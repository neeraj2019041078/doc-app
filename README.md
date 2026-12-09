# 🩺 Doctor Appointment Booking — Node.js + Google Calendar

Backend for a single-doctor appointment booking system, built with **Node.js, Express and MongoDB**, with **Google Calendar integration (OAuth 2.0)** so that every booked appointment is created as a real calendar event.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google_Calendar_API-4285F4?style=flat-square&logo=googlecalendar&logoColor=white)

---

## ✨ Features

- 👤 **User APIs** under `/api/v1/user` (MVC structure: models, controllers, routes)
- 📅 **Google Calendar integration** — OAuth 2.0 sign-in (`/google`, `/google/redirect`) and `POST /schedule_event` to create an appointment event (patient name, email, phone) in the doctor's calendar, timezone `Asia/Kolkata`
- 🗄️ **MongoDB (Mongoose)** models for users and appointments
- 🔒 Password hashing with **bcrypt**
- 🌐 Serves the built React frontend from `/build`

---

## 🏗️ Project Structure

```
doc-app/
├── config/          # MongoDB connection
├── controllers/     # userCtrl.js
├── models/          # userModels.js, appointmentModel.js
├── routes/          # user routes
├── build/           # production frontend build
└── server.js        # Express app, Google OAuth + Calendar endpoints
```

---

## 🚀 Getting Started

```bash
npm install
npm start        # runs server.js on PORT (default 8080)
```

Create a `.env` file (do **not** commit it):

```env
PORT=8080
MONGO_URL=<your MongoDB connection string>
CLIENT_ID=<Google OAuth client id>
CLIENT_SECRET=<Google OAuth client secret>
REDIRECT_URL=http://localhost:8080/google/redirect
API_KEY=<Google API key>
```

---

## 👨‍💻 Author

**Neeraj Verma** — [LinkedIn](https://www.linkedin.com/in/neeraj2000/) · [GitHub](https://github.com/neeraj2019041078)
