MERN E-Commerce Backend API
A robust and scalable backend API built with Node.js and Express.js for e-commerce applications. It features secure JWT-based user authentication, user role management, full product CRUD operations with pagination and filtering, input validation for safe data handling, and global error handling middleware. Developed using an in-memory database to ease development and testing.

🚀 Key Features
Secure user authentication using JWT and bcrypt hashing

Role-based user access control (default role: customer)

Product management including creation, reading, updating, and deletion with support for pagination and category filters

Input validation implemented via express-validator for endpoint security

Centralized error handling, including a 404 handler middleware

Modern ES6 module syntax for better code management

📁 Project Layout

restaurant-api/
├── node_modules/
├── .env                   # Environment variables
├── package.json           # Project metadata and dependencies
├── .gitignore             
├── README.md             
├── config/                
│   ├── appConfig.js        # Application configurations
│   └── dbConfig.js         # Database configurations
├── src/
│   ├── server.js           # Server entry point
│   ├── app.js              # Express app setup and middleware
│   ├── models/             # Data models
│   ├── middleware/         # Custom middleware (auth, logger, error handlers)
│   │   ├── auth.js
│   │   ├── logger.js
│   │   ├── 404handler.js
│   │   └── errorHandler.js
│   ├── database/
│   │   └── memory.js       # In-memory database for development
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── customerRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   └── controllers/
│       ├── authController.js
│       ├── customerController.js
│       ├── productController.js
│       └── orderController.js
🛠 Technology Stack
Node.js with ES6 modules

Express.js framework

JSON Web Tokens (JWT) for authentication

bcryptjs for password hashing

express-validator for validating inputs

dotenv for managing environment variables

In-memory database for easy setup during development

🚀 Getting Started
Clone the repository and install dependencies:


git clone <repository-url>
cd restaurant-api
npm install
Create a .env file in the root directory with the following content:


PORT=8080
JWT_SECRET=your_jwt_secret_key
Start the development server:

npm run dev
The server will run at http://localhost:8080.

📖 API Endpoints
Authentication
Method	Endpoint	Description	Auth Required
POST	/api/users/register	Register a new user	No
POST	/api/users/login	User login, returns JWT token	No
Products
Method	Endpoint	Description	Auth Required
POST	/api/products	Create a new product	Yes
GET	/api/products	List products with optional pagination and category filtering	No
PUT	/api/products/:id	Update product details	Yes
DELETE	/api/products/:id	Delete a product	Yes
🔐 Authentication Workflow
Register with POST /api/users/register to create an account.

Login with POST /api/users/login to receive an access token.

For protected routes (product creation, update, deletion), include the header:
Authorization: Bearer <JWT_TOKEN>.

🧪 Testing with curl
Register a user:


curl -X POST http://localhost:8080/api/users/register \
-H "Content-Type: application/json" \
-d '{"name":"John","email":"john@example.com","password":"123456"}'
Login a user:

curl -X POST http://localhost:8080/api/users/login \
-H "Content-Type: application/json" \
-d '{"email":"john@example.com","password":"123456"}'
📝 Development Scripts
Add in package.json:

json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
⚠ Production Recommendations
Swap out the in-memory database with MongoDB using Mongoose.

Implement rate limiting to prevent abuse.

Use Redis to manage user sessions.

Deploy with process managers like PM2 or containerize with Docker.

🤝 Contribution Guidelines
Fork the repo.

Make a feature branch.

Add tests for new features.

Submit a pull request.

📄 License
This project is licensed under the MIT License.\