# Sprint 2: Authentication & Frontend UI

## Goals
Add user authentication and build the complete frontend with Bootstrap 5.

## What Was Accomplished
- Built JWT-based authentication system (register/login)
- Created auth middleware (middleware/auth.mjs) to protect score submission routes
- Created user controller (controllers/userController.mjs) with register and login
- Created user routes (routes/userRoutes.mjs) for /api/users/register and /api/users/login
- Password hashing with bcrypt (10 salt rounds)
- Protected routes: POST, PUT, DELETE on scores require authentication
- GET /api/scores remains public, so that anyone can view the leaderboard
- Built game page (index.html) with Bootstrap 5 — navbar, game area, score display, leaderboard
- Built a login page (login.html) with a success alert after registration
- Built register page (register.html) with password confirmation and validation
- Created game.js — game logic, score submission, leaderboard, and delete functionality
- Created auth.js — login/register form handling and redirect flow
- Created styles.css — game area, target circle, modal overlay
- Game over pop-up with different flows for logged-in vs guest users
- Leaderboard search bar filters players by name in real-time
- The delete button appears next to your own scores only when logged in
- Navbar dynamically shows Login/Register or username/Logout
- Set up Render deployment linked to the dev branch with auto-deploy

## Key Decisions
- JWT over sessions for stateless authentication — token stored in localStorage
- Single Login/Register button — login is default, register linked from the bottom
- Game over pop-up instead of an inline submit button for a cleaner UX
- Leaderboard on the same page as the game
- Bootstrap 5 via CDN for responsive design without custom build tools