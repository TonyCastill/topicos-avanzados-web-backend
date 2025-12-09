# Task Manager Backend

Backend API for the Task Manager application built with Node.js, Express, and MongoDB.

## Features

- RESTful API design
- JWT-based authentication
- User registration and login
- CRUD operations for tasks
- Advanced task filtering and search
- Task statistics and analytics
- Role-based access control (User/Admin)
- Input validation and error handling
- MongoDB with Mongoose ODM

## Tech Stack

- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **express-validator** - Input validation
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment configuration

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB Atlas account or local MongoDB

## Installation

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the root directory:
```env
PORT=5000
MONGO_URI=mongodb+srv://expressUser:yourStrongPassword123@cluster0.yxifwto.mongodb.net/taskmanager
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

3. Start the development server:
```bash
npm run dev
```

Or for production:
```bash
npm start
```

## API Endpoints

### Health Check
- `GET /api/health` - Check server status

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile (protected)
- `PUT /api/auth/profile` - Update user profile (protected)

### Tasks
- `GET /api/tasks` - Get all tasks with filters (protected)
- `POST /api/tasks` - Create a new task (protected)
- `GET /api/tasks/stats/overview` - Get task statistics (protected)
- `GET /api/tasks/:id` - Get task by ID (protected)
- `PUT /api/tasks/:id` - Update task (protected)
- `DELETE /api/tasks/:id` - Delete task (protected)

### Users (Admin only)
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

## Project Structure

```
backend/
├── config/
│   └── db.js                 # Database configuration
├── controllers/
│   ├── authController.js     # Authentication logic
│   ├── taskController.js     # Task management logic
│   └── userController.js     # User management logic
├── middleware/
│   ├── authMiddleware.js     # JWT verification
│   └── validationMiddleware.js
├── models/
│   ├── User.js               # User schema
│   └── Task.js               # Task schema
├── routes/
│   ├── authRoutes.js         # Auth endpoints
│   ├── taskRoutes.js         # Task endpoints
│   └── userRoutes.js         # User endpoints
├── utils/
│   └── generateToken.js      # JWT utilities
├── .env                      # Environment variables
├── .gitignore
├── package.json
└── server.js                 # Entry point
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Server port | 5000 |
| MONGO_URI | MongoDB connection string | - |
| JWT_SECRET | Secret key for JWT | - |
| NODE_ENV | Environment (development/production) | development |

## Data Models

### User Model
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  avatar: String,
  role: String (user/admin),
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Task Model
```javascript
{
  user: ObjectId (ref: User),
  title: String,
  description: String,
  status: String (pending/in-progress/completed/cancelled),
  priority: String (low/medium/high/urgent),
  category: String (work/personal/shopping/health/education/other),
  dueDate: Date,
  completedAt: Date,
  tags: [String],
  attachments: [Object],
  subtasks: [Object],
  createdAt: Date,
  updatedAt: Date
}
```

## Authentication

The API uses JWT (JSON Web Tokens) for authentication. Include the token in the Authorization header:

```
Authorization: Bearer <token>
```

## Error Handling

The API returns consistent error responses:

```json
{
  "message": "Error message",
  "errors": [...]  // Validation errors if applicable
}
```

## Security Features

- Password hashing with bcrypt (10 salt rounds)
- JWT token authentication (30-day expiration)
- Protected routes with middleware
- Input validation on all endpoints
- CORS configuration
- Role-based access control

## Development

### Running the server
```bash
npm run dev
```

### Testing endpoints
Use tools like Postman, Insomnia, or curl to test the API endpoints.

### Database connection
Make sure your MongoDB instance is running and the connection string in `.env` is correct.

## Deployment

1. Set environment variables on your hosting platform
2. Update `NODE_ENV` to `production`
3. Ensure MongoDB Atlas IP whitelist includes your server
4. Use a process manager like PM2 for production

## Common Issues

### Connection refused
- Check if MongoDB is running
- Verify connection string in `.env`
- Check network/firewall settings

### JWT errors
- Ensure JWT_SECRET is set
- Check token expiration
- Verify token format in Authorization header

### Validation errors
- Check request body format
- Ensure required fields are provided
- Verify data types match schema

## Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon

## License

ISC
