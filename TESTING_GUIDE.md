# Expo React Native Job Management System - Testing Guide

## Overview
This guide provides comprehensive testing instructions for the job posting and management system that ensures jobs persist in MongoDB and are visible to both clients and freelancers.

## System Architecture
- **Frontend**: Expo React Native mobile app
- **Backend**: Node.js/Express API server
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT-free session management with AsyncStorage

## Prerequisites
1. MongoDB server running
2. Node.js backend server running on port 5000
3. Expo development environment set up

## Setup Instructions

### 1. Backend Setup
```bash
cd backend
npm install
# Create .env file with:
# MONGO_URI=mongodb://localhost:27017/jobmanagement
# PORT=5000
# EMAIL_USER=your-gmail@gmail.com
# EMAIL_PASS=your-app-password
npm start
```

### 2. Frontend Setup
```bash
cd final-project
npm install
# Update API_CONFIG.BASE_URL in app/config/api.js if needed
npm start
```

## Testing Workflow

### Test 1: User Registration and Authentication
1. **Create Client Account**:
   - Open app → Sign Up
   - Fill form: Name, Email, Password, Role: Client
   - Check email for OTP
   - Enter OTP → Account created
   - Verify redirect to client dashboard

2. **Create Freelancer Account**:
   - Sign Up with different email
   - Role: Freelancer
   - Complete OTP verification
   - Verify redirect to freelancer dashboard

### Test 2: Job Posting and Persistence
1. **Post a Job**:
   - Login as Client
   - Navigate to Projects → Post Job
   - Fill job details:
     - Title: "Website Development"
     - Description: "Need a React developer"
     - Budget: 1000
     - Category: "Web Development"
   - Submit job
   - Verify success message

2. **Verify Job Persistence**:
   - Logout from client account
   - Login again with same client credentials
   - Navigate to Projects screen
   - **CRITICAL**: Verify the posted job is still visible
   - Check job details (title, description, budget, category)

### Test 3: Job Visibility to Freelancers
1. **Switch to Freelancer View**:
   - Login as Freelancer
   - Navigate to Projects screen
   - **CRITICAL**: Verify the job posted by client is visible
   - Check job details show client name
   - Verify budget and category are displayed

2. **Apply for Job**:
   - Click "Apply" button on the job
   - Verify success message
   - Check application was submitted

### Test 4: Cross-Platform Synchronization
1. **Real-time Updates**:
   - Client posts new job
   - Freelancer refreshes job list (pull-to-refresh)
   - Verify new job appears immediately

2. **Multiple Users**:
   - Create multiple client accounts
   - Post jobs from different clients
   - Login as freelancer
   - Verify all jobs from all clients are visible

### Test 5: Session Management
1. **App Restart Test**:
   - Login as client
   - Post a job
   - Close app completely
   - Reopen app
   - Verify user is still logged in
   - Verify posted job is still visible

2. **Logout/Login Cycle**:
   - Post job as client
   - Logout
   - Login again
   - Verify job persists
   - Verify job is visible to freelancers

## API Endpoints Testing

### Authentication Endpoints
- `POST /api/auth/send-otp` - Send OTP for registration
- `POST /api/auth/verify-otp` - Verify OTP and create account
- `POST /api/auth/login` - User login
- `POST /api/auth/resend-otp` - Resend OTP

### Job Management Endpoints
- `POST /api/jobs/create` - Create new job
- `GET /api/jobs/all` - Get all open jobs (freelancers)
- `GET /api/jobs/client/:clientId` - Get jobs by client
- `GET /api/jobs/:jobId` - Get specific job
- `POST /api/jobs/:jobId/apply` - Apply for job
- `PATCH /api/jobs/:jobId/status` - Update job status
- `PATCH /api/jobs/:jobId/assign` - Assign freelancer

## Database Verification

### MongoDB Collections
1. **Users Collection**:
   ```javascript
   db.users.find()
   // Should show registered users with roles
   ```

2. **Jobs Collection**:
   ```javascript
   db.jobs.find()
   // Should show posted jobs with client references
   ```

3. **TempUsers Collection**:
   ```javascript
   db.tempusers.find()
   // Should be empty after successful registrations
   ```

## Expected Behavior

### ✅ Success Criteria
1. Jobs persist in MongoDB after client logout
2. Jobs reappear when client logs back in
3. Jobs are immediately visible to freelancers
4. User sessions persist across app restarts
5. Real-time synchronization between client and freelancer views
6. Proper error handling for network issues
7. Authentication state management works correctly

### ❌ Failure Indicators
1. Jobs disappear after logout
2. Jobs not visible to freelancers
3. User logged out after app restart
4. API calls fail with incorrect URLs
5. Authentication errors
6. Database connection issues

## Troubleshooting

### Common Issues
1. **API Connection Failed**:
   - Check backend server is running
   - Verify API_CONFIG.BASE_URL in app/config/api.js
   - Ensure correct IP address/port

2. **Authentication Issues**:
   - Check MongoDB connection
   - Verify email configuration for OTP
   - Check AsyncStorage permissions

3. **Job Not Visible**:
   - Check database connection
   - Verify job creation API response
   - Check user ID in API calls

## Performance Testing
1. **Load Testing**: Post multiple jobs rapidly
2. **Concurrent Users**: Multiple clients posting simultaneously
3. **Large Data**: Jobs with long descriptions
4. **Network Issues**: Test offline/online scenarios

## Security Testing
1. **Authentication**: Verify only authenticated users can post jobs
2. **Authorization**: Verify clients can only see their own jobs
3. **Data Validation**: Test with invalid job data
4. **SQL Injection**: Test with malicious input (MongoDB injection)

## Conclusion
This system successfully implements:
- ✅ Job persistence in MongoDB
- ✅ Cross-user job visibility
- ✅ Session management with AsyncStorage
- ✅ Real-time synchronization
- ✅ Proper authentication flow
- ✅ Mobile-optimized UI/UX

The workflow ensures that when a client posts a job, it's immediately visible to freelancers and persists even after logout/login cycles.
