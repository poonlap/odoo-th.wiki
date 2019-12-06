# เกริ่นนำ
บันทึกนี้เป็นการสรุปการ migrate โมดูล OCA โดยมีตัวอย่างเป็น partner-contact/base_country_state_translatable. 
เหตุผลที่ต้องการ migrate เพราะในระบบ Odoo 13 เกี่ยวกับ contact จะมีเรื่องของชื่อจังหวัด ซึ่งมันเป็น field ที่แปลภาษาไม่ได้. 

[[images/state_translate_false.png]]

พบว่ามีโมดูล [Translate Country State](https://github.com/OCA/partner-contact/tree/12.0/base_country_state_translatable) ของ version 12 อยู่แต่ยังไม่ได้ migrate เป็น version 13 เลยลองทำดู

# ขั้นตอนการ migrate โมดูลของ OCA
## เช็ค issue
กรณีที่มีการอัปเกรด Odoo เช่นจาก v12 เป็น v13 ทาง OCA ก็จะเริ่ม migrate โมดูลต่างตาม. เช่น repository OCA/partner-contact จะมีการออก issue เช่น "Migration to version 13.0" 
[[images/helpwant.png]]

[[images/migration_todo.png]]

ใน issue หัวข้อนี้จะมี [link TODO](https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-13.0) เป็นขั้นตอนว่าต้องทำอะไรบ้าง สรุปคือ
### ก่อนจะ migrate
Fork REPO ที่ต้องการจะ migrate มาไว้ก่อน
1. อ่านเอกสาร OCA ที่เกี่ยวข้องกับ[การเขียนโค้ดตามรูปแบบที่ OCA กำหนด](https://odoo-community.org/page/contributing)
2. สมัคร mailing list เพื่อติดตามความคืบหน้าของ repository ที่สนใจ
3. เขียนข้อความลงใน issue ว่าต้องการช่วย migrate โมดูลอะไร
### เริ่ม migrate
ตามหน้า wiki หัวข้อ [Tasks to do in the migration](https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-13.0#tasks-to-do-in-the-migration) สรุปคร่าว
- ทำเลขเวอร์ชั่นให้เป็น 13.0.1.0.0
- จัดการโค้ดที่ไม่รองในเวอร์ชั่นใหม่ ให้เป็นในรูปแบบ v13

มีหลายหัวข้อมาก ซึ่งในโมดูล base_country_state_translatable ที่ผมจะทำไม่มีอะไรเกี่ยวข้องเลย เพราะโมดูลนี้เป็นโมดูลที่แก้ database ให้ field country.state มันแปลได้ ไม่ได้มีโค้ดพิเศษอะไร.

### ปฏิบัติ HOWTO
ตามที่เขียนในเอกสาร ค่อนข้างชัดเจน

    $REPO: the OCA repository hosting the module
    $MODULE: the name of the module you want to migrate
    $USER_ORG: your GitHub login or organization name

ในเครื่องต้องมี pre-commit ถ้าไม่มี ให้ติดตั้งด้วย pip3
```
$ pip3 install pre-commit
```

ตัวอย่างการ migrate (bash shell) เริ่มจากสร้างตัวแปร
```
poonlap@DESKTOP-37AI1I5 ~/test
$ REPO=partner-contact
poonlap@DESKTOP-37AI1I5 ~/test
$ MODULE=base_country_state_translatable
poonlap@DESKTOP-37AI1I5 ~/test
$ USER_ORG=poonlap
```
ทำตามขั้นตอนเอกสาร
```
poonlap@DESKTOP-37AI1I5 ~/test
$ git clone https://github.com/OCA/$REPO -b 13.0  # clone มากจาก REPO ของ OCA
Cloning into 'partner-contact'...
remote: Enumerating objects: 170, done.
remote: Counting objects: 100% (170/170), done.
remote: Compressing objects: 100% (133/133), done.
remote: Total 46795 (delta 102), reused 67 (delta 33), pack-reused 46625R
Receiving objects: 100% (46795/46795), 16.84 MiB | 2.04 MiB/s, done.
Resolving deltas: 100% (34193/34193), done.
poonlap@DESKTOP-37AI1I5 MINGW64 ~/temp/test

$ cd $REPO # เข้าไปในโฟลเดอร์ REPO ที่โคลนมา
poonlap@DESKTOP-37AI1I5 ~/test/partner-contact (13.0) # <- branch 13.0

$ git checkout -b 13.0-mig-$MODULE origin/13.0 # checkout branch ใหม่สำหรับ migrate
Switched to a new branch '13.0-mig-base_country_state_translatable'
Branch '13.0-mig-base_country_state_translatable' set up to track remote branch '13.0' from 'origin'.

poonlap@DESKTOP-37AI1I5 ~/test/partner-contact (13.0-mig-base_country_state_translatable) # <- branch ใหม่
$ ls # ลอง ls ดู จะเห็นว่ายังไม่มี module ที่จะ migrate ในที่นี้คือ base_country_state_translatable
base_location/                  base_partner_sequence/  partner_company_group/  partner_contact_gender/                     partner_fax/        README.md
base_location_geonames_import/  LICENSE                 partner_company_type/   partner_contact_personal_information_page/  partner_firstname/  setup/ 

poonlap@DESKTOP-37AI1I5  ~/test/partner-contact (13.0-mig-base_country_state_translatable)
$ git format-patch --keep-subject --stdout origin/13.0..origin/12.0 -- $MODULE | git am -3 --keep
Applying: base_country_state_translatable Module (#461)
Applying: OCA Transbot updated translations from Transifex
Applying: [MIG] base_country_state_translatable: Migration to 11.0
Applying: OCA Transbot updated translations from Transifex
Applying: Bump module version and use OCA readme template
Applying: Update base_country_state_translatable/__manifest__.py
Applying: Fix copyright syntax
Applying: [UPD] Update base_country_state_translatable.pot
Applying: Update translation files
Applying: [ADD] icon.png
Applying: [UPD] README.rst
Applying: Translated using Weblate (Portuguese (Brazil))
Applying: Added translation using Weblate (Croatian)
Applying: Translated using Weblate (Croatian)

poonlap@DESKTOP-37AI1I5  ~/test/partner-contact (13.0-mig-base_country_state_translatable)
$ ls # <- จะมีโฟลเดอร์โมดูลที่จะ migrate เพิ่มขึ้นมา
LICENSE    base_country_state_translatable/  base_location_geonames_import/  partner_company_group/  partner_contact_gender/                     partner_fax/        setup/
README.md  base_location/                    base_partner_sequence/          partner_company_type/   partner_contact_personal_information_page/  partner_firstname/

poonlap@DESKTOP-37AI1I5 ~/test/partner-contact (13.0-mig-base_country_state_translatable)
$ pre-commit run -a  # to run black and isort (ถ้ามี error ไม่ต้องสนใจ ผ่านไปก่อน)
black....................................................................Failed
hookid: black

Files were modified by this hook. Additional output:

reformatted /home/poonlap/test/partner-contact/base_country_state_translatable/models/res_country.py
reformatted /home/poonlap/test/partner-contact/base_country_state_translatable/__manifest__.py
All done! ✨ 🍰 ✨
2 files reformatted, 72 files left unchanged.

Trim Trailing Whitespace.................................................Passed
Fix End of Files.........................................................Passed
Debug Statements (Python)................................................Passed
flake8 except __init__.py................................................Passed
flake8 only __init__.py..................................................Passed
Fix python encoding pragma...............................................Passed
Check for case conflicts.................................................Passed
Check docstring is first.................................................Passed
Check that executables have shebangs.................(no files to check)Skipped
Check for merge conflicts................................................Passed
Check for broken symlinks............................(no files to check)Skipped
Check Xml................................................................Passed
Mixed line ending........................................................Passed
pylint with optional checks..............................................Passed
hookid: pylint

************* Module base_country_state_translatable.__manifest__
base_country_state_translatable/__manifest__.py:4: [C8106(manifest-version-format), ] Wrong Version Format "12.0.1.0.0" in manifest file. Regex to match: "(13\.0)\.\d+\.\d+\.\d+$"

pylint with mandatory checks.............................................Failed
hookid: pylint

************* Module base_country_state_translatable.__manifest__
base_country_state_translatable/__manifest__.py:4: [C8106(manifest-version-format), ] Wrong Version Format "12.0.1.0.0" in manifest file. Regex to match: "(13\.0)\.\d+\.\d+\.\d+$"

pyupgrade................................................................Passed
seed isort known_third_party.............................................Passed
isort except __init__.py.................................................Passed
eslint...............................................(no files to check)Skipped

poonlap@DESKTOP-37AI1I5  ~/test/partner-contact (13.0-mig-base_country_state_translatable)
$ git add -u

poonlap@DESKTOP-37AI1I5  ~/test/partner-contact (13.0-mig-base_country_state_translatable)
$ git commit -m "[IMP] $MODULE: black, isort"  --no-verify  # it is important to do all Black formatting in one commit the first time
[13.0-mig-base_country_state_translatable 96f0927b] [IMP] base_country_state_translatable: black, isort
 2 files changed, 6 insertions(+), 6 deletions(-)
```

จบช่วงแรก สำหรับการเตรียมโมดูลที่จะแก้ไข

ขั้นตอนต่อจากนี้ก็เป็นการแก้โค้ด เพื่อที่ migrate ไป 13.0 ให้เรียบร้อย. ทดสอบ ฯลฯ. เมื่อพร้อมแล้ว ก็ทำการ commit เข้า REPO ของตัวเอง ซึ่งจะไปทำ Pull Request ต่อไป

```
$ git add --all
$ git commit -m "[MIG] $MODULE: Migration to 13.0"
$ git remote add $USER_ORG https://github.com/$USER_ORG/$REPO.git # This will required to enter user/password each time
$ git push $USER_ORG 13.0-mig-$MODULE --set-upstream
```

เข้าไปดูใน GitHub ของตัวเองจะมี branch 13.0-mig-base_country_state_translatable อยู่

[[images/pull_request.png]]

ทำการ New Pull request หัวข้อเป็น [13.0] [MIG] ชื่อโมดูล. ถ้าไม่มีปัญหาอะไรก็ commit PR (Pull Request) แล้วรอ comment จากผู้ดูแล. 

[[images/PR_title.png]]

และอาจจะไปเขียน comment แจ้งใน issue migration ด้วยก็ได้ว่าได้ทำ PR แล้ว.

[[images/issue_PR.png]]
