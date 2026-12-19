# CloudForge App (Full Package + Auto APK Builder)

รวมไฟล์เวอร์ชันเดิมครบทั้งหมด พร้อมเพิ่ม **`.github/workflows/build.yml`**, `package.json` และ `capacitor.config.json` เพื่อให้ **GitHub Actions คอมไพล์ไฟล์ `.apk` ให้อัตโนมัติ**

## ไฟล์ทั้งหมดในแพ็กนี้
- `index.html`, `styles.css`, `app.js`, `manifest.json`, `sw.js`, `icon.svg` — ตัวแอป CloudForge (Clean Edition: Code, Repositories, Terminals + `⏻ Shutdown`, Pages Public Preview, Unlimited `.yml`/`.yaml` Builder, AI)
- `.github/workflows/build.yml` — **[ใหม่]** สร้างไฟล์ `app-debug.apk` อัตโนมัติผ่าน Capacitor + Gradle บน GitHub Actions
- `.github/workflows/main.yml` — **[เดิม]** Workflow หลักสำหรับกำหนด CPU/RAM/Software/Timeout
- `.github/workflows/pages.yml` — **[เดิม]** Deploy หน้าเว็บขึ้น GitHub Pages อัตโนมัติ
- `docker/docker-compose.yml` — **[เดิม]** รัน ReDroid ค้างไว้ 24 ชม. บนเซิร์ฟเวอร์ตัวเอง
- `package.json`, `capacitor.config.json` — **[ใหม่]** ตั้งค่าโปรเจกต์ Capacitor สำหรับ Build APK

## วิธีโหลดไฟล์ `.apk` จาก GitHub Actions
1. แตกไฟล์ `cloudforge-app-with-apk-builder.zip` แล้วอัปโหลดไฟล์และโฟลเดอร์ทั้งหมดขึ้นที่ชั้นนอกสุดของ Repository บน GitHub (branch `main`)
2. ไปที่แท็บ **Actions** → เลือก **`Build Android APK`** (หากยังไม่เริ่มให้กด **Run workflow**)
3. รอประมาณ 3–5 นาทีจนขึ้นติ๊กถูกสีเขียว ✓
4. กดเข้าไปที่รายการนั้น แล้วเลื่อนลงไปที่ **Artifacts** → ดาวน์โหลด **`cloudforge-app-debug-apk`** แตกไฟล์จะได้ `app-debug.apk` ไปติดตั้งบน Android ได้ทันที
