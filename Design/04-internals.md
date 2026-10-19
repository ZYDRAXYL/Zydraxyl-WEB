# 04 — ระบบภายใน

> WEB ไม่มีฐานข้อมูลและไม่มี server — "data model" ของ WEB คือไฟล์ JSON ที่สร้างใน CI แล้วกลายเป็นหน้า HTML
> ทุกไฟล์ที่ WEB **สร้างเอง** และมีคนอื่นอ่าน มี `format` + `formatVersion` ตั้งแต่ไฟล์แรก (ECO-R1, ECO-R2)

---

## 1. ข้อมูลเข้า-ออก

| ไฟล์ | format | ใครเขียน | ใครอ่าน | ใน repo WEB |
|---|---|---|---|---|
| `vendor/eco/catalog/eco.json` (+ `.minisig`) | `eco.catalog` 1.0 (ECO-K3) | repo สัญญา | WEB build · เผยแพร่ให้ Hub/แอป/Z.I.Z | vendor (ห้ามแก้ · ECO-R32) |
| `vendor/eco/compat-matrix.json` | ข้อเสนอ P6 | CI ของ repo สัญญา (ECO-R31) | WEB build | vendor |
| `vendor/eco/schemas/**` | JSON Schema 2020-12 | repo สัญญา + แอปเจ้าของ format | WEB build → `/schemas/` | vendor |
| `vendor/eco/tokens/tokens.css` | — (ECO-T3) | generator ของ repo สัญญา | หน้าเว็บ | vendor |
| `eco-release.json` (asset ใน release ของแต่ละแอป) | `eco.release` 1.0 — ข้อเสนอ P2 | release workflow ของแอป | WEB fetch · Hub | ไม่เก็บ — รวมเข้า `data/` |
| `data/releases/<appId>.json` | `eco.releases` 1.0 — ข้อเสนอ P1 | WEB fetch (A) | WEB build · Hub | commit โดย bot |
| `content/<lang>/**.md` · `i18n/<lang>.json` | — | คน | WEB build | ต้นฉบับของ WEB |

## 2. Pipeline ดึง release — `tools/fetch-releases.mjs` (จังหวะ A)

### 2.1 ทริกเกอร์

| ทริกเกอร์ | เมื่อไหร่ | หมายเหตุ |
|---|---|---|
| `repository_dispatch` type `eco-release` | release workflow ของแอปใด ๆ publish เสร็จ | payload `{app, tag}` ใช้เป็น **คำใบ้** เท่านั้น — fetch ยังไล่ทุกแอปเสมอ (payload ปลอมไม่มีผล) |
| `schedule` วันละครั้ง (เช่น 03:17 UTC) | เก็บตก dispatch ที่หาย · release ที่คนสร้างมือ | GitHub ไม่ยิง workflow จาก event ที่สร้างด้วย `GITHUB_TOKEN` (`UPDATE.md` §2.17) |
| `workflow_dispatch` | กดมือ | — |
| push ที่แตะ `content/` `templates/` `vendor/` | แก้เนื้อหา/สัญญา | ข้าม fetch ใช้ `data/` ที่ commit อยู่ |

### 2.2 ขั้นตอนต่อแอป (ทุก `apps[].builds[]` ใน `eco.json`)

```
1. ตรวจ build: platform == "windows-x64" (v1 — coordinator default 7) · releaseRepo อยู่ใน org ZYDRAXYL · tagPattern ไม่ว่าง
2. GET /repos/{releaseRepo}/releases?per_page=100&page=n   (ไล่จนหน้าว่าง · Authorization: token · User-Agent · ETag cache)
3. กรอง: tag ตรง tagPattern (glob → regex ที่ anchor ทั้งสองข้าง) · ไม่ใช่ draft · prerelease → channel "prerelease"
4. แยกเวอร์ชันจาก tag: ตัด prefix ตาม tagPattern → ต้องตรง ^\d+\.\d+\.\d+$ (ไม่ตรง = ข้ามพร้อม warning ใน log)
5. เลือกไฟล์: จับคู่ asset กับ glob ใน builds[].assets ({installer, portable}) · URL ต้องขึ้นต้นด้วย
   https://github.com/{releaseRepo}/releases/download/{tag}/   (ECO-K4) ไม่งั้นทิ้ง asset นั้น
6. SHA-256 ตามลำดับ §2.4
7. ถ้ามี asset ชื่อ eco-release.json → โหลด (≤ 64 KB) · ตรวจ format/app/version ตรงกับ release · ไม่ตรง = ไม่ใช้ + warning
8. เรียงด้วยเลขเวอร์ชัน (compareVersions — ทีละ segment แบบตัวเลข) **ไม่เชื่อลำดับของ API** (ECO-K4, UPDATE.md §2.17)
9. ใส่ revoked = sha256 อยู่ใน eco.json revoked.sha256
10. เขียน data/releases/<appId>.json (เรียง key คงที่ → diff สะอาด)
```

### 2.3 กฎเลือก "ล่าสุด"

ล่าสุด = เวอร์ชันสูงสุดใน channel `stable` ที่ไม่ถูก revoke และมี asset อย่างน้อย 1 ไฟล์ · เท่ากัน = ตัวที่มาก่อนชนะ
(ตรงกับ `pickOwnRelease()` ของ DraconDex หลังแก้ §2.17) · ไม่ใช้ `/releases/latest` และไม่ใช้ป้าย "Latest" ของ GitHub

### 2.4 ที่มาของ SHA-256 (เรียงตามความน่าเชื่อ)

| ลำดับ | แหล่ง | `sha256Source` |
|---|---|---|
| 1 | `digest: "sha256:<hex>"` ของ asset (GitHub คำนวณเอง ตั้งแต่ 2025-06, เปลี่ยนไม่ได้) | `github-digest` |
| 2 | บรรทัดใน `checksums-sha256.txt` ของ release เดียวกัน (DraconDex มีอยู่แล้ว) | `checksums-file` |
| 3 | CI โหลดไฟล์มา hash เอง ครั้งเดียว แล้ว cache ตาม `tag+name+size` | `ci-computed` |

ถ้า 1 กับ 2 มีทั้งคู่แต่ไม่ตรงกัน → **ไม่แสดงปุ่มดาวน์โหลดของไฟล์นั้น** + build ขึ้น warning ใน summary (ไฟล์อาจถูกแทนที่)

### 2.5 ยามกันพัง (fail เสียงดัง ไม่เงียบ)

| เงื่อนไข | ผล |
|---|---|
| ไม่มี secret token | job แดง พร้อมชื่อ secret + วิธีตั้ง (ECO-G5) |
| API ตอบไม่ใช่ 200 / เน็ตล่ม ระหว่าง fetch แอปใด | **ไม่เขียนทับ** `data/releases/<appId>.json` เดิม · ขึ้น warning · เว็บยังแสดงข้อมูลเก่าพร้อมป้าย "ข้อมูล ณ …" |
| แอปที่เคยมี release แต่รอบนี้ได้ 0 ตัว / จำนวนลดลง | job แดง — release ไม่ควรหายไปเอง (repo กลายเป็น private = เคสจริง `UPDATE.md` §2.17) · ผ่านได้เมื่อคนใส่ `allowShrink: ["<appId>"]` ใน input ของ workflow_dispatch |
| `eco.json` ไม่ตรง `eco.lock.json` | build แดง (ECO-R32) |
| แอปใน `eco.json` ไม่มี build `windows-x64` | ไม่ใช่ error — หน้าแอปแสดง "ยังไม่มีให้ดาวน์โหลดบน Windows" (เช่น Ourobask วันนี้, T3-A §0) |

### 2.6 งบ rate limit

แอป ~10 × หน้า 1–2 หน้า + `eco-release.json` เฉพาะ release ใหม่ (cache ตาม tag) ≈ 30 request ต่อรอบ ≪ 5,000/ชม. ของ token
→ ไม่ต้องจำกัดอะไรเพิ่ม (ponytail: ถ้าวันหนึ่ง release เกินหลายพันตัว ค่อยเปลี่ยนเป็นดึงเฉพาะหน้าที่ ETag เปลี่ยน)

### 2.7 `data/releases/<appId>.json` — format `eco.releases` 1.0 (ข้อเสนอ P1)

ไฟล์เดียวกันนี้เผยแพร่ที่ `/releases/<appId>.json` ให้ Hub ใช้แทน GitHub API

```json
{
  "format": "eco.releases", "formatVersion": "1.0",
  "app": "bahamyth", "generatedAt": "2026-10-18T03:17:42Z", "ecoContract": "eco-v0.1.0",
  "builds": [
    {
      "build": "exe", "platform": "windows-x64",
      "releaseRepo": "ZYDRAXYL/Zydraxyl-WEB", "tagPattern": "bahamyth-v*",
      "latest": "1.3.0",
      "releases": [
        {
          "version": "1.3.0", "tag": "bahamyth-v1.3.0", "channel": "stable",
          "publishedAt": "2026-10-12T07:08:00Z",
          "notesUrl": "https://github.com/ZYDRAXYL/Zydraxyl-WEB/releases/tag/bahamyth-v1.3.0",
          "assets": [
            {
              "role": "portable", "name": "BahaMyth-1.3.0-win-x64.zip",
              "url": "https://github.com/ZYDRAXYL/Zydraxyl-WEB/releases/download/bahamyth-v1.3.0/BahaMyth-1.3.0-win-x64.zip",
              "bytes": 88080384, "sha256": "9f2b…", "sha256Source": "github-digest"
            },
            {
              "role": "installer", "name": "BahaMyth-Setup-1.3.0.exe", "url": "…", "bytes": 84934656, "sha256": "…",
              "sha256Source": "checksums-file"
            }
          ],
          "eco": {
            "writes": [{"format": "baha.world", "version": "1.3"}, {"format": "ddx.page", "version": "1.2"}],
            "reads": [{"format": "baha.world", "majors": [1]}, {"format": "eco.entity-set", "majors": [1]}],
            "nativeData": {"id": "baha.world", "version": "1.3"}
          },
          "revoked": false
        }
      ]
    }
  ]
}
```

- `eco` มาจาก `eco-release.json` (P2) — release ที่ไม่มีไฟล์นั้น (เช่น DraconDex ก่อน v6) → `"eco": null` → หน้าเว็บแสดง "ไม่ระบุ"
- notes ไม่อยู่ในไฟล์นี้ (Hub ไม่ต้องใช้) · หน้า HTML ดึง notes ระหว่าง fetch แล้วเก็บแยกที่ `data/notes/<appId>/<version>.md`
- กติกาผู้อ่านของไฟล์นี้ = ECO-R14 (ข้ามฟิลด์ที่ไม่รู้จัก)

### 2.8 `eco-release.json` — format `eco.release` 1.0 (ข้อเสนอ P2, asset ใน release ของแอป)

```json
{
  "format": "eco.release", "formatVersion": "1.0", "app": "bahamyth", "version": "1.3.0",
  "build": "exe", "platform": "windows-x64", "ecoProtocol": 1, "minWindows": "10.0.19045",
  "formats": {
    "writes": [{"format": "baha.world", "version": "1.3"}, {"format": "ddx.page", "version": "1.2"},
               {"format": "eco.entity-set", "version": "1.0"}],
    "reads": [{"format": "baha.world", "majors": [1]}, {"format": "eco.entity-set", "majors": [1]}]
  },
  "nativeData": {"id": "baha.world", "version": "1.3"},
  "mcp": {"protocols": ["2025-11-25"]},
  "summary": {"th": "เพิ่มเส้นเวลาแบบหลายสาย", "en": "Multi-track timelines"}
}
```

ทำไมต้องมีทั้งที่ `eco.json` มี `formats` แล้ว: `eco.json` บอกแค่ **ปัจจุบัน** — คลังเวอร์ชันเก่า (F12) และการเตือน "เวอร์ชันเก่าเปิดข้อมูลใหม่ไม่ได้"
ของ Hub (ECO-K7) ต้องรู้ว่า **แต่ละ release** อ่าน/เขียนอะไร · ไฟล์นี้ release workflow สร้างจากค่าคงที่ในโค้ดของแอป ไม่ใช่เขียนมือ

## 3. ตารางความเข้ากันได้ (จังหวะ B)

สองแหล่ง แสดงแยกกันชัด ๆ เพื่อไม่ให้ "ประกาศ" ดูเหมือน "ทดสอบแล้ว":

| แหล่ง | ความหมาย | ป้ายบนเว็บ |
|---|---|---|
| `compat-matrix.json` จาก repo สัญญา (ECO-R31, ผล CI จาก fixture) | **ทดสอบแล้ว** | ✓ เปิดได้ (ทดสอบ) · ⚠ … · ✕ … |
| `eco` ของแต่ละ release (P2) + ตาราง §6.1 ของสัญญา | **ตามที่แอปประกาศ** | ตัวอักษรจาง + "ตามที่ประกาศ" |

กติกาแปลงเป็นป้าย (ใช้ ECO-R15 ตรง ๆ, `W` = เวอร์ชันที่ผู้เขียนเขียน, `R` = majors ที่ผู้อ่านประกาศ):

| เงื่อนไข | ป้าย | คำบนเว็บ |
|---|---|---|
| major(W) ∈ R และผู้อ่านรู้จัก minor ≥ minor(W) | ✓ | เปิดได้เต็ม |
| major(W) ∈ R แต่ผู้อ่านรู้จัก minor ต่ำกว่า | ⚠ | เปิดได้ บางส่วนอาจไม่แสดง (ECO-R15 #6) |
| major(W) ∉ R · ผู้อ่านไม่รู้จัก format | ✕ | ดูได้อย่างเดียว (rendition) |

`minReader` อยู่ในไฟล์แต่ละไฟล์ ไม่อยู่ใน release → เว็บบอกได้แค่ระดับ "ตามที่ประกาศ" · คำตอบสุดท้ายอยู่ที่ตารางที่ทดสอบแล้ว

## 4. การเผยแพร่แคตตาล็อก

1. `vendor/eco/catalog/eco.json` + `.minisig` ถูกคัดลอกไป `dist/eco.json` **ไบต์ต่อไบต์** (ห้าม pretty-print ห้าม minify — ลายเซ็นผูกกับไบต์)
2. build ตรวจ sha256 กับ `eco.lock.json` และตรวจลายเซ็นด้วย public key ที่ฝังใน `tools/` (Node `crypto` Ed25519) — ไม่ผ่าน = build แดง
   (กันเว็บเผยแพร่แคตตาล็อกที่ Hub จะปฏิเสธ — ECO-K2)
3. URL คงที่ตลอดไป: `https://<origin>/eco.json` · `https://<origin>/eco.json.minisig` · `https://<origin>/releases/<appId>.json`
   — Hub ฝัง `<origin>` ไว้ใน binary จึง **ย้ายโดเมนไม่ได้โดยไม่ทิ้ง Hub รุ่นเก่า** ❓ → Grill Q4
4. GitHub Pages ส่ง `ETag` + `Cache-Control: max-age=600` [K, verify] → Hub ใช้ `If-None-Match` ได้ฟรี
5. ลายเซ็นของ `/releases/*.json` — ❓ → Grill Q13 (ทางเลือก: ไม่เซ็น + Hub ตรวจ prefix URL และ sha256 · หรือเซ็นด้วย "index key" ใน CI ที่ประกาศ public key ไว้ใน `eco.json`)

## 5. Release mirror (ใช้เมื่อ Grill Q5 = ค)

| เรื่อง | กติกา |
|---|---|
| ใครรัน | release workflow ของ repo ซอร์ส (private) — ยกแบบ DraconDex `mirror-release.sh` + job `mirror` (`UPDATE.md` §2.17) |
| ปลายทาง | `ZYDRAXYL/Zydraxyl-WEB` releases |
| tag | `<appId>-v<X.Y.Z>` เสมอ (เช่น `bahamyth-v1.3.0`) → `tagPattern` ใน `eco.json` = `"<appId>-v*"` · ไม่มีสองแอปชน namespace |
| ไฟล์ | asset ครบชุดเดิม + `eco-release.json` + `checksums-sha256.txt` |
| notes | คัดลอก + ต่อท้ายบรรทัด "ลิงก์ด้านบนชี้เข้า repo ที่ไม่ public" (แบบเดิมของ DraconDex) |
| token | PAT ตัวเดียวของ chain (ECO-G5) ที่มี `contents: write` บน Zydraxyl-WEB · ไม่มี = fail เสียงดัง |
| ป้าย "Latest" ของ GitHub | ไม่มีความหมาย (หลายแอปปนกัน) — ไม่มีใครพึ่ง (ECO-K4 จัดอันดับด้วยเวอร์ชัน) |
| DraconDex | **ไม่ย้าย** — ยังอยู่ที่ DraconDex-WEB เพราะ updater ในแอปที่ติดตั้งไปแล้วอ่านที่นั่น (`UPDATE.md` §2.1) |
| repo ซอร์สที่เป็น public | release ที่ repo ตัวเองได้เลย ไม่ต้อง mirror (`releaseRepo` = repo นั้น) |

## 6. i18n th/en

| เรื่อง | กติกา |
|---|---|
| URL | ไทยที่ราก `/…` · อังกฤษใต้ `/en/…` · path เป็น ASCII ทั้งหมด (`/apps/bahamyth/versions/`) |
| ไม่ redirect อัตโนมัติ | ไม่ดู `Accept-Language` (GitHub Pages ทำไม่ได้อยู่แล้ว และทำลาย cache) · มีลิงก์ "ไทย \| EN" ทุกหน้าไปหน้าเดียวกันอีกภาษา |
| ข้อความ UI | `i18n/th.json` / `en.json` · build แดงถ้า key ไม่ตรงกัน (แบบ `check-l10n.sh` ของ QuetzaLib) |
| เนื้อหา | `content/th/x.md` คู่ `content/en/x.md` · ไม่มีภาษาอังกฤษ → หน้า `/en/x/` แสดงเนื้อหาไทย + แถบ "ยังไม่มีฉบับภาษาอังกฤษ" (ไม่แปลด้วยเครื่องเงียบ ๆ) · ใส่ `hreflang` เฉพาะเมื่อมีทั้งคู่ |
| ชื่อแอป · format id · เลขเวอร์ชัน | ไม่แปล |
| release notes | แสดงตามที่เขียนบน GitHub · ถ้ามี `summary.{th,en}` ใน `eco-release.json` แสดงเป็นบรรทัดแรก ❓ → Grill Q25 |
| วันที่ | ตาราง = ISO `2026-10-12` (เรียงได้) · ข้อความ = `Intl.DateTimeFormat('th-TH-u-ca-gregory')` "12 ต.ค. 2026" (ค.ศ.) |
| ขนาดไฟล์ | `84 MB` ทศนิยม 1 ตำแหน่ง · หารด้วย 1,048,576 แต่เขียน "MB" — ตรงกับตัวเลขที่ Windows Explorer แสดงในเครื่องผู้ใช้ |
| ฟอนต์ | `"Segoe UI Variable Text","Segoe UI","Noto Sans Thai UI","Noto Sans Thai",system-ui,sans-serif` (T4-A D3) + `woff2` subset ไทย/ละติน host เอง `font-display:swap` + preload |
| ระยะบรรทัด | เนื้อหา ≥ 1.6 · หัวข้อ ≥ 1.35 · ห้าม 1.1–1.2 (สระ/วรรณยุกต์ซ้อนถูกตัด) |
| ตัดคำ | `lang="th"` ให้เบราว์เซอร์ตัดคำไทย · hash/path/URL ใช้ `overflow-wrap:anywhere` · ไม่ใช้ `text-overflow:ellipsis` กับข้อความไทย |

## 7. Hosting

| เรื่อง | ค่า |
|---|---|
| ที่ | GitHub Pages ของ `ZYDRAXYL/Zydraxyl-WEB` · deploy ด้วย `actions/upload-pages-artifact` + `actions/deploy-pages` |
| โดเมน | ❓ Grill Q4 — แนะนำโดเมนของตัวเองตั้งแต่วันแรก (`CNAME`) · HTTPS บังคับ |
| ขีดจำกัด | site ≤ 1 GB · bandwidth ~100 GB/เดือน (soft) [K, verify] — ไม่มี binary บนเว็บจึงห่างมาก |
| header | ตั้งไม่ได้ → CSP ผ่าน `<meta>` (`frame-ancestors` ใช้ใน meta ไม่ได้ — ยอมรับ: เว็บไม่มีอะไรให้ clickjack) |
| redirect | ไม่มี server redirect → **URL ที่ประกาศแล้วห้ามย้าย** (§9) · ถ้าจำเป็นใช้หน้า `<meta http-equiv="refresh">` |

## 8. ความปลอดภัย — ค่าจาก GitHub ทุกตัวไม่น่าเชื่อ (แบบ `UPDATE.md` §2.3)

| ค่า | ตรวจ |
|---|---|
| `tag_name` | ตรง `tagPattern` + เวอร์ชัน `^\d+\.\d+\.\d+$` |
| `browser_download_url` | prefix `https://github.com/<releaseRepo>/releases/download/<tag>/` (pin ทั้ง host และ path) |
| `html_url` | prefix `https://github.com/<releaseRepo>/releases/` |
| `body` (notes) | ≤ 20,000 ตัวอักษร · `markdown-it` `html:false` · ลิงก์ที่ชี้ repo private ของ org → แสดงเป็นข้อความ + หมายเหตุ |
| `name`, `size` | ชื่อไฟล์ escape ทุกที่ · size เป็นจำนวนเต็ม ≥ 0 |
| `eco-release.json` | ≤ 64 KB · ต้อง parse ได้ · `app`/`version` ตรงกับ release · ฟิลด์ที่ไม่รู้จักข้าม (ECO-R14) |

ลิงก์ `zydraxyl://` บนเว็บสร้างจาก `appId`/`version` ที่ผ่านการตรวจแล้วเท่านั้น · ลิงก์ภายนอกทุกตัว `rel="noopener noreferrer"`

## 9. URL ที่สัญญาว่าจะไม่เปลี่ยน

| URL | ทำไม |
|---|---|
| `/eco.json` · `/eco.json.minisig` | Hub ฝังไว้ (ECO-K1) |
| `/releases/<appId>.json` | Hub ใช้แทน API (P1) |
| `/schemas/<format>/<MAJOR.MINOR>.schema.json` | `$id` ของ schema (P7) |
| `/apps/<appId>/` · `/apps/<appId>/<version>/` | ลิงก์ที่ผู้ใช้แชร์/ใส่ใน issue |
| `/open/` | ลิงก์ที่อยู่ในไฟล์ส่งออกแล้ว (P4) — **อยู่ในไฟล์ของผู้ใช้ตลอดไป** |

## 10. การทดสอบ (`node --test`, ไม่มี network)

| เทสต์ | กันอะไร |
|---|---|
| feed เรียงผิดจริงจาก `UPDATE.md` §2.17 → ล่าสุดต้องเป็นตัวที่เลขสูงสุด | บั๊ก 2.9 vs 2.10 |
| tag ของ train อื่น (`flutter-v*`, `sdb-v*`) ใน repo เดียวกันถูกข้าม | `UPDATE.md` §2.8 |
| asset URL ชี้ repo อื่น → ถูกทิ้ง | pin prefix |
| sha256 ในแคตตาล็อก `revoked` → ไม่มีปุ่มดาวน์โหลด | F9 |
| digest กับ checksums ไม่ตรงกัน → ไม่มีปุ่มดาวน์โหลด | §2.4 |
| จำนวน release ลดลง → fetch แดง | §2.5 |
| `i18n/th.json` vs `en.json` key ตรงกัน | §6 |
| `dist/eco.json` sha256 == lock · ลายเซ็นผ่าน | §4 |
| regex ของหน้า `open#` = regex ใน fixture ของ repo สัญญา (ถ้ามี) | ECO-C2 |
| ลิงก์ภายในทุกตัวใน `dist/` เปิดได้ (offline link check) | URL หาย |
