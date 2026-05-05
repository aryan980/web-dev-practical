# MediCare — Healthcare Appointment Management System
### Capstone Project | React | Redux Toolkit | Tailwind CSS

---

## 🏥 Project Overview
A full-featured healthcare appointment management system built with modern React. Allows admins, doctors, and patients to manage appointments, patient records, and doctor profiles with role-based access.

---

## 🛠 Tech Stack
| Area | Technology |
|------|-----------|
| Frontend | React 18 (Vite) |
| State Management | Redux Toolkit |
| Routing | React Router v6 |
| Styling | Tailwind CSS |
| Charts | Recharts |
| HTTP (optional) | Axios |
| Deployment | Vercel / Netlify |

---

## ✅ Features Implemented
- 🔐 **Authentication** — Role-based login (Admin / Doctor / Patient) with protected routes
- 📅 **Appointments CRUD** — Book, edit, delete, update status
- 👥 **Patients CRUD** — Add, edit, delete, view patient cards with details
- ⚕ **Doctors Directory** — Filter by specialty, toggle availability
- 📊 **Dashboard Charts** — Weekly bar chart + Status pie chart (Recharts)
- 🔍 **Search + Filter + Sort** — Debounced search on all pages
- 📄 **Pagination** — Across appointments and patients pages
- 🌙 **Dark Mode Toggle** — Persisted via localStorage
- ⚡ **Lazy Loading** — All pages are code-split with React.lazy
- 🛡 **Error Boundary** — Wraps the main app
- 📱 **Responsive UI** — Works on mobile and desktop

---

## 🚀 Setup Instructions

### 1. Install dependencies
```bash
npm install
```

### 2. Run development server
```bash
npm run dev
```

### 3. Build for production
```bash
npm run build
```

### 4. Deploy to Vercel
```bash
npm install -g vercel
vercel --prod
```

---

## 🔑 Demo Login Credentials
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@medicare.com | admin123 |
| Doctor | doctor@medicare.com | doc123 |
| Patient | patient@medicare.com | pat123 |

---

## 📁 Folder Structure
```
src/
├── components/
│   ├── layout/       # Sidebar, Header, Layout
│   ├── ui/           # Modal, Pagination, SearchInput, StatCard...
│   └── ProtectedRoute.jsx
├── pages/
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── Appointments.jsx
│   ├── Patients.jsx
│   ├── Doctors.jsx
│   └── Profile.jsx
├── store/
│   ├── store.js
│   ├── authSlice.js
│   ├── appointmentsSlice.js
│   ├── patientsSlice.js
│   ├── doctorsSlice.js
│   └── uiSlice.js
├── hooks/
│   └── index.js      # useDebounce, usePagination, useModal, useLocalStorage
├── utils/
│   └── index.js      # formatDate, formatTime, helpers
└── App.jsx
```

---

## 🌐 Public API (Optional Extension)
To integrate a live healthcare API, replace mock data in slices with:
- **Open Disease API**: `https://disease.sh/v3/covid-19/` (stats, charts)
- **Random User API**: `https://randomuser.me/api/` (realistic patient data)

---

## 📄 Submission Checklist
- [x] GitHub repository (this project)
- [ ] Live deployed link (deploy to Vercel)
- [ ] Project report (PDF)
- [ ] Demo video (optional)
- [ ] Viva / presentation

---

*Built as part of the Frontend Engineering Capstone Project*
