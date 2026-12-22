วิธี Build APK ด้วยมือถือ Android อย่างเดียว

1. สมัคร/เข้าสู่ระบบ GitHub ที่ https://github.com
2. สร้าง repository ใหม่ชื่อ LifeSurvivor และตั้งเป็น Public เพื่อเริ่มต้นได้ง่าย
3. แตกไฟล์ ZIP นี้ด้วยแอปจัดการไฟล์บน Android
4. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดด้านในไปไว้ที่ root ของ repository โดยคงโครงสร้างเดิม รวมโฟลเดอร์ .github ด้วย
   ถ้าเว็บ/แอปซ่อนโฟลเดอร์ที่ขึ้นต้นด้วยจุด ให้สร้างไฟล์ .github/workflows/build-apk.yml ผ่านหน้า Add file > Create new file แล้ววางเนื้อหาจากไฟล์เดียวกันใน ZIP
5. เปิดแท็บ Actions ใน repository แล้วเลือก Build LIFE SURVIVOR APK
6. กด Run workflow แล้วรอจนงานแสดงเครื่องหมายถูกสีเขียว
7. เปิดงานที่สำเร็จ เลื่อนลงไป Artifacts แล้วแตะ LIFE-SURVIVOR-debug-APK เพื่อดาวน์โหลด ZIP
8. แตก ZIP ที่ดาวน์โหลด จะได้ app-debug.apk แตะไฟล์นั้นเพื่อติดตั้ง
9. หาก Android เตือน ให้เปิดอนุญาตติดตั้งแอปจากแหล่งที่มานี้เฉพาะเมื่อมั่นใจว่าไฟล์มาจาก workflow/repository ของเรา

หมายเหตุ:
- GitHub Actions เป็นเครื่อง Build บนคลาวด์ ต้องมีอินเทอร์เน็ตและบัญชี GitHub
- Debug APK ใช้ทดสอบส่วนตัว ไม่ใช่ไฟล์เผยแพร่ Play Store
- เก็บ repository เป็น Private ได้เช่นกัน แต่อาจมีข้อจำกัดโควตา Actions ตามบัญชี
- ต้องอัปโหลดโฟลเดอร์/ไฟล์ภายในโปรเจกต์ ไม่ใช่อัปโหลด ZIP เป็นไฟล์เดียว
