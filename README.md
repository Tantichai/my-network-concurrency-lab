# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: Network Programming
เสนอ: ศิวกุล คุณสุข
จัดทำโดย: ตันติชัย พานทอง รหัสนักศึกษา 6714951005

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2
- [📂 Project](./Project) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 3
---
1.Multithreading
<img width="973" height="817" alt="Screenshot 2026-12-11 115344" src="https://github.com/user-attachments/assets/4b3bb458-7acc-47d4-a128-15a41afc17c6" />
2.Asynchronous
<img width="1410" height="866" alt="Screenshot 2026-12-11 115514" src="https://github.com/user-attachments/assets/d5e8eadc-9e90-4518-84ad-1e089c40635f" />
3.การสร้าง Docker Server และจำลองผู้ใช้งาน (User) ที่คลิกปุ่มแบบสุ่ม
<img width="701" height="786" alt="Screenshot 2026-12-11 115859" src="https://github.com/user-attachments/assets/0e7be512-e1a2-4d04-9a9c-45bbd239b4da" />
## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
