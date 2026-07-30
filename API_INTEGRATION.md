# NammaQA - API Integration Documentation

## Overview
This project has been fully integrated with the backend REST API running at `http://localhost:8080/api/v1`.

## Architecture

### Services Layer (`src/services/`)
All API calls are organized in service modules:

- **api.js** - Base axios configuration with interceptors
- **categoryService.js** - Question categories management
- **questionService.js** - Question bank operations
- **assessmentService.js** - Test/Assessment configuration
- **candidateService.js** - Candidate (CRM) management
- **sessionService.js** - Test session lifecycle
- **assignmentService.js** - Assign tests to candidates
- **resultService.js** - Test results and evaluation
- **userService.js** - User management

### Pages with API Integration

#### 1. **Categories Page** (`/categories`)
- View all question categories
- Create new categories
- Edit/Update categories
- Delete categories (soft delete)

**API Endpoints Used:**
```javascript
GET /v1/categories              // Get all categories
GET /v1/categories/{id}         // Get category by ID
POST /v1/categories             // Create category
PUT /v1/categories/{id}         // Update category
DELETE /v1/categories/{id}      // Delete category
```

#### 2. **Questions Page** (`/questions`)
- List questions with filters
- Filter by category, type, difficulty
- Search questions
- Pagination support
- Delete questions

**API Endpoints Used:**
```javascript
GET /v1/questions               // Get all with filters
GET /v1/questions/{id}          // Get question by ID
POST /v1/questions              // Create question
PUT /v1/questions/{id}          // Update question
DELETE /v1/questions/{id}       // Delete question
```

**Query Parameters:**
- `search` - Search in question text
- `categoryId` - Filter by category
- `type` - MCQ_SINGLE, MCQ_MULTIPLE, TRUE_FALSE, SHORT_ANSWER, CODING
- `difficulty` - EASY, MEDIUM, HARD
- `page` - Page number (0-indexed)
- `size` - Items per page
- `sortBy` - Sort field
- `direction` - asc/desc

#### 3. **Assessments Page** (`/assessments`)
- List all assessments
- Search assessments
- View assessment details
- Delete assessments

**API Endpoints Used:**
```javascript
GET /v1/assessments             // Get all assessments
GET /v1/assessments/{id}        // Get assessment by ID
POST /v1/assessments            // Create assessment
PUT /v1/assessments/{id}        // Update assessment
DELETE /v1/assessments/{id}     // Delete assessment
```

## Test Flow (Session Management)

### Starting a Test Session
```javascript
import { sessionService, assignmentService } from '../services';

// 1. Get assignment for candidate
const assignment = await assignmentService.getAssignmentById(assignmentId);

// 2. Start session
const sessionData = {
  assignmentId: assignmentId,
  ipAddress: '192.168.1.1',
  browserInfo: navigator.userAgent
};
const session = await sessionService.startSession(sessionData);
```

### Submitting Answers
```javascript
// Submit answers (can be done multiple times during test)
const answersData = {
  sessionId: session.data.id,
  answers: [
    {
      questionId: 1,
      selectedOptionId: 5,  // for MCQ
      textAnswer: null      // for text-based answers
    },
    {
      questionId: 2,
      selectedOptionId: null,
      textAnswer: "My answer text"
    }
  ]
};
await sessionService.submitAnswers(answersData);
```

### Finalizing Test
```javascript
// Submit/Complete the session
await sessionService.submitSession(sessionId);

// Evaluate the session
const evaluateData = {
  sessionId: sessionId,
  evaluatedById: evaluatorUserId,  // optional
  feedback: "Great performance"     // optional
};
const result = await resultService.evaluateSession(evaluateData);
```

## Candidate & Assignment Flow

### Creating a Candidate
```javascript
import { candidateService } from '../services';

const candidateData = {
  fullName: "John Doe",
  email: "john@example.com",
  phone: "+1234567890",
  password: "securePassword123",
  role: "CANDIDATE",
  profilePictureUrl: "https://..."
};
const candidate = await candidateService.createCandidate(candidateData);
```

### Assigning Assessment to Candidate
```javascript
import { assignmentService } from '../services';

const assignmentData = {
  candidateId: candidateId,
  assessmentId: assessmentId,
  dueDate: "2026-06-01T10:00:00",  // ISO format
  remarks: "Complete within 2 hours"
};
const assignment = await assignmentService.createAssignment(assignmentData);
// Returns assignment with unique access token
```

### Updating Assignment Status
```javascript
const statusData = {
  status: "IN_PROGRESS",  // PENDING, IN_PROGRESS, COMPLETED, EXPIRED, CANCELLED
  remarks: "Started the test"
};
await assignmentService.updateAssignmentStatus(assignmentId, statusData);
```

## Results & Evaluation

### Get Results
```javascript
import { resultService } from '../services';

// Get result by session
const result = await resultService.getResultBySession(sessionId);

// Get all results for a candidate
const candidateResults = await resultService.getResultsByCandidate(candidateId, {
  page: 0,
  size: 10
});
```

### Add Feedback to Result
```javascript
await resultService.updateFeedback(resultId, "Excellent performance! Consider improving on algorithms.");
```

## Authentication

The API uses Bearer token authentication. Store the token after login:

```javascript
// After successful login
localStorage.setItem('authToken', token);

// The api.js interceptor automatically adds it to all requests:
// Authorization: Bearer <token>
```

## Error Handling

All services include try-catch error handling. Errors are logged to console and can be displayed in the UI:

```javascript
try {
  const response = await categoryService.getAllCategories();
  if (response.success) {
    setCategories(response.data);
  }
} catch (error) {
  console.error('Error:', error);
  setError('Failed to fetch categories');
}
```

## API Response Format

All API responses follow this structure:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... },
  "errors": {},
  "timestamp": "2026-05-16T10:30:00"
}
```

For paginated responses:
```json
{
  "success": true,
  "data": {
    "content": [...],
    "totalPages": 10,
    "totalElements": 95,
    "size": 10,
    "number": 0,
    "first": true,
    "last": false
  }
}
```

## Environment Configuration

To change the API base URL, edit `src/services/api.js`:

```javascript
const API_BASE_URL = 'http://localhost:8080/api/v1';
// For production:
// const API_BASE_URL = 'https://api.nammaqa.com/api/v1';
```

## Next Steps

1. **Implement Authentication** - Create login/register pages
2. **Update TestPage** - Integrate session APIs for live tests
3. **Add Create/Edit Forms** - Complete CRUD operations for all entities
4. **Add Loading States** - Improve UX with proper loading indicators
5. **Error Boundaries** - Add React error boundaries for better error handling
6. **Add Toast Notifications** - Use MUI Snackbar for user feedback

## Available Scripts

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
```

## Testing the APIs

Before using the frontend, ensure the backend is running:
```bash
# Backend should be running at:
http://localhost:8080

# Check Swagger UI:
http://localhost:8080/api/swagger-ui.html

# Check API docs:
http://localhost:8080/api/v3/api-docs
```

## Support

For backend API issues, refer to the Swagger documentation at:
`http://localhost:8080/api/swagger-ui.html`
