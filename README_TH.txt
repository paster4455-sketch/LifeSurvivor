LIFE SURVIVOR — Android project

โปรเจกต์นี้ห่อเกม HTML ต้นแบบไว้ใน Android WebView
ต้องใช้ Android Studio และ Android SDK เพื่อ Build เป็น APK

วิธี Build:
1. แตกไฟล์ ZIP บนคอมพิวเตอร์
2. เปิด Android Studio > Open > เลือกโฟลเดอร์ LifeSurvivorAndroid
3. รอ Gradle Sync และติดตั้ง Android SDK Platform 35 หากระบบถาม
4. เลือก Build > Build Bundle(s) / APK(s) > Build APK(s)
5. กด locate เพื่อหาไฟล์ APK ที่สร้างเสร็จ

หมายเหตุ:
- Package: com.lifesurvivor.game
- Version: 1.0
- Minimum Android: 6.0 (API 23)
- เกมเก็บเซฟไว้ใน localStorage ของ WebView บนอุปกรณ์
- ยังไม่ได้ลงนามสำหรับเผยแพร่บน Play Store
