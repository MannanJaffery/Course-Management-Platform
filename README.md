# Course Management Platform

A course marketplace web app: browse course categories, open a course, pay by card, and manage your enrolled courses. Users sign in with Firebase Authentication and card payments run through Stripe.

[![Live demo](https://img.shields.io/badge/Live_demo-mini--flex.vercel.app-0E374E?style=flat-square&logo=vercel&logoColor=white)](https://mini-flex.vercel.app)
![React](https://img.shields.io/badge/React-0E374E?style=flat-square&logo=react&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-0E374E?style=flat-square&logo=firebase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-0E374E?style=flat-square&logo=stripe&logoColor=white)
![Express](https://img.shields.io/badge/Express-0E374E?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0E374E?style=flat-square&logo=tailwindcss&logoColor=white)

## Features

- **Accounts**: register, log in, reset a forgotten password and change your password, all through Firebase Authentication. Account pages sit behind protected routes.
- **Course catalogue**: categories loaded from Cloud Firestore, each with its own set of courses, plus a detail page per course (`/:category/:course`).
- **Card payments**: checkout uses Stripe Elements on the frontend and a payment intent created by a small Express API, so the secret key never reaches the browser.
- **My courses**: enrolled courses are saved to the user's profile. You can remove one or edit its description with a rich-text editor (React Quill).
- **Marketing pages**: home, about and contact, with Swiper carousels and a responsive Tailwind CSS layout.
- **Error logging**: a small service records failures instead of swallowing them.

## Architecture

```text
React + Vite SPA  ──►  Firebase Auth and Firestore (Courses, subCourse, user profiles)
        │
        └──►  Express API  ──►  Stripe  (POST /create-payment-intent -> clientSecret)
              (backend/)
```

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, React Router, Tailwind CSS, Swiper, React Quill |
| Auth and data | Firebase Authentication and Cloud Firestore |
| Payments | Stripe (`@stripe/react-stripe-js`) with an Express and `stripe` backend |
| Hosting | Vercel (frontend) and Railway (payment API) |

## Run it locally

**Frontend**

```bash
git clone https://github.com/MannanJaffery/Course-Management-Platform.git
cd Course-Management-Platform
npm install
cp .env.example .env          # add your Firebase API key
npm run dev                   # http://localhost:5173
```

**Payment API**

```bash
cd backend
npm install
cp .env.example .env          # add your Stripe secret key (test mode)
node index.js                 # http://localhost:5000
```

The deployed payment API URL is set in `src/components/payment.jsx`, and the CORS origin is set in `backend/index.js`. Point both at your own deployment or at `http://localhost:5000` and `http://localhost:5173` when running locally. The Stripe publishable key (a public, test-mode key) is set in `src/App.jsx`. Use Stripe test keys and the test card `4242 4242 4242 4242`.

| Variable | Where | Purpose |
| --- | --- | --- |
| `VITE_API_KEY` | frontend | Firebase web API key (the rest of the Firebase config is in `src/firebase.js`) |
| `SECRET_STRIPE_KEY` | backend | Stripe secret key |
| `PORT` | backend | optional, defaults to 5000 |

## Project structure

```text
src/components/   home, courses, course details, category, payment, login, register, navbar
src/context/      auth context, course provider (Firestore data)
src/services/     error logging
backend/          Express server with the Stripe payment-intent endpoint
```

## Known limitations and next steps

- The API URL and CORS origin are fixed in code; they should come from environment variables.
- Stripe confirms the payment in the browser; a webhook would make enrolment reliable if the tab closes mid-payment.
- Automated tests are not in place yet.

## Author

Built by **Mannan Jaffery**: [Portfolio](https://mannan.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/mannan-jaffery) · [GitHub](https://github.com/MannanJaffery)
