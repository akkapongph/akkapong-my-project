# ระบบรับสมัคร Soft Skills (สำเนาหน้าเว็บ)

สำเนาไฟล์หน้าเว็บของ https://bsru-softskills1.netlify.app/ ดาวน์โหลดเมื่อ 30 พ.ย. 2569 เก็บไว้เป็นต้นฉบับสำหรับรีวิวและพัฒนาต่อ

- **หน้าเว็บ (frontend):** `index.html` ไฟล์เดียว มี HTML, CSS และ JavaScript ครบ โฮสต์บน Netlify
- **ระบบหลังบ้าน (backend):** Google Apps Script (`window.API_URL` ที่ลงท้ายด้วย `/exec`) หน้าเว็บส่งคำสั่งแบบ `POST {fn, args}` ผ่านตัวเชื่อมที่จำลอง `google.script.run`
- ฟังก์ชันที่เรียกใช้: `getPublicConfig`, `submitApplication` และฟังก์ชันผู้ดูแล `admin*`
- ตัดสคริปต์ HUD และคอมเมนต์ที่ Netlify แทรกเข้ามาตอน deploy ออกแล้ว ส่วนอื่นเหมือนต้นฉบับทุกอย่าง
- **ไม่มี** โค้ดฝั่ง Apps Script (`Code.gs`) ในรีโปนี้

ดูเพิ่มเติม:
- [รีวิวการใช้งานและ accessibility](../docs/softskills-review.md)
- [คู่มือการสมัครสำหรับอาจารย์และนักศึกษา](../docs/softskills-applicant-guide.md)
