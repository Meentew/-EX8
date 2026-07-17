# เว็บไซต์ Personal Homepage — HW8

เว็บไซต์นี้มี 8 หน้า ตรงตามเกณฑ์ของโจทย์:

| ไฟล์ | หน้า |
|---|---|
| `index.html` | Home |
| `about.html` | About |
| `cv.html` | CV / Resume |
| `portfolio.html` | ผลงานการบ้าน (Portfolio) |
| `contact.html` | ติดต่อ (Contact Form) |
| `hw1.html` `hw2.html` `hw3.html` | หน้ารายละเอียดผลงานแต่ละชิ้น |

ทุกหน้ามีเมนู `Home | About | CV | Portfolio | Contact` เหมือนกัน และใช้ไฟล์สไตล์เดียวกัน
คือ `css/style.css` (ใช้ Flexbox/Grid, สี, และฟอนต์ตามเกณฑ์)

## 1. สิ่งที่ต้องแก้ไขก่อนส่งงาน

ค้นหาคำว่า `ชื่อ-นามสกุล`, `XXXXXXX`, `yourname@example.com`, `08X-XXX-XXXX`,
`มหาวิทยาลัย XXX` ในทุกไฟล์ .html แล้วแก้เป็นข้อมูลจริงของคุณ

- **รูปภาพ**: ตอนนี้ใช้ภาพประกอบ SVG แทนที่ไว้ก่อน (`images/avatar.svg`, `images/project.svg`,
  `images/banner.svg`) ให้แทนที่ด้วยรูปจริงอย่างน้อย 3 รูป (รูปนักศึกษา / รูปผลงาน / รูปประกอบ)
  แล้วแก้ path ใน `<img src="...">` ให้ตรงกับไฟล์รูปใหม่
- **ลิงก์ดาวน์โหลด**: ปุ่ม Download และ `assets/cv.pdf` ยังเป็นลิงก์ตัวอย่าง ให้สร้างโฟลเดอร์
  `assets/` แล้วใส่ไฟล์ CV และไฟล์ zip ของแต่ละการบ้านจริง

## 2. วิธีเพิ่มการบ้านใหม่ในอนาคต

ใน `portfolio.html` ให้คัดลอกทั้งบล็อก `<article class="card">...</article>` มา 1 ชุด
แก้หัวข้อ คำอธิบาย ลิงก์ View (ชี้ไปไฟล์ hwN.html ใหม่) และลิงก์ Download
จากนั้นคัดลอก `hw3.html` เป็นไฟล์ `hwN.html` ใหม่ แล้วแก้เนื้อหาให้ตรงกับงานชิ้นนั้น

## 3. รันบน IIS (Local Deployment)

1. เปิด **IIS Manager** → คลิกขวา *Sites* → **Add Website**
2. ตั้งชื่อ site, เลือก Physical path ไปที่โฟลเดอร์นี้ (โฟลเดอร์ที่มี `index.html`)
3. ตั้ง Port เป็น `8080`
4. Start site แล้วเปิดเบราว์เซอร์ไปที่ `http://localhost:8080`

> หากเข้าไม่ได้ ให้ตรวจสอบว่า Windows Firewall เปิด Port 8080 และ IIS มี Default Document
> เป็น `index.html` (Features View → Default Document)

## 4. Deploy ขึ้น Cloud (แนะนำ GitHub Pages — ฟรีและง่ายที่สุด)

```bash
git init
git add .
git commit -m "HW8 personal homepage"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

จากนั้นไปที่ repo บน GitHub → **Settings → Pages** → Source เลือก branch `main` / folder `/root`
รอสักครู่จะได้ URL แบบ `https://<username>.github.io/<repo>/`

## 5. ตรวจสอบมาตรฐาน HTML/CSS ก่อนส่ง

- ตรวจ HTML5: https://validator.w3.org/ (เลือก "Validate by File Upload" หรือใส่ URL หลัง deploy)
- ตรวจ CSS: https://jigsaw.w3.org/css-validator/

## 6. เอกสารประกอบการส่งงาน

อย่าลืมกรอกเอกสารสรุปตามฟอร์แมตที่โจทย์กำหนด (Student Info, Website Info, Pages Detail,
Features Checklist, Cloud Deployment) แล้วอัปโหลดขึ้น OneDrive ตามที่อาจารย์กำหนด
