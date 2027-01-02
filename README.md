[README.md](https://github.com/user-attachments/files/37105146/README.md)
# StudyBuddy

เว็บแอปช่วยจัดการการบ้าน ตารางเรียน ตารางสอบ และเวลาอ่านหนังสือ สำหรับนักเรียน ม.1–ม.6

## เปิดเว็บไซต์บน GitHub Pages

ไฟล์ `index.html`, `style.css` และ `app.js` อยู่ที่ root ของ repository แล้ว เพื่อให้ URL หลักของ GitHub Pages เปิดเว็บได้โดยตรง

1. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ไปยัง root ของ repository
2. เข้า **Settings → Pages**
3. เลือก **Deploy from a branch**
4. เลือก branch `main` และ folder `/ (root)` แล้วกด Save
5. เปิด URL ของ GitHub Pages

## ฟีเจอร์

- ภาพรวมสถิติการบ้านและงานที่ใกล้ครบกำหนด
- เพิ่ม แก้ไข ลบ และเปลี่ยนสถานะการบ้าน
- ระดับความสำคัญ 3 ระดับ
- ตั้งวันครบกำหนดและเวลาแจ้งเตือนผ่าน Browser Notification
- ตารางเรียนรายสัปดาห์และตารางสอบ
- จัดการรายวิชา
- Pomodoro Timer 25/5/15 นาที
- Responsive รองรับมือถือและคอมพิวเตอร์

## หมายเหตุ

รุ่นนี้เป็น Frontend Prototype ที่เก็บข้อมูลใน Local Storage ข้อมูลจึงอยู่ในเบราว์เซอร์และอุปกรณ์ที่ใช้งานเท่านั้น ยังไม่มีระบบสมาชิกหรือฐานข้อมูลกลาง และการแจ้งเตือนจะทำงานได้เมื่อเว็บเปิดอยู่และเบราว์เซอร์อนุญาตการแจ้งเตือนแล้ว

**อย่านำรหัสผ่านหรือ API token ไปใส่ในไฟล์ JavaScript ฝั่งหน้าเว็บ** หากต้องการเชื่อม Turso ในรุ่นถัดไป จะต้องมี backend เช่น Netlify Functions เพื่อเก็บ token เป็น environment variable ฝั่งเซิร์ฟเวอร์

## โครงสร้างฐานข้อมูลที่แนะนำสำหรับรุ่นถัดไป

- `users`: id, full_name, grade, classroom, email, password_hash
- `subjects`: id, user_id, subject_code, name, teacher, day_of_week, start_time, end_time, room
- `tasks`: id, user_id, subject_id, title, description, due_at, priority, status
- `notifications`: id, user_id, task_id, remind_at, sent_at, status
- `exams`: id, user_id, subject_id, exam_at, room, note

ผู้พัฒนา: นาย อธิบดี คเณศายะ ม.4/8 เลขที่ 4
