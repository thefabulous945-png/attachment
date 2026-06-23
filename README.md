# UniAttach - University Attachment Tracking System

A comprehensive full-stack web application for managing university attachment and internship placements. Streamlines the process from application, through monitoring, to evaluation.

## Features

### 👩‍🎓 Student Portal
- Register and apply for attachment placements
- Submit weekly logbooks with activities and reflections
- View performance evaluations from supervisors
- Track attachment status and progress
- Upload final reports

### 🏢 Supervisor Portal
- View assigned students
- Approve/reject weekly logbook entries
- Submit performance evaluations
- Provide feedback and recommendations
- Monitor student progress at workplace

### 👨‍🏫 Lecturer Dashboard
- Monitor all students in department
- Schedule workplace visits
- Grade student attachments
- View analytics and statistics
- Generate reports

### ⚙️ Admin Portal
- Manage all attachments and approvals
- Add and manage company partners
- Monitor system-wide analytics
- Generate comprehensive reports
- Manage users and roles

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js + Express.js
- **Database**: PostgreSQL
- **Authentication**: JWT (JSON Web Tokens)

## Project Structure

```
attachment/
├── backend/
│   ├── middleware/
│   │   └── auth.js          # Authentication middleware
│   ├── routes/
│   │   ├── auth.js          # Login/signup routes
│   │   ├── students.js      # Student routes
│   │   ├── supervisors.js   # Supervisor routes
│   │   ├── lecturers.js     # Lecturer routes
│   │   └── admin.js         # Admin routes
│   ├── db.js                # Database connection
│   ├── setupDatabase.js     # Database initialization
│   ├── server.js            # Main server file
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── css/
│   │   └── style.css        # Global styles
│   ├── js/
│   │   ├── auth.js          # Authentication logic
│   │   ├── dashboard.js     # Dashboard utilities
│   │   ├── student.js       # Student functions
│   │   ├── supervisor.js    # Supervisor functions
│   │   ├── lecturer.js      # Lecturer functions
│   │   └── admin.js         # Admin functions
│   ├── pages/
│   │   ├── student-dashboard.html
│   │   ├── supervisor-portal.html
│   │   ├── lecturer-dashboard.html
│   │   └── admin-portal.html
│   ├── index.html           # Login page
│   └── signup.html          # Signup page
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14+)
- PostgreSQL (v12+)
- npm or yarn

### Backend Setup

1. **Navigate to backend folder**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set:
   ```
   PORT=5000
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=uniattach
   DB_USER=postgres
   DB_PASSWORD=your_password
   JWT_SECRET=your_jwt_secret_key
   ```

4. **Create PostgreSQL database**
   ```bash
   createdb uniattach
   ```

5. **Initialize database tables**
   ```bash
   npm run setup-db
   ```

6. **Start the backend server**
   ```bash
   npm run dev
   ```
   Server will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend folder**
   ```bash
   cd frontend
   ```

2. **Start a local web server**
   
   **Using Python 3:**
   ```bash
   python -m http.server 8000
   ```
   
   **Using Node.js (http-server):**
   ```bash
   npm install -g http-server
   http-server -p 8000
   ```

3. **Open in browser**
   ```
   http://localhost:8000
   ```

## Database Schema

### Users Table
- id, email, reg_no, password, name, role, course, department, phone, is_active

### Companies Table
- id, name, location, contact_person, contact_phone, contact_email, industry

### Attachments Table
- id, student_id, company_id, supervisor_id, start_date, end_date, status, approved_by, approved_date

### Logbooks Table
- id, attachment_id, week_number, activities, skills_learned, challenges, mood_rating, status, comments

### Evaluations Table
- id, attachment_id, evaluator_id, score, professionalism, technical_skills, communication, punctuality, teamwork, comments

### Reports Table
- id, attachment_id, file_path, submission_date, status, grade, feedback, graded_by, graded_date

### Visits Table
- id, attachment_id, lecturer_id, visit_date, observations, student_progress, supervisor_feedback

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/signup` - User registration

### Students
- `GET /api/students/dashboard` - Get student dashboard data
- `POST /api/students/apply-attachment` - Apply for attachment
- `POST /api/students/submit-logbook` - Submit logbook entry
- `GET /api/students/logbooks/:attachment_id` - Get logbook entries

### Supervisors
- `GET /api/supervisors/students` - Get assigned students
- `PUT /api/supervisors/logbook/:logbook_id/approve` - Approve logbook
- `POST /api/supervisors/submit-evaluation` - Submit evaluation

### Lecturers
- `GET /api/lecturers/students` - Get department students
- `POST /api/lecturers/schedule-visit` - Schedule workplace visit
- `POST /api/lecturers/grade-student` - Grade student
- `GET /api/lecturers/analytics` - Get analytics

### Admin
- `GET /api/admin/attachments` - Get all attachments
- `PUT /api/admin/attachments/:attachment_id/approve` - Approve attachment
- `GET /api/admin/companies` - Get companies
- `POST /api/admin/companies` - Add company
- `GET /api/admin/analytics` - Get system analytics

## Usage

### For Students
1. Register with registration number (e.g., UoK/CS/2021/001)
2. Apply for attachment at company
3. Submit weekly logbooks
4. View evaluations from supervisors
5. Upload final report

### For Company Supervisors
1. View assigned students
2. Approve/reject weekly logbook entries
3. Submit performance evaluations
4. Provide feedback

### For Lecturers
1. Monitor students from your department
2. Schedule workplace visits
3. Grade completed attachments
4. View analytics

### For Admins
1. Approve/manage all attachments
2. Manage company partnerships
3. View system-wide reports
4. Monitor overall placement statistics

## Test Credentials

The demo supports quick testing with any credentials. After entering them, the system will create demo data.

## Advanced Features (Future Enhancements)

- GPS verification for workplace visits
- QR code-based attendance tracking
- Email notifications
- AI-powered logbook analysis
- Mobile app (React Native)
- SMS notifications
- Attachment opportunity recommendations
- Document storage (AWS S3)
- Video interviews
- Real-time notifications with WebSockets

## Security Features

- JWT-based authentication
- Password hashing with bcryptjs
- Role-based access control
- SQL injection protection
- CORS enabled

## Deployment

### Backend (Heroku Example)
```bash
heroku create your-app-name
git push heroku main
```

### Frontend (Netlify/Vercel)
Deploy the frontend folder directly

## Troubleshooting

### Database Connection Error
- Ensure PostgreSQL is running
- Check connection credentials in `.env`
- Verify database exists

### CORS Error
- Check backend server is running
- Verify API_URL in frontend JavaScript files

### Port Already in Use
```bash
# Change PORT in .env or kill process
lsof -ti:5000 | xargs kill -9  # macOS/Linux
netstat -ano | findstr :5000   # Windows
```

## Contributing

1. Create a feature branch
2. Commit changes
3. Push to branch
4. Create pull request

## License

MIT License

## Author

Built for University of Kabianga

## Support

For issues, please create an issue in the repository or contact the development team.

---

**Note**: This is an educational project demonstrating best practices in full-stack web development, authentication, database design, and real-world business workflows.
