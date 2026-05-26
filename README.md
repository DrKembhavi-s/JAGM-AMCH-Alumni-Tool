# 🎓 JAGM AMCH Alumni Tool

**A cloud-based Alumni Registration and Management System for Jain AGM Ayurvedic Medical College & Hospital, Varur, Karnataka.**

Developed by: **Dr. Aakash Kembhavi**, MD Ayurveda | MS Counselling & Psychotherapy  
Principal, Jain AGM Ayurvedic Medical College & Hospital, Varur  
Director of PG Studies, SJG Ayurvedic Medical College, Koppal  

---

## 🌐 Live Tool

👉 [https://drkembhavi-s.github.io/JAGM-AMCH-Alumni-Tool/](https://drkembhavi-s.github.io/JAGM-AMCH-Alumni-Tool/)

---

## 📋 About This Tool

The JAGM AMCH Alumni Tool is a fully functional, Firebase-powered web application that allows alumni of Jain AGM Ayurvedic Medical College & Hospital to register their details and stay connected with the institution. It provides the college administration with a live dashboard to view, manage, and download alumni records.

This tool is part of the broader **Astanga Wellness Digital Education Initiative** — a suite of web-based tools developed to support Ayurveda education, research, and institutional management.

---

## ✨ Features

### For Alumni (Students)
- Simple, mobile-friendly registration form
- Fields include: Name, Registration Number, Admission Batch, WhatsApp Number, Email, Address, Occupation, Marital Status, PG Enrollment details, and Board Registration Number
- Duplicate registration prevention (by Registration Number)
- Instant confirmation on successful registration
- No login required — just fill and submit

### For Admin (College Administration)
- Secure admin login (password-protected)
- Live dashboard showing all registered alumni
- Real-time data fetched from Firebase Firestore
- Download all alumni as CSV
- Download alumni batch-wise as CSV
- **Printable Alumni Directory** — print all batches or a specific batch as a formatted, professional directory
- Refresh button to load latest registrations

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Database | Google Firebase Firestore |
| Hosting | GitHub Pages |
| Authentication | Password-based admin access |
| Export | CSV download, Browser print API |

---

## 🔒 Security & Data

- Alumni registration data is stored securely in **Google Firebase Firestore**
- Firestore rules are configured so that:
  - Anyone can **submit** a registration
  - Only admin can **read or export** data (via the secured admin panel)
  - No external read/write/delete access is permitted
- Admin credentials are held securely within the application
- No personal data is shared with third parties

---

## 📁 Repository Structure

```
JAGM-AMCH-Alumni-Tool/
│
├── index.html        # Complete single-file application
└── README.md         # This file
```

---

## 🚀 Deployment

This tool is deployed via **GitHub Pages** from the `main` branch. Any update to `index.html` automatically triggers a redeployment within 2–3 minutes.

---

## 👨‍💼 Administration

For admin access to the alumni dashboard, contact:

**Dr. Aakash Kembhavi**  
Principal, Jain AGM Ayurvedic Medical College & Hospital  
Varur, Hubballi-Dharwad District, Karnataka  
Astanga Wellness Pvt. Ltd., Hubli

---

## 🔗 Related Tools & Platforms

- [Ayurveda Unfiltered Voice Platform](https://drkembhavi-s.github.io/Ayurveda-Unfiltered-Voice/) — Reform, research, and advocacy platform
- [Dr. Kembhavi's Blog](https://drkembhavi-s.github.io) — Ayurveda Unfiltered

---

## 📄 License

This tool was developed exclusively for **Jain AGM Ayurvedic Medical College & Hospital, Varur** under the Astanga Wellness Digital Education Initiative. All rights reserved. Not for redistribution or reuse without permission.

---

*Built with care for the Ayurveda community — connecting graduates, honouring roots, building futures.*
