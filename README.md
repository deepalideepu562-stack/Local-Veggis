# 🌱 Local Veggies Marketplace

A lightweight, full-stack local produce marketplace built with **Node.js**, **Express**, and a persistent JSON database (`data.json`). Features role-based accounts (Vendors & Customers), real-time stock management, individual vendor stall profiles with Google Maps directions, dynamic shopping cart with fulfillment options (Shop Pickup vs Home Delivery), and enquiry tracking.

---

## 🚀 How to Run the App from GitHub

### 1. Clone the Repository
```bash
git clone https://github.com/deepalideepu562-stack/IDT-prototype.git
cd IDT-prototype
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start the Server
```bash
npm start
```
*Or directly with Node:*
```bash
node server.js
```

### 4. Open in Your Browser
Open [http://localhost:3000](http://localhost:3000) in your web browser.

---

## 🌐 How to Deploy Live on the Web (Free)

Because this app has a dynamic Node.js backend (`server.js` with APIs for orders, auth, and enquiries), you can host it live online using **Render** (free):

1. Go to [Render.com](https://render.com) and sign in with your GitHub account.
2. Click **New +** > **Web Service**.
3. Select your repository: `deepalideepu562-stack/IDT-prototype`.
4. Configure settings:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
5. Click **Create Web Service**.
Render will build and give you a live public URL (e.g., `https://idt-prototype.onrender.com`) that anyone can access!

---

## 🔑 Demo Login Accounts

| Role | Email | Password | Details |
| :--- | :--- | :--- | :--- |
| **Customer** | `customer@veggies.com` | `customer123` | Priya Sharma (Browse veggies, Cart, Orders, Enquiries) |
| **Vendor** | `vendor@veggies.com` | `vendor123` | Ramesh Patel (*Green Fresh Veggies*, Gandhi Road) |
| **Vendor 2** | `lakshmi@veggies.com` | `vendor123` | Lakshmi Devi (*Lakshmi Vegetables*, Station Road) |

---

## ✨ Features

- **Separate Portals**: Dedicated authentication and dashboard flows for Vendors and Customers.
- **Customer Shopping**:
  - Live search and category filters.
  - Image cards with real-time stock indicators.
  - Quantity selection and dynamic shopping cart with auto-calculated totals.
  - Choose between **🏪 Shop Pickup** (Free) and **🚚 Home Delivery** (₹30, or Free over ₹200).
  - Track live order status.
- **Vendor Management**:
  - Add, edit, and delete vegetable listings.
  - Automatic alerts for unsold vegetables ($\ge 2$ days) and expiry date warnings.
  - Reply to customer enquiries with status updates (*Accepted* / *Rejected*).
- **Vendor Shop Profiles & Directions**:
  - View individual vendor shop details: operating hours, stall address, phone number.
  - One-click **Google Maps Directions** link to locate stalls in person.

