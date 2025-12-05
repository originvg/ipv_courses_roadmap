# IPV Courses Roadmap

A study website for IPV students built with React and Node.js/Express.

---

## 📁 Project Structure

```
ipv_courses_roadmap/
├── client/                    # React frontend (Vite)
│   ├── public/                # Static assets
│   ├── src/
│   │   ├── assets/            # Images, fonts, etc.
│   │   ├── components/        # Reusable UI components
│   │   ├── pages/             # Page components
│   │   ├── services/          # API service functions
│   │   ├── App.jsx            # Main app component
│   │   └── main.jsx           # Entry point
│   ├── package.json
│   └── vite.config.js
│
├── server/                    # Express backend
│   ├── src/
│   │   ├── config/            # Database & app configuration
│   │   ├── controllers/       # Route handlers (business logic)
│   │   ├── middleware/        # Custom middleware (auth, uploads, etc.)
│   │   ├── models/            # Mongoose schemas
│   │   ├── routes/            # API route definitions
│   │   ├── app.js             # Express app setup
│   │   └── server.js          # Entry point
│   ├── uploads/               # Uploaded files (PDFs, etc.)
│   └── package.json
│
├── .gitignore                 # Git ignore rules
└── README.md                  # This file
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn
- MongoDB Atlas account

### Installation

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd ipv_courses_roadmap
   ```

2. **Install client dependencies**
   ```bash
   cd client
   npm install
   ```

3. **Install server dependencies**
   ```bash
   cd ../server
   npm install
   ```

4. **Set up environment variables**
   
   Create a `.env` file in `/server`:
   ```env
   PORT=5000
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/ipv_courses
   ```

### Running the Application

**Start the client (React):**
```bash
cd client
npm run dev
```
→ Runs on `http://localhost:5173`

**Start the server (Express):**
```bash
cd server
npm run dev
```
→ Runs on `http://localhost:5000`

---

## 📚 Tech Stack

| Layer    | Technology        |
|----------|-------------------|
| Frontend | React + Vite      |
| Backend  | Node.js + Express |
| Database | MongoDB Atlas     |
| Styling  | TailwindCSS       |

---

## 📖 API Endpoints

| Method | Endpoint                     | Description           |
|--------|------------------------------|-----------------------|
| GET    | `/api/courses`               | Get all courses       |
| GET    | `/api/subjects/:courseId`    | Get subjects by course|
| GET    | `/api/tutorials/:subjectId`  | Get tutorials by subject|
| POST   | `/api/upload`                | Upload a PDF file     |

---

## 👤 Author

IPV Student Project
