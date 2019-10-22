ตัวอย่างการติดตั้ง App หรือโมดูลที่สร้างเอง เช่น ต้องการจะติดตั้งโมดูล [Odoo 13 Accounting PDF Reports](https://apps.odoo.com/apps/modules/13.0/accounting_pdf_reports/) ดาว์นโหลด App และเก็บไว้ในโฟลเดอร์ addons ซึ่งเป็นโฟลเดอร์ที่เราระบุใน docker-compose.yml

สร้างไฟล์ docker-compose.yml เช่น

```
version: '2'
services:
  web:
    image: poonlap/odoo-th
    depends_on:
      - db
    ports:
      - "8069:8069"
    volumes:
      - ./addons:/mnt/extra-addons
  db:
    image: postgres:10
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_PASSWORD=odoo
      - POSTGRES_USER=odoo
```

รัน docker-compose
```
$ ls
addons/ docker-compose.yml
$ ls addons/
accounting_pdf_reports/
$ docker-compose.exe up -d
Creating temp_db_1 ... done
Creating temp_web_1 ... done
```

ไปหน้า Apps เพื่อที่จะติดตั้ง App ที่ดาวน์โหลดมา

![](https://raw.githubusercontent.com/poonlap/images/master/odoo13_account_reports.png)