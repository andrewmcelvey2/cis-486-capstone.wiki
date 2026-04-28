# Debug Case Study & Future Plans

## Bugs Encountered

### Bug 1: MongoDB Authentication Failed
**What broke:** Server crashed on startup with 'bad auth : authentication failed' error.

**Why:** The database password in .env didn't match what Atlas expected. The password had been rotated, but the old one was still in the file.

**Fix:** Went to Atlas → Database & Network Access → edited the database user → auto-generated a new secure password → updated .env with the new password.

### Bug 2: index.html Not Found (ENOENT Error)
**What broke:** Error: ENOENT: no such file or directory, stat 'public/index.html'

**Why:** The index.html file was created in public/html/index.html but app.mjs was looking for public/index.html.

**Fix:** Updated the file path in app.mjs to join(__dirname, 'public', 'html', 'index.html') to match the actual folder structure.

### Bug 3: Module Not Found (Import Path Mismatch)
**What broke:** App crashed with ERR_MODULE_NOT_FOUND when importing route and controller files.

**Why:** Import paths didn't match actual filenames. The import said 'scoresRoutes.mjs' but the file was named 'scoreRoutes.mjs'.

**Fix:** Updated all import paths to exactly match the filenames on disk.

### Bug 4: Score Model Import Casing (500 Internal Server Error)
**What broke:** Submitting a score returned 500 Internal Server Error. Console showed 'scores.map is not a function'.

**Why:** The Score model was imported as 'score' (lowercase) but referenced as 'Score' (uppercase) throughout the CRUD functions.

**Fix:** Changed the import from 'import score from' to 'import Score from' to match usage in the controller.

### Bug 5: GitHub Actions SSH Deploy Key Passphrase
**What broke:** GitHub Actions workflow failed with 'Permission denied (publickey)' when deploying to GCP.

**Why:** The SSH deploy key was generated with a passphrase. GitHub Actions runs non-interactively and cannot enter a passphrase.

**Fix:** Generated a new key with -N "" flag to force an empty passphrase and updated the GitHub secret with the new private key.

---

## Future Plans

If I were to continue developing Reaction Challenge Pro, these are the features I would add:

### Admin Role
Add an admin account that can view all users, delete any score from the leaderboard, and manage user accounts. The User model already has a role field — it would just need admin-specific routes, controller logic, and a protected admin dashboard page.

### Stronger Password Requirements
Require passwords to include at least one uppercase letter, one number, and one special character. Add visual feedback on the register page showing password strength as the user types.

### Best Score Leaderboard
Update the leaderboard to display only each player's highest score instead of every submitted score. This keeps the leaderboard clean and makes rankings more competitive.