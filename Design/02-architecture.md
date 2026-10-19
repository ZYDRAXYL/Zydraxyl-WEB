# 02 — สถาปัตยกรรม

## 1. ขอบเขต: WEB ทำ / ไม่ทำ

| WEB ทำ | WEB ไม่ทำ (และใครทำแทน) |
|---|---|
| เผยแพร่ `eco.json` + `eco.json.minisig` ที่ URL คงที่ แบบเหมือนต้นฉบับทุกไบต์ (ECO-K1, ECO-R32) | เป็นเจ้าของ/แก้ `eco.json` → repo สัญญา (ECO-G1) |
| สร้าง + เซ็น **ดัชนี release** ต่อแอปจาก GitHub Releases ตอน build (ECO-K8) | ติดตั้ง/รัน/ถอนแอป → Hub (ECO-K7) |
| หน้าเว็บ: Eco · แอป · ดาวน์โหลด · คลังทุกเวอร์ชัน · release แต่ละตัว · ตารางเข้ากันได้ · format · คู่มือ · `open#` | เห็นโปรเจกต์ในเครื่อง / เปิดเร็ว / เปิดโปรเจกต์ในหลายแอป → Hub (ECO §10) |
| (ถ้าเจ้าของเลือก Q5 = ค/ง) เป็น release mirror สาธารณะของแอปที่ repo ซอร์สเป็น private (Grill Q5) | ส่งไฟล์/ข้อมูลระหว่างแอป → `.zeco` + MCP ของแต่ละแอป (ECO §9) |
| เผยแพร่ JSON Schema ของ format ที่ URL คงที่ (ข้อเสนอ W-P7) | เก็บข้อมูลผู้ใช้ · บัญชี · analytics (ไม่มีเลย — Grill Q9) |

**หลัก:** WEB เป็น *ผู้อ่าน* ข้อมูลจากที่อื่นแล้ว *แสดงผล* — ไม่มีข้อมูลที่ WEB เป็นต้นฉบับ ยกเว้นข้อความเล่าเรื่องและคู่มือ

## 2. Stack + เหตุผล

| ชั้น | เลือก | เหตุผล | ทางเลือก |
|---|---|---|---|
| ผลลัพธ์ | HTML + CSS static ล้วน + `site.js` ไฟล์เดียว (≤ 10 KB, ไม่มี framework) | หน้าเร็ว · ไม่มี server · ไม่มี state · ตรงกับ coordinator default ข้อ 2 | — |
| ตัว build | **Node 22 LTS + `tools/build-site.mjs`** (template literal + `markdown-it`) | ทั้ง Eco เป็น vanilla JS/Node (DraconDex EXE, tooling ของ chain) · template มี ~8 แบบ · ทดสอบได้ด้วย `node --test` ที่มีมาในตัว | Astro + Starlight (research T1-A) — ค่าเริ่ม ไม่ถามเจ้าของ (Grill Q11 ยุบแล้ว) · ย้ายเฉพาะส่วน docs ไปได้ถ้าวันหนึ่งใหญ่มาก |
| Markdown | `markdown-it` (MIT) ค่าเริ่ม `html:false` | release notes เป็นข้อมูลจากภายนอก — ปิด raw HTML ตั้งแต่ต้น + `validateLink` ตัด `javascript:` ในตัว | `marked` (ไม่มี sanitize แล้ว ต้องเพิ่ม lib) |
| ค้นหา | Pagefind (MIT) — **v1** ไม่ใช่ MVP | index สร้างตอน build · ไม่มี server · รองรับภาษาไทยต้องตรวจ (verify) | ไม่มีค้นหา (MVP) |
| ธีม | `tokens.css` ที่ generate จาก repo สัญญา (ECO-T1, ECO-T3) | ธีมเดียวกับทุกแอป · ห้ามแก้มือ | — |
| ฟอนต์ | Noto Sans + Noto Sans Thai (OFL) Regular/Bold แปลงจาก TTF ใน `DraconDex-SDB/assets/fonts` เป็น subset `woff2` host เอง (ECO-T4) | ไม่เรียก Google Fonts ตอนเปิดหน้า = ไม่มี third-party request | — |
| hosting | **GitHub Pages** deploy จาก Actions artifact | ฟรี · org เดียวกัน · ไม่ต้องมี function | Netlify / Cloudflare Pages → Grill Q10 |
| CI | GitHub Actions | ที่เดียวกับทุก repo ของเจ้าของ | — |

dependency ทั้งหมดของ WEB: `markdown-it` (MVP) · `pagefind` (v1) — นอกนั้นเป็น Node built-in (`fetch`, `crypto`, `node:test`)
การเพิ่ม dependency ใหม่ต้องเขียนเหตุผลลงเอกสารนี้ก่อน

## 3. Process model — ไม่มี server มีแค่ 3 จังหวะ

```
 (A) CI: fetch  ── network ──────────────────────────────────────────────┐
     ทริกเกอร์: repository_dispatch "eco-release" · cron วันละครั้ง · กดมือ   │
     อ่าน  vendor/eco/catalog/eco.json  (ไฟล์ที่ vendor มา, ECO-R32)         │
     เรียก GitHub API ด้วย token ต่อ build ใน eco.json  (ECO-K4)              │
     เขียน data/releases/<appId>.json  → commit เฉพาะเมื่อเปลี่ยน (bot)      │
                                                                         ▼
 (B) CI: build  ── ไม่มี network · pure ─────────────────────────────────────┐
     อ่าน  vendor/eco/* + data/* + content/* + i18n/*                        │
     เขียน dist/  (HTML ทุกภาษา + eco/eco.json + eco/releases/*.json + schemas/)│
     เซ็น  eco/releases/*.json → .minisig ด้วย secret ECO_RELEASE_KEY (ECO-K8)  │
           ไม่มี secret = แดง (ECO-G5) · ตรวจลายเซ็นกับ releaseKeys ก่อน deploy  │
     ตรวจ  ลิงก์ · i18n parity · eco-contract --check · ไม่มีแอปไหน release หาย │
                                                                         ▼
 (C) เบราว์เซอร์  ── static ────────────────────────────────────────────────
     HTML ใช้ได้โดยไม่มี JS · site.js เพิ่มแค่: ธีม · กรองตาราง · คัดลอก SHA-256 ·
     อ่าน fragment ของหน้า open# · fallback เมื่อ zydraxyl:// ไม่ตอบ
     ไม่เรียก api.github.com · ไม่มี cookie · ไม่มี request ข้ามโดเมน
```

**ทำไมแยก (A) กับ (B):** (B) ไม่มี network จึงทดสอบด้วย fixture ได้ทั้งหมด และ build ซ้ำจาก commit เดิมได้ผลเดิม (ยกเว้นลายเซ็น ซึ่งไม่ commit) ·
(A) commit `data/` เข้า repo เฉพาะเมื่อเนื้อหาเปลี่ยน (`generatedAt` ไม่นับ — 04 §2.2 ข้อ 10) → git log ของ `data/` คือ **ประวัติว่าเว็บเคยประกาศ release อะไรเมื่อไหร่** (ใช้ตรวจย้อนหลังได้)

## 4. ชั้นข้อมูล

```
ต้นทาง (ไม่ใช่ของ WEB)                    ของ WEB (generate)                    ผลลัพธ์ที่เผยแพร่
──────────────────────                    ──────────────────                    ────────────────
repo สัญญา  eco.json + .minisig  ─vendor─► vendor/eco/catalog/        ─copy───► /eco/eco.json · /eco/eco.json.minisig
            schemas/ compat-matrix.json   vendor/eco/schemas/ …       ─copy───► /schemas/<format>/<ver>.schema.json
            tokens.css                    vendor/eco/tokens/          ─copy───► /assets/tokens.css
GitHub Releases ของทุก releaseRepo ─(A)─► data/releases/<appId>.json ─(B)──► /eco/releases/<appId>.json + .minisig + หน้า HTML
eco-release.json (asset ต่อ release) ─(A)─► รวมเข้า data/releases/    ─(B)──► คอลัมน์ format/เข้ากันได้
content/ (ข้อความเล่าเรื่อง th/en)  ───────────────────────────────── ─(B)──► หน้า HTML
```

## 5. โครงโฟลเดอร์

```
Zydraxyl-WEB/
├── README.md                     ภาษาไทยสั้น ๆ
├── Design/                       เอกสารชุดนี้
├── content/                      ต้นฉบับของ WEB เอง (Markdown + front-matter)
│   ├── th/ en/                   home.md · eco/*.md · apps/<appId>.md · docs/**.md · about.md
│   └── shared/                   ภาพหน้าจอ (ติดป้าย "ภาพจำลอง" ถ้ายังไม่มีของจริง)
├── templates/                    *.mjs — function คืน HTML string (layout · app · versions · release · matrix · format · open · 404)
├── i18n/th.json  i18n/en.json    ข้อความ UI — key ต้องตรงกันทั้งสองไฟล์
├── assets/                       site.css (layout เท่านั้น สีมาจาก token) · site.js · fonts/ · icons/
├── data/releases/<appId>.json    generate โดย (A) — ห้ามแก้มือ · commit โดย bot
├── vendor/eco/                   สำเนาจาก repo สัญญา (ECO-R32) — ห้ามแก้มือ · eco.lock.json
├── tools/
│   ├── fetch-releases.mjs        (A) network เท่านั้นอยู่ที่นี่
│   ├── build-site.mjs            (B) pure
│   └── eco-contract.mjs          vendor มาจาก repo สัญญา (--check / --upstream / --vendor)
├── test/                         node:test + fixtures/ (รวม feed จริงที่เรียงผิดจาก UPDATE.md §2.17)
├── .github/
│   └── workflows/site.yml        fetch → build → test → deploy Pages
└── package.json                  "build" "test" "fetch" — WEB ไม่มี release ของตัวเอง (ไม่มี tag `v*`)
```

ถ้า Grill Q5 = ค หรือ ง (WEB เป็น mirror กลางของแอปที่ซอร์ส private — ง คือคำแนะนำ): script mirror **รันใน repo ซอร์สของแต่ละแอป** (แบบ DraconDex — ซอร์สอ่านตัวเองแล้วเขียนเข้า WEB)
ไม่ได้อยู่ใน WEB · WEB แค่เป็นที่รับ release ที่มี tag `<appId>-v*` (04 §5)

`dist/` ไม่ commit — Actions อัปโหลดเป็น Pages artifact

## 6. โค้ดที่ยืมจาก DraconDex (provenance) — แบบ copy-then-own

WEB **ไม่คัดลอก module ของ DraconDex** (Classifier ฯลฯ) — ยืมแค่ตรรกะเล็ก ๆ ที่ผ่านบั๊กจริงมาแล้ว

| ยืมอะไร | จาก (repo · path) | ทำไม | หลังยืม |
|---|---|---|---|
| `compareVersions()` + `byVersionDesc()` | `DraconDex-WEB` `assets/js/releases.js` (public) | เทียบเลขทีละ segment — ผ่านบั๊ก 2.9 vs 2.10 แล้ว (`UPDATE.md` §2.17) | **พอร์ตพร้อมเพิ่มลำดับ prerelease แบบ SemVer** (2.9 < 2.10 · 1.0.0-beta.2 < 1.0.0) — ห้ามยกตรง ๆ เพราะตัวเดิมตัดส่วนหลัง `-` ทิ้ง (ECO-K4) · เป็นของ WEB · บันทึก commit ต้นทางในหัวไฟล์ · ไม่ sync กลับ |
| กติกา `pickOwnRelease` (กรอง namespace + สูงสุดชนะ) | `DraconDex-EXE` `electron/src/db/update.js` (ตาม `UPDATE.md` §2.8, §2.17 — path ใน `UPDATE.md` ยังเขียน `DraconDex-APP` เพราะเขียนก่อนแยก repo 2026-09-10) | ตรรกะเดียวกับ ECO-K4 | เขียนใหม่ใน `fetch-releases.mjs` ตามกติกา ไม่คัดลอกโค้ด (repo private) |
| feed จริงที่เรียงผิด (`v4.12.0 … flutter-v2.10.1`) | `UPDATE.md` §2.17 | เป็น fixture ที่กันบั๊กกลับมา | `test/fixtures/feed-misordered.json` |
| `mirror-release.sh` + job `mirror` | `DraconDex-EXE` `.github/scripts/mirror-release.sh` + job `mirror` ใน `build-electron.yml` (ตาม `UPDATE.md` §2.17 · path ของ script ยังไม่ได้ตรวจใน clone ของ EXE — **verify**) | mirror tag ตามชื่อเดิม · ต่อท้าย notes ว่าลิงก์ชี้ repo private · fail เสียงดังถ้าไม่มี token | ใช้เฉพาะถ้า Grill Q5 = ค/ง · ฝั่ง repo ซอร์สเป็นคนรัน script (WEB แค่รับ) |

ไฟล์ที่ยืมทุกไฟล์มีหัวความเห็น: `// provenance: <repo>@<commit> <path> — copied 2026-xx-xx, owned by Zydraxyl-WEB since` · commit ต้นทางยังไม่ได้ pin — ใส่ hash จริงของ DraconDex-WEB / DraconDex-EXE ตอนคัดลอก ห้ามใส่ชื่อ branch

## 7. ตำแหน่งใน chain

```
repo สัญญา ─► … ─► Zydraxyl-HUB ─► Zydraxyl-WEB          (ECO-G2: WEB เป็นท้ายสุด ไม่มี edge ออก)
                                  carries: eco-contract  (eco.json+sig · schemas · compat-matrix · tokens · eco.lock.json)

ทุกแอป release workflow ── repository_dispatch "eco-release" ──► Zydraxyl-WEB   (แจ้งเตือนเท่านั้น ไม่ใช่ edge — WEB ดึงข้อมูลเอง)

chain ของ DraconDex (ของเดิม ไม่เปลี่ยน — DraconDex-APP/chain/chain.json):
DraconDex-EXE ──release-mirror──► DraconDex-WEB   (Zydraxyl-WEB อ่าน release ของ DraconDex จาก DraconDex-WEB ตาม eco.json)
DraconDex-APK ──release-mirror──► DraconDex-WEB   (train flutter-v* — Zydraxyl-WEB กรองทิ้งด้วย tagPattern)
DraconDex-PWA ──app-source─────► DraconDex-WEB   (DraconDex-WEB เป็นที่ host build PWA ด้วย)
```

- dispatch ใช้ PAT ตัวเดียวกับ chain (ECO-G5) — ไม่มี token = step ของแอปนั้น **fail เสียงดังหลัง release ถูก publish แล้ว** (ไม่บล็อก release) และ cron วันละครั้งของ WEB เก็บตกให้
- ❓ ความสัมพันธ์ระยะยาวของ Zydraxyl-WEB กับ DraconDex-WEB → [Grill Q3](./07-grill-me.md#q3)

## 8. ความปลอดภัย (สรุป — รายละเอียดใน 04 §8)

1. ทุกค่าจาก GitHub เป็นข้อมูลภายนอก: tag ผ่าน `tagPattern` · URL ต้องขึ้นต้นด้วย `https://github.com/<releaseRepo>/releases/download/` (ECO-K4) · notes ผ่าน `markdown-it` `html:false` + ตัดความยาว
2. CSP ผ่าน `<meta http-equiv>` (GitHub Pages ตั้ง header เองไม่ได้): `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'`
   (Pagefind ใน v1 ต้องเพิ่ม `'wasm-unsafe-eval'` ใน `script-src` — verify ก่อนเปิดใช้)
3. ไม่มี inline script/handler · ไม่มี third-party request · ไม่มี cookie
4. `eco.json` ที่เผยแพร่ต้องตรง sha256 ใน `eco.lock.json` — ไม่ตรง = build แดง (ECO-R32)
