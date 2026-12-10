
# SIGNIFY AI – API CONTRACT

## Project
AI-powered Indian Sign Language Recognition System.

## Technology Stack
- Mobile: Flutter
- Backend: Python Flask
- Hand Tracking: MediaPipe
- Machine Learning: Scikit-learn
- Database: Firebase Firestore

## API Endpoints

### GET /health
Checks backend availability.

### POST /translate
Receives input and returns a sign prediction.

### GET /history
Returns the authenticated user's translation history.

## ML Model Interface

Function:
predict_sign(landmarks)

Expected response:
- status
- label
- confidence
- model_version

## Development Rules
- Every member works on their assigned branch.
- No direct pushes to main.
- All changes must be reviewed before merging.
- Never upload private credentials.
