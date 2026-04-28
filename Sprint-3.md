# Sprint 3: Deployment & CI/CD

## Goals
Deploy the app to GCP and set up automated deployment via GitHub Actions.

## What Was Accomplished
- Reused existing GCP VM (34.60.47.213) running Debian Linux
- Verified Node.js (v20.20.0) and PM2 (v6.0.14) already installed
- Installed Nginx (v1.22.1) for reverse proxy
- Cloned cis-486-capstone repo to ~/cis-486-capstone on the VM
- Ran npm install and created .env on the VM
- Stopped old legendary-memory-yar app in PM2, started capstone as 'capstone'
- Configured Nginx reverse proxy to route port 80 traffic to localhost:3000
- App live at machine.barrycumbie.com
- Added instructor's student-key to ~/.ssh/authorized_keys
- Generated SSH deploy key (ed25519) for GitHub Actions
- Added deploy key as SSH_PRIVATE_KEY secret in GitHub repo
- Created .github/workflows/deploy-main-to-gcp.yml for auto-deployment
- Workflow: SSH into VM → git pull → npm ci → pm2 restart

## PM2 Commands
- `pm2 stop app && pm2 delete app`
- `pm2 start ~/cis-486-capstone/app.mjs --name capstone`
- `pm2 save`