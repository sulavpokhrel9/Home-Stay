# 🏠 HOMESTAY - Hostel Management Web App

A full-stack MERN application for hostel discovery, booking, and management.

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express.js, MongoDB, Mongoose
- **Auth:** JWT-based authentication with role-based access control
- **Email:** Nodemailer for OTP-based password reset

## Project Structure

```
Homestay/
├── backend/
│   ├── config/         # Database configuration
│   ├── controllers/    # Route handlers
│   ├── middleware/      # Auth, error handling, file upload
│   ├── models/         # Mongoose schemas (User, Hostel, Booking)
│   ├── routes/         # API route definitions
│   ├── services/       # Email service
│   ├── uploads/        # Uploaded images
│   ├── server.js       # Entry point
│   └── .env            # Environment variables
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/ # Reusable components (Navbar, Footer, etc.)
│   │   ├── context/    # Auth & Toast context providers
│   │   ├── pages/      # Page components
│   │   │   ├── auth/   # Login, Register, ForgotPassword
│   │   │   ├── user/   # Profile, MyBookings, HostelDetail
│   │   │   └── admin/  # Dashboard, ManageHostels, ManageBookings
│   │   ├── services/   # Axios API configuration
│   │   ├── App.jsx     # Root component with routing
│   │   ├── main.jsx    # Entry point
│   │   └── index.css   # Tailwind + custom styles
│   └── index.html
└── README.md
```

## Prerequisites

- **Node.js** v18+ (https://nodejs.org)
- **MongoDB** running locally or a MongoDB Atlas URI

## Setup & Installation

### 1. Install Node.js
Download and install from https://nodejs.org/en/download

### 2. Backend Setup

```bash
cd backend
npm install
```

Edit `.env` with your configuration:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/homestay
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
CLIENT_URL=http://localhost:5173
```

Start the backend:
```bash
npm run dev
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The app will be available at **http://localhost:5173**

## Features

### User Features
- Register & login with JWT authentication
- Browse hostels with search and filters (price, gender, availability, city)
- View detailed hostel pages with image gallery
- Book hostels with date selection and guest count
- View and manage bookings (cancel pending/approved)
- Edit profile (name, email, phone, profile picture)
- Change password
- Forgot password with email OTP

### Admin Features
- Admin dashboard with stats overview
- Add, edit, and delete hostel listings
- Upload multiple hostel images
- Manage amenities
- Accept or reject booking requests
- View all users and bookings

## API Endpoints

### Auth
- `POST /api/auth/register` - Register user
- `POST /api/auth/register-admin` - Register admin
- `POST /api/auth/login` - Login
- `POST /api/auth/forgot-password` - Send OTP
- `POST /api/auth/reset-password` - Reset password
- `GET /api/auth/me` - Get current user

### Users
- `GET /api/users/profile` - Get profile
- `PUT /api/users/profile` - Update profile
- `PUT /api/users/change-password` - Change password
- `GET /api/users` - Get all users (admin)

### Hostels
- `GET /api/hostels` - List hostels (with search/filter)
- `GET /api/hostels/featured` - Featured hostels
- `GET /api/hostels/:id` - Hostel details
- `POST /api/hostels` - Create hostel (admin)
- `PUT /api/hostels/:id` - Update hostel (admin)
- `DELETE /api/hostels/:id` - Delete hostel (admin)

### Bookings
- `POST /api/bookings` - Create booking
- `GET /api/bookings/my` - User's bookings
- `PUT /api/bookings/:id/cancel` - Cancel booking
- `GET /api/bookings` - All bookings (admin)
- `GET /api/bookings/stats` - Booking stats (admin)
- `PUT /api/bookings/:id/status` - Approve/reject (admin)
