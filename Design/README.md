# Zydraxyl-WEB — เอกสารออกแบบ

> **สถานะ: ออกแบบ ยังไม่สร้าง** · ร่างรอบแรก 2026-10-18 · ทุกข้อเป็น "ข้อเสนอ" จนกว่าเจ้าของจะตอบ [`07-grill-me.md`](./07-grill-me.md)

## WEB คืออะไร (3 ประโยค)

Zydraxyl-WEB คือ **เว็บไซต์ static สาธารณะ** ของ Zydraxyl Eco: เล่าว่า Eco คืออะไร, เป็นหน้าดาวน์โหลด Hub และทุกแอป,
และเป็น **คลังทุกเวอร์ชัน + ตารางความเข้ากันได้** ที่ผู้ใช้ใช้เลือกเวอร์ชันเก่าได้อย่างปลอดภัย (หน้าตาของ "version control" ของ Eco)
นอกจากนี้ WEB เป็น **ผู้เผยแพร่แคตตาล็อก `eco.json`** ที่ Hub แอป และ Z.I.Z อ่าน (ตาม ECO-K1) และมีหน้า `open#` ที่อธิบายลิงก์ `zydraxyl://`
ส่วน "ตัวค้นหาโปรเจกต์ (locator)" "เปิดเร็ว" และ "เชื่อมแอปโดยตรง" **อยู่ใน Zydraxyl-HUB** เพราะเบราว์เซอร์มองไม่เห็นเครื่องผู้ใช้ — WEB อธิบายและส่งลิงก์ไปหา Hub แทน
(❓ รอเจ้าของตัดสิน → [Grill Q1](./07-grill-me.md#q1))

## ความต้องการของเจ้าของ → อยู่ตรงไหนในแบบนี้

| เจ้าของขอ | ทำที่ไหน | WEB ทำส่วนไหน | เอกสาร |
|---|---|---|---|
| หน้าดาวน์โหลด Hub และแอปอื่นใน Eco | **WEB** | ทั้งหมด | 03 §F1–F3 · 05 §2.1–2.4 |
| แสดงข้อมูลของ Zydraxyl | **WEB** | ทั้งหมด | 03 §F18–F22, F26 · 05 §2.1, §2.6 |
| ดึง GitHub Releases ทั้งล่าสุดและเก่า | **WEB** (ตอน build ใน CI) | ทั้งหมด — ผลเป็นดัชนี release ตาม ECO-K8 | 04 §2 |
| เป็น version control ของ Eco ให้ใช้เวอร์ชันเก่าได้ | **WEB + Hub** | คลังทุกเวอร์ชัน · ตารางเข้ากันได้ · ป้ายสถานะการดูแล · คำเตือนเมื่อเวอร์ชันเก่าไม่มีตัวป้องกันข้อมูล · ปุ่มส่งต่อให้ Hub | 03 §F5–F14 · 05 §2.3–2.4 · 06 §4 |
| | | Hub: ติดตั้งหลายเวอร์ชันคู่กัน (ECO-K7) | Zydraxyl-HUB |
| project locator (เห็นทุกโปรเจกต์ของทุกแอปในเครื่อง, เปิดเร็ว, ทำหลายแอปบนโปรเจกต์เดียว) | **Hub** (ECO §10) | หน้าอธิบาย + ภาพจำลอง + ลิงก์ดาวน์โหลด Hub · ทางเลือก File System Access บันทึกพร้อมข้อจำกัดใน 06 §3 | 06 §3 |
| ให้แอปใน Eco เชื่อมกันทั้งตรงและอ้อม | **แอปทุกตัว + Hub** (ECO §9) | คู่มือ Export/Connect/Rules · หน้า format · หน้า `open#` | 06 §2, §5 |

## สารบัญ + ลำดับการอ่าน

| # | ไฟล์ | อ่านเมื่อ |
|---|---|---|
| 1 | [`01-research-summary.md`](./01-research-summary.md) | อยากรู้ว่าทำไมออกแบบแบบนี้ |
| 2 | [`02-architecture.md`](./02-architecture.md) | stack · CI · โครงโฟลเดอร์ · ที่มาของโค้ดที่ยืมจาก DraconDex |
| 3 | [`03-features.md`](./03-features.md) | รายการ feature + ลำดับ MVP / v1 / later |
| 4 | [`04-internals.md`](./04-internals.md) | ข้อมูล · pipeline · release mirror · hosting · i18n th/en |
| 5 | [`05-ux-ui.md`](./05-ux-ui.md) | หน้าทุกหน้า · ASCII layout · flow · ธีม · การเข้าถึง |
| 6 | [`06-eco-integration.md`](./06-eco-integration.md) | WEB ในสัญญา Eco · locator · deep link · **ข้อเสนอเพิ่มเข้า Eco contract (`W-P<n>`)** |
| 7 | [`07-grill-me.md`](./07-grill-me.md) | **คำถามที่เจ้าของต้องตอบ (20 ข้อ)** — เริ่มที่ Q1 |

**อ่านเร็ว (10 นาที):** README นี้ → 06 §1 (ตารางหน้าที่) → 07 Round 1

## ศัพท์ที่ใช้ในชุดนี้

| คำ | ความหมาย |
|---|---|
| `<origin>` | โดเมนของ WEB — ยังไม่ได้ตัดสิน (Grill Q4) · URL ของไฟล์เครื่อง (`/eco/eco.json`) ฝังอยู่ใน Hub จึงต้องคงที่ตลอดไป |
| แคตตาล็อก | `eco.json` (format `eco.catalog`, ECO-K3) — ต้นฉบับอยู่ใน repo สัญญา WEB แค่เผยแพร่ |
| ดัชนี release | `/eco/releases/<appId>.json` + `.minisig` (format `eco.releases`, **ECO-K8**) — WEB สร้างและเซ็นใน CI จาก GitHub Releases |
| `eco-release.json` | ไฟล์ที่แต่ละแอปแนบใน release บอก `native` + `ecoProtocol` (ECO-K8) — WEB เสนอรหัส `eco.release-meta` (W-P2) |
| `W-P<n>` | ข้อเสนอเข้าสัญญาของ WEB (06 §6) · `P1`–`P13` ใน 05 = หน้าเว็บ · "P7 ของ Hub" = ข้อเสนอใน `Zydraxyl-HUB/Design/06-eco-integration.md` |
| release mirror | การคัดลอก release จาก repo ซอร์ส private ไป repo public ตามแบบ DraconDex `UPDATE.md` §2.17 |
| repo สัญญา | repo ที่ถือ `ECO-CONTRACT` (ECO-G1 — ข้อเสนอ `Zydraxyl-ECO`) |

## แหล่งที่อ้างถึง

- สัญญา Eco: `Zydraxyl-HUB/Design/eco/ECO-CONTRACT.md` (อ้างด้วยรหัสกฎ เช่น ECO-K1)
- research: `Zydraxyl-HUB/Design/eco/research/` — T1-A, T2-A, T3-A, T4-A (ส่วน `[WEB]`) และ T5
- บทเรียนของเจ้าของ: `DraconDex-APP/docs/UPDATE.md` §2 (DraconDex-WEB เป็น release mirror ของ DraconDex-EXE ที่เป็น private),
  `DraconDex-APP/docs/PUBLISH.md` (DraconDex ส่งออก Nexus เป็นเว็บ static ได้อยู่แล้ว)
