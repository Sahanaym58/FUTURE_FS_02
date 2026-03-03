# Lead Management CRM

A full-stack Lead Management CRM web application.

## Tech Stack

- **Frontend**: React.js (functional components + hooks), CSS, Axios, React Router
- **Backend**: Node.js, Express.js, RESTful API
- **Database**: MongoDB (via Mongoose)

## Project Structure

```
backend/
  ├── config/       - MongoDB connection
  ├── controllers/  - Business logic
  ├── middleware/   - Auth, error handling
  ├── models/       - MongoDB schemas
  ├── routes/       - API endpoints
  ├── utils/        - Utilities
  ├── server.js     - Entry point
  └── package.json

frontend/
  ├── public/       - Static files
  ├── src/
  │   ├── components/ - React components
  │   ├── pages/      - Pages (Login, Dashboard, Leads)
  │   ├── App.js      - Main app
  │   ├── api.js      - Axios setup
  │   ├── index.js    - Entry point
  │   └── styles.css  - Global styles
  └── package.json
```

## Setup & Run

### Prerequisites
- Node.js & npm
- MongoDB running locally or remote URI set in `.env`

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm run dev
```

Default admin: `username: admin`, `password: adminpassword`  
(Set via `ADMIN_USER` and `ADMIN_PASS` in `.env`)

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
# Ensure REACT_APP_API_URL points to backend (default: http://localhost:5000/api)
npm start
```

Access at `http://localhost:3000`

## API Routes

**Auth**
- `POST /api/auth/login` - Login, returns JWT token

**Leads** (all protected, require Bearer token)
- `GET /api/leads` - List leads (query: `status`, `sort`)
- `GET /api/leads/stats` - Get stats by status
- `POST /api/leads` - Create lead
- `PUT /api/leads/:id` - Update lead
- `DELETE /api/leads/:id` - Delete lead
- `POST /api/leads/:id/notes` - Add note

## Features

✅ Secure admin login with JWT  
✅ Lead CRUD operations  
✅ Filter by status (new, contacted, converted)  
✅ Sort by date (newest, oldest)  
✅ Add notes to leads  
✅ Real-time stats dashboard  
✅ Responsive UI  
✅ Protected routes  

## Example .env Files

**Backend (.env)**
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/crm_db
JWT_SECRET=your_secret_key_here
ADMIN_USER=admin
ADMIN_PASS=adminpassword
```

**Frontend (.env)**
```
REACT_APP_API_URL=http://localhost:5000/api
```

## Notes

- Passwords are hashed with bcrypt
- JWT tokens expire after 8 hours
- Validation via express-validator
- CORS enabled
- Error handling middleware
