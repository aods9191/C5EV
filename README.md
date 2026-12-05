# OMODA C5 EV Dashboard (With Simulator)

โปรเจกต์ Android (Kotlin + Jetpack Compose) สำหรับทดสอบหน้าจอแดชบอร์ดพร้อมข้อมูลจำลอง (Simulator) และไฟล์ GitHub Actions สำหรับ Build `.apk` อัตโนมัติ

## วิธีสร้างไฟล์ `.apk` ผ่าน GitHub
1. แตกไฟล์ `.zip` นี้
2. นำไฟล์ทั้งหมดอัปโหลดขึ้น GitHub Repository (ตรวจสอบให้แน่ใจว่าโฟลเดอร์ `.github/workflows/build-apk.yml` ถูกอัปโหลดขึ้นไปด้วย)
3. ไปที่แท็บ **Actions** บน GitHub แล้วเลือก **Build Android APK** -> กด **Run workflow**
4. เมื่อ Build เสร็จ ดาวน์โหลดไฟล์ `.apk` ได้จากส่วน **Artifacts** ด้านล่างของหน้ารันงาน
