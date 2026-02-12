# AI Resume Screening Application

This is a full-stack application that uses AI to screen and rank resumes based on skills and relevance.

## Project Structure

```
logiclords/
├── backend/          # FastAPI backend server
│   ├── main.py       # Main application file with API endpoints
│   ├── auth.py       # Authentication routes (login/register)
│   ├── database.py   # Database configuration
│   ├── models.py     # Database models and ML functions
│   ├── model.py      # Alternative model file
│   ├── resume_parser.py  # Resume text extraction
│   ├── requirements.txt   # Python dependencies
│   └── run_backend.bat    # Script to run backend
└── frontend/         # HTML/CSS/JavaScript frontend
    ├── index.html    # Home page
    ├── login.html    # Login page
    ├── register.html # Registration page
    ├── upload.html   # Resume upload page
    ├── analysis.html # Analysis status page
    ├── result.html   # Results display page
    ├── dashboard.html # User dashboard
    ├── style.css     # Main styles
    ├── css/          # CSS files
    │   ├── style.css
    │   └── auth.css
    └── js/           # JavaScript files
        ├── app.js    # Main application logic
        └── navigation.js # Navigation functions
```

## Features

✅ **User Authentication**: Register and login with email/password
✅ **Resume Upload**: Upload multiple PDF/DOCX resumes
✅ **AI Ranking**: Automatic skill-based ranking of candidates
✅ **Results Export**: Download results as CSV
✅ **Responsive Design**: Works on desktop and mobile

## Installation

### Backend Setup

1. **Install Python dependencies**:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

2. **Run the backend server**:
   ```bash
   python -m uvicorn main:app --reload
   ```
   
   The backend will run at: `http://127.0.0.1:8000`

   Or use the batch script (Windows):
   ```bash
   run_backend.bat
   ```

### Frontend Setup

No installation needed! The frontend is served by the backend as static files.

Just open your browser and go to: `http://127.0.0.1:8000`

## API Endpoints

### Authentication
- `POST /auth/register` - Register new user
  - Body: `{"username": "...", "email": "...", "password": "..."}`
- `POST /auth/login` - Login user
  - Body: `{"email": "...", "password": "..."}`

### Resume Processing
- `POST /upload-resumes` - Upload and analyze resumes
  - Body: multipart/form-data with files
  - Returns: Ranked resumes with scores
- `GET /download-results` - Download results as CSV

### Health Check
- `GET /api/health` - Check if backend is running

## How to Use

1. **Open the App**:
   - Start the backend: `python -m uvicorn main:app --reload`
   - Open browser: `http://127.0.0.1:8000`

2. **Register/Login**:
   - Click "Register" to create new account
   - Or "Login" if you already have an account

3. **Upload Resumes**:
   - Go to "Upload & Screen Resumes"
   - Select PDF or DOCX files
   - Click "Upload & Analyze"

4. **View Results**:
   - See ranked candidates with scores
   - Read AI summary of top candidate
   - Download results as CSV

## Technologies Used

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - Database ORM
- **SQLite** - Database
- **python-jose** - JWT token handling
- **passlib + bcrypt** - Password hashing
- **pydantic** - Data validation

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling
- **JavaScript (Vanilla)** - Interactivity
- **Fetch API** - API communication
- **LocalStorage** - Client-side data storage

## Environment Variables

Create a `.env` file in the backend folder (optional):
```
DATABASE_URL=sqlite:///./users.db
SECRET_KEY=logiclords-secret
ALGORITHM=HS256
```

## Database

The app uses SQLite. The database file will be created automatically:
- Location: `backend/users.db`

## Troubleshooting

### Backend won't start
- Ensure Python 3.8+ is installed
- Install all requirements: `pip install -r requirements.txt`
- Check port 8000 is available

### Frontend API errors
- Ensure backend is running at `http://127.0.0.1:8000`
- Check browser console for error messages
- Clear localStorage if having issues: `localStorage.clear()`

### Resume upload fails
- Ensure file is PDF or DOCX format
- Check file size is reasonable
- Verify backend logs for extraction errors

## Security Notes

⚠️ **Development Only**: 
- CORS is open to all origins (not for production)
- Secret key is hardcoded (use environment variables in production)
- Passwords are hashed with bcrypt by default

For production:
- Use environment variables for secrets
- Restrict CORS origins
- Use HTTPS
- Implement proper rate limiting
- Add request validation

## Future Improvements

- [ ] Job description matching
- [ ] Advanced ML model for better scoring
- [ ] Team collaboration features
- [ ] Resume parsing improvements
- [ ] Analytics dashboard
- [ ] Email notifications
- [ ] API documentation (Swagger/OpenAPI)

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is provided as-is for educational purposes.
