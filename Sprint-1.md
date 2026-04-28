# Sprint 1: Project Setup & Architecture

## Goals
Set up the project foundation — repo, database, folder structure, and core backend.

## What Was Accomplished
- Created new GitHub repo (cis-486-capstone) with README proposal
- Created 7 GitHub Issues (one per capability box) and 3 milestones
- Added instructor as collaborator
- Set up MongoDB Atlas cluster (legendary-memory) with database user
- Configured network access on Atlas to allow connections from anywhere (0.0.0.0/0)
- Installed dependencies: express, mongoose, dotenv, express-session, bcrypt, jsonwebtoken, nodemon
- Created MVC folder structure: /routes, /controllers, /models, /middleware
- Created app.mjs entry point with Mongoose connection to MongoDB Atlas
- Created Score model (models/score.mjs) with userId, playerName, score, timestamps
- Created User model (models/users.mjs) with username, password, role
- Created scores controller (controllers/scoreController.mjs) with full CRUD
- Created scores routes (routes/scoreRoutes.mjs) mapping endpoints to the controller
- Wired routes into app.mjs and confirmed server runs successfully

## Key Decisions
- Mongoose over native MongoDB driver for schemas, validation, and cleaner syntax
- MVC architecture to organize code professionally
- Scores tied to users via the userId field
- Guest play allowed — scores only save for logged-in users
- MongoDB Atlas (cloud) rather than local/self-hosted MongoDB

## Commands Used
- `npm init -y`
- `npm install express mongoose dotenv express-session bcrypt`
- `npm install --save-dev nodemon`
- `mkdir routes controllers models middleware`
- `npm run dev`
- `git checkout -b dev`