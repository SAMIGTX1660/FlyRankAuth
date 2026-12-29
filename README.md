# Auth Login and Protect

A small auth API built with Express and Supabase Auth. FlyRank backend internship, week 4.

**Status:** Stage 1 done. Sign up and log in work.

## Setup

1. Clone this repo and open the folder.
2. Install packages:

```bash
npm install
```

3. Create a `.env` file:

```
SUPABASE_URL=your_project_url
SUPABASE_KEY=your_publishable_key
PORT=3000
```

4. Start the server:

```bash
node server.js
```

## Routes

| Method | Route | Auth needed | Success |
|---|---|---|---|
| POST | /auth/signup | No | 201 |
| POST | /auth/login | No | 200 |

## Try it

Use Git Bash. Use your own email.

```bash
curl -i -X POST http://localhost:3000/auth/signup -H "Content-Type: application/json" -d '{"email":"YOUR_EMAIL","password":"YOUR_TEST_PASSWORD"}'
```

For log in, change `signup` to `login`.

## What I tested

| Case | Expected | Result |
|---|---|---|
| Sign up with a real email | 201 | 201 |
| Log in with correct details | 200 | 200 |
| Log in with invalid details | 401 | 401 |
| Sign up with an invalid email | 400 | 400 |
| Broken JSON | 400 with a safe message | Fixed and working |
| Email limit reached | 429 | 400. Fix not retested |

## What I learned

1. Supabase rejected my invalid email at sign up.
2. Supabase limits how many emails it sends.
3. Broken JSON first returned a page showing my folder paths. An error handler fixed it.
4. Log in gives one message for any failed login. This makes it harder for attackers to find real users.

## Not tested yet

1. Missing email or password
2. No request body
3. Same email signing up twice
4. Short password
5. Wrong data types

## How I used AI

AI wrote the starter code, drafted the sign up and log in routes, and wrote the error handler. It also explained bugs and suggested test cases.

I set up Supabase, added the keys, ran the server and tested the results above.