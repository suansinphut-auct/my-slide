ฉันใช้ slidev ทำ slides นะ
ฝากนายไป init project ใน 20251009 นะ

------
ฉันต้องการ slides ดังนี้ แบบสวยงามที่สุด เข้ากับเนื้อหาที่ฉันให้
ฉันจะนำเสนอความคืบหน้าของ projects ที่ฉันทำ โดยในสัปดาห์นี้ฉันทำความคืบหน้าได้ดังนี้

1. Security Pending Update
- Helpo 
    - CVE-2025-27515 
- Service.auct.co.th
    - จากเดิม 27 vulnerabilities (8 low, 5 moderate, 10 high, 4 critical)
    - เหลือ 13 vulnerabilities (2 low, 2 moderate, 6 high, 3 critical)
- Plan Next หาทางแก้ไขตัวโปรแกรมจริง

2. SSO & turntiles Process
- ตารางสถานะปัจจุบัน (ลองดูใน /20251001/slides.md)
- Projects ดำเนินการเสร็จแล้ว 
    - ภาพแนวตั้งด้านซ้าย แสดง ภาพหน้า login
    - ภาพด้านขวา แบ่งเป็น 2 ส่วน 
        - ส่วนบน plugins turntiles settings
        - ส่วนล่าง plugins microsoft sso settings
- Service.auct.co.th อยู่ระหว่างดำเนินการ

3. Helpo UAT
- Upgrade to Laravel 10
- แทนที่ 2 abandoned packages ด้วย 2 อันใหม่
- Next Step Helpo 
    ตารางกำหนดการของ helpo (ลองดูใน /20251001/slides.md)

4. AUCT Projects
- AUCT-Content - ภาพการ binding ของ auct-content จาก cloudflare r2 
    - ภาพใหญ่ตรงกลางหน้าจอ ui ของ postman
    - การจัดการไฟล์ต่าง ๆ ของ auct-content เรียบร้อยแล้ว
- AUCTBid 
    - Hyperdrive
    - Revamp API ไปใช้ Hono แทน