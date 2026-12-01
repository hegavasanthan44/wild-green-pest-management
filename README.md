# 🌿 Wild Green Pest Management

A modern, responsive, full-stack pest control business website designed to help customers explore pest management services and submit service booking requests online.

Built with React, Tailwind CSS, Node.js, Express.js and MongoDB.

**Live Website:** https://wildgreenpest.in/

---

## 📌 Project Overview

Wild Green Pest Management is a full-stack web application developed for a real-world pest control business.

The platform provides customers with information about pest control services and a convenient way to submit booking requests. It also includes an administrative interface to manage customer bookings.

The primary goal of this project is to create a user-friendly digital presence for a local business while simplifying its customer enquiry and booking process.

## ✨ Key Features

- **Responsive Design:** User-friendly interface across desktop, tablet and mobile devices.
- **Service Information:** Displays pest control services and business information.
- **Online Booking:** Allows customers to submit service booking requests.
- **Admin Authentication:** Secure administrator login using JWT authentication.
- **Booking Management:** Admin interface for managing customer bookings.
- **Database Integration:** MongoDB for storing application data.
- **REST API:** Backend APIs built using Node.js and Express.js.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | UI styling and responsive design |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| JWT | Authentication |
| Vercel | Frontend deployment |
| Render | Backend deployment |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

The application follows a client-server architecture.

```text
             Customer
                 |
                 v
       React + Tailwind CSS
                 |
                 v
          REST API Requests
                 |
                 v
        Node.js + Express.js
                 |
                 v
              MongoDB
                 |
                 v
         Application Data
```

## 📂 Project Structure

```text
wild-green-pest-management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── package.json
│   └── ...
│
├── README.md
└── .gitignore
```

*Note: Adjust the folder structure above if your actual project uses different names or directories.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/hegavasanthan44/wild-green-pest-management.git
```

### 2. Navigate to the project directory

```bash
cd wild-green-pest-management
```

### 3. Install frontend dependencies

```bash
cd frontend
npm install
```

### 4. Install backend dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 5. Configure environment variables

Create `.env` files using the environment variable names required by your application.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Never commit actual credentials or secret keys to GitHub.

### 6. Run the application

Start the backend using the appropriate script in its `package.json`.

```bash
npm start
```

Start the frontend in its own terminal using the appropriate development script.

```bash
npm run dev
```

## 🚀 Deployment

The original production application uses:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB

The portfolio repository is maintained separately from the original production repository.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building responsive user interfaces using React.
- Developing RESTful APIs using Node.js and Express.js.
- Integrating MongoDB with a full-stack application.
- Implementing JWT-based authentication.
- Connecting frontend and backend services.
- Working with Git and GitHub for version control.
- Deploying full-stack applications.

## 👨‍💻 Developer

**Hega Vasanthan**

B.Tech Artificial Intelligence and Machine Learning

GitHub: [@hegavasanthan44](https://github.com/hegavasanthan44)

---

⭐ If you find this project interesting, feel free to explore the repository!
























# Pest Control Backend

## Setup

1. Install dependencies:
   ```bash
   cd backend/backend
   npm install express mongoose cors dotenv json2csv jsonwebtoken nodemailer
   ```

2. Copy `.env.example` to `.env` and fill in your MongoDB Atlas URI and secrets.

3. Start server:
   ```bash
   node server.js
   ```

## API Endpoints
- `POST /api/bookings` — Create booking
- `GET /api/bookings` — List bookings
- `PUT /api/bookings/:id/complete` — Mark booking completed
- `DELETE /api/bookings/:id` — Delete booking
- `GET /api/bookings/export` — Export bookings to CSV
- `POST /api/admin/login` — Admin login
- `GET /api/admin/bookings` — Admin bookings (JWT required)

## Deployment
- Host on Render.com (free tier)
- Set environment variables in Render dashboard


# Pest Control Website (Chennai)

## Features
- Modern, minimal UI (green/white/gray)
- Fully responsive (mobile/desktop)
- SEO optimized (meta, title, H1)
- WhatsApp chat widget
- Booking form (MongoDB)
- Admin panel (login, manage/export bookings)
- Nodemailer email confirmation (optional)
- Favicon & logo
- SEO footer (address, phone)

## Setup

### Frontend
1. Install dependencies:
   ```bash
   cd frontend
   npm install
   ```
2. Start dev server:
   ```bash
   npm start
   ```
3. Deploy to Vercel (connect repo, follow prompts)

### Backend
1. Install dependencies:
   ```bash
   cd backend/backend
   npm install
   ```
2. Copy `.env.example` to `.env` and fill in MongoDB Atlas URI, JWT secret, email config.
3. Start server:
   ```bash
   node server.js
   ```
4. Deploy to Render (connect repo, set env vars)

### MongoDB
- Use [MongoDB Atlas](https://www.mongodb.com/atlas) for free cloud database
- Paste connection string in `.env`

## Customization
- Update images in `frontend/public/` (ant.jpg, termite.jpg, cockroach.jpg, hero.jpg, logo.svg, favicon.ico)
- Change WhatsApp number in `WhatsAppWidget.js`
- Update address/phone in `Footer.js` and `Contact.js`

## Admin Login
- Username: `admin`
- Password: `***************`

## Booking API
- POST `/api/bookings` (see backend README)

## License
MIT
