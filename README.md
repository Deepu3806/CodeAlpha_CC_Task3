# Cloud-Based Bus Pass System ✅ TASK 3

**Scalable online ticket booking system hosted on Render.com cloud platform.**

## ✨ Features
- ✅ **Prevents ticket loss/theft**: Single-use QR code tickets stored in database
- ✅ **No incorrect pricing**: Server-side price validation (Chennai-Bangalore: ₹500)
- ✅ **High traffic handling**: Cloud auto-scaling (Render.com)
- ✅ **Digital QR validation**: Scan-once tickets via `/validate/{ticket_id}` endpoint

## 🛠 Tech Stack
Backend: Flask + PostgreSQL + JWT Auth
Container: Docker
Cloud: Render.com (Auto-scaling)
Security: Single-use QR codes

## 🚀 Quick Demo
POST /register → {"username": "user", "password": "pass"}

POST /login → Get JWT token

POST /book → {"route": "Chennai-Bangalore"}
↓ Returns: {"ticket_id": 1, "price": 500.0, "qr": "base64_image"}

**Live Demo**: https://bus-pass-system.onrender.com

## 📁 File Structure
├── app.py # Flask API (bookings + QR generation)
├── Dockerfile # Containerizes app
├── requirements.txt # Python dependencies
└── README.md # This file

## 🌐 API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Create user account |
| POST | `/login` | Get JWT token |
| POST | `/book` | Book ticket + generate QR |
| GET  | `/validate/{id}` | Validate/single-use QR |

## ☁️ Cloud Deployment
- **Platform**: Render.com (Free tier, auto-scaling)
- **Scalability**: Auto-provisions servers on high traffic
- **Reliability**: Multi-region, health checks

## 🎓 Built for CC  Internship Task 3
**Student Project** - Cloud Computing Intern, Chennai
**Status**: ✅ Task Complete & Deployed

---
![Cloud Bus Pass System](https://via.placeholder.com/800x400/1e3a8a/ffffff?text=🚍+Cloud+Bus+Pass+System)


GET /validate/1 → {"valid": true} (marks ticket used)

text
