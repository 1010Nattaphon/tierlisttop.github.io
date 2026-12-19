# IN THE TOP LANE — Wild Rift Champion Tier List

เว็บไซต์จัดอันดับแชมเปี้ยน Wild Rift แบบ Static รันบน GitHub Pages

## โครงสร้างไฟล์
- `index.html` — หน้าเว็บหลัก
- `champions/` — รูปแชมเปี้ยน (.webp) ชื่อไฟล์คือชื่อแชมเปี้ยนที่แสดงบนหน้าเว็บ
- `.nojekyll` — ปิดการประมวลผลของ Jekyll เพื่อให้ไฟล์ทั้งหมดถูกเสิร์ฟตามที่เป็น

## เพิ่มแชมเปี้ยนใหม่
วางไฟล์ `.webp` ลงในโฟลเดอร์ `champions/` แล้วแก้รายการ `CHAMPIONS` ใน `index.html` ให้มีชื่อเดียวกับชื่อไฟล์ (ไม่รวมนามสกุล)

## วิธีเปิดผ่าน GitHub Pages
1. สร้าง repository ใหม่ที่ https://github.com/new ตั้งชื่อเช่น `in-the-top-lane` และเลือก **Public**
2. กด **Add file > Upload files** แล้วลากทั้งไฟล์ `index.html`, โฟลเดอร์ `champions/` และ `.nojekyll` ขึ้นไป
3. กด **Commit changes**
4. ไปที่ **Settings > Pages**
5. ที่ **Build and deployment** เลือก **Deploy from a branch**
6. เลือก Branch: `main` และ Folder: `/(root)` แล้วกด **Save**
7. รอสักครู่ แล้วเปิด `https://<ชื่อผู้ใช้>.github.io/in-the-top-lane/`

## หมายเหตุ
- ผู้ใช้ไม่ต้องอัปโหลดรูปใด ๆ รูปทั้งหมดโหลดจากรีโพโดยตรง
- การจัดอันดับ (Tier) จะบันทึกใน localStorage ของเบราว์เซอร์แต่ละเครื่อง กดปุ่ม "บันทึก" เพื่อเก็บไว้
- การแชร์ Tier List ร่วมกันระหว่างผู้ใช้ต้องใช้ฐานข้อมูลและ Backend เพิ่มเติม
