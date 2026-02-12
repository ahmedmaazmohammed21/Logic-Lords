# Quick Start Guide - AI Resume Screening

Complete guide to run the fully connected frontend and backend application.

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- A modern web browser (Chrome, Firefox, Safari, Edge)

## Step-by-Step Setup

### 1. Install Dependencies (First Time Only)

Open a terminal/command prompt and navigate to the backend folder:

```bash
cd backend
pip install -r requirements.txt
```

This will install all required packages including:
- FastAPI (web framework)
- SQLAlchemy (database ORM)
- python-jose (JWT authentication)
- passlib + bcrypt (password security)
- And all resume processing libraries

### 2. Start the Backend Server

Run the backend:

**Windows:**
```bash
python -m uvicorn main:app --reload
```

**Mac/Linux:**
```bash
python3 -m uvicorn main:app --reload
```

Or use the batch script (Windows only):
```bash
run_backend_updated.bat
```

Expected output:
```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete
```

### 3. Access the Application

Open your browser and go to:
```
http://127.0.0.1:8000
```

You should see the home page with "AI Powered Resume Screening".

## Using the Application

### First Time Users

1. **Click "Register"** at the top right
2. **Fill in the form:**
   - Username: Your preferred username
   - Email: Your email address
   - Password: A secure password
3. **Click "Register"** button
4. **You'll be redirected to login** - Use your email and password

### Existing Users

1. **Click "Login"** at the top right
2. **Enter your email and password**
3. **Click "Login" button**

### Upload & Screen Resumes

1. **Click "Start Screening"** or **"Upload & Screen Resumes"**
2. **Click "Choose Files"** and select one or more resumes
   - Supported formats: PDF, DOCX
   - You can select multiple files at once
3. **Click "Upload & Analyze"**
4. **Wait for results** (shows loading message)
5. **View ranked candidates** with:
   - Ranking position
   - Filename
   - Score (based on skills found)
   - Matched skills list
   - AI summary of top candidate

### Download Results

1. **After viewing results**, click **"Download Results"**
2. **A CSV file will download** with all candidates and scores
3. **Open in Excel** or any spreadsheet application

### Logout

1. **Click the "Logout" button** (shown on some pages)
2. You'll be redirected to the home page
3. You can login again anytime

## Troubleshooting

### Problem: "Backend is not running" or connection refused

**Solution:**
1. Make sure you started the backend server
2. Check that it's running on `http://127.0.0.1:8000`
3. Look for error messages in the terminal
4. Try port 8001 if 8000 is in use:
   ```bash
   python -m uvicorn main:app --reload --port 8001
   ```

### Problem: "Registration failed - User already exists"

**Solution:**
- Use a different email address (must be unique per user)

### Problem: "Login failed - Invalid credentials"

**Solution:**
1. Check spelling of email address
2. Verify password is correct
3. Make sure you registered first
4. If you forgot the password, delete `users.db` file and restart
   ⚠️ Warning: This will delete all registered users

### Problem: "Failed to process resume"

**Solution:**
1. Ensure file is valid PDF or DOCX
2. File should not be corrupted
3. Try a different file
4. Check backend logs for detailed error

### Problem: "No results displayed"

**Solution:**
1. Ensure resumes have technical content
2. Check that resumes contain recognized skills:
   - python, java, react, machine learning, fastapi, sql, javascript
3. View browser console (F12) for errors
4. Try uploading different resumes

### Problem: Authentication tokens not working

**Solution:**
1. Clear browser localStorage:
   ```javascript
   // In browser console (F12):
   localStorage.clear()
   ```
2. Logout and login again
3. Clear browser cookies
4. Try in incognito/private mode

## File Locations to Know

```
logiclords/
├── backend/
│   ├── main.py              ← Main application
│   ├── auth.py              ← Login/Register logic
│   ├── models.py            ← User model & skill matching
│   ├── database.py          ← Database configuration
│   ├── resume_parser.py     ← PDF/DOCX parsing
│   ├── users.db             ← User database (created automatically)
│   └── requirements.txt     ← Dependencies
└── frontend/
    ├── index.html           ← Home page
    ├── login.html           ← Login page
    ├── register.html        ← Registration page
    ├── upload.html          ← Upload resumes page
    ├── analysis.html        ← Analysis status page
    ├── result.html          ← Results display page
    ├── css/
    │   ├── style.css        ← Main styles
    │   └── auth.css         ← Login/Register styles
    └── js/
        ├── app.js           ← Upload & results logic
        └── navigation.js    ← Navigation functions
```

## API Endpoints (For Reference)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/health` | Check if backend is running |
| POST | `/auth/register` | Create new account |
| POST | `/auth/login` | Login to account |
| POST | `/upload-resumes` | Upload & analyze resumes |
| GET | `/download-results` | Download results as CSV |

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `F12` | Open Developer Tools / Browser Console |
| `Ctrl+Shift+K` (Firefox) / `Ctrl+Shift+J` (Chrome) | Open Console |
| `Ctrl+L` | Focus address bar |

## Tips & Tricks

1. **Bulk Upload**: Select multiple files at once when uploading
2. **Check Scores**: Higher scores = more matched skills found
3. **Update Skills**: Edit `backend/models.py` to add custom skills
4. **Test Data**: Create dummy resumes with specific skills to test
5. **Export Results**: Download CSV to analyze in Excel/Sheets
6. **Multiple Logins**: Same email = same account
7. **Skill Case**: Skill matching is case-insensitive

## Development Tips

### View Backend Logs

All server logs appear in the terminal where you ran the backend.

### View Frontend Errors

Open browser developer tools:
- Windows/Linux: Press `F12`
- Mac: Press `Cmd + Option + I`
- Go to "Console" tab to see any JavaScript errors

### Database Inspection

The SQLite database is at: `backend/users.db`

You can view it with free tools like:
- SQLite Browser (sqlitebrowser.org)
- DBeaver Community Edition
- VS Code SQLite extension

### Test API Endpoints

Use any of these tools:
- **Postman** - Graphical API testing
- **curl** - Command line
- **Browser DevTools Network tab**

Example curl for testing:
```bash
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"pass123"}'
```

## Performance Notes

- First resume upload may take 2-3 seconds
- Large files (>10MB) may take longer
- Multiple file uploads process sequentially
- Results display instantly from localStorage

## Security Notes (Development)

⚠️ **This application is for development ONLY!**

For production deployment:
1. Change the SECRET_KEY in `backend/auth.py`
2. Use environment variables for sensitive data
3. Restrict CORS origins
4. Enable HTTPS
5. Add rate limiting
6. Use a production database (PostgreSQL, MySQL)
7. Implement request validation
8. Add logging and monitoring

## Getting Help

1. **Check error messages** in browser console (F12)
2. **Check backend terminal** for server errors
3. **Review README.md** for more details
4. **Check API_REFERENCE.md** for endpoint details
5. **Check INTEGRATION_SUMMARY.md** for what was changed

## Common Tasks

### Add a New User
1. Open app → Click Register → Fill form → Click Register

### Process Resumes
1. Login → Go to Upload page → Select files → Click Upload & Analyze

### Download Results
1. After upload → View results → Click "Download Results" button

### Change Skills to Match
Edit `backend/models.py` - modify the SKILLS list and redeploy

### Reset All Data
Delete `backend/users.db` and restart the server

## Next Steps

After setup:
1. Create a test account
2. Upload some sample resumes
3. View the results
4. Download the CSV
5. Explore the code
6. Customize skills and scoring
7. Deploy to cloud (in future)

## Support Resources

- FastAPI docs: https://fastapi.tiangolo.com
- SQLAlchemy docs: https://docs.sqlalchemy.org
- JavaScript fetch() API: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- SQLite info: https://www.sqlite.org

---

**You're all set! Start the backend and open http://127.0.0.1:8000 to begin.**
