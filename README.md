# OIBSIP — Oasis Infobyte Internship (Web Development & Designing)

Repo for the Oasis Infobyte Internship (OIB-SIP), Web Development and Designing track.
Internship ID: `OIB/N2/IP3813` · 1 month (5 Nov – 15 Dec 2026).

## Level 3 — Pizza Delivery App (chosen task)

A full-stack pizza delivery application. One task completes the whole level.
Full details live in [`WebDev-L3-PizzaDelivery/README.md`](WebDev-L3-PizzaDelivery/README.md).

- **Frontend:** React 19 + Vite 6
- **Backend:** Node.js + Express 4 + MongoDB (Mongoose 8)
- **Auth:** register/login with bcryptjs-hashed passwords, JWT (7-day expiry)
- **Orders:** pizza builder (base, sauce, cheese, veggies, size, quantity) with live pricing; order total is calculated server-side from the menu and stored in MongoDB with status `Order Received`

## What is done

- **Step 1:** project skeleton — Express server with MongoDB connection + health route, React app shell.
- **Step 2:** auth (JWT) + pizza builder with server-side pricing.

## Still to come

Admin login + inventory dashboard, stock auto-decrement, low-stock email alerts, Razorpay checkout (test mode), real-time order tracking, order history page.

## Run it locally

```bash
# Backend (http://localhost:5000)
cd WebDev-L3-PizzaDelivery/backend
cp .env.example .env   # add your MongoDB Atlas URI + JWT_SECRET
npm install
npm run dev

# Frontend
cd ../frontend
cp .env.example .env   # VITE_API_URL, default http://localhost:5000
npm install
npm run dev
```

Without a `MONGODB_URI`, the API still starts — `GET /api/health` and `GET /api/pizzas` work, while auth and order routes answer `503 Database not available`.

## Author

Hamza Khan — Full-Stack Developer (Next.js, React Native, Supabase)
Portfolio: https://www.hamzacode88.com/ · GitHub: https://github.com/Hamza-code88
