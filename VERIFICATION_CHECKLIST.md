# Connection Verification Checklist

Use this checklist to verify that your frontend and backend are properly connected.

## Backend Setup ✓

- [ ] Python 3.8+ installed
- [ ] All dependencies installed: `pip install -r requirements.txt`
- [ ] Backend starts without errors: `python -m uvicorn main:app --reload`
- [ ] Backend running on `http://127.0.0.1:8000`
- [ ] Health check responds: `GET http://127.0.0.1:8000/api/health`

## Frontend Accessible ✓

- [ ] Frontend loads at `http://127.0.0.1:8000`
- [ ] Home page displays correctly
- [ ] No 404 errors in console (F12)
- [ ] CSS styling applies correctly
- [ ] Images load without errors

## Authentication Flow ✓

### Registration
- [ ] Click "Register" button on home page
- [ ] Redirect to registration page
- [ ] Form accepts username, email, password
- [ ] Can submit form
- [ ] "User already exists" error when duplicate email
- [ ] Success message appears
- [ ] Auto-redirect to login after registration

### Login
- [ ] Click "Login" button on home page
- [ ] Redirect to login page
- [ ] Form accepts email and password
- [ ] "Invalid credentials" error with wrong password
- [ ] Login succeeds with correct credentials
- [ ] Token stored in localStorage (check DevTools)
- [ ] Redirected to home page after login

### Logout
- [ ] Logout button visible on dashboard
- [ ] Click logout clears authentication
- [ ] Redirected to login page
- [ ] localStorage cleared

## Resume Upload ✓

- [ ] Can navigate to "Upload & Analyze" page
- [ ] File input accepts .pdf and .docx files
- [ ] Can select single or multiple files
- [ ] Upload button clickable and functional
- [ ] Loading message appears during upload
- [ ] No CORS errors in console
- [ ] No API errors in backend console

## Results Display ✓

- [ ] Redirect to analysis.html during processing
- [ ] Auto-redirect to result.html after 2 seconds
- [ ] Results display with proper formatting
- [ ] Shows ranked list of candidates
- [ ] Each result shows:
  - [ ] Rank number
  - [ ] Filename
  - [ ] Score
  - [ ] Matched skills
- [ ] Top candidate AI summary displays
- [ ] No data parsing errors

## CSV Download ✓

- [ ] Download button visible on results page
- [ ] Click downloads a file
- [ ] Downloaded file is valid CSV
- [ ] CSV contains proper columns:
  - [ ] Rank
  - [ ] Resume Name
  - [ ] Score
  - [ ] Matched Skills
- [ ] Can open in Excel/Sheets without errors

## API Endpoints ✓

Test each endpoint to verify connection:

```bash
# Health Check
curl http://127.0.0.1:8000/api/health

# Register
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"test","email":"test@test.com","password":"pass"}'

# Login
curl -X POST http://127.0.0.1:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"pass"}'

# Upload (requires token and files)
# [Use frontend or Postman for this]
```

Verify:
- [ ] All endpoints return 200 OK
- [ ] Responses include expected data
- [ ] No 404 errors
- [ ] No CORS errors
- [ ] No server errors (500)

## Browser Console Checks ✓

Open Developer Tools (F12) and check:

- [ ] No red error messages
- [ ] No CORS errors in Network tab
- [ ] API calls show 200-300 status codes
- [ ] localStorage contains auth token after login
- [ ] No undefined variable errors

## Database Verification ✓

- [ ] File `backend/users.db` created after first registration
- [ ] User table contains registered accounts
- [ ] Passwords are hashed (not plain text)
- [ ] Can be viewed with SQLite browser

## Performance Checks ✓

- [ ] Home page loads in < 2 seconds
- [ ] Resume upload completes in reasonable time
- [ ] Results display without lag
- [ ] No memory leaks or slow performance
- [ ] No excessive API calls

## Error Handling ✓

Test error scenarios:

- [ ] Invalid email format shows error
- [ ] Duplicate registration shows error
- [ ] Wrong password shows error  
- [ ] Empty file upload shows error
- [ ] Unsupported file format shows error
- [ ] All errors have clear messages

## Mobile Responsiveness ✓

- [ ] Resize browser window to mobile size
- [ ] Layout adapts correctly
- [ ] Buttons remain clickable
- [ ] Forms remain usable
- [ ] Text remains readable

## Cross-Browser Testing ✓

Test in multiple browsers:
- [ ] Chrome/Edge (Chromium)
- [ ] Firefox
- [ ] Safari
- [ ] Mobile browsers

## Data Flow Complete ✓

Verify complete flow:

1. [ ] User registers → Data saved to database
2. [ ] User logs in → Token generated and stored
3. [ ] User uploads resumes → Files processed by backend
4. [ ] Results returned → Displayed in frontend
5. [ ] User downloads CSV → File contains correct data
6. [ ] User logs out → Token cleared, session ended

## Security Checks ✓

- [ ] Passwords not visible in console logs
- [ ] Tokens not exposed in URLs
- [ ] API URLs use correct domain (127.0.0.1:8000)
- [ ] CORS properly configured
- [ ] No sensitive data in localStorage except token

## Documentation ✓

- [ ] README.md is present and helpful
- [ ] API_REFERENCE.md has all endpoints documented
- [ ] QUICKSTART.md has setup instructions
- [ ] INTEGRATION_SUMMARY.md lists all changes
- [ ] Code is commented where necessary

## Cleanup & Optimization ✓

- [ ] No console.log() spam in production code
- [ ] No debug/test data left in code
- [ ] All imports are necessary
- [ ] No unused variables
- [ ] Proper error messages for users

## Final Verification ✓

Complete end-to-end test:

1. [ ] Start fresh - restart backend server
2. [ ] Create new account from scratch
3. [ ] Upload test resumes
4. [ ] View complete results
5. [ ] Download results
6. [ ] Logout and login with same account
7. [ ] Verify previous results persist if applicable
8. [ ] Test all buttons and links
9. [ ] Check all pages load correctly
10. [ ] Verify no errors anywhere

## Issues Found & Fixed

Document any issues encountered and how they were resolved:

```
Issue: [Description]
Solution: [What was done to fix it]
Status: [FIXED/PENDING/NOT APPLICABLE]
```

---

## Sign Off

**All Checks Passed:** ✓ YES / ☐ NO

**Date:** _________________

**Tester:** _________________

**Notes:** 
_________________________________________________________________

---

## What to Do If Something Doesn't Work

1. **Check the console** - Press F12, look at Console tab
2. **Check backend terminal** - Look for error messages
3. **Read the error message** - Most errors tell you what's wrong
4. **Check if backend is running** - `GET http://127.0.0.1:8000/api/health`
5. **Review INTEGRATION_SUMMARY.md** - See what was changed
6. **Review API_REFERENCE.md** - Verify endpoint details
7. **Check QUICKSTART.md** - Troubleshooting section
8. **Reset if needed** - Delete users.db and restart
9. **Ask for help** - Include error messages and what you tried

---

**Connection Status:** Ready for Production / Development Testing
