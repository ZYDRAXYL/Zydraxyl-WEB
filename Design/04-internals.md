# 04 — ระบบภายใน

> WEB ไม่มีฐานข้อมูลและไม่มี server — "data model" ของ WEB คือไฟล์ JSON ที่สร้างใน CI แล้วกลายเป็นหน้า HTML
> ทุกไฟล์ที่ WEB **สร้างเอง** และมีคนอื่นอ่าน มี `format` + `formatVersion` ตั้งแต่ไฟล์แรก (ECO-R1, ECO-R2)

---

## 1. ข้อมูลเข้า-ออก

| ไฟล์ | format | ใครเขียน | ใครอ่าน | ใน repo WEB |
|---|---|---|---|---|
| `vendor/eco/catalog/eco.json` (+ `.minisig`) | `eco.catalog` 1.0 (ECO-K3) | repo สัญญา | WEB build · เผยแพร่ให้ Hub/แอป/Z.I.Z | vendor (ห้ามแก้ · ECO-R32) |
| `vendor/eco/compat-matrix.json` | ข้อเสนอ W-P6 | CI ของ repo สัญญา (ECO-R31) | WEB build | vendor |
| `vendor/eco/schemas/**` | JSON Schema 2020-12 | repo สัญญา + แอปเจ้าของ format | WEB build → `/schemas/` | vendor |
| `vendor/eco/tokens/tokens.css` | — (ECO-T3) | generator ของ repo สัญญา | หน้าเว็บ | vendor |
| `eco-release.json` (asset ใน release ของแต่ละแอป) | `eco.release-meta` 1.0 — ข้อเสนอ W-P2 (ไฟล์ที่ ECO-K8 อ้างถึงแต่ยังไม่มีรหัส format) | release workflow ของแอป | WEB fetch · Hub | ไม่เก็บ — รวมเข้า `data/` |
| `data/releases/<appId>.json` (+ `.minisig` ตอน build) | `eco.releases` 1.0 — **ECO-K8** (อยู่ในทะเบียน ECO-I3 แล้ว) | WEB fetch (A) · เซ็นใน (B) | WEB build · Hub | commit โดย bot (ไม่ commit ลายเซ็น) |
| `content/<lang>/**.md` · `i18n/<lang>.json` | — | คน | WEB build | ต้นฉบับของ WEB |

## 2. Pipeline ดึง release — `tools/fetch-releases.mjs` (จังหวะ A)

### 2.1 ทริกเกอร์

| ทริกเกอร์ | เมื่อไหร่ | หมายเหตุ |
|---|---|---|
| `repository_dispatch` type `eco-release` | release workflow ของแอปใด ๆ publish เสร็จ | payload `{app, tag}` ใช้เป็น **คำใบ้** เท่านั้น — fetch ยังไล่ทุกแอปเสมอ (payload ปลอมไม่มีผล) |
| `schedule` วันละครั้ง (เช่น 03:17 UTC) | เก็บตก dispatch ที่หาย · release ที่คนสร้างมือ | GitHub ไม่ยิง workflow จาก event ที่สร้างด้วย `GITHUB_TOKEN` (`UPDATE.md` §2.17) · ⚠ GitHub ปิด scheduled workflow ของ repo public ที่ไม่มีความเคลื่อนไหว 60 วัน **(verify)** — WEB commit `data/` เฉพาะเมื่อเปลี่ยน จึงต้องมี keep-alive (เช่น commit เดือนละครั้ง หรือเปิด workflow ใหม่ด้วย `gh workflow enable` — เลือกตอนสร้าง) · ป้าย "ข้อมูลเก่า" (F31) คำนวณใน `site.js` จาก `generatedAt` จึงขึ้นได้แม้ CI หยุด |
| `workflow_dispatch` | กดมือ | — |
| push ที่แตะ `content/` `templates/` `vendor/` | แก้เนื้อหา/สัญญา | ข้าม fetch ใช้ `data/` ที่ commit อยู่ |

### 2.2 ขั้นตอนต่อแอป (ทุก `apps[].builds[]` ใน `eco.json`)

```
1. ตรวจ build: platform == "windows-x64" (v1 — coordinator default 7; macOS/Linux = later: เพิ่ม platform ใน eco.json แล้วผ่อนเงื่อนไขนี้ ไม่ต้องรื้อ)
   · releaseRepo อยู่ใน org ZYDRAXYL · tagPattern ไม่ว่าง
2. GET /repos/{releaseRepo}/releases?per_page=100&page=n   (ไล่จนหน้าว่าง · Authorization: token · User-Agent · ETag cache)
3. กรอง: tag ตรง tagPattern (glob → regex ที่ anchor ทั้งสองข้าง) · ตัด draft เสมอ ·
   channel = "beta" เมื่อ GitHub ตั้ง prerelease:true ไม่งั้น "stable" (ECO-K8 — ไม่เดาจากชื่อ tag) · ไม่ตัด beta ออกจากดัชนี
4. แยกเวอร์ชันจาก tag: ตัด prefix ตาม tagPattern → ต้องเป็น SemVer X.Y.Z หรือ X.Y.Z-<pre> เช่น 1.3.0-beta.2
   (ไม่ตรง = ข้ามพร้อม warning ใน log)
5. เลือกไฟล์: จับคู่ asset กับ glob ใน builds[].assets → kind = ชื่อ key ({installer, portable}) · URL ต้องขึ้นต้นด้วย
   https://github.com/{releaseRepo}/releases/download/{tag}/   (ECO-K4) ไม่งั้นทิ้ง asset นั้น
   asset ที่ไม่ตรง glob ใด (เช่น DraconDex-Portable-<v>.exe ไฟล์เดียว) และไม่ใช่ checksums/eco-release.json
   → เก็บใน otherAssets (ชื่อ · ขนาด · sha256) เพื่อแสดงเป็น "ไฟล์อื่น" บนหน้า release เท่านั้น — ไม่มีปุ่ม Hub · ไม่อยู่ใน assets[] ของ ECO-K8
6. SHA-256 ตามลำดับ §2.4
7. ถ้ามี asset ชื่อ eco-release.json → โหลด (≤ 64 KB) · ตรวจ format/app/version ตรงกับ release · ไม่ตรง = ไม่ใช้ + warning
   · ถ้ามี entry ต้องตรงกับ builds[].entry ของ eco.json ไม่งั้น warning (ค่าที่ใช้คือของ eco.json — ECO-K3)
8. เรียงด้วยเวอร์ชันแบบ SemVer (ตัวเลขทีละ segment: 2.9 < 2.10 · 1.3.0-beta.2 < 1.3.0) **ไม่เชื่อลำดับของ API** (ECO-K4)
9. ใส่ revoked = sha256 อยู่ใน eco.json revoked.sha256
10. เขียน data/releases/<appId>.json (เรียง key คงที่ → diff สะอาด) · generatedAt เปลี่ยนเฉพาะเมื่อเนื้อหาส่วนอื่นเปลี่ยน
    (เทียบ diff โดยไม่นับ generatedAt) → cron ที่ไม่เจอ release ใหม่ไม่สร้าง commit
```

### 2.3 กฎเลือก "ล่าสุด"

ล่าสุด = เวอร์ชันสูงสุดใน channel `stable` ที่ไม่ถูก revoke และมี asset อย่างน้อย 1 ไฟล์ · เท่ากัน = ตัวที่มาก่อนชนะ
(ตรงกับ `pickOwnRelease()` ของ DraconDex หลังแก้ §2.17 + ตัด prerelease เฉพาะขั้นนี้ตาม ECO-K4) · ไม่ใช้ `/releases/latest` และไม่ใช้ป้าย "Latest" ของ GitHub
· beta ไม่เคยเป็น "ล่าสุด" แต่ยังอยู่ในดัชนีและแสดงหลังสวิตช์ "แสดงรุ่นทดสอบ" (F8)

### 2.4 ที่มาของ SHA-256 (เรียงตามความน่าเชื่อ)

| ลำดับ | แหล่ง | `sha256Source` |
|---|---|---|
| 1 | `digest: "sha256:<hex>"` ของ asset (GitHub คำนวณเองตั้งแต่ราว 2025-06 — `[S]` จาก snippet ของ research ยังไม่ได้อ่านเอกสารจริง · **ตรวจกับ `api.github.com` บน asset จริงก่อนพึ่ง** · asset ที่อัปโหลดก่อนหน้านั้นได้ `digest: null`) | `github-digest` |
| 2 | บรรทัดใน `checksums-sha256.txt` ของ release เดียวกัน (DraconDex มีตั้งแต่ 2026-08-07) | `checksums-file` |
| 3 | CI โหลดไฟล์มา hash เอง ครั้งเดียว แล้ว cache ตาม `tag+name+size` | `ci-computed` |

ถ้า 1 กับ 2 มีทั้งคู่แต่ไม่ตรงกัน → **ไม่แสดงปุ่มดาวน์โหลดของไฟล์นั้น** + build ขึ้น warning ใน summary (ไฟล์อาจถูกแทนที่)
· asset ที่ `digest: null` และไม่มี checksums (release เก่าของ DraconDex ก่อน 2026-08-07) ต้องได้ sha256 จากข้อ 3 เสมอ (มี fixture ใน §10)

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
→ ไม่ต้องจำกัดอะไรเพิ่ม (ข้อจำกัดที่รู้: ดึงทุกหน้าทุกรอบ · ถ้าวันหนึ่ง release เกินหลายพันรายการค่อยเปลี่ยนเป็นดึงเฉพาะหน้าที่ ETag เปลี่ยน)

### 2.7 `data/releases/<appId>.json` — format `eco.releases` 1.0 (ECO-K8)

WEB **รับ ECO-K8 ตามที่เขียน** — โครง ชื่อฟิลด์ และการเซ็นเหมือน Hub `04-internals.md` §3.4 ทุกตัว · ไฟล์เดียวกันนี้เผยแพร่ที่ `/eco/releases/<appId>.json` (+ `.minisig`, §4)
ฟิลด์ที่ติดป้าย *(W-P10)* เป็นฟิลด์เพิ่มแบบ optional ที่ WEB ใช้ — ผู้อ่านที่ไม่รู้จักข้ามได้ (ECO-R14) · ขอให้สัญญาบันทึกไว้ใน ECO-K8 (06 §6 W-P10)

```json
{
  "format": "eco.releases", "formatVersion": "1.0", "app": "bahamyth", "generatedAt": "2026-10-18T03:17:42Z",
  "releases": [
    {
      "version": "1.3.0", "tag": "bahamyth-v1.3.0", "channel": "stable", "publishedAt": "2026-10-12T07:08:00Z",
      "notes": "## มีอะไรใหม่\n…(ตัดที่ 8,000 ตัวอักษร)",
      "notesUrl": "https://github.com/ZYDRAXYL/Zydraxyl-WEB/releases/tag/bahamyth-v1.3.0",
      "assets": [
        {
          "build": "exe", "platform": "windows-x64", "kind": "portable",
          "name": "BahaMyth-1.3.0-win-x64.zip",
          "url": "https://github.com/ZYDRAXYL/Zydraxyl-WEB/releases/download/bahamyth-v1.3.0/BahaMyth-1.3.0-win-x64.zip",
          "sizeBytes": 88080384, "sha256": "9f2b…", "entry": "BahaMyth.exe", "sha256Source": "github-digest"
        },
        {
          "build": "exe", "platform": "windows-x64", "kind": "installer",
          "name": "BahaMyth-Setup-1.3.0.exe", "url": "…", "sizeBytes": 84934656, "sha256": "…", "entry": "BahaMyth.exe",
          "sha256Source": "checksums-file"
        }
      ],
      "native": {"format": "<id ที่เก็บ native ของ BahaMyth — ยังไม่ลงทะเบียนใน ECO-I3>", "writes": "1.3", "reads": ">=1.0.0 <2.0.0"},
      "ecoProtocol": 1,
      "formats": {
        "writes": [{"format": "ddx.page", "version": "1.0"}, {"format": "eco.entity-set", "version": "1.0"}],
        "reads": [{"format": "eco.entity-set", "majors": [1]}]
      },
      "summary": {"th": "เพิ่มเส้นเวลาแบบหลายสาย", "en": "Multi-track timelines"},
      "otherAssets": [],
      "revoked": false
    }
  ]
}
```

| ฟิลด์ | ที่มา | หมายเหตุ |
|---|---|---|
| `version` `tag` `channel` `publishedAt` `notes` `assets[]` `native` `ecoProtocol` | ECO-K8 | `notes` ตัดที่ 8,000 ตัวอักษร (ECO-K8) · `entry` มาจาก `builds[].entry` ของ `eco.json` |
| `kind` | ชื่อ key ใน `builds[].assets` (`installer` / `portable`) | ⚠ Hub §3.4 ตัวอย่างเขียน `"zip"` — ชุดค่าของ `kind` ต้องตกลงในสัญญา (W-P10) |
| `native` | `eco-release.json` (§2.8) | id ของ **ที่เก็บ native** (ทะเบียน native ใน ECO-I3: `ddx.vault`, `ryu.project`, …) **ไม่ใช่** format แลกเปลี่ยน · BahaMyth/LevelthanQ/Ourobask ยังไม่มี id native (ECO-I3 ⚠) — ตัวอย่างข้างบนจึงเป็นตัวยึดที่ · release ที่ไม่มี `eco-release.json` (เช่น DraconDex ≤ 5) → ไม่มี `native` → เว็บแสดง "ไม่ระบุ" |
| `formats` *(W-P10)* | `eco-release.json` (optional) | format **แลกเปลี่ยน** (`.zeco`) ที่ release นี้อ่าน/เขียน — คนละเรื่องกับ `native` · ไม่มี = "ไม่ระบุ" |
| `sha256Source` `notesUrl` `summary` `otherAssets` `revoked` *(W-P10)* | WEB | ใช้แสดงผลบนเว็บ · Hub ไม่ต้องใช้ |

- ตัวอย่างนี้สมมติว่า BahaMyth ใช้ mirror กลาง (Grill Q5 = ค/ง) — ถ้า repo ของแอปเป็น public, `url` ชี้ repo นั้น
- notes ฉบับเต็ม (ไม่ตัด) เก็บแยกที่ `data/notes/<appId>/<version>.md` สำหรับหน้า HTML เท่านั้น
- กติกาผู้อ่านของไฟล์นี้ = ECO-R14 (ข้ามฟิลด์ที่ไม่รู้จัก)

### 2.8 `eco-release.json` — format `eco.release-meta` 1.0 (ข้อเสนอ W-P2, asset ใน release ของแอป)

ECO-K8 อ้างถึงไฟล์นี้แล้ว (`native` และ `ecoProtocol` มาจากมัน) และ Eco Q16 แนะนำให้บังคับ แต่ยังไม่มีรหัส format ในทะเบียน ECO-I3 —
WEB เสนอรหัส **`eco.release-meta`** (ตั้งให้ต่างจาก `eco.releases` ชัด ๆ กันพิมพ์สลับใน schema/fixture/URL)

```json
{
  "format": "eco.release-meta", "formatVersion": "1.0", "app": "bahamyth", "version": "1.3.0",
  "build": "exe", "platform": "windows-x64",
  "native": {"format": "<id ที่เก็บ native>", "writes": "1.3", "reads": ">=1.0.0 <2.0.0"},
  "ecoProtocol": 1,
  "entry": "BahaMyth.exe",
  "formats": {
    "writes": [{"format": "ddx.page", "version": "1.0"}, {"format": "eco.entity-set", "version": "1.0"}],
    "reads": [{"format": "eco.entity-set", "majors": [1]}]
  },
  "summary": {"th": "เพิ่มเส้นเวลาแบบหลายสาย", "en": "Multi-track timelines"},
  "minWindows": "10.0.19045"
}
```

| ฟิลด์ | บังคับ | เหตุผล |
|---|---|---|
| `native` · `ecoProtocol` | ✓ (ECO-K8) | Hub ตรวจก่อนเปิดด้วย `nativeFormat` × `native.reads` (ECO-K7) |
| `entry` | ไม่ (ยืนยันค่าใน `eco.json` — Eco Q16) | ค่าที่ใช้จริงมาจาก `eco.json` ที่เซ็นแล้ว (ECO-K3) |
| `formats` · `summary` · `minWindows` | ไม่ | แสดงบนเว็บ (คลังเวอร์ชันเก่า · บรรทัดสรุปภาษาไทย — 04 §6) · `mcp` **ไม่ใส่** เพราะซ้ำกับ `eco.json` |

ไฟล์นี้ release workflow สร้างจากค่าคงที่ในโค้ดของแอป ไม่ใช่เขียนมือ · การบังคับใช้ตัดสินที่ [Eco Q16](../../Zydraxyl-HUB/Design/eco/GRILL-ME.md#q16) ไม่ถามซ้ำใน WEB
· **ตีความของ WEB (ต้องให้สัญญายืนยัน — W-P10):** release ที่แนบไฟล์นี้พร้อม `native` = ประกาศว่าทำตาม ECO-K7 (ปฏิเสธการเขียนข้อมูล native ที่ใหม่กว่า) ·
ไม่มีไฟล์นี้ = **ไม่มีตัวป้องกัน** → หน้า release แสดงคำเตือน (05 §2.4)

## 3. ตารางความเข้ากันได้ (จังหวะ B)

สองแหล่ง แสดงแยกกันชัด ๆ เพื่อไม่ให้ "ประกาศ" ดูเหมือน "ทดสอบแล้ว":

| แหล่ง | ความหมาย | ป้ายบนเว็บ |
|---|---|---|
| `compat-matrix.json` จาก repo สัญญา (ECO-R31, ผล CI จาก fixture) | **ทดสอบแล้ว** | ✓ เปิดได้ (ทดสอบ) · ⚠ … · ✕ … |
| `formats` (format แลกเปลี่ยน) ของแต่ละ release จาก `eco-release.json` (W-P2/W-P10) + ตาราง §6.1 ของสัญญา | **ตามที่แอปประกาศ** | ตัวอักษรจาง + "ตามที่ประกาศ" |

กติกาแปลงเป็นป้าย (ใช้ ECO-R15 ตรง ๆ, `W` = เวอร์ชันที่ผู้เขียนเขียน, `R` = majors ที่ผู้อ่านประกาศ):

| เงื่อนไข | ป้าย | คำบนเว็บ |
|---|---|---|
| major(W) ∈ R และผู้อ่านรู้จัก minor ≥ minor(W) | ✓ | เปิดได้เต็ม |
| major(W) ∈ R แต่ผู้อ่านรู้จัก minor ต่ำกว่า | ⚠ | เปิดได้ บางส่วนอาจไม่แสดง (ECO-R15 #6) |
| major(W) ∉ R · ผู้อ่านไม่รู้จัก format | ✕ | ดูได้อย่างเดียว (rendition) |

`minReader` อยู่ในไฟล์แต่ละไฟล์ ไม่อยู่ใน release → เว็บบอกได้แค่ระดับ "ตามที่ประกาศ" · คำตอบสุดท้ายอยู่ที่ตารางที่ทดสอบแล้ว
ตารางนี้ตอบเรื่อง **ไฟล์แลกเปลี่ยน `.zeco`** เท่านั้น · "เวอร์ชันเก่าเปิดโปรเจกต์ของฉันได้ไหม" เป็นอีกคำถาม — ตอบจาก `native` (ที่เก็บ native, ECO-K7) และแสดงแยกคอลัมน์ (05 §2.3–2.4)

## 4. การเผยแพร่แคตตาล็อก + ดัชนี release

1. `vendor/eco/catalog/eco.json` + `.minisig` ถูกคัดลอกไป `dist/eco/eco.json` **ไบต์ต่อไบต์** (ห้าม pretty-print ห้าม minify — ลายเซ็นผูกกับไบต์)
2. build ตรวจ sha256 กับ `eco.lock.json` และตรวจลายเซ็นด้วยกุญแจ owner ที่ฝังใน `tools/` — ไม่ผ่าน = build แดง (กันเว็บเผยแพร่แคตตาล็อกที่ Hub จะปฏิเสธ — ECO-K2) ·
   ตัวตรวจ minisign ใช้อัลกอริทึมเดียวกับ Hub `04-internals.md` §3.3 (`sigAlg` `"Ed"` = ตรวจกับไบต์ของไฟล์ · `"ED"` = ตรวจกับ BLAKE2b-512 ของไฟล์ · `keyId` ต้องตรง · ต้องตรวจ `globalSig` ของ sig ‖ trusted comment ด้วย) —
   ถ้า repo สัญญามีตัวตรวจกลางให้ vendor มาแทนการเขียนเอง · เทสต์ชุดเดียวกับ Hub: ไฟล์ดี · แก้ 1 ไบต์ · keyId ไม่รู้จัก · globalSig ผิด · กุญแจดอกที่สอง
3. URL คงที่ตลอดไป: `https://<origin>/eco/eco.json` · `https://<origin>/eco/eco.json.minisig` · `https://<origin>/eco/releases/<appId>.json` (+ `.minisig`)
   — ตรงกับค่าเริ่มของ Hub (`catalogUrl` = `https://<web>/eco/eco.json`, Hub `04-internals.md` §1.2) และ `releases` ใน ECO-K3 เป็น path **สัมพัทธ์กับแคตตาล็อก** (`releases/dracondex.json` → `/eco/releases/dracondex.json`) ·
   ECO-K1 บอกแค่ "URL คงที่" → ขอให้สัญญาเขียน path นี้ลงไป (W-P11) · Hub ฝัง `<origin>` ไว้ใน binary จึง **ย้ายโดเมนไม่ได้โดยไม่ทิ้ง Hub รุ่นเก่า** ❓ → Grill Q4
   · build ตรวจว่า path ที่เผยแพร่ = `builds[].releases` ของแคตตาล็อกที่ vendor มา (resolve จาก `/eco/eco.json`) ไม่ตรง = build แดง
4. GitHub Pages ส่ง `ETag` + `Cache-Control: max-age=600` [K, verify] → Hub ใช้ `If-None-Match` ได้ฟรี
5. **ดัชนี release เซ็นด้วยกุญแจ release ตาม ECO-K8:** ขั้น (B) เซ็น `dist/eco/releases/<appId>.json` ทุกไฟล์เป็น `.minisig` ด้วย secret ของ CI ชื่อ `ECO_RELEASE_KEY` (ชื่อเสนอ) ·
   public key อยู่ใน `releaseKeys[]` (scope `releases`) ของ `eco.json` ที่เจ้าของเซ็นแบบออฟไลน์ (ECO-K3) · ไม่มี secret = build แดงพร้อมชื่อ secret + วิธีตั้ง (ECO-G5) ·
   build ตรวจ `.minisig` ที่เพิ่งสร้างกับ `releaseKeys` ของแคตตาล็อกที่ vendor มาก่อน deploy (กันกุญแจใน CI ไม่ตรงกับที่ประกาศ) ·
   รูปแบบสองกุญแจรอเจ้าของตัดสินที่ Eco Q17 · ส่วนที่เป็นของ WEB (secret อยู่ที่ไหน ใครหมุนกุญแจ) → Grill Q13 ·
   ⚠ `sigAlg` ที่ CI ใช้ต้องตกลงกับ Hub — `"ED"` ต้องมี BLAKE2b-512 ฝั่ง Hub ซึ่ง Electron อาจไม่มี (Hub `04-internals.md` §3.3)

## 5. Release mirror (ใช้เมื่อ Grill Q5 = ค หรือ ง — ง = เฉพาะแอปที่ repo ซอร์สเป็น private)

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
| ฟอนต์ | `"Segoe UI Variable Text","Segoe UI","Noto Sans Thai","Noto Sans",system-ui,sans-serif` · Noto Sans + Noto Sans Thai ตาม ECO-T4 (มีแค่ Regular 400 / Bold 700 แบบ TTF ใน `DraconDex-SDB/assets/fonts`) → แปลงเป็น `woff2` subset ไทย/ละติน host เอง `font-display:swap` + preload · ใช้แค่น้ำหนัก 400/700 · `Noto Sans Thai UI` (T4-A D3) ไม่อยู่ในชุดฟอนต์ของ Eco — ❓ ยังเปิดอยู่ที่ T4-A OQ-F4 |
| ระยะบรรทัด | เนื้อหา ≥ 1.5 (research) — ค่าเริ่มของ WEB 1.6 (มาจากการทดสอบในฟอรัมชิ้นเดียว `[S]`) รอผลหน้าทดสอบตัวอักษร (05 §6) ก่อนล็อก · หัวข้อ ≥ 1.35 · ห้าม 1.1–1.2 (สระ/วรรณยุกต์ซ้อนถูกตัด) |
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
| `tag_name` | ตรง `tagPattern` + เวอร์ชัน SemVer `X.Y.Z` หรือ `X.Y.Z-<pre>` (§2.2 ข้อ 4) |
| `browser_download_url` | prefix `https://github.com/<releaseRepo>/releases/download/<tag>/` (pin ทั้ง host และ path) |
| `html_url` | prefix `https://github.com/<releaseRepo>/releases/` |
| `body` (notes) | ในดัชนีตัดที่ 8,000 ตัวอักษร (ECO-K8) · ฉบับเต็มสำหรับหน้า HTML ≤ 20,000 · `markdown-it` `html:false` · ลิงก์ที่ชี้ repo private ของ org → แสดงเป็นข้อความ + หมายเหตุ |
| `name`, `size` | ชื่อไฟล์ escape ทุกที่ · size เป็นจำนวนเต็ม ≥ 0 |
| `eco-release.json` | ≤ 64 KB · ต้อง parse ได้ · `app`/`version` ตรงกับ release · ฟิลด์ที่ไม่รู้จักข้าม (ECO-R14) |

ลิงก์ `zydraxyl://` บนเว็บสร้างจาก `appId`/`version` ที่ผ่านการตรวจแล้วเท่านั้น · ลิงก์ภายนอกทุกตัว `rel="noopener noreferrer"`

## 9. URL ที่สัญญาว่าจะไม่เปลี่ยน

| URL | ทำไม |
|---|---|
| `/eco/eco.json` · `/eco/eco.json.minisig` | Hub ฝังไว้ (ECO-K1 · Hub `catalogUrl`) |
| `/eco/releases/<appId>.json` · `/eco/releases/<appId>.json.minisig` | Hub อ่านแทน GitHub API (ECO-K8) — path สัมพัทธ์กับแคตตาล็อกตาม ECO-K3 |
| `/schemas/<format>/<MAJOR.MINOR>.schema.json` | `$id` ของ schema (W-P7) |
| `/apps/<appId>/` · `/apps/<appId>/<version>/` | ลิงก์ที่ผู้ใช้แชร์/ใส่ใน issue |
| `/open/` (รูปเดียว มีขีดท้าย) | ลิงก์ที่อยู่ในไฟล์ส่งออกแล้ว (W-P4, W-P11) — **อยู่ในไฟล์ของผู้ใช้ตลอดไป** · `/open` ไม่มีขีดท้าย: GitHub Pages redirect ไป `/open/` และเบราว์เซอร์คงส่วน `#…` ไว้ **(verify — มีเทสต์ §10)** |

## 10. การทดสอบ (`node --test`, ไม่มี network)

| เทสต์ | กันอะไร |
|---|---|
| feed เรียงผิดจริงจาก `UPDATE.md` §2.17 → ล่าสุดต้องเป็นตัวที่เลขสูงสุด | บั๊ก 2.9 vs 2.10 |
| SemVer: `1.3.0-beta.1` < `1.3.0-beta.2` < `1.3.0` · prerelease:true → `channel:"beta"` · beta ไม่เป็น "ล่าสุด" แต่อยู่ในดัชนี · สวิตช์ F8 แสดงมัน | ECO-K4, ECO-K8 |
| tag ของ train อื่น (`flutter-v*`) ใน repo เดียวกันถูกข้าม (เคสจริงของ DraconDex-WEB) · ชุดสังเคราะห์ `bahamyth-v*` ปน `ryulong-v*` ใน mirror กลาง | `UPDATE.md` §2.8 · §5 |
| asset URL ชี้ repo อื่น → ถูกทิ้ง | pin prefix |
| asset ที่ไม่ตรง glob (เช่น `DraconDex-Portable-<v>.exe`) → อยู่ใน `otherAssets` ไม่อยู่ใน `assets[]` | F7 |
| release เก่าแบบมีแต่ installer ไม่มี checksums (DraconDex ก่อน 2026-08-07) → ไม่มีปุ่ม [ติดตั้งใน Hub] · sha256 = `ci-computed` | F13 · §2.4 |
| asset ที่ `digest: null` → ยังได้ sha256 จาก checksums หรือ CI | §2.4 |
| sha256 ในแคตตาล็อก `revoked` → ไม่มีปุ่มดาวน์โหลด | F9 |
| digest กับ checksums ไม่ตรงกัน → ไม่มีปุ่มดาวน์โหลด | §2.4 |
| จำนวน release ลดลง → fetch แดง | §2.5 |
| cron ที่ไม่มี release ใหม่ → ไฟล์ใน `data/` ไม่เปลี่ยน (`generatedAt` ไม่ขยับ) | §2.2 ข้อ 10 |
| `/eco/releases/*.json` ผ่าน schema ของ `eco.releases` · `.minisig` ผ่านกับ `releaseKeys` ของ `eco.json` ที่ vendor มา | ECO-K8 |
| ตัวตรวจ minisign: ไฟล์ดี · แก้ 1 ไบต์ · keyId ไม่รู้จัก · globalSig ผิด · กุญแจดอกที่สอง | §4 ข้อ 2 |
| path ที่เผยแพร่ = `builds[].releases` ของแคตตาล็อก (resolve จาก `/eco/eco.json`) | §4 ข้อ 3 |
| `i18n/th.json` vs `en.json` key ตรงกัน | §6 |
| `dist/eco/eco.json` sha256 == lock · ลายเซ็นผ่าน | §4 |
| regex ของหน้า `open#` = regex ใน fixture ของ repo สัญญา (ถ้ามี) | ECO-C2 |
| `/open` (ไม่มีขีดท้าย) ไปถึง `/open/` โดยไม่เสียส่วน `#…` (ตรวจบน Pages จริงหลัง deploy ครั้งแรก) | §9 |
| contrast ของข้อความในแถวตารางสถานะ hover / ขยาย ทุกธีมที่ `tokens.css` มี | 05 §5 |
| ลิงก์ภายในทุกตัวใน `dist/` เปิดได้ (offline link check) | URL หาย |
