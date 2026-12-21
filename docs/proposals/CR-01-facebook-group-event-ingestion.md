# CR-01: Facebook Group Event-Driven Ingestion สำหรับผู้ใช้หลายบัญชี

**สถานะ:** ร่างเพื่อขอคำตัดสินผลิตภัณฑ์และสถาปัตยกรรม · 21 ธันวาคม 2026  
**ประเภท:** Change Request / Architecture Proposal  
**ผู้เสนอ:** Product / Engineering  
**ขอบเขต:** การค้นพบโพสต์ใหม่จาก Facebook Groups และส่งเข้าสู่ Paiya  
**ยังไม่อนุมัติให้เปิดการเก็บข้อมูล Facebook จริง:** เอกสารนี้เป็นข้อเสนอ ไม่ใช่การอนุมัติ live adapter หรือการเปลี่ยนสิทธิ์การเก็บข้อมูล

## 1. สรุปคำขอเปลี่ยนแปลง

เปลี่ยนทิศทางจาก Collector ที่เจ้าของระบบเปิดหน้า Group และสั่งเก็บเป็นรอบ ไปสู่ระบบค้นพบโพสต์แบบ event-driven หรือ notification-assisted โดย Facebook Groups เป็นแหล่งข้อมูลหลักของ MVP

เมื่อมีโพสต์ใหม่ในกลุ่มที่บัญชีผู้ใช้ติดตาม ระบบควรได้รับสัญญาณโดยเร็ว สร้างงาน resolve permalink และดึงเฉพาะข้อมูลที่ผู้ใช้และระบบมีสิทธิ์เข้าถึง จากนั้น normalize เป็น observation และส่งผ่าน inbox contract เดิมให้ Paiya ประเมินสินค้า ราคา และเงื่อนไขด้วยกฎ/Agent

ตัวอย่างเส้นทางที่ต้องการ:

`Facebook Group post → notification signal → event queue → post resolver → observation bundle → Paiya ingest → rule/agent evaluation`

เป้าหมายไม่ใช่การทำ scraping polling ให้ถี่ขึ้น แต่คือการลดการอ่าน feed ซ้ำโดยใช้สัญญาณการเปลี่ยนแปลงก่อน อย่างไรก็ตาม Notification ไม่ใช่ webhook และไม่มีหลักประกันว่าจะส่งครบหรือทันที จึงต้องออกแบบเป็น **notification-assisted discovery with reconciliation** ไม่ใช่รับประกัน real-time event delivery

## 2. เหตุผลทางธุรกิจ

พฤติกรรมซื้อขายสินค้ามือสองที่ต้องการติดตามเกิดขึ้นใน Facebook Groups มากกว่าหน้า Marketplace ในกลุ่มมีทั้ง:
- บุคคลทั่วไปที่ขายของที่ไม่ได้ใช้แล้ว
- ร้านค้าและพ่อค้าที่ลงประกาศหาลูกค้า
- ผู้ซื้อที่โพสต์ตามหาสินค้า ทำให้เกิด demand signal
- ประกาศที่มีรายละเอียดและการต่อรองต่อเนื่องในคอมเมนต์

ดังนั้น Facebook Groups เป็นแหล่ง Supply และ Demand ที่ต้องรองรับโดยตรง การเปลี่ยนไปใช้ Marketplace หรือเว็บประกาศทั่วไปแทนไม่ตอบโจทย์ผลิตภัณฑ์

## 3. เป้าหมายและข้อกำหนด

### 3.1 เป้าหมาย

1. ผู้ใช้ทั่วไปที่เป็นสมาชิกกลุ่มสามารถติดตามโพสต์ใหม่ได้โดยไม่ต้องเป็น Admin หรือ Moderator
2. ผู้ใช้แต่ละคนเชื่อมบัญชี/แหล่งแจ้งเตือนของตนเองได้ โดยไม่ใช้ session ของผู้พัฒนาร่วมกัน
3. ระบบรับสัญญาณจาก Notification หรือช่องทางที่ได้รับอนุญาต แล้วสร้างงานดึงโพสต์เฉพาะรายการนั้น
4. เก็บ permalink, source timestamp (ถ้าทราบ), observed_at, source identity, กลุ่มที่พบ, ข้อความที่จำเป็น และหลักฐานภาพตาม grant
5. ส่งข้อมูลเข้าสู่ inbox contract ปัจจุบันได้ โดยไม่ให้ Paiya runtime ต้องเปิด Facebook เอง
6. แยกความล้มเหลวของการรับสัญญาณ การ resolve โพสต์ การ parse และการ ingest ออกจากกัน
7. รองรับหลายผู้ใช้โดยแยกบัญชี สิทธิ์ กลุ่ม การตั้งค่า และข้อมูลส่วนตัวอย่างชัดเจน

### 3.2 สิ่งที่ไม่ใช่เป้าหมาย

- ไม่สร้าง Facebook Groups Webhook เองหรืออ้างว่ามี webhook สาธารณะสำหรับทุกโพสต์
- ไม่รับประกันการติดตามกลุ่มที่บัญชีผู้ใช้ไม่มีสิทธิ์เห็น
- ไม่ใช้บัญชีหนึ่งเป็นตัวแทนให้ผู้ใช้รายอื่นเข้าถึงกลุ่มส่วนตัว
- ไม่หลบ CAPTCHA, checkpoint, rate limit, login wall, bot detection หรือข้อจำกัดการเข้าถึง
- ไม่ใช้ hidden/private endpoints, reverse-engineered app APIs, cookie export/import หรือ fingerprint/stealth evasion
- ไม่เก็บ DMs, รายชื่อสมาชิก, reactions หรือข้อมูลโปรไฟล์ที่ไม่จำเป็น
- ไม่ส่งข้อความต่อรองหรือดำเนินการซื้อขายอัตโนมัติใน CR นี้
- ไม่เปลี่ยน observation v1 หรือ inbox contract โดยไม่มี compatibility review แยกต่างหาก

## 4. ข้อเท็จจริงและข้อจำกัดที่ต้องออกแบบตาม

### 4.1 Notification ไม่ใช่ Webhook

Facebook มีการตั้งค่า notification ของกลุ่มสำหรับบัญชีที่เข้าถึงกลุ่มได้ แต่การแจ้งเตือนใน Bell, push notification และอีเมลเป็นช่องทางที่ Facebook ควบคุมเอง ไม่ใช่ public event subscription ที่ Paiya สมัครรับได้

การมี notification บนหน้าเว็บไม่ได้หมายความว่ามี API ที่ extension หรือ process ภายนอกสามารถอ่าน notification center ได้โดยตรง ระบบปฏิบัติการและ browser จำกัดการอ่าน notification ของแอป/เว็บไซต์อื่นด้วย ดังนั้นห้ามตั้งสมมติฐานว่า Chrome extension สามารถดักทุก system notification ได้

### 4.2 ไม่มี Groups Webhook ทั่วไปให้ใช้แทน

Groups API เดิมของ Meta ถูกยกเลิกแล้ว จึงไม่ควรออกแบบบนสมมติฐานว่าแอปทั่วไปจะ subscribe ทุกโพสต์ในทุกกลุ่มผ่าน Graph API ได้ หาก Meta เปิด API หรือโปรแกรม partner ใหม่ในอนาคต ให้ทำ adapter แยกและตรวจข้อกำหนดปัจจุบันก่อนใช้งาน

### 4.3 ขอบเขตสมาชิกและกลุ่มสาธารณะ/ส่วนตัว

- **กลุ่มส่วนตัว:** ผู้ใช้ต้องเป็นสมาชิกและมีสิทธิ์เห็นโพสต์นั้นเอง การเชื่อมบัญชีของผู้ใช้หนึ่งคนไม่ให้สิทธิ์ผู้ใช้อื่น
- **กลุ่มสาธารณะ:** การมองเห็นแบบสาธารณะไม่ได้แปลว่าอนุญาตให้เก็บอัตโนมัติหรือใช้เชิงพาณิชย์ได้ ต้องตรวจข้อกำหนด Meta และช่องทางอนุญาตก่อน
- **ผู้ใช้ที่ไม่ได้เป็นสมาชิก:** Notification ของกลุ่มไม่ใช่ช่องทางค้นพบโพสต์ที่บัญชีนั้นไม่มีสิทธิ์เห็น ต้องไม่อ้างว่าระบบรับโพสต์จากกลุ่มดังกล่าวได้
- **ผู้ใช้หลายคน:** ต้องแยก source authorization และ data ownership ต่อผู้ใช้/tenant ห้ามใช้ grant ส่วนบุคคลของเจ้าของระบบเป็น grant รวมของผลิตภัณฑ์

### 4.4 Email เป็นสัญญาณเสริม ไม่ใช่ event bus ที่เชื่อถือได้

อีเมลแจ้งเตือนอาจถูกสรุปรวม หน่วงเวลา เปลี่ยนรูปแบบ หรือไม่ส่งทุกโพสต์ตามการตั้งค่าบัญชี จึงใช้เป็น candidate signal ได้เมื่อผู้ใช้เชื่อม mailbox โดยชัดแจ้ง แต่ห้ามถือว่าเป็น feed ที่ครบถ้วนหรือเรียงตามเวลา

## 5. แนวทางสถาปัตยกรรมที่เสนอ

### 5.1 แบ่งระบบเป็นสอง plane

**User-side source connector** ทำงานภายใต้บัญชีและอุปกรณ์ของผู้ใช้ รับสัญญาณ/ลิงก์ที่ผู้ใช้มีสิทธิ์เห็น และส่งเฉพาะ event envelope ที่จำเป็นเข้าสู่ Paiya

**Paiya ingestion plane** รับ event, deduplicate, queue งาน resolve, ตรวจ provenance และสร้าง observation bundle โดยไม่รับ Facebook credentials หรือ cookies

การแยกนี้ทำให้ผู้ใช้หลายคนใช้ผลิตภัณฑ์เดียวกันได้โดยไม่รวม session Facebook ไว้ที่ server กลาง

### 5.2 ลำดับความสำคัญของ adapter

| ลำดับ | Adapter | บทบาท | สถานะที่เสนอ |
|---|---|---|---|
| 1 | User-assisted share/copy permalink | ผู้ใช้กด Share/Copy link แล้วส่งเข้ามา | ทำเป็น fallback/MVP ที่ทดสอบได้ |
| 2 | Email notification connector | อ่านอีเมลแจ้งเตือนที่ผู้ใช้อนุญาตให้เชื่อม | ทดลองความครบถ้วนและ latency; best effort |
| 3 | Browser-tab notification observer | อ่านเฉพาะข้อมูลที่ปรากฏในแท็บ Facebook ที่ผู้ใช้เปิดและมีสิทธิ์เห็น | ทำ technical spike เท่านั้น; UI-dependent, ไม่ใช่ webhook |
| 4 | Official/authorized provider adapter | ใช้เฉพาะ API/ผู้ให้บริการที่มีสิทธิ์และเงื่อนไขเชิงพาณิชย์ตรวจสอบแล้ว | ยังไม่เลือก provider |
| 5 | Feed reconciliation | ตรวจช่องว่าง/รายการที่ notification พลาดจากแหล่งที่อนุญาต | ออกแบบหลังพิสูจน์ source และสิทธิ์ |

ไม่เสนอให้ใช้ OS-wide notification interception เป็นแกนหลัก เนื่องจากขอบเขตสิทธิ์ ความเข้ากันได้ และการระบุ permalink ไม่แน่นอน โดยเฉพาะบน iOS

### 5.3 Event pipeline

`Source adapter → Event normalizer → Durable queue → Deduplicator → Post resolver → Evidence collector → Inbox publisher → Paiya validator/ingest`

หน้าที่:
1. **Source adapter:** รับ candidate event จากช่องทางที่ผู้ใช้เปิดใช้และอนุญาต
2. **Event normalizer:** แปลงสัญญาณเป็น envelope กลาง ไม่ parse ราคาหรือสเปก
3. **Durable queue:** เก็บงานก่อน resolve เพื่อไม่ให้ event หายเมื่อ process restart
4. **Deduplicator:** รวม event ซ้ำจาก push/email/browser ด้วย canonical permalink หรือ stable source key
5. **Post resolver:** เปิดเฉพาะ permalink ที่รับมา ภายใต้ source authorization ที่ตรวจได้
6. **Evidence collector:** เก็บข้อความ/ภาพเท่าที่จำเป็นและอยู่ใน grant
7. **Inbox publisher:** เขียน bundle ตาม contract เดิมและ publish แบบ atomic
8. **Paiya:** validate/import แล้วค่อยให้ extraction และ Agent ทำงาน

### 5.4 Event envelope ขั้นต่ำ

ฟิลด์เสนอสำหรับชั้น event ภายใน (ยังไม่ใช่การเปลี่ยน observation.v1):

| Field | ความหมาย |
|---|---|
| `event_id` | UUID ที่ connector สร้าง |
| `tenant_id` / `user_id` | เจ้าของ connection และขอบเขตข้อมูล |
| `source_kind` | เช่น `facebook_notification_email`, `facebook_tab_signal`, `user_shared_link` |
| `source_account_ref` | opaque reference ของ connection ห้ามเป็น access token/cookie |
| `group_ref` | group key ภายในที่ไม่เปิดเผย URL จริงใน log |
| `post_permalink` | URL ที่ notification หรือผู้ใช้ให้มา ถ้ามี |
| `source_post_id` | ID ที่เห็นได้และตรวจสอบได้ ถ้ามี |
| `notification_observed_at` | เวลาที่ connector เห็นสัญญาณ |
| `source_published_at` | เวลาโพสต์ต้นทาง ถ้าเชื่อถือได้; nullable |
| `received_at` | เวลาที่ Paiya รับ event |
| `signal_payload` | ข้อความขั้นต่ำที่จำเป็น พร้อมจำกัดขนาดและ redact ข้อมูลส่วนเกิน |
| `provenance` | adapter/version และวิธีรับสัญญาณ |
| `authorization_ref` | grant ที่ใช้ตรวจสิทธิ์ ไม่ใช่ credential |

Event ที่ไม่มี permalink อาจอยู่สถานะ `unresolved_candidate` ได้ แต่ห้ามให้ resolver เดาสุ่มหรือไล่ค้นทั้งกลุ่มเพื่อหาต้นทาง

### 5.5 State machine

`received → deduplicated → queued → resolving → resolved → bundled → validated → ingested`

สถานะทางเลือก:
- `unresolved_candidate`: ไม่มี permalink หรือหลักฐานพอสำหรับ resolve
- `authorization_denied`: ไม่มี grant/ผู้ใช้ไม่มีสิทธิ์
- `source_unavailable`: ต้นทางเข้าไม่ได้
- `challenge_or_login_required`: ต้องหยุด ไม่ retry อัตโนมัติ
- `rate_limited`: เคารพ Retry-After และ pause ตาม policy
- `parse_partial`: ได้ข้อมูลบางส่วนแต่ยังเก็บ coverage/partial reason
- `expired`: งานหมดอายุตาม retention หรือ grant ถูกเพิกถอน

การ retry ต้อง idempotent และไม่เปิด source ใหม่เมื่อ grant ถูกเพิกถอนหรือสถานะเป็น challenge/login required

## 6. Multi-user, permission และ privacy

1. ทุก source connection ต้องเป็นของผู้ใช้/tenant ที่เชื่อมเอง และมีสถานะ active/revoked/expired
2. กลุ่มและ grant ต้องมี owner, purpose, scopes, retention, created_at, expires_at และ revocation state
3. ห้ามแชร์ cookies, browser profile, email credentials หรือ token ระหว่างผู้ใช้
4. ผู้ใช้หนึ่งคนอาจส่ง event เข้าคลังส่วนตัวของตนเองได้; การแชร์ observation ข้าม tenant ต้องเป็น feature แยกที่ต้องมีฐานสิทธิ์และ consent ชัดเจน
5. การเพิกถอน connection/grant ต้องหยุดรับ event และหยุด resolve งานค้างทันที พร้อม purge ข้อมูลตาม revocation contract
6. Log ใช้ opaque IDs และไม่เก็บเนื้อหาโพสต์เต็ม, email body, cookie หรือ token
7. กำหนด retention สำหรับ event envelope, raw notification, post evidence และ derived data แยกกัน
8. ห้ามนำข้อมูลกลุ่มจริงไปใส่ใน Git, Issue, PR, fixture หรือ telemetry สาธารณะ
9. การเชื่อม mailbox ต้องใช้ OAuth/connector ที่ได้รับอนุญาตและ scope ต่ำสุด ไม่เก็บรหัสผ่าน mailbox
10. การทำงานกับ Facebook จริงเป็น high-risk ตาม AGENTS.md และต้องมีการอนุมัติใน Issue ก่อนเริ่ม

## 7. ความเข้ากันได้กับ Paiya ปัจจุบัน

- คง Collector เป็น process แยกจาก Paiya runtime ตาม ADR 0006
- คง inbox bundle v1 เป็น boundary แรก ไม่ให้ source adapter เขียน PostgreSQL โดยตรง
- เพิ่ม event queue ก่อน post resolver ได้ โดยไม่จำเป็นต้องเปลี่ยน observation v1 ใน spike
- `source_kind=facebook_live` และ I2 ยังอยู่ภายใต้ Issue #91 และการอนุมัติระดับสูงเดิม
- ADR 0005 อนุมัติความเสี่ยงของเจ้าของสำหรับขอบเขตเดิม ไม่ครอบคลุมการให้บริการหลายผู้ใช้/การใช้ connection ของผู้ใช้รายอื่น ต้องออกคำตัดสินใหม่ก่อน live multi-user collection
- สถาปัตยกรรมปัจจุบันเป็น local-first/owner-local ตาม ADR 0004; การให้หลายคนใช้บริการส่วนกลางจะเปลี่ยน trust boundary, authentication, tenant isolation, network exposure และ data retention ต้องมี CR/ADR แยกก่อนย้ายไป SaaS
- ห้ามเปลี่ยนเอกสารเดิมให้สื่อว่าการรับ Notification เป็นการอนุญาตจาก Meta

## 8. แผนพิสูจน์ความเป็นไปได้

### Spike A — Notification evidence (ไม่เก็บโพสต์จริงเข้าคลัง)

ใช้บัญชีทดสอบที่ผู้ทดสอบควบคุมและกลุ่มที่ได้รับอนุญาต:
- เปิดการแจ้งเตือน All Posts ในกลุ่มที่บัญชีเป็นสมาชิก
- บันทึกชนิด notification ที่เกิดจริง: Bell, browser push, OS push, email
- ตรวจว่ามี permalink, group identity, post text และเวลาหรือไม่
- วัด latency, จำนวน notification ที่หาย, notification ซ้ำ และกรณี email digest
- ไม่เก็บ cookie/token หรือข้อมูลสมาชิกที่ไม่จำเป็น
- ใช้ fixture สังเคราะห์ในการทดสอบ parser

### Spike B — User-side connector feasibility

- ทดสอบเฉพาะ browser tab ที่ผู้ใช้เปิดเองและเห็นโพสต์ได้
- ยืนยันว่าไม่ต้องอ่าน hidden endpoint, ไม่ต้อง export cookie และไม่ bypass challenge
- ตรวจความสามารถในการส่ง event envelope ไป local endpoint
- เมื่อแท็บปิด, session หมด, notification permission ถูกปิด หรือ UI เปลี่ยน ต้องรายงาน source health อย่างตรงไปตรงมา
- ห้ามรัน background collection จนกว่าจะผ่านการอนุมัติ live scope

### Spike C — Multi-user isolation

ใช้ข้อมูลสังเคราะห์สองผู้ใช้:
- connection ของ A ใช้กับ event ของ B ไม่ได้
- grant ถูกเพิกถอนแล้ว event ใหม่และงานค้างถูก block
- tenant A เปิด evidence ของ tenant B ไม่ได้
- duplicate signal จาก email และ browser รวมเป็น event เดียวโดยไม่รวมคนละโพสต์
- log ไม่มี credential หรือเนื้อหาที่ไม่จำเป็น

## 9. เกณฑ์รับมอบที่เสนอ

| ID | เกณฑ์ |
|---|---|
| CR01-AT01 | Event ที่มี permalink ถูก persist ก่อน resolve และไม่หายเมื่อ worker restart |
| CR01-AT02 | event ซ้ำจากหลาย adapter ไม่สร้าง observation ซ้ำ |
| CR01-AT03 | event ที่ไม่มี permalink ถูกพักเป็น unresolved candidate ไม่เดา URL หรือ scan ทั้งกลุ่ม |
| CR01-AT04 | การ resolve ตรวจ authorization ของผู้ใช้และกลุ่มก่อนเปิด source |
| CR01-AT05 | ผู้ใช้ A ไม่สามารถอ่าน event, post evidence, group config หรือ connection ของผู้ใช้ B |
| CR01-AT06 | grant/connection ถูกเพิกถอนแล้ว event ใหม่และงานค้างถูกปฏิเสธ |
| CR01-AT07 | challenge, login, checkpoint และ rate limit ทำให้หยุดตาม policy โดยไม่มี stealth/retry หลบข้อจำกัด |
| CR01-AT08 | inbox bundle ผ่าน validator เดิมและ replay ซ้ำได้โดยไม่สร้างรายการธุรกิจซ้ำ |
| CR01-AT09 | dashboard แยก signal latency, resolve latency, ingest latency, unresolved, duplicate, partial และ source downtime |
| CR01-AT10 | รายงาน coverage จาก sample ที่ตรวจเทียบได้เท่านั้น ห้ามแสดงว่า coverage 100% หากไม่รู้จำนวนโพสต์จริงทั้งหมด |
| CR01-AT11 | ทดสอบกับบัญชีสมาชิกทั่วไปได้โดยไม่ต้องใช้สิทธิ์ Admin |
| CR01-AT12 | กลุ่มที่บัญชีไม่มีสิทธิ์เข้าถึงถูกปฏิเสธอย่างชัดเจน ไม่ใช้ connection ของผู้ใช้อื่นแทน |

### ตัวชี้วัด pilot

- Signal latency: เวลาจาก notification observed ถึง event received
- Resolve latency: เวลาจาก event received ถึง post resolved
- End-to-end latency: เวลาจาก signal ถึง validated inbox
- Signal precision: สัดส่วน event ที่ resolve เป็นโพสต์จริงที่ตรงกัน
- Duplicate rate: สัดส่วน event ซ้ำที่ถูก deduplicate
- Unresolved rate: สัดส่วน signal ที่ไม่มี permalink/resolve ไม่ได้
- Sampled recall: จำนวนโพสต์ที่ระบบพบเทียบกับชุดโพสต์ที่ผู้ทดสอบบันทึกอิสระในช่วงเวลาเดียวกัน
- Authorization failures, challenge stops และ rate-limit pauses

ห้ามใช้จำนวน notification ที่ได้รับเป็นตัวแทนจำนวนโพสต์ทั้งหมด เพราะ Facebook อาจกรอง/รวม/หน่วง notification

## 10. ลำดับส่งมอบที่เสนอ

1. **Decision gate:** ตัดสินว่าจะรองรับ local-per-user connector ก่อน หรือจะทำ central multi-tenant service; ตัดสิน scope กลุ่มสาธารณะ/ส่วนตัวและการเชื่อมบัญชี
2. **Spike A:** วัดหลักฐาน Notification โดยยังไม่เขียน live collector
3. **Event contract:** ออกแบบ schema และ queue ด้วย fixture สังเคราะห์
4. **Manual fallback:** รับ permalink ที่ผู้ใช้ Share/Copy เข้ามา และส่งเข้า inbox contract เดิม
5. **Spike B:** ทดสอบ browser-tab observer แบบจำกัดขอบเขตและไม่เปิด background collection
6. **Spike C:** ทดสอบ isolation, revocation และ retention ด้วยข้อมูลสังเคราะห์
7. **Permission review:** ตรวจข้อกำหนด Meta, privacy, data retention และข้อกำหนดเชิงพาณิชย์ของ connector/provider
8. **Live pilot:** เปิดเฉพาะหลังมี Issue ระบุผู้อนุมัติ บัญชี/กลุ่มที่ได้รับอนุญาต scopes และเกณฑ์หยุดอย่างชัดเจน

ห้ามเริ่มจากการทำระบบดัก OS notification หรือการขยาย browser scraper เป็นบริการหลายผู้ใช้ก่อนผ่าน Decision gate และ Spike A

## 11. คำตัดสินที่ต้องการจาก Product Owner

โปรดตอบใน Issue ที่ติดตาม CR นี้:

1. **Deployment model:** (A) ผู้ใช้แต่ละคนรัน local connector ของตนเองแล้วส่ง event เข้าระบบ หรือ (B) Paiya เป็นบริการส่วนกลางแบบ multi-tenant
2. **Group access:** ยืนยันหรือไม่ว่า private group ต้องมีบัญชีผู้ใช้ที่เป็นสมาชิกและมีสิทธิ์เห็นโพสต์นั้น ส่วน non-member ไม่สามารถติดตามผ่าน notification ได้
3. **Public group:** จะไม่เปิด automated collection จนกว่าจะตรวจสิทธิ์/ข้อกำหนดแยกเป็นราย source ใช่หรือไม่
4. **Notification source:** อนุมัติให้ทำ Spike A เพื่อวัด Bell/push/email โดยไม่เก็บโพสต์จริงและไม่ทำ live automation หรือไม่
5. **Fallback:** อนุมัติ manual Share/Copy permalink เป็นทางเข้า MVP ระหว่างพิสูจน์ Notification หรือไม่

## 12. เอกสารที่เกี่ยวข้อง

- [Collector README](../../collector/README.md)
- [External Collector](../architecture/external-collector.md)
- [Collector inbox contract](../architecture/contracts/collector-inbox.md)
- [ADR 0004 — Local access and MCP](../architecture/decisions/0004-local-access-and-mcp.md)
- [ADR 0005 — Owner-directed collection](../architecture/decisions/0005-owner-directed-collection.md)
- [ADR 0006 — Collector monorepo](../architecture/decisions/0006-collector-monorepo.md)
- [Issue #91 — Collector inbox / facebook_live ingest approval](https://github.com/Freshair129/paiya/issues/91)

---

**ข้อสรุป:** ให้ Facebook Groups เป็น source priority ของผลิตภัณฑ์ได้ แต่ไม่ควรยึด Notification เป็น webhook ที่รับประกันได้ สถาปัตยกรรมที่สมเหตุสมผลคือ notification-assisted event ingestion, user-scoped authorization, durable queue, resolver แบบเปิดเฉพาะ permalink และ reconciliation ที่วัด coverage ตามหลักฐานจริง
