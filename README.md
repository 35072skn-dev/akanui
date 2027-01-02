# StudyBuddy

เว็บแอปช่วยจัดการการบ้าน ตารางเรียน ตารางสอบ และเวลาอ่านหนังสือ สำหรับนักเรียน ม.1–ม.6

## วิธีเปิดใช้งาน
1. ดาวน์โหลดหรือแตกไฟล์ ZIP นี้
2. เปิด `index.html` ด้วยเว็บเบราว์เซอร์ หรือใช้ VS Code + Live Server
3. ข้อมูลจะถูกบันทึกไว้ใน Local Storage ของเบราว์เซอร์เครื่องนั้น

## อัปโหลดขึ้น GitHub Pages
1. สร้าง Repository ใหม่ใน GitHub
2. อัปโหลดไฟล์ `index.html`, `style.css`, `app.js` และ `README.md` ไปไว้ที่ root ของ repository
3. เข้า **Settings → Pages**
4. ในส่วน Build and deployment เลือก **Deploy from a branch**
5. เลือก branch `main` และ folder `/ (root)` แล้วกด Save
6. รอสักครู่ แล้วเปิด URL ที่ GitHub Pages แสดงให้

## ฟีเจอร์
- ภาพรวมสถิติการบ้านและงานที่ใกล้ครบกำหนด
- เพิ่ม แก้ไข ลบ และเปลี่ยนสถานะการบ้าน
- ระดับความสำคัญ 3 ระดับ
- ตั้งวันครบกำหนดและเวลาแจ้งเตือนผ่าน Browser Notification
- ตารางเรียนรายสัปดาห์และตารางสอบ
- จัดการรายวิชา
- Pomodoro Timer 25/5/15 นาที
- Responsive รองรับมือถือและคอมพิวเตอร์

## หมายเหตุด้านข้อมูลและการแจ้งเตือน
รุ่นนี้เป็น **Frontend Prototype** ที่เก็บข้อมูลใน Local Storage จึงยังไม่มีระบบสมาชิกจริงหรือฐานข้อมูลกลาง ข้อมูลจะอยู่ในเบราว์เซอร์และอุปกรณ์ที่ใช้งานเท่านั้น ไม่ควรเก็บรหัสผ่านจริงใน Local Storage

การแจ้งเตือนทำงานเมื่อเว็บเปิดอยู่และผู้ใช้อนุญาต Browser Notifications แล้ว หากต้องการแจ้งเตือนแม้ปิดเว็บ/ปิดเครื่อง ต้องเพิ่ม Backend, ฐานข้อมูล, Service Worker และระบบ Push Notification เช่น Firebase Cloud Messaging

## โครงสร้างฐานข้อมูลที่แนะนำสำหรับรุ่นถัดไป
- `users`: id, full_name, grade, classroom, email, password_hash
- `subjects`: id, user_id, subject_code, name, teacher, day_of_week, start_time, end_time, room
- `tasks`: id, user_id, subject_id, title, description, due_at, priority, status
- `notifications`: id, user_id, task_id, remind_at, sent_at, status
- `exams`: id, user_id, subject_id, exam_at, room, note

ผู้พัฒนา: นาย อธิบดี คเณศายะ ม.4/8 เลขที่ 4
