#   Simple Task Management with Token Authentication

A simple Node.js + Express application that demonstrates JWT token-based authentication with secure cookies.
Users can register, log in, view their profile, manage their personal tasks, and admins can view all users and tasks.
All data is stored in memory (no database) for simplicity and testing purposes.

Features

Register and Login with hashed passwords (using bcrypt)

JWT tokens stored securely in HTTP-only cookies

Protected routes accessible only to authenticated users

User-specific task management (Add, View, Delete)

Role-based access control (Admin/User)

Logout functionality that clears cookies

In-memory storage for users and tasks

Tech Stack

Backend: Node.js, Express.js

Authentication: JWT (jsonwebtoken), bcryptjs

Security: HTTP-only cookies, SameSite Strict

Storage: In-memory arrays (no database)

Testing Tools: Postman or browser

Setup Instructions
Step 1: Clone the Repository
git clone https://github.com/your-username/token-cookie-project.git
cd token-cookie-project

Step 2: Install Dependencies
npm install

Step 3: Create .env File

Create a .env file in the root folder with the following content:

JWT_SECRET=super_secret_change_me
NODE_ENV=development
PORT=4000


(Do not share your .env file. For submission, include .env.example instead.)

Step 4: Run the Server
node server.js


You should see output similar to:

API running on http://localhost:4000
Seed logins -> admin@test.com/admin123, user@test.com/user123

Pre-Seeded Users
Email	Password	Role
admin@test.com
	admin123	admin
user@test.com
	user123	user
API Endpoints
Authentication Routes
Method	Endpoint	Description	Protected
POST	/register	Register a new user	No
POST	/login	Login user and set JWT cookie	No
POST	/logout	Clear cookie	Yes
GET	/profile	Get logged-in user info	Yes
Task Routes (User)
Method	Endpoint	Description	Protected
GET	/tasks	Get logged-in user's tasks	Yes
POST	/tasks	Add a new task	Yes
DELETE	/tasks/:id	Delete user's own task	Yes
Admin Routes
Method	Endpoint	Description	Role
GET	/admin/users	View all users	Admin
GET	/admin/tasks	View all tasks	Admin
Authentication Flow

Login / Register

User sends credentials to the server.

Server verifies and hashes the password.

A JWT token is created and stored inside an HTTP-only cookie (authToken).

Accessing Protected Routes

The token is automatically read from the cookie (not sent manually).

Middleware validates the token and attaches user data to the request.

Access is granted if the token is valid.

Logout

The cookie is cleared from the browser, ending the session.

This ensures secure token handling and protection against client-side script access (XSS).

Example Environment File (.env.example)
JWT_SECRET=your_secret_here
NODE_ENV=development
PORT=4000

Project Folder Structure
token-cookie-tasks/
│
├── server.js
├── package.json
├── .env
├── .env.example
├── README.md
├── .gitignore
└── screenshots/
    ├── login_cookie.png
    ├── profile_info.png
    ├── get_tasks.png
    ├── add_task.png
    ├── delete_task.png
    ├── admin_access.png
    └── logout.png

Screenshots to Include
Step	Endpoint	Method	Description
1	/login or /register	POST	Show cookie (authToken) creation
2	/profile	GET	Show authenticated user info
3	/tasks	GET	Show only logged-in user’s tasks
4	/tasks	POST	Show new task creation
5	/tasks/:id	DELETE	Show task deletion or 403 error
6	/admin/users or /admin/tasks	GET	Show admin allowed / user forbidden
7	/logout	POST	Show cookie cleared (optional)
Deployment (Optional)

Push your code to GitHub.

Deploy on Render or Railway.

Set environment variables on the hosting platform:

JWT_SECRET

NODE_ENV=production

Use the deployed URL in your submission.

Short Authentication Explanation

When a user logs in, a JWT token is generated and stored in an HTTP-only cookie.

Protected routes validate this token using middleware.

The token identifies the user and their role (admin/user).

Only authorized users can access specific routes.

Logout clears the cookie, removing the session.