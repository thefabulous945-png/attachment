# Quick Start Guide

## 1. Start PostgreSQL Database

If not running, start PostgreSQL:
```bash
# macOS (using Homebrew)
brew services start postgresql

# Windows (if installed via installer)
# PostgreSQL service should auto-start

# Linux
sudo systemctl start postgresql
```

## 2. Initialize Database

From the backend folder:
```bash
npm run setup-db
```

This will create all necessary tables in the `uniattach` database.

## 3. Start Backend Server

```bash
cd backend
npm install  # if not done yet
npm run dev
```

Backend runs on: `http://localhost:5000`

## 4. Start Frontend Server

In a new terminal:
```bash
cd frontend
python -m http.server 8000
# or
http-server -p 8000
```

Frontend runs on: `http://localhost:8000`

## 5. Access the Application

Open browser: `http://localhost:8000`

## Demo Login

Use any of these combinations (or create your own):

### Student
- Email: `student@example.com` or registration number `UoK/CS/2021/001`
- Password: `password123`

### Supervisor
- Email: `supervisor@company.com`
- Password: `password123`

### Lecturer
- Email: `lecturer@university.com`
- Password: `password123`

### Admin
- Email: `admin@university.com`
- Password: `password123`

## Key Features to Test

### As Student
1. Go to "My Attachments" and apply for attachment
2. Submit weekly logbook entries
3. View evaluations
4. Upload final report

### As Supervisor
1. View assigned students
2. Approve/reject logbook entries
3. Submit evaluations with ratings

### As Lecturer
1. Monitor department students
2. Schedule workplace visits
3. Grade completed attachments
4. View analytics

### As Admin
1. Approve/manage all attachments
2. Add new companies
3. View system-wide analytics

## Troubleshooting

**Port 5000 in use?**
```bash
# Find process
lsof -i :5000
# Kill it
kill -9 <PID>
```

**Database error?**
```bash
# Check if running
psql -U postgres -c "SELECT 1"

# Reconnect and recreate
dropdb uniattach
createdb uniattach
npm run setup-db
```

**API calls failing?**
- Make sure backend is running on port 5000
- Check browser console for errors
- Verify token in localStorage

## File Locations

- Backend: `backend/server.js`
- Frontend: `frontend/index.html`
- Database Setup: `backend/setupDatabase.js`
- API Routes: `backend/routes/`
