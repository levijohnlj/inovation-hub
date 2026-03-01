# 🚀 Innovation Hub — College Department Website

A **professional animated website** for a College Department Innovation Hub built with React + Vite + Tailwind CSS + Framer Motion.

---

## ✅ Prerequisites

Make sure you have **Node.js v18+** installed.  
Download from: https://nodejs.org

---

## 🛠️ Setup & Run in VSCode

### Step 1 — Open folder in VSCode
```
File → Open Folder → select this folder
```

### Step 2 — Open Terminal in VSCode
```
Terminal → New Terminal  (or Ctrl + `)
```

### Step 3 — Install dependencies
```bash
npm install
```

### Step 4 — Start development server
```bash
npm run dev
```

### Step 5 — Open in browser
Visit: **http://localhost:5173**

---

## 📁 Project Structure

```
innovation-hub/
├── index.html
├── package.json
├── vite.config.ts
├── src/
│   ├── main.tsx              ← Entry point
│   ├── styles/               ← Global CSS
│   └── app/
│       ├── App.tsx           ← Root component
│       └── components/
│           ├── Navbar.tsx
│           ├── HeroSection.tsx
│           ├── AboutSection.tsx
│           ├── HubsSection.tsx     ← ✏️ EDIT YOUR 10 HUBS HERE
│           ├── FeaturesSection.tsx
│           ├── EventsSection.tsx
│           ├── ContactSection.tsx
│           └── Footer.tsx
```

---

## 🎨 Customising Your 10 Hubs

Open `src/app/components/HubsSection.tsx`

Find the `hubs` array at the top and update each hub's:
- `name` — Hub name
- `description` — One-line description  
- `image` — URL to your hub's photo (or local path like `/images/hub1.jpg`)
- `color` — Accent color for that hub card

### Adding local images:
1. Put your images in `public/images/` folder
2. Set `image: "/images/your-hub-photo.jpg"`

---

## 🏗️ Build for Production

```bash
npm run build
```
Output goes to `dist/` folder — ready to deploy!

