<h1 align="center">🍽️ QueueLess</h1>

<p align="center">
  <b>Order from your canteen. Skip the queue.</b><br/>
  A role-based canteen ordering system with live stock, QR pickup and a web + mobile client.
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-better--sqlite3-003B57?logo=sqlite&logoColor=white">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-54-000020?logo=expo&logoColor=white">
</p>

<p align="center">
  <a href="#-the-problem">Problem</a> •
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-demo-accounts">Demo Accounts</a> •
  <a href="#-api-reference">API</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-team">Team</a>
</p>

---

## ❓ The Problem

Canteen counters get crowded at break time. Students wait in long lines, and staff track orders and stock by hand.

QueueLess lets students pre-order from a live menu, then collect with a QR code once the order is ready. Vendors keep stock accurate, and admins manage the menu and order flow from one place.

---

## ✨ Features

<details open>
<summary><b>🎓 Student</b></summary>

- Register with a roll number, log in and browse the live menu
- Add items to a cart and place an order; stock updates instantly
- Choose **Pay on pickup** or **Razorpay (simulated)** at checkout
- Optionally split an order's cost with another person
- Track order status with an estimated pickup time
- Get a unique **pickup QR code** for every order

</details>

<details>
<summary><b>🧑‍🍳 Vendor</b></summary>

- Live stock dashboard with availability toggles and low-stock highlighting
- Update order status (Pending → Preparing → Ready)
- **Scan the student's QR code** (camera or image upload) to complete the pickup

</details>

<details>
<summary><b>🛠️ Admin</b></summary>

- Create, edit and delete menu items
- View all incoming orders and update their status
- Update stock and availability

</details>

<details>
<summary><b>📱 Platforms</b></summary>

- **Web:** React single-page app with dark/light theme and toast notifications
- **Mobile:** Expo / React Native app with a camera QR scanner
- **API:** Express server with token-based sessions and role-based access control

</details>

---

## 🔄 How an Order Flows

```text
Student places order ──► Stock is reduced, pickup QR is issued
        │
        ▼
 Pending ──► Preparing ──► Ready ──► Completed
 (admin/vendor updates)             (vendor scans student's QR)
```

A vendor cannot mark an order *Completed* by hand. The order must be **Ready** and the QR token must match, so only the real customer can collect it.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Web client | React 19, Vite 7, react-toastify, html5-qrcode |
| Mobile | Expo 54, React Native 0.81, expo-camera, AsyncStorage |
| Backend | Node.js, Express 5, CORS |
| Database | SQLite via better-sqlite3 (auto-created and seeded on first run) |
| Auth | Token sessions stored in the database, role checks via middleware |
| Payments | Simulated Razorpay flow (no real money moves) |

---

## 🚀 Quick Start

**Prerequisites:** Node.js 18+ and Git.

### 1. Clone

```bash
git clone https://github.com/jayakanthh/QueueLess.git
cd QueueLess
```

### 2. Start the backend (port 4000)

```bash
cd server
npm install
npm run dev
```

The SQLite database `server/data/queueless.db` is created and seeded with demo users and menu items on first run.

### 3. Start the web client

```bash
cd client
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`). Requests to `/api` are proxied to `http://localhost:4000`.

### 4. Start the mobile app (optional)

```bash
cd mobile
npm install
npx expo start
```

On a physical device, point the app at your computer's LAN IP:

```bash
EXPO_PUBLIC_API_URL=http://<your-lan-ip>:4000 npx expo start
```

<details>
<summary><b>⚙️ Configuration</b></summary>

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `PORT` | server | `4000` | Backend port |
| `VITE_API_URL` | client | empty (uses Vite proxy) | Backend URL for deployed builds |
| `EXPO_PUBLIC_API_URL` | mobile | `http://localhost:4000` | Backend URL for the mobile app |

</details>

---

## 🔑 Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@canteen.com` | `admin123` |
| Vendor | `vendor@canteen.com` | `vendor123` |
| Student | `student@canteen.com` | `student123` |

New registrations always create student accounts.

---

## 📡 API Reference

<details>
<summary><b>Auth</b></summary>

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/health` | Public | Health check |
| POST | `/api/auth/register` | Public | Create a student account and session |
| POST | `/api/auth/login` | Public | Log in and receive a token |
| POST | `/api/auth/logout` | Logged in | End the session |
| GET | `/api/me` | Logged in | Current user profile |

</details>

<details>
<summary><b>Menu</b></summary>

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/menu` | Public | List menu items |
| POST | `/api/menu` | Admin | Create an item |
| PUT | `/api/menu/:id` | Admin | Update an item |
| PATCH | `/api/menu/:id/stock` | Admin, Vendor | Update stock and availability |
| DELETE | `/api/menu/:id` | Admin | Delete an item |

</details>

<details>
<summary><b>Orders and Payments</b></summary>

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/orders` | Logged in | Admin/vendor see all orders, students see their own |
| POST | `/api/orders` | Student | Place an order |
| PATCH | `/api/orders/:id/status` | Admin, Vendor | Update order status |
| POST | `/api/orders/:id/redeem` | Vendor | Complete an order with its pickup token |
| POST | `/api/orders/redeem-by-token` | Vendor | Complete an order from a scanned QR token |
| POST | `/api/payments/create-order` | Student | Create a simulated payment |
| POST | `/api/payments/confirm` | Student | Confirm a simulated payment |

Authenticated requests send `Authorization: Bearer <token>`.

</details>

---

## 📂 Project Structure

```text
QueueLess/
├── client/        # React + Vite web app (student, vendor and admin portals)
├── mobile/        # Expo / React Native app
├── server/        # Express API + SQLite database
│   ├── index.js   # Routes, auth, orders, payments
│   └── data/      # SQLite file is created here
├── app.js         # Legacy static prototype (script)
├── index.html     # Legacy static prototype (page)
├── styles.css     # Legacy static prototype (styles)
├── DESIGN.md      # Design document
└── LICENSE        # MIT
```

The root `index.html`, `app.js` and `styles.css` are an older static version. The current product is the React client in `client/`.

---

## ⚠️ Known Limitations

This is a learning and demo project, not production software.

- Passwords are stored in plain text, and sessions do not expire
- Payments are simulated; there is no real Razorpay integration
- No rate limiting or audit logging
- Supports a single canteen

---

## 🗺️ Roadmap

- [x] Role-based portals (student, vendor, admin)
- [x] SQLite storage
- [x] QR-based pickup verification
- [x] Web and mobile clients
- [ ] Password hashing and session expiry
- [ ] Real payment gateway and receipts
- [ ] Multi-canteen support

---

## 👥 Team

| Name | GitHub |
|---|---|
| Jayakanth | [@jayakanthh](https://github.com/jayakanthh) |
| Parthiv Meduri | [@Parthiv19M](https://github.com/Parthiv19M) |

<a href="https://github.com/jayakanthh/QueueLess/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=jayakanthh/QueueLess" alt="Contributors"/>
</a>

---

## 📄 License

Released under the [MIT License](LICENSE).

<p align="center"><i>If QueueLess saved you a queue, give it a ⭐</i></p>
