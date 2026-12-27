# EduTech Portal — Updated

## รายการปรับปรุง
1. เปิดเว็บทุกครั้งเป็น Guest; Admin/นักเรียนต้องกรอก PIN ผ่าน Keypad และนำปุ่มลัด PIN ออก
2. JSON Backup/Restore ครบทุกส่วนจาก `getPortalState()` ได้แก่ brand, contexts, apps, users, auditLogs, favorites, publicCategories, announcement และ sidebarAnnouncement
3. บีบอัดรูปโปรไฟล์ก่อนบันทึก และช่องอัปโหลดโลโก้/ภาพพื้นหลัง/ไอคอนใช้ `compressImageFile()` อยู่แล้ว
4. เพิ่มฟอร์มเปลี่ยน PIN Admin ในแท็บ ผู้ใช้ & สิทธิ์
5. หน้าสมัครสมาชิกเลือกหมวดหมู่ได้หลายรายการ; บันทึกเฉพาะรายการที่ติ๊ก และต้องเลือกอย่างน้อย 1 หมวดหมู่
6. Admin แก้สิทธิ์หมวดหมู่รายสมาชิกได้ โดยรายการที่ติ๊กตรงกับหมวดหมู่ที่เห็นจริงทันที; Admin เห็นทุกหมวดหมู่ และ Guest เห็นเฉพาะหมวดหมู่ที่เปิดสิทธิ์ไว้
7. ซิงก์สถานะ checkbox, แถบตัวกรอง, จำนวนหมวดหมู่ และรายการ WebApp ให้ยึดสิทธิ์ชุดเดียวกัน

## Deploy
- วาง `index.html` ไว้ที่ root
- วาง `api/state.js` ในโฟลเดอร์ `api/`
- ใช้ `schema.sql` สร้างตาราง `portal_state`
- เชื่อม Vercel Postgres ให้มี `POSTGRES_URL` แล้ว Deploy ใหม่

## ข้อควรทราบด้านความปลอดภัย
API ในชุดนี้เป็น endpoint อ่าน/เขียน state โดยยังไม่มีการยืนยันตัวตนฝั่งเซิร์ฟเวอร์ และ PIN ยังเป็นส่วนหนึ่งของ state ที่ส่งไปยังเบราว์เซอร์ จึงไม่ใช่ระบบยืนยันตัวตนที่ปลอดภัยสำหรับข้อมูลสำคัญ ควรเพิ่ม server-side authentication, password hashing และ authorization ก่อนใช้งานจริงในวงกว้าง
