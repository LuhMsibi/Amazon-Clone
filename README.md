# Amazon Clone (React + Firebase + Stripe)

A production-style e-commerce UI built with React, Firebase (Auth & Firestore), and Stripe payments. This repository includes a React frontend and Firebase Cloud Functions for server-side payment handling.

---

## Demo & Screenshots
<img width="1909" height="916" alt="image" src="https://github.com/user-attachments/assets/6fc2c351-5165-4231-8282-eba17cdbbcb1" />
<img width="1919" height="923" alt="image" src="https://github.com/user-attachments/assets/d2124707-f0ba-4ee1-9dcc-83b8acdd4eb9" />
<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/368f1d14-b9f6-44ba-a022-e7132b9852f3" />
<img width="1918" height="910" alt="image" src="https://github.com/user-attachments/assets/3293540c-b31b-4080-964d-50b08000f505" />







---

## Tech Stack

- Frontend: React (Create React App)
- Routing: `react-router-dom`
- State: Context API (`StateProvider` / `reducer.js`)
- Styling: CSS modules / plain CSS
- Backend / Auth: Firebase Auth & Firestore
- Payment processing: Stripe (client + Cloud Function)
- Deployment: `gh-pages` or Firebase Hosting (project contains Firebase config)

---

## Key Features

- User authentication with Firebase Auth
- Add/remove items from a shopping cart and persist in state
- Stripe payment integration using a Firebase Cloud Function to create PaymentIntents
- Orders page showing completed purchases
- Responsive UI and reusable components (Header, Product, CheckoutProduct, Subtotal)

---

## Quick Start (local)

Prerequisites: Node.js (16+), npm, and Firebase CLI (for functions/hosting).

1. Install dependencies

```bash
npm install
```

2. Create a local environment file

Create a `.env.local` (not checked into git) and add your keys. Example variables used by this repo:

```ini
# Firebase (example names)
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=

# Stripe
REACT_APP_STRIPE_PUBLISHABLE_KEY=
```

3. Start the app

```bash
npm start
```

4. (Optional) Run Firebase emulators for functions and hosting

```bash
firebase emulators:start --only functions,hosting
```

---

## Deployment

- To build the frontend:

```bash
npm run build
```

- To deploy with Firebase Hosting + Functions (recommended):

```bash
firebase deploy --only hosting,functions
```

Or use `npm run deploy` (gh-pages) if you prefer GitHub Pages for frontend-only hosting.

---

Then read it in your function via `functions.config().stripe.secret`.

---

## Code Structure (high level)

- `public/` — static assets and recommended screenshot folder: `/public/screenshots`
- `src/` — React source
  - `App.js` — routes and app-level listeners
  - `Header.js`, `Home.js`, `Product.js`, `Checkout.js`, `Payment.js`, `Orders.js` — main pages/components
  - `firebase.js` — Firebase initialization (replace with env variables)
  - `StateProvider.js`, `reducer.js` — Context API state management
- `functions/` — Firebase Cloud Functions for server-side Stripe integration

---

## Screenshots

Screenshots for reviewers:

- Home / Product listing
- Product details
- Cart / Checkout
- Payment confirmation / Orders

If images are included, place them in `/public/screenshots/` and reference them like:

```
![Alt text](/screenshots/filename.png)
```

---
