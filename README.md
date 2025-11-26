# Request Management Application

A full-stack request management application built with Node.js, Express, TypeScript, PostgreSQL, and React.

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL database
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
# Copy the example env file
cp .env.example .env

# Edit .env and fill in your actual values:
# - DATABASE_URL: Your PostgreSQL connection string
# - JWT_SECRET: Generate using: node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

4. Run database migrations:
```bash
npx prisma migrate dev
```

5. Start the development server:
```bash
npm run dev
```

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

## 📁 Project Structure

```
request-management-app/
├── backend/          # Node.js + Express + TypeScript backend
│   ├── src/         # Source code
│   ├── prisma/      # Database schema and migrations
│   └── .env.example # Environment variables template
├── frontend/        # React + TypeScript frontend
│   └── src/        # Source code
└── README.md       # This file
```

## 🔒 Security Notes

- **Never commit `.env` files** - They contain sensitive credentials
- Always use `.env.example` as a template for new environments
- Generate strong JWT secrets using cryptographically secure methods
- Keep your database credentials secure

## ️ Technologies Used

### Backend
- Node.js & Express
- TypeScript
- PostgreSQL with Prisma ORM
- JWT Authentication

### Frontend
- React
- TypeScript
- Vite

## 📝 License

This project is private and not licensed for public use.
