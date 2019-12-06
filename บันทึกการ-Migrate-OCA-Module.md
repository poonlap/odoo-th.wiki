# เกริ่นนำ
ในระบบ Odoo 13 เกี่ยวกับ contact จะมีเรื่องของชื่อจังหวัด ซึ่งมันเป็น field ที่แปลภาษาไม่ได้. 

[[images/state_translate_false.png]]

พบว่ามีโมดูล [Translate Country State](https://github.com/OCA/partner-contact/tree/12.0/base_country_state_translatable) ของ version 12 อยู่แต่ยังไม่ได้ migrate เป็น version 13 เลยลองทำดู

# ขั้นตอนการ migrate โมดูลของ OCA
## เช็ค issue
กรณีที่มีการอัปเกรด Odoo เช่นจาก v12 เป็น v13 ทาง OCA ก็จะเริ่ม migrate โมดูลต่างตาม. เช่น repository OCA/partner-contact จะมีการออก issue เช่น "Migration to version 13.0" 
[[images/helpwant.png]]

["images/migration_todo.png"]

ใน issue หัวข้อนี้จะมี link TODO เป็นขั้นตอนว่าต้องทำอะไรบ้าง สรุปคือ
### ก่อนจะ migrate
1. อ่านเอกสาร OCA ที่เกี่ยวข้องกับ[การเขียนโค้ดตามรูปแบบที่ OCA กำหนด](https://odoo-community.org/page/contributing)
2. สมัคร mailing list เพื่อติดตามความคืบหน้าของ repository ที่สนใจ
3. เขียนข้อความลงใน issue ว่าต้องการช่วย migrate โมดูลอะไร
### เริ่ม migrate
ตามหน้า wiki หัวข้อ [Tasks to do in the migration](https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-13.0#tasks-to-do-in-the-migration) สรุปคร่าว
- ทำเลขเวอร์ชั่นให้เป็น 13.0.1.0.0
- จัดการโค้ดที่ไม่รองในเวอร์ชั่นใหม่ ให้เป็นในรูปแบบ v13
มีหลายหัวข้อมมาก ซึ่งในโมดูล base_country_state_translatable ที่ผมจะทำไม่มีอะไรเกี่ยวข้องเลย เพราะโมดูลนี้เป็นโมดูลที่แก้ database ให้ field country.state มันแปลได้ ไม่ได้มีโค้ดพิเศษอะไร.

### ปฏิบัติ HOWTO
ตามที่เขียนในเอกสาร ค่อนข้างชัดเจน

    $REPO: the OCA repository hosting the module
    $MODULE: the name of the module you want to migrate
    $USER_ORG: your GitHub login or organization name

อาจจะตั้งตัวแปรต่างๆดังนี้
```
$ REPO=partner-contac
$ MODULE=base_country_state_translatable
$ USER_ORG=poonlap
```