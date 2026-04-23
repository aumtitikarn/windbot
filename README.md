# Windbot — v1 (UI + Gemini Script)

Web app สำหรับสร้างคลิปอัตโนมัติ. รอบนี้เสร็จแค่ส่วน UI + การเรียก Gemini 1.5 Pro เพื่อคืน scene-by-scene JSON — ยังไม่ได้ต่อ Imagen / ElevenLabs / Remotion.

## Stack

- Next.js 14 (App Router) + TypeScript
- Tailwind CSS + shadcn/ui primitives (copy-in, ไม่ต้องรัน shadcn CLI)
- Gemini 1.5 Pro ผ่าน `@google/generative-ai`
- Theme: `#A855F7` (purple) + `#FFFFFF`

## เริ่มใช้งาน

```bash
cd windbot
npm install
npm run dev
```

เปิด http://localhost:3000 แล้ว:

1. คลิก **API Keys** มุมขวาบน → ใส่ Gemini API key (รับได้ที่ https://aistudio.google.com/apikey)
2. เลือกประเภทคลิป (ปักตะกร้า / เล่าเรื่อง / สั้น / ยาว)
3. กรอกหัวข้อหรือชื่อสินค้า
4. กด **Generate Script** → จะได้ JSON scenes พร้อม visualPrompt / narration / durationSec

## โครงสร้าง

```
windbot/
├── app/
│   ├── page.tsx              # หน้าเดียว render <GenerateForm />
│   ├── layout.tsx
│   ├── globals.css           # theme variables (purple)
│   └── api/script/route.ts   # POST Gemini 1.5 Pro → คืน Script JSON
├── components/
│   ├── generate-form.tsx     # ฟอร์มหลัก + state
│   ├── api-key-dialog.tsx    # modal ใส่ keys (localStorage)
│   ├── script-preview.tsx    # แสดงผล scenes
│   └── ui/                   # shadcn primitives
└── lib/
    ├── api-keys.ts           # load/save localStorage
    ├── types.ts              # Script, Scene, ClipType
    └── utils.ts              # cn()
```

## API keys เก็บที่ไหน

อยู่ใน `localStorage` ของ browser. ส่งผ่าน header `x-user-gemini-key` ไป server route แต่ไม่ถูก log หรือ persist ที่ฝั่ง server.

## รอบถัดไป

- Imagen 3 / Veo generation
- ElevenLabs voiceover
- Remotion composition + render
- Nano Banana integration (basket)
# windbot
