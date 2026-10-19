# 01 — สรุปการค้นคว้า

> แหล่ง: `Zydraxyl-HUB/Design/eco/research/T1-A-structure.md` §2 · `T2-A-features.md` §[WEB] · `T3-A-internals.md` §1, §5 ·
> `T4-A-uxui.md` Part B, D, F · `T5-eco-research.md` §1, §4.2, §5, §6
> ป้ายความมั่นใจจาก research: `[V]` อ่านแหล่งจริง · `[S]` snippet · `[M]`/`[K]` ความจำของ model ยังไม่ตรวจ ·
> `[3P]` มีแค่เว็บบุคคลที่สามพูดถึง ไม่ถือเป็นข้อเท็จจริงของผลิตภัณฑ์ · `[NS]` research ไม่ได้ตรวจ —
> ข้อที่ไม่ใช่ `[V]` ต้องตรวจก่อนเขียน ADR · URL ของแหล่งอยู่ในตาราง §1 และในไฟล์ research ที่อ้างในหัวข้อ §2 แต่ละข้อ

---

## 1. ผลิตภัณฑ์/โปรเจกต์ที่เทียบ

| ชื่อ | URL | licence | ยืมอะไร | เลี่ยงอะไร |
|---|---|---|---|---|
| GitHub Releases + REST API | https://docs.github.com/en/rest/releases | — | แหล่งข้อมูลจริงของทุกเวอร์ชัน · `digest: sha256:` ต่อ asset (ราว 2025-06 · asset ที่อัปโหลดก่อนนั้นเป็น `null`) `[S]` — sandbox ของ research เปิดหน้าเอกสารไม่ได้ (T3-A หัวไฟล์) · ตรวจกับ asset จริงก่อนพึ่ง | เรียก API จากเบราว์เซอร์ผู้เข้าชม (60 req/ชม./IP, 304 ไม่ฟรีถ้าไม่มี token) [S] |
| DraconDex-WEB (ของเจ้าของ) | `DraconDex-APP/docs/UPDATE.md` §2.17 | — | เป็น release mirror ของ repo private · `compareVersions()`/`byVersionDesc()` · `per_page=100` · เลือกเวอร์ชันสูงสุดไม่เชื่อลำดับ list | `releases.js` ดึง API ตอนเปิดหน้า → พังเงียบเมื่อ repo กลายเป็น private (เหตุการณ์ 2026-08-28) |
| Godot download + archive | https://godotengine.org/download/archive/ · https://github.com/godotengine/godot-website | MIT | หน้าเดียวต่อเวอร์ชัน · "Looking for another version?" · SHA-256 ต่อไฟล์ [V/S] | ไฟล์ `data/_versions.yml` แก้มือทุก release [V] → เราสร้างจาก API ใน CI แทน |
| Blender previous versions | https://www.blender.org/download/previous-versions/ | GPL | คลัง "ทุกเวอร์ชันที่เคยปล่อย" · ป้าย LTS [S] | — |
| Node.js Release schedule | https://github.com/nodejs/Release | MIT | ป้ายสถานะ Current / Maintenance / End-of-life พร้อมวันที่ [V] | — |
| VS Code download | https://code.visualstudio.com/Download | — (หน้าไม่ได้ตรวจ) | ปุ่มหลักปุ่มเดียว + ทางเลือกอื่นด้านล่าง [3P] | ตรวจ OS แบบซับซ้อน — Eco v1 มีแค่ Windows |
| itch "broth" | https://github.com/itchio/itch | MIT | URL คงที่ที่ client ใช้แทน API [V] | ต้องมี service รันตลอด — เราใช้ไฟล์ static แทน |
| Tauri updater static JSON | https://raw.githubusercontent.com/tauri-apps/tauri-docs/v2/src/content/docs/plugin/updater.mdx | MIT/Apache | feed JSON static ที่ client อ่าน + ลายเซ็น [V] | — |
| Claude Code deep links | https://code.claude.com/docs/en/deep-links | — | หลัก "เติมให้ ไม่สั่งรัน" สำหรับลิงก์ที่เปิดแอป [V] | — |
| Astro Starlight / VitePress / Docusaurus | https://starlight.astro.build | MIT | i18n + ค้นหา + docs ฟรี [K] | เป็น framework ตัวเดียวใน Eco ที่ไม่ใช่ vanilla (ดู §3) |
| Pagefind | https://pagefind.app | MIT | ค้นหาเต็มข้อความบนเว็บ static ไม่ต้องมี server [K] | — |
| File System Access API | https://developer.chrome.com/docs/capabilities/web-apis/file-system-access | — | อ่านโฟลเดอร์ที่ผู้ใช้เลือกเอง เก็บ handle ใน IndexedDB · Chrome 122+ "อนุญาตทุกครั้ง" [S] | Chromium เท่านั้น · ไล่ดิสก์ไม่ได้ · เปิด exe ไม่ได้ (§2.4) |
| Chrome Local Network Access | https://blog.openreplay.com/chrome-local-network-access-lna-permission/ | — | — | เว็บ public → `127.0.0.1` ต้องขอสิทธิ์ (Chrome 142+ · แต่ละเบราว์เซอร์ทำต่างกัน) [S] + ต้องมี listener ซึ่ง ECO-S7 ห้ามใน v1 |
| DraconDex `PUBLISH.md` | `DraconDex-APP/docs/PUBLISH.md` | — | DraconDex ส่งออก Nexus เป็นเว็บ static (sanitize CSS, ไม่มีสคริปต์นอกจาก `site.js`) → แนวเดียวกับ WEB · ทางเลือกเขียนหน้าเล่าเรื่องด้วย DraconDex (Grill Q3 ตัวเลือก ง) | — |

## 2. ข้อสรุปตามหัวข้อ

### 2.1 โครงสร้าง (T1-A §2)

1. **ข้อมูล release ต้องสร้างตอน build ไม่ใช่ตอนเปิดหน้า** — CI มี token (5,000 req/ชม.) ไม่โดน 60 req/ชม./IP · `releaseRepo` ต้องเป็น public ตาม ECO-K4 (asset ของ repo private โหลดไม่ได้) และ token ข้าม repo = PAT ของ ECO-G5 ไม่ใช่ `GITHUB_TOKEN` (ขอบเขตแค่ repo ตัวเอง — `UPDATE.md` §2.17) ·
   หน้าเว็บเร็ว ไม่มี rate limit ไม่มี error state · เวลาที่ข้อมูลเก่าแสดงเป็น "ข้อมูล ณ …" (T3-A §5.1, T4-A B3.4)
2. **"version control" ของ Eco = คลังที่เปิดดูได้ + ความสามารถของ Hub ที่ติดตั้งหลายเวอร์ชันคู่กัน** — WEB โชว์, Hub ลงมือ (T1-A §2.1 ข้อ 2)
3. **locator บนเว็บทำไม่ได้ในฐานะฟีเจอร์หลัก** — research ทุกชิ้น (T1-A, T2-A W19, T3-A §5.6, T4-A B0, T5 §5) สรุปตรงกัน
4. WEB ↔ Hub คุยกันได้ทางเดียว: ลิงก์ `zydraxyl://` (หน้าเว็บไม่รู้ว่าเปิดสำเร็จไหม)

### 2.2 Feature (T2-A §[WEB])

MVP ที่ research จัด: ปุ่มดาวน์โหลดเดียว (W1) · คลังทุกเวอร์ชัน (W2) · ป้าย Latest/pre-release (W3) · SHA-256 ต่อไฟล์ (W4) ·
release notes จาก GitHub (W6) · ป้ายสถานะการดูแล (W9) · ข้อมูลเวอร์ชันสร้างจาก API (W12) · หน้าเล่า Eco + สถานะต่อแอป (W14–15) ·
ลิงก์แชร์ได้ (W18) · feed static ให้ Hub (W22) · ข้อความ "ไม่ใช่ Windows" (W27)
→ ใช้ใน [`03-features.md`](./03-features.md) โดยปรับให้เข้ากับสัญญา (เช่น W22 = `eco.json` + ดัชนี release ECO-K8) · **ที่ปรับลำดับจาก research:** W9 → v1 (F11 — ต้องมีนโยบาย Q17 ก่อน) ·
W24 (research: later `[NS]`) → F10 MVP / F25 v1 เพราะทำตอน build ได้ฟรี · W7 (ลิงก์ source archive, later) ไม่ใช้

### 2.3 ระบบภายใน (T3-A §1.2, §5)

| ข้อ | สรุป | ใช้ใน |
|---|---|---|
| กฎเลือก release | กรองด้วย tag namespace · ตัด draft · **จัดอันดับด้วยเลขเวอร์ชัน (SemVer รวม `-beta.N`)** · `per_page=100` + แบ่งหน้า · pin prefix URL · prerelease เก็บเป็น `channel:"beta"` ไม่นับเป็น "ล่าสุด" | 04 §2.2–2.3 (= ECO-K4 + ECO-K8) |
| SHA-256 | `digest` ของ GitHub → ถ้าไม่มี `checksums-sha256.txt` → ถ้าไม่มี CI โหลดมา hash เอง (ครั้งเดียว cache ตาม tag) | 04 §2.4 |
| ตารางเข้ากันได้ | pure function ของข้อมูล สร้างตอน build ไม่ต้องมี JS | 04 §3 |
| i18n | สองต้นไม้ th/en จาก template เดียว · `hreflang` · ไม่ redirect อัตโนมัติตาม `Accept-Language` | 04 §6 |
| hosting | GitHub Pages พอ (ไม่ต้องมี function) | 04 §7 |

**ข้อขัดกันใน research:** T1-A แนะนำ Netlify (เพราะ TRX ใช้อยู่) ส่วน T3-A แนะนำ GitHub Pages — **เลือก GitHub Pages** เพราะ WEB
ไม่ต้องมี server function และ deploy จาก Actions ใน org เดียวกัน (Grill Q10)
**ข้อขัดกับสัญญา:** T1-A/T3-A เขียนลิงก์ `zydraxyl://install?app=…` แต่ ECO-C2 รับแค่สองรูป (เปิดโปรเจกต์/entity) ไม่มี query
→ WEB ใช้รูปที่สามแบบไม่มี query ที่ Hub เสนอ (P7 ของ Hub `zydraxyl://hub/install/<appId>[/<semver>]`) แทนรูปของ research

### 2.4 UX (T4-A Part B, D)

- เว็บใช้ token ชุดเดียวกับ DraconDex แต่เปลี่ยน rail เป็นแถบบน · ความกว้างเนื้อหา ≤ 1120 · gutter 16/24
- ปุ่มเต็มสี (filled) **ปุ่มเดียวต่อพื้นที่** — บนหน้าแรกคือ "ดาวน์โหลด Hub" (UX-LAYOUT §5)
- คลังเวอร์ชันมีคอลัมน์ **format / เข้ากับอะไร** ซึ่ง Godot ไม่มีแต่ Eco ต้องมี
- ไม่มีกลลวง: ไม่ขออีเมล · ไม่มี countdown · แอปที่ยังออกแบบอยู่ติดป้าย "กำลังออกแบบ" และภาพจำลองต้องเขียนว่า "ภาพจำลอง"
- ไทย: line-height ≥ 1.5 (WEB ตั้งค่าเริ่ม 1.6 แล้วทดสอบก่อนล็อก — 04 §6) · ไม่ตัด ellipsis กลางคำไทย · `lang="th"` ให้เบราว์เซอร์ตัดคำ

### 2.5 Eco (T5 + สัญญา)

- WEB อยู่ **ท้าย** Eco chain (ECO-G2: `… ─► Zydraxyl-HUB ─► Zydraxyl-WEB`) และเป็นผู้เผยแพร่ `eco.json` (ECO-K1) — ไม่ใช่เจ้าของ (ECO-G1 ข้อ ค. ถูกปัด เพราะทิศผิด)
- บทเรียน `UPDATE.md` §2.8/§2.17 ถูกเขียนเป็นข้อมูลในแคตตาล็อกแล้ว (`releaseRepo`, `tagPattern`, `rank: "version"`) — WEB ใช้ตามนั้น
- WEB ไม่อยู่ใน compat matrix (สัญญา §17 คอลัมน์ WEB = — · ECO-R30/R31 — ECO-K6 พูดถึง Hub เท่านั้น) — WEB แค่ **แสดง** matrix ที่ repo สัญญาสร้าง (ECO-R31)
- ดัชนี release ต่อแอปที่ research เสนอ ถูกรวมเข้าสัญญาแล้วเป็น **ECO-K8** (โครงไฟล์ + การเซ็นด้วยกุญแจ release) — WEB สร้างตามนั้น

## 3. จุดที่แบบนี้เลือกต่างจาก research (พร้อมเหตุผลบรรทัดเดียว)

| research แนะนำ | แบบนี้เลือก | เหตุผล |
|---|---|---|
| Astro + Starlight (T1-A §2.2) | Node script ตัวเดียว + template + `markdown-it` | ทั้ง Eco เป็น vanilla JS และ DraconDex-WEB ก็เป็น HTML มือ · เว็บมี template ~8 แบบ ไม่คุ้มเพิ่ม framework (ค่าเริ่มของ agent — 02 §2) |
| แคตตาล็อกเก็บรายการ release ทุกตัว (T3-A §1.2) | `eco.json` ตามสัญญา + ดัชนี release แยกไฟล์ต่อแอป ตาม **ECO-K8** (`eco.json` ชี้ด้วย `releases` + `releaseKeys`) | `eco.json` เปลี่ยนน้อย เซ็นแบบ offline ได้ · ดัชนีเปลี่ยนทุก release ให้ CI เซ็นด้วยกุญแจ release (ที่เก็บกุญแจ: Grill Q13) |
| `zydraxyl://install?app=&version=` | `zydraxyl://hub/install/<appId>/<version>` (ข้อเสนอ P7 ของ Hub — version optional ในรูปของ Hub) | ECO-C2 ห้าม query string |
| loopback ping ให้เว็บรู้ว่ามี Hub (T1-A §2.1 ข้อ 4) | ไม่ทำ · ใช้ timeout heuristic | ECO-S7 ไม่มี listener ใน v1 + Chrome LNA prompt |
| asset naming contract ตายตัว (T1-A, T3-A Q4) | ใช้ glob ใน `eco.json` `builds[].assets` ตาม ECO-K3 + ไฟล์ `eco-release.json` ต่อ release (ECO-K8 · บังคับไหม = Eco Q16) | ไม่ต้องบังคับ DraconDex เปลี่ยนชื่อไฟล์ที่ปล่อยไปแล้ว |
