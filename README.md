# 🍏 AION EV Cockpit — Progressive Web App (PWA)

👑 **พัฒนาโดย VRmagician 🇹🇭**  
*(Based on ha-gac-connect by wattferry — MIT License)*

ระบบควบคุมและตรวจสอบสถานะรถยนต์ไฟฟ้า **GAC AION** (รองรับ AION V, AION Y Plus, AION ES, AION UT ฯลฯ) สำหรับผู้ใช้งาน **iPhone (iOS)**, **iPad**, **Android** และ **คอมพิวเตอร์ (PC / Mac)**

---

## 📖 คู่มือการใช้งานและการอัปเดท (PDF Guide)
สำหรับท่านที่ต้องการดูขั้นตอนแบบละเอียดพร้อมภาพประกอบทีละขั้นตอน สามารถเปิดอ่านบนหน้าเว็บหรือดาวน์โหลดคู่มือ PDF ได้ทันที:  
👉 **[📥 คู่มือการติดตั้ง AION Cockpit PWA (PDF)](docs/AION_Cockpit_PWA_Manual.pdf)**  
👉 **[🔄 คู่มือวิธีการอัปเดทเวอร์ชัน (PDF)](docs/Aion_Cockpit_PWA_Update.pdf)** *(สำหรับผู้ที่ติดตั้งแล้ว ต้องการอัปเดทเป็นเวอร์ชันล่าสุด)*

---

## 🚀 ติดตั้งใช้งานบน Cloud ส่วนตัว (1-Click Deploy)
กดปุ่มด้านล่างเพื่อเปิดใช้งานเซิร์ฟเวอร์ส่วนตัวฟรีตลอด 24 ชั่วโมง ผ่านระบบ Cloud (Render.com):

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/VRmagician/aion-cockpit-pwa-releases)

---

### 📋 ขั้นตอนการติดตั้งใช้งานบน iPhone (iOS):
1. **กดปุ่ม `Deploy to Render` ด้านบน**
   * หากยังไม่มีบัญชี Render สามารถกด Sign up ฟรีด้วย Google หรือ GitHub ได้ทันที
2. **กดปุ่ม "Apply" หรือ "Create Web Service"**
   * ระบบ Render จะทำการสร้างเซิร์ฟเวอร์ส่วนตัวของคุณที่ศูนย์ข้อมูลสิงคโปร์ (ใช้เวลาประมาณ 1-2 นาที)
3. **เปิดใช้งานบน iPhone:**
   * เมื่อระบบสร้างเสร็จ คุณจะได้รับ URL เว็บส่วนตัว (เช่น `https://aion-cockpit-xxxx.onrender.com`)
   * นำลิงก์ไปเปิดในเบราว์เซอร์ **Safari** บน iPhone
   * กดปุ่มแชร์ (ไอคอนสี่เหลี่ยมลูกศรชี้ขึ้นที่แถบด้านล่างของ Safari)
   * เลือกเมนู **"เพิ่มไปยังหน้าจอโฮม (Add to Home Screen)"**
4. **เปิดใช้งานแอป:**
   * ไอคอน AION Cockpit จะปรากฏบนหน้าจอโฮมของ iPhone สามารถกดเปิดใช้งานได้เต็มจอเสมือนแอปแท้ทันที!

---

### 🔄 วิธีการอัปเดทเวอร์ชันบน Render (อ่านหน้าเว็บได้ทันที ไม่ต้องโหลด PDF):
สำหรับท่านที่ติดตั้งใช้งานไปแล้ว และในแอปขึ้นปุ่มแจ้งเตือนเวอร์ชันใหม่ สามารถอัปเดทได้ง่ายๆ ตามขั้นตอนนี้ (หรือเปิดดูแบบภาพประกอบได้ที่ [Aion_Cockpit_PWA_Update.pdf](docs/Aion_Cockpit_PWA_Update.pdf)):
1. เปิดหน้าแอป **Aion Cockpit PWA** แล้วกดปุ่ม **Update (ดูวิธีอัปเดต)**
2. ในหน้าต่าง **เกี่ยวกับ** กดปุ่ม **ไปที่ Render Dashboard**
3. เมื่อเข้ามาหน้า **Overview** ของ Render ให้เลื่อนลงไปด้านล่าง
4. ในหัวข้อ Ungrouped Services กดเลือก Service ชื่อ **`aion-cockpit`**
5. กดปุ่ม **`Manual Deploy`**
6. เลือกเมนู **`Deploy latest commit`**
7. รอสักครู่จนสถานะจาก `Building ...` เปลี่ยนเป็นเครื่องหมายถูกสีเขียว
8. เมื่อขึ้นสถานะ **`Deploy succeeded`** เป็นอันเสร็จสิ้นการอัปเดท (กลับไปที่แอปแล้วรีเฟรชหน้าเพื่อใช้งานเวอร์ชันใหม่ได้ทันที)

---

### 📱 สำหรับผู้ใช้งาน Android
หากท่านใช้งานสมาร์ทโฟน Android ขอแนะนำให้ดาวน์โหลดแอปพลิเคชันแบบ APK ได้ที่:  
👉 **[AION Cockpit for Android (APK Releases)](https://github.com/VRmagician/aion-cockpit-releases)**

---

### 🔒 ความปลอดภัยและความเป็นส่วนตัว (Privacy & Security)
* **ระบบความปลอดภัย Owner Gatekeeper:** หน้า Dashboard ได้รับการปกป้องด้วยระบบยืนยันตัวตนเจ้าของรถ หากบุคคลอื่นได้รับลิงก์ URL จะไม่สามารถดูสถานะรถ ข้อมูลแบตเตอรี่ แรงดันลมยาง หรือส่งคำสั่งใดๆ ได้ เว้นแต่จะระบุเบอร์มือถือหรืออีเมลที่ลงทะเบียนไว้กับบัญชีรถได้ถูกต้อง
* **ไม่มีเซิร์ฟเวอร์กลางเก็บข้อมูล:** ทุกคนมีเซิร์ฟเวอร์ส่วนตัวของตัวเอง ข้อมูลการล็อกอินและคำสั่งควบคุมรถจะสื่อสารตรงระหว่างอุปกรณ์ของคุณกับระบบ Cloud ของรถ AION เท่านั้น
* **ไม่มีค่าใช้จ่าย:** สามารถใช้งานบนโควต้า Free Tier ของ Render ได้ฟรีตลอดการใช้งาน

---

<details>
<summary>🔍 Keywords: AION Cockpit PWA, AION EV Cockpit iOS, GAC AION Thailand, VRmagician</summary>

AION Cockpit, AION EV Cockpit, VRmagician, GAC AION Dashboard, AION V, AION Y Plus, AION ES, AION UT, แอปดูสถานะรถยนต์ไฟฟ้า AION, iPhone Safari PWA, Android APK, Render Cloud

</details>
