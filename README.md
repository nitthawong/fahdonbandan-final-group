# Chat AI พร้อม Portfolio ของกลุ่มฟ้าดลบันดาล

โปรเจกต์เว็บแอปพลิเคชัน Portfolio ที่ให้ผู้เยี่ยมชมสามารถพูดคุยกับ AI เพื่อสอบถามเรื่องราว ผลงาน และทักษะของกลุ่มและสมาชิกแต่ละคนได้

## สมาชิกในกลุ่ม
1. ภุพิง (พชรพล กมลเลิศ) - AI Integration & CI/CD Pipeline
2. รัน (นิษฐา วงค์ยะลา) - Backend API
3. แฮม (อาทิตยา รวยทรัพย์) - Frontend Developer & Chat UI

## การติดตั้งและการรันโปรเจกต์
1. Clone repository นี้ลงเครื่อง
2. เข้าไปที่โฟลเดอร์ frontend และ backend เพื่อติดตั้งแพ็กเกจด้วยคำสั่ง `npm install`
3. ตั้งค่าไฟล์ `.env` ตามไฟล์ `.env.example`

 ## 🌐 เว็บไซต์ที่ใช้งานจริง

https://fahdonbandan-final-group-1.onrender.com

> ใช้ Render แพ็กเกจฟรี ถ้าไม่มีคนใช้นานเซิร์ฟเวอร์จะพัก การเข้าครั้งแรกหรือส่งแชตครั้งแรกอาจรอ 30–50 วินาที

## 🧰 เทคโนโลยีที่ใช้

| ส่วน | เทคโนโลยี |
|---|---|
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Database | PostgreSQL (Neon) |
| AI | Groq API |
| CI | GitHub Actions |
| CD / Hosting | Render |

## 👥 สมาชิกและหน้าที่

| ชื่อ | หน้าที่ |
|---|---|
| อาทิตยา รวยทรัพย์ | Frontend |
| นิษฐา วงศ์ยะลา | Backend |
| พชรพล กมลเลิศ | AI & CI/CD |

## ⚙️ ระบบทำงานอย่างไร

```
ผู้ใช้พิมพ์ข้อความ → Frontend → Backend (/api/chat) → Groq API
                                     ↓
                          บันทึกประวัติแชตลง PostgreSQL → ส่งคำตอบกลับ Frontend
```

ข้อมูลของทีมเก็บในไฟล์ JSON แล้วใส่ใน system prompt เพื่อให้ AI ตอบจากข้อมูลนี้เท่านั้น

## 🚀 วิธีรันในเครื่อง

ต้องมี Node.js และ Docker

**1. ฐานข้อมูล**

```bash
docker start fahdon-postgres
```

**2. Backend** (สร้างไฟล์ `.env` ก่อน ดูหัวข้อ Environment Variables)

```bash
cd backend
npm install
node src/index.js
```

**3. Frontend**

```bash
cd frontend
npm install
npm run dev -- --host
```

เปิดที่ http://localhost:5173

## 🔑 Environment Variables

**Backend (`backend/.env`)**

| ตัวแปร | ความหมาย |
|---|---|
| `DATABASE_URL` | ลิงก์เชื่อมต่อ PostgreSQL |
| `GROQ_API_KEY` | API Key ของ Groq |
| `CLIENT_URL` | โดเมนของหน้าเว็บ สำหรับ CORS (ไม่ตั้ง = อนุญาตทั้งหมด) |
| `AI_MODEL` | บังคับชื่อโมเดล (ไม่บังคับ ถ้าไม่ตั้งระบบเลือกให้เอง) |
| `PORT` | พอร์ต (ค่าเริ่มต้น 5000) |

**Frontend**

| ตัวแปร | ความหมาย |
|---|---|
| `VITE_API_URL` | URL ของ Backend เช่น `https://fahdonbandan-final-group.onrender.com` |

> ⚠️ ห้าม commit ไฟล์ `.env` หรือ API Key ขึ้น GitHub

## 📡 API

| Method | Path | หน้าที่ |
|---|---|---|
| POST | `/api/chat` | ส่งข้อความและรับคำตอบจาก AI |
| GET | `/api/chat/history/:sessionId` | ดึงประวัติแชต |
| DELETE | `/api/chat/history/:sessionId` | ลบประวัติแชต |

ป้องกันการยิงถี่: จำกัด 20 ครั้งต่อนาทีต่อ IP

## 🔄 CI/CD

- **CI:** `.github/workflows/ci.yml` (GitHub Actions) ตรวจ lint และ build ของ Frontend และตรวจ Backend ทุกครั้งที่ push หรือเปิด Pull Request เข้า `main`
- **CD:** Render ดึงโค้ดจาก GitHub แล้ว build และ deploy ให้อัตโนมัติ
  - Backend: Web Service
  - Frontend: Static Site (Root Directory `frontend`, Build `npm install && npm run build`, Publish `dist`)
  - ฐานข้อมูล: Neon (ระบบสร้างตาราง `messages` ให้เองตอนเริ่มทำงาน)
