# API Quick Reference

## Base URL
```
http://127.0.0.1:8000
```

## Authentication Endpoints

### Register New User
```http
POST /auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secure_password_123"
}

Response 200:
{
  "message": "Registered successfully"
}

Response 400:
{
  "detail": "User already exists"
}
```

### Login User
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secure_password_123"
}

Response 200:
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}

Response 401:
{
  "detail": "Invalid credentials"
}
```

## Resume Processing Endpoints

### Upload and Analyze Resumes
```http
POST /upload-resumes
Content-Type: multipart/form-data
Authorization: Bearer {access_token}

Files: resume1.pdf, resume2.pdf, resume3.docx

Response 200:
{
  "total_resumes": 3,
  "ranked_resumes": [
    {
      "filename": "john_resume.pdf",
      "score": 7,
      "matched_skills": ["python", "fastapi", "sql", "machine learning"]
    },
    ...
  ],
  "top_candidate": {
    "filename": "john_resume.pdf",
    "score": 7,
    "matched_skills": ["python", "fastapi", "sql", "machine learning"],
    "description": "This resume achieved a score of 7..."
  }
}
```

### Download Results as CSV
```http
GET /download-results
Authorization: Bearer {access_token}

Response 200: (CSV File)
Rank,Resume Name,Score,Matched Skills
1,john_resume.pdf,7,"python, fastapi, sql, machine learning"
2,jane_resume.pdf,5,"java, react, javascript"
...
```

## Health Check Endpoint

### Check Backend Status
```http
GET /api/health

Response 200:
{
  "message": "Backend is running successfully!",
  "status": "ok"
}
```

## Frontend JavaScript Examples

### Register User
```javascript
const response = await fetch('http://127.0.0.1:8000/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'john_doe',
    email: 'john@example.com',
    password: 'password123'
  })
});
```

### Login User
```javascript
const response = await fetch('http://127.0.0.1:8000/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'john@example.com',
    password: 'password123'
  })
});

const data = await response.json();
localStorage.setItem('access_token', data.access_token);
localStorage.setItem('token_type', data.token_type);
```

### Upload Resumes
```javascript
const formData = new FormData();
formData.append('files', file1);
formData.append('files', file2);

const response = await fetch('http://127.0.0.1:8000/upload-resumes', {
  method: 'POST',
  body: formData,
  headers: {
    'Authorization': 'Bearer ' + localStorage.getItem('access_token')
  }
});

const results = await response.json();
localStorage.setItem('analysisResult', JSON.stringify(results));
```

### Download Results
```javascript
window.location.href = 'http://127.0.0.1:8000/download-results';
```

## Skill List for Scoring

The system currently recognizes these skills:
- python
- java
- react
- machine learning
- fastapi
- sql
- javascript

Scoring is based on how many of these skills are found in the resume.

## Error Handling

All errors return JSON with detail message:

```javascript
if (!response.ok) {
  const error = await response.json();
  console.error(error.detail);
}
```

### Common Error Codes
- `400` - Bad Request (invalid input)
- `401` - Unauthorized (invalid credentials)
- `404` - Not Found
- `422` - Validation Error
- `500` - Server Error

## Token Management

Tokens are stored in localStorage:
```javascript
// Get token
const token = localStorage.getItem('access_token');

// Clear token (logout)
localStorage.removeItem('access_token');
localStorage.removeItem('token_type');

// Token expires after 2 hours
```

## Debugging Tips

1. **Check network tab** in browser DevTools
2. **See backend logs** in terminal where server runs
3. **Clear localStorage** if experiencing issues: 
   ```javascript
   localStorage.clear()
   ```
4. **Verify backend is running**: `GET http://127.0.0.1:8000/api/health`
5. **Check CORS** - backend has CORS enabled for all origins

## Rate Limiting

Currently no rate limiting is implemented.
For production, consider adding rate limiting middleware.

## CORS Headers

The backend allows:
- All origins (`*`)
- All methods (GET, POST, PUT, DELETE, etc.)
- All headers
- Credentials

## Security Notes

⚠️ This API is for development only!

For production:
1. Change SECRET_KEY to something secure
2. Restrict CORS origins
3. Use HTTPS only
4. Implement rate limiting
5. Add request validation
6. Log security events
7. Use environment variables for secrets
