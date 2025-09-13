# StudyBuddy Backend

StudyBuddy is an interactive web platform that empowers users to create, share, and practice with custom quiz sets. This repository contains the backend source code, built with NestJS and PostgreSQL, and integrates Google Gemini AI for intelligent answer evaluation.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [License](#license)

---

## Features

- **Quiz Set Creation & Management**
  - Create personalized quiz sets with short-answer questions
  - Update and delete quiz sets (creator permissions)
  - Set quiz sets as private or share them publicly
  - Track quiz attempt counts and history

- **AI-Powered Answer Evaluation**
  - Integrates Google Gemini AI for intelligent answer assessment
  - Evaluates student answers against correct answers with flexibility
  - Returns boolean correctness and Korean explanations
  - Fallback to AI integration available

- **User Authentication & Security**
  - Secure JWT-based authentication with access and refresh tokens
  - Access tokens expire in 1 hour, refresh tokens in 7 days
  - Username and email uniqueness validation
  - Password hashing with bcrypt

- **Quiz Sharing & Collaboration**
  - Share quiz sets with specific users
  - Track shared quiz sets and access permissions
  - Remove sharing permissions when needed

- **Search & Discovery**
  - Search quiz sets by various criteria
  - Filter public quiz sets by university and department
  - Track recently attempted quiz sets

- **Multi-tenancy Support**
  - University and department-based organization
  - Filtered content delivery based on institution

---

## Tech Stack

### Core Technologies
- **Backend Framework:** [NestJS](https://nestjs.com/) v10.0.0 (TypeScript v5.1.3)
- **Database:** PostgreSQL with TypeORM v0.3.20
- **Authentication:** JWT with Passport.js
- **AI Integration:** Google Gemini AI v0.21.0
- **Validation:** class-validator & class-transformer
- **Password Security:** bcrypt

### Key Dependencies
- `@google/generative-ai` - AI-powered answer evaluation
- `@nestjs/jwt` - JWT token management
- `@nestjs/passport` - Authentication strategies
- `@nestjs/config` - Environment configuration
- `@nestjs/typeorm` - Database ORM integration

---

## API Endpoints

### Authentication & Users

#### User Registration & Login
- `POST /auth/signup` - Register a new user
  - Body: `{ username, password, email, university, department }`
  - Returns: `{ access_token, refresh_token, user_info }`

- `POST /auth/login` - User login
  - Body: `{ username, password }`
  - Returns: `{ access_token, refresh_token, user_info }`

#### User Validation
- `GET /auth/check-username?username={username}` - Check username availability
  - Returns: `{ isAvailable: boolean }`

- `GET /auth/check-email?email={email}` - Check email availability
  - Returns: `{ isAvailable: boolean }`

#### Account Management
- `DELETE /auth/withdraw` - Delete user account (🔒)
  - Returns: Success message

### Token Management

- `POST /token/refresh` - Refresh JWT tokens
  - Headers: `Authorization: Bearer {refresh_token}`
  - Returns: `{ access_token, refresh_token }`

### Quiz Set Management

All quiz endpoints require authentication (🔒) except filtered and search endpoints.

#### Quiz CRUD Operations
- `POST /quiz` - Create new quiz set (🔒)
  - Body: `{ title, public, university?, department?, subject, book?, quizType, quizzes }`
  - Returns: Created quiz set details

- `GET /quiz/:id` - Get quiz problems by set ID (🔒)
  - Requires: Creator or shared access
  - Returns: Quiz set with all questions

- `PUT /quiz/:id` - Update quiz set (🔒)
  - Requires: Creator permissions only
  - Body: Updated quiz set data
  - Returns: Updated quiz set

- `DELETE /quiz/:id` - Delete quiz set (🔒)
  - Requires: Creator permissions only
  - Returns: Success message

#### Quiz Discovery & Search
- `GET /quiz/created` - Get user's created quiz sets (🔒)
  - Returns: Array of user's quiz sets

- `GET /quiz/shared` - Get quiz sets shared with user (🔒)
  - Returns: Array of shared quiz sets

- `GET /quiz/recent` - Get recently attempted quiz sets (🔒)
  - Returns: Array of recently attempted quiz sets

- `GET /quiz/filtered?university={uni}&department={dept}&limit={num}` - Get filtered public quiz sets
  - Query params: `university` (optional), `department` (optional), `limit` (optional)
  - Returns: Filtered public quiz sets

- `GET /quiz/search` - Search quiz sets
  - Query params: Search criteria
  - Returns: Matching quiz sets

#### Quiz Sharing
- `POST /quiz/:id/share` - Share quiz set with another user (🔒)
  - Body: `{ targetUsername }`
  - Requires: Creator permissions
  - Returns: Success message

- `DELETE /quiz/:id/share` - Remove quiz set sharing (🔒)
  - Body: `{ targetUsername }`
  - Requires: Creator permissions
  - Returns: Success message

#### Quiz Analytics
- `PATCH /quiz/:id/increment-count` - Increment quiz attempt count (🔒)
  - Updates attempt history and count
  - Returns: Success message

### AI Answer Evaluation

- `POST /evaluate` - Evaluate user's answer using AI (🔒)
  - Body: `{ userAnswer, correctAnswer }`
  - Returns: `{ isCorrect: boolean, explanation: string }`
  - Uses Google Gemini AI for evaluation

### General

- `GET /` - Health check endpoint
  - Returns: `"Hello World!"`

---

## Database Schema

### Users Entity
```typescript
{
  userID: string (UUID, Primary Key)
  username: string (unique)
  password: string (hashed with bcrypt)
  email: string (unique)
  university: string
  department: string
  createdAt: Date
  updatedAt: Date
}
```

### QuizSet Entity
```typescript
{
  setID: string (Primary Key)
  title: string
  creatorId: string (Foreign Key → Users.userID)
  public: boolean
  university?: string (nullable)
  department?: string (nullable)
  subject: string
  book?: string (nullable)
  quizType: string
  cnt: number (attempt count, default: 0)
}
```

### ShortAnswerQuiz Entity
```typescript
{
  id: number (Primary Key, auto-increment)
  no: number (question number)
  question: string
  answer: string
  quizSetID: string (Foreign Key → QuizSet.setID)
}
```

### QuizSetShare Entity (Many-to-Many)
```typescript
{
  userId: string (Primary Key, Foreign Key → Users.userID)
  quizSetId: string (Primary Key, Foreign Key → QuizSet.setID)
}
```

### QuizAttemptHistory Entity
```typescript
{
  id: number (Primary Key, auto-increment)
  userId: string (Foreign Key → Users.userID)
  quizSetId: string (Foreign Key → QuizSet.setID)
  lastAttemptDate: Date
}
```

---

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL database
- Google Gemini API key

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd STUDY_BUDDY_backend/quiz

# Install dependencies
npm install
```

### Database Setup

```bash
# Create PostgreSQL database
createdb your_database_name

# Run migrations (if available)
npm run migration:run
```

### Running the Application

```bash
# Development mode with hot reload
npm run start:dev

# Production build and start
npm run build
npm run start:prod

# Standard development start
npm run start
```

The server will start on `http://localhost:4000`

---

## Environment Variables

Create a `.env` file in the root directory:

```env
# Database Configuration
DB_USERNAME=your_postgres_username
DB_PASSWORD=your_postgres_password
DB_NAME=your_database_name
NODE_ENV=development

# JWT Configuration
JWT_SECRET=your_jwt_access_token_secret_key
JWT_REFRESH_SECRET=your_jwt_refresh_token_secret_key

# AI Integration
GEMINI_API_KEY=your_google_gemini_api_key
```

### JWT Token Configuration
- **Access Token**: Expires in 1 hour
- **Refresh Token**: Expires in 7 days

---

## Project Structure

```
src/
├── auth/                           # Authentication module
│   ├── decorators/                 # Custom decorators (@GetUser)
│   ├── auth.controller.ts         # Token refresh endpoints
│   ├── auth.service.ts            # Token generation logic
│   ├── auth.module.ts             # Auth module configuration
│   ├── jwt.strategy.ts            # JWT authentication strategy
│   └── jwt-refresh.strategy.ts    # JWT refresh token strategy
├── config/                        # Configuration files
│   └── typeorm.config.ts          # Database configuration
├── evaluate/                      # AI answer evaluation
│   ├── dto/                       # Evaluation DTOs
│   ├── evaluate.controller.ts     # Evaluation endpoints
│   ├── evaluate.service.ts        # Gemini AI integration
│   └── evaluate.module.ts         # Evaluation module
├── migrations/                    # Database migrations
├── quiz-set/                      # Quiz management
│   ├── dto/                       # Quiz set DTOs
│   ├── entities/                  # Database entities
│   ├── repositories/              # Custom repositories
│   ├── quiz-set.controller.ts     # Quiz endpoints
│   ├── quiz-set.service.ts        # Quiz business logic
│   └── quiz-set.module.ts         # Quiz module
├── quiz-types/                    # Different quiz implementations
│   └── short-answer-quiz/         # Short answer quiz type
├── users/                         # User management
│   ├── dto/                       # User DTOs
│   ├── users.controller.ts        # User/auth endpoints
│   ├── users.service.ts           # User business logic
│   ├── users.entity.ts            # User database entity
│   └── users.module.ts            # Users module
├── app.module.ts                  # Main application module
├── app.controller.ts              # Basic app endpoints
├── main.ts                        # Application bootstrap
└── data-source.ts                 # TypeORM data source configuration
```

---



## License

This project is MIT licensed.

---

For frontend features and usage, please refer to the [StudyBuddy Frontend](https://github.com/ajinjink/STUDY_BUDDY_frontend).