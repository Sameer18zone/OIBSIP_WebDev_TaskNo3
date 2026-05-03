# OIBSIP_WebDev_Task3

# 🍕 Pizza Delivery Application — Full Stack

## Tech Stack
- **Frontend**: React + Vite + React Router
- **Backend**: Node.js + Express
- **Database**: MongoDB Atlas
- **Auth**: JWT + bcrypt
- **Email**: Nodemailer (Gmail)
- **Payment**: Razorpay (Test Mode)

---

## 📁 Folder Structure
```
pizza-app/
├── backend/
│   ├── models/          → User, Order, Inventory schemas
│   ├── routes/          → Auth, Order, Payment, Inventory, Pizza routes
│   ├── middleware/      → JWT auth middleware
│   ├── config/          → Email utility (Nodemailer)
│   ├── server.js        → Main Express server
│   ├── .env             → Backend environment variables
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── pages/       → All pages (Login, Register, Dashboard, Builder, Admin)
    │   ├── context/     → Auth context (global state)
    │   └── App.jsx      → Routes
    ├── .env             → Razorpay key
    └── package.json
```

---

## ⚙️ SETUP STEPS

### STEP 1 — Install dependencies

Open terminal, go to backend folder:
```bash
cd pizza-app/backend
npm install
```

Go to frontend folder:
```bash
cd ../frontend
npm install
```

---

### STEP 2 — Configure Backend `.env`

Open `backend/.env` and fill in:

```env
PORT=5000
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/pizzadb

JWT_SECRET=any_random_secret_string_here
JWT_EXPIRE=7d

EMAIL_USER=yourgmail@gmail.com
EMAIL_PASS=your_gmail_app_password     ← NOT your Gmail login password!

RAZORPAY_KEY_ID=rzp_test_XXXXXXXX
RAZORPAY_KEY_SECRET=XXXXXXXXXXXXXXXX

FRONTEND_URL=http://localhost:5173
```

#### How to get Gmail App Password:
1. Go to myaccount.google.com
2. Security → 2-Step Verification (enable it)
3. Search "App passwords"
4. Create new → Copy the 16-digit password
5. Paste it in EMAIL_PASS

---

### STEP 3 — Configure Frontend `.env`

Open `frontend/.env`:
```env
VITE_RAZORPAY_KEY_ID=rzp_test_XXXXXXXX   ← same Key ID from Razorpay
```

Also add Razorpay script in `frontend/index.html` inside `<head>`:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

---

### STEP 4 — Create Admin User

After starting backend, use Postman or Thunder Client (VS Code extension):

**POST** `http://localhost:5000/api/auth/register`
```json
{
  "name": "Admin",
  "email": "admin@pizzeria.com",
  "password": "admin123",
  "role": "admin"
}
```
Then verify the email sent to that inbox, then login.

---

### STEP 5 — Run the Project

Terminal 1 (Backend):
```bash
cd pizza-app/backend
npm run dev
```
→ Server runs on http://localhost:5000

Terminal 2 (Frontend):
```bash
cd pizza-app/frontend
npm run dev
```
→ App opens on http://localhost:5173

---

## 🧪 Test Razorpay Payment

Use these test card details:
- Card Number: `4111 1111 1111 1111`
- Expiry: Any future date
- CVV: Any 3 digits
- OTP: `1234`

---

## ✅ Features Checklist

- [x] User Registration + Login
- [x] Email Verification
- [x] Forgot Password / Reset Password
- [x] Pizza Menu Dashboard
- [x] Custom Pizza Builder (5 steps)
- [x] Razorpay Payment Integration
- [x] Order Placement
- [x] Order Status Tracking (User side)
- [x] Admin — View All Orders
- [x] Admin — Update Order Status
- [x] Admin — Inventory Management
- [x] Low Stock Email Alert to Admin
- [x] JWT Protected Routes

---

## 📬 API Endpoints

### Auth
| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login |
| GET | /api/auth/verify/:token | Verify email |
| POST | /api/auth/forgot-password | Send reset email |
| PUT | /api/auth/reset-password/:token | Reset password |

### Orders
| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/orders | Place order |
| GET | /api/orders/my | Get my orders |
| GET | /api/orders | Get all orders (admin) |
| PUT | /api/orders/:id/status | Update status (admin) |

### Payment
| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/payment/create-order | Create Razorpay order |
| POST | /api/payment/verify | Verify payment signature |

### Inventory
| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/inventory | Get inventory (admin) |
| PUT | /api/inventory/:id | Update item qty (admin) |
