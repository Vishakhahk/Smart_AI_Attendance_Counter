# 📸 Smart Class Attendance — AI Headcount

A lightweight, browser-based attendance tracking app for classrooms.
Snap a photo of your class and let AI count the students automatically — no app install, no server, no login required.

---

## 🚀 Live Demo

> Open `index.html` directly in any modern browser — it just works.

---

## ✨ Features

- 📷 **Camera support** — works with front and back camera on mobile & desktop
- 🤖 **AI-powered detection** — automatically detects and counts people in the photo
- 🟩 **Visual bounding boxes** — highlights each detected student with confidence score
- ✏️ **Manual override** — edit the count if AI misses anyone
- 📅 **Attendance history** — saves one record per day, viewable in-app
- 📴 **Fully offline** — no internet needed after first load (AI model cached by browser)
- 📱 **Mobile-friendly** — optimized for phone use in the classroom

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML + Tailwind CSS | UI & responsive layout |
| Vanilla JavaScript | App logic |
| TensorFlow.js | In-browser ML runtime |
| COCO-SSD (MobileNetV2) | Person detection model |
| localStorage | Attendance record persistence |

---

## 📖 How to Use

1. Open `index.html` in your browser
2. Wait for **"AI Ready ✅"** status in the top-right
3. Click **Back Camera** (recommended) or **Front Camera**
4. Point camera at your class and click **📸 CAPTURE**
5. Click **🔍 ANALYZE & COUNT STUDENTS**
6. Adjust the count manually if needed
7. Click **✅ SAVE ATTENDANCE FOR TODAY**


## 📁 Project Structure
```
smart-attendance/
└── index.html       # Entire app — single file, no dependencies to install
```
## ⚠️ Limitations

- Detection accuracy depends on lighting, angle, and student visibility
- Partially hidden students may be missed by the AI
- Data is stored in `localStorage` — clearing browser cache will erase history
- No export, login, or multi-device sync (yet)

## 🔮 Planned Improvements

- [ ] CSV / Excel export for records
- [ ] File/image upload option
- [ ] Adjustable AI confidence threshold
- [ ] Subject or class name tagging
- [ ] Attendance percentage stats over time


[MIT](LICENSE)
