# SkillSync-P2P

# SkillSync – Peer-to-Peer Learning Platform

## 📖 Overview

SkillSync is a full-stack peer-to-peer learning platform that connects learners with mentors based on their skills and learning interests. The platform enables users to book one-on-one learning sessions, make secure payments, attend online meetings, and provide feedback after each session.

The system aims to create a collaborative learning environment where knowledge sharing is simple, reliable, and accessible.

---

## 🚀 Features

### 👨‍🎓 User
- User Registration & Login
- JWT Authentication
- Create and Manage Profile
- Add Existing Skills
- Select Skills to Learn
- Search Mentors by Skill
- View Mentor Profiles and Ratings
- Book Learning Sessions
- Online Payment Integration (Razorpay)
- Receive Session Notifications
- Join Google Meet Sessions
- Rate and Review Mentors
- View Booking History

### 👨‍🏫 Mentor
- Mentor Registration & Login
- Add Teaching Skills
- Set Available Time Slots
- Manage Profile
- View Session Requests
- Accept/Reject Bookings
- Conduct Online Sessions
- Track Earnings
- Receive Ratings & Reviews

### 👨‍💼 Admin
- Dashboard
- Manage Users
- Manage Mentors
- Verify Mentor Profiles
- Manage Bookings
- Monitor Payments
- View Reports & Analytics

---

## 🛠 Tech Stack

### Frontend
- React.js
- Tailwind CSS
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Authentication
- JSON Web Token (JWT)
- bcrypt.js

### Payment Gateway
- Razorpay

### Video Conferencing
- Google Meet Integration

### Version Control
- Git
- GitHub

---

## 📂 Project Structure

```
SkillSync/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── Components/
│   │   ├── Pages/
│   │   ├── Context/
│   │   ├── Services/
│   │   ├── Hooks/
│   │   ├── Assets/
│   │   └── App.jsx
│
├── server/
│   ├── Config/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Models/
│   ├── Routes/
│   ├── Utils/
│   ├── Services/
│   └── server.js
│
├── README.md
└── package.json
```

---

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/skillsync.git
```

Navigate to project

```bash
cd skillsync
```

---

### Install Backend

```bash
cd server
npm install
```

### Install Frontend

```bash
cd client
npm install
```

---

## ▶ Running the Project

### Backend

```bash
cd server
npm start
```

or

```bash
npm run dev
```

### Frontend

```bash
cd client
npm start
```

---

## 🔐 Environment Variables

Create a `.env` file inside the server folder.

```env
PORT=5000

MONGO_URI=your_mongodb_connection

JWT_SECRET=your_secret_key

RAZORPAY_KEY_ID=your_key

RAZORPAY_SECRET=your_secret

CLIENT_URL=http://localhost:3000
```

---

## 📚 Database Collections

- Users
- Mentors
- Skills
- Bookings
- Payments
- Reviews
- Notifications

---

## 🔄 Workflow

1. User registers/login.
2. User selects skills to learn.
3. Mentors register and add teaching skills.
4. User searches mentors.
5. User books a session.
6. Payment is completed through Razorpay.
7. Google Meet link is shared.
8. Session is conducted.
9. User rates and reviews mentor.

---

## 🔒 Security Features

- JWT Authentication
- Password Hashing using bcrypt
- Protected Routes
- Input Validation
- Secure Payment Processing
- Role-Based Authorization

---

## 📸 Screenshots

### Home Page

(Add Screenshot)

### Login Page

(Add Screenshot)

### Mentor Dashboard

(Add Screenshot)

### User Dashboard

(Add Screenshot)

### Booking Page

(Add Screenshot)

### Payment Page

(Add Screenshot)

---

## 🎯 Future Enhancements

- AI-Based Mentor Recommendation
- Chat System
- Video Call Integration
- Certificate Generation
- Email Notifications
- Push Notifications
- Calendar Integration
- Session Recording
- Mobile Application
- AI Chatbot

---

## 👨‍💻 Team

**Project Name:** SkillSync

Developed as a Final Year B.Tech Project.

---

## 📜 License

This project is developed for educational purposes.

---

## ⭐ Acknowledgements

- React.js
- Node.js
- Express.js
- MongoDB
- Tailwind CSS
- Razorpay
- Google Meet
- GitHub
