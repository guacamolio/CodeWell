# CodeWell
Gala Darbs/Prakse

LEETCODE CLONE - TO DO LIST

STEP 1: SET UP THE PROJECT AND DATABASE
[ ] Set up the React project with Vite in client
[ ] Add Tailwind CSS
[ ] Set up the Node.js + Express project in server
[ ] Install packages: express, cors, helmet, dotenv, bcrypt, jsonwebtoken, zod, express-rate-limit
[ ] Write docker-compose.yml for the database
[ ] Create the database tables: users, problems, tags, problem_tags, test_cases, starter_code, submissions
[ ] Connect the server to the database

STEP 2: AUTH 
[ ] POST /api/auth/register (check the data, hash the password)
[ ] POST /api/auth/login (give back a JWT)
[ ] GET /api/auth/me
[ ] Middleware that checks the JWT
[ ] Middleware that checks if the user is an admin
[ ] Register page
[ ] Login page
[ ] AuthContext
[ ] Protected routes (redirect to login if not logged in)
[ ] Navbar with login, logout and profile links

STEP 3: PROBLEM LIST AND PROBLEM PAGE 
[ ] GET /api/problems with search and filters
[ ] GET /api/problems/:slug (do not send hidden tests)
[ ] Problem list page with a table
[ ] Search box
[ ] Difficulty filter and tag filter
[ ] Difficulty badge (green, yellow, red)
[ ] Problem page with a split screen
[ ] Show the description with react-markdown
[ ] Add the Monaco editor
[ ] Language choice dropdown
[ ] Starting code for each language
[ ] Save the code in the browser automatically
[ ] Reset code button
[ ] Next and previous problem buttons

STEP 4: JUDGE0 AND THE RUN FUNCTION
[ ] Add Judge0 to docker-compose
[ ] Test Judge0 with a simple request
[ ] Find the language IDs on your Judge0 (GET /languages)
[ ] Write a judge0 service file in the server
[ ] POST /api/problems/:slug/run (public tests only)
[ ] Collect results from all tests into one answer
[ ] Handle all statuses: Accepted, Wrong Answer, Runtime Error, Compilation Error, Time Limit
[ ] Run button in the UI
[ ] Loading spinner and turn off buttons while running
[ ] Results panel
[ ] Show the failed test (input, expected output, your output)
[ ] Show error messages
[ ] Show time and memory
[ ] Custom Input tab
[ ] POST /api/run-custom

STEP 5: SUBMIT AND SUBMISSION HISTORY
[ ] POST /api/problems/:slug/submit (all tests)
[ ] Save the submission in the database
[ ] Submit button in the UI
[ ] GET /api/submissions
[ ] GET /api/submissions/:id
[ ] Submissions tab on the problem page
[ ] Open an old submission in the editor
[ ] Check mark on solved problems in the list
[ ] Rate limit on Run and Submit
[ ] Code length limit

STEP 6: PROFILE AND STATISTICS
[ ] Profile page
[ ] Number of solved problems (easy, medium, hard)
[ ] Full submission history
[ ] Daily streak 
[ ] Activity calendar 

STEP 7: ADMIN PANEL
[ ] Admin routes in the server
[ ] Add a problem
[ ] Edit a problem
[ ] Delete a problem 
[ ] Add and delete test cases
[ ] Mark a test as public or hidden
[ ] Add starting code for each language
[ ] Admin page in the UI
[ ] Only admins can open it

STEP 8: IMPROVE THE DESIGN 
[ ] Dark theme
[ ] Same colors and buttons everywhere
[ ] Toast messages (Saved, Error)
[ ] Text for empty places ("No submissions yet")
[ ] 404 page
[ ] Footer
[ ] Phone layout (maybe)
[ ] Home page

STEP 9: TESTING AND SAFETY
[ ] Register with an email that is already used
[ ] Log in with a wrong password
[ ] Open a protected page without logging in
[ ] Correct solution (Accepted)
[ ] Wrong solution (Wrong Answer)
[ ] Code with a mistake (Compilation Error)
[ ] Loop that never ends (Time Limit)
[ ] Code that uses too much memory
[ ] Empty code and very long code
[ ] Normal user opens the admin page
[ ] Press Submit many times in a row
[ ] Test on a phone
[ ] Check that hidden tests never reach the frontend
[ ] Check that passwords are hashed
[ ] Check that SQL queries are safe
[ ] Check that .env is not on GitHub


STEP 10: EXTRA FEATURES 
[ ] Leaderboard
[ ] Comments on problems
[ ] Hints
[ ] Solutions after solving
[ ] Contest with a timer
[ ] Light mode
[ ] Latvian and English language choice
[ ] Random problem button
[ ] Change password



