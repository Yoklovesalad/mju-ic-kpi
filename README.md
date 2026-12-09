# MJU-IC EdPEx & KPI Data Center
Dashboard ติดตามแผนปฏิบัติการ 7 ด้านและ EdPEx หมวด 7 ปีงบประมาณ 2570

## สถาปัตยกรรม
- GitHub Pages: เว็บสาธารณะสำหรับเปิดดู
- Supabase Auth: เข้าสู่ระบบผู้ดูแล
- Supabase Postgres + Row Level Security: อ่านสาธารณะ แต่เขียนได้เฉพาะ user_id ที่อยู่ใน admin_users
- Supabase Realtime: กระจายการเปลี่ยนแปลงฐานข้อมูลไปยังหน้าที่เปิดอยู่
- LeTCI: Level, Trend, Comparison, Integration ต่อ KPI
- ข้อมูลตั้งต้น: KPI 39 รายการจากระบบต้นแบบที่มีอยู่ใน repository

## ตั้งค่าก่อนเปิดใช้
1. สร้างโปรเจกต์ที่ https://supabase.com/dashboard
2. รันไฟล์ supabase/schema.sql ใน SQL Editor
3. ตั้งค่า Project URL และ anon/publishable key ใน config.js (ห้ามใช้ service_role key)
4. Authentication > Providers > Email: เปิด Email/Password
5. สร้าง user ใน Authentication > Users โดยใช้อีเมล mjuic@kpi.local และกำหนดรหัสผ่านใหม่ที่ปลอดภัย
6. คัดลอก UUID ของ user แล้วรัน: insert into public.admin_users(user_id) values ('UUID-ของ-user');
7. หน้า Login รับ username mjuic@kpi แล้ว map เป็น mjuic@kpi.local เพื่อใช้ Supabase Auth
8. ทดสอบหน้าต่างไม่ระบุตัวตน: ทุกคนอ่านได้ แต่แก้ไขไม่ได้; แอดมินเท่านั้นที่เพิ่ม/แก้ไข/ลบได้

## Deploy
Repository Settings > Pages > Build and deployment > Source: GitHub Actions. Workflow จะ deploy เมื่อ push เข้า main. URL ปรากฏใน Settings > Pages.

## ความปลอดภัย
ไม่ฝังรหัสผ่านใน source code. รหัสผ่านที่เคยส่งในแชตไม่ถูกนำมาใส่ในเว็บ และควรเปลี่ยนก่อนใช้งานจริง. RLS เป็นตัวบังคับสิทธิ์ที่ฐานข้อมูล ไม่ใช่แค่ซ่อนปุ่ม.
GitHub Pages เป็น static hosting; ฐานข้อมูลและ realtime ทำงานผ่าน Supabase.
