# ล่ามพกพา (ไทย ⇄ อังกฤษ / จีน / ญี่ปุ่น)

1. Supabase (ไม่บังคับ ใช้เก็บประวัติ): เปิด SQL Editor แล้วรัน `supabase.sql`
2. GitHub: อัปโหลดไฟล์ทั้งหมดขึ้น repository
3. Render: New > Web Service > เลือก repo
   - Build: `npm install`
   - Start: `npm start`
4. Environment บน Render
   - `ANTHROPIC_API_KEY` (จำเป็น)
   - `APP_PIN` (จำเป็น รหัสที่ผู้ใช้ต้องกรอก ควรตั้งให้ยาว)
   - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (ถ้าเก็บประวัติ ห้ามใส่ในโค้ดหน้าเว็บ)
