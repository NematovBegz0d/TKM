# Jondor tuman «Kelajak» markazi

> O'quvchilarni qo'shimcha ta'limga jalb etish, iste'dodni aniqlash va rivojlantirish platformasi.

**PQ-277 | 2025-yil 8-sentabr** asosida tashkil etilgan Jondor tumani «Kelajak» markazi uchun rasmiy veb-platforma.

---

## 🚀 Ishga tushirish

```bash
# Paketlarni o'rnatish (ixtiyoriy — faqat lokal server uchun)
npm install

# Lokal server ishga tushirish
npm run dev       # http://localhost:3000
npm run start     # http://localhost:5000
npm run preview   # http://localhost:8080 (brauzer avtomatik ochiladi)
```

Yoki hech narsa o'rnatmasdan, `index.html` ni brauzerda to'g'ridan-to'g'ri oching.

---

## 📁 Loyiha strukturasi

```
kelajak/
├── index.html              # Entry point
├── styles.css              # Global CSS + design tokens
├── app.jsx                 # Root React komponenti
├── package.json
│
├── data/
│   ├── seed.js             # Barcha statik ma'lumotlar (45 maslahatchi, 138 to'garak, 45 maktab)
│   └── store.js            # Reaktiv store — admin o'zgartirishlari jonli aks etadi
│
├── components/
│   └── ui.jsx              # Umumiy UI: Avatar, Modal, Toast, CountUp, Reveal, Gerb, useStore
│
├── sections/               # Landing page bo'limlari
│   ├── Navbar.jsx          # Sticky navigatsiya + hamburger
│   ├── Hero.jsx            # Hero + animatsiyali hisoblagichlar
│   ├── About.jsx           # Markaz haqida + accordion + pillars
│   ├── StatsBanner.jsx     # Ko'k statistika strip
│   ├── Circles.jsx         # Filterlash mumkin bo'lgan to'garaklar gridi
│   ├── News.jsx            # Yangiliklar + tadbirlar
│   ├── SchoolsMap.jsx      # 45 ta maktab interaktiv grid (hover tooltip)
│   ├── Rating.jsx          # Podium + Top-10 jadval
│   ├── Leadership.jsx      # Rahbariyat cards
│   ├── Consultants.jsx     # Flip-card maslahatchilar gridi + qidiruv
│   ├── Contact.jsx         # Bog'lanish formasi + xarita
│   └── Footer.jsx          # Ko'p ustunli footer
│
├── auth/
│   └── LoginModal.jsx      # Login modal (admin + maslahatchi)
│
├── admin/                  # Admin panel (5 tab)
│   ├── Dashboard.jsx       # KPI kartalar + grafik + maslahatchilar jadvali
│   ├── Reports.jsx         # Hisobotlarni tasdiqlash / rad etish
│   ├── AdminRating.jsx     # Ball tahrirlash + Excel eksport
│   ├── Messaging.jsx       # Xabar yuborish (sayt ichida)
│   ├── Settings.jsx        # CRUD: to'garak, yangilik, maslahatchi, maktab qo'shish
│   └── Panel.jsx           # Yig'ilib/yoyilib turuvchi admin shell (5 tab)
│
├── consultant/             # Maslahatchi paneli
│   ├── Panel.jsx           # Shaxsiy mini-dashboard (ball, to'garaklar, xabarlar)
│   └── ReportModal.jsx     # Haftalik hisobot topshirish formasi
│
└── modals/                 # Ochiq modal oynalar
    ├── CircleDetail.jsx    # To'garak batafsil + yozilish
    ├── NewsArticle.jsx     # To'liq yangilik o'qish
    ├── Profile.jsx         # Maslahatchi profili
    └── EditConsultant.jsx  # Ball, o'quvchilar, telefon tahrirlash
```

---

## 🔐 Demo hisoblar

| Rol | Login | Parol |
|-----|-------|-------|
| 👑 Admin | `admin` | `admin123` |
| 👤 Maslahatchi | `sardor` | `user123` |

---

## 🎨 Dizayn tizimi

| Token | Qiymat |
|-------|--------|
| `--primary` | `#1565C0` (ko'k) |
| `--accent` | `#FF6F00` (oltin) |
| `--success` | `#2E7D32` (yashil) |
| `--bg` | `#F5F7FA` |
| Font | Inter (Google Fonts) |
| Border-radius | 14px (card), 9px (btn) |

---

## ⚙️ Texnologiyalar

- **React 18** — UI
- **Babel Standalone** — JSX transpiler (build-tool siz)
- **Vanilla CSS** — Dizayn tizimi
- **useSyncExternalStore** — Reaktiv global store

> **Eslatma:** Bu loyiha build jarayonisiz (Vite/Webpack) ishlaydi. Ma'lumotlar brauzer xotirasida saqlanadi — sahifa yangilansa demo holatiga qaytadi.

---

## 📊 Imkoniyatlar

### 🌐 Landing Page (ommaviy)
- Animatsiyali hisoblagichlar (count-up)
- 138 ta to'garak filterlash + batafsil modal
- 45 ta maktab interaktiv grid (hover tooltip)
- Reyting podiumi + Top-10 jadval
- Yangiliklar + to'liq maqola o'qish
- Maslahatchilar flip-card gridi + qidiruv
- Bog'lanish formasi

### 👑 Admin Panel
- KPI dashboard + bar grafik
- Hisobotlarni tasdiqlash/rad etish (+20 ball)
- Ball tahrirlash → jonli reyting qayta saralanadi
- Xabar yuborish tizimi
- **To'liq CRUD:** to'garak, yangilik, maslahatchi, maktab qo'shish
- Yangiliklar: qo'shish, tahrirlash, o'chirish → saytda darhol aks etadi

### 👤 Maslahatchi Paneli
- Shaxsiy ball + reyting + to'garaklar
- Haftalik hisobot topshirish (+20 ball)
- Xabarlar bildirishnomasi

---

© 2025–2026 Jondor tuman «Kelajak» markazi · Maktabgacha va maktab ta'limi vazirligi
# TKM
