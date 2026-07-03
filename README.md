# voltpay
# ⚡ VoltPay — Smart Electricity Bill Management & Payment Portal

**VoltPay** is a modern, dynamic, single‑page Electricity Bill Management System that lets consumers monitor consumption, calculate bills instantly, pay online (demo), download digital receipts, and manage multiple connections from a single dashboard. Built with pure HTML5, CSS3, and Vanilla JavaScript — no frameworks, no dependencies.

![VoltPay Screenshot](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue) ![Made With](https://img.shields.io/badge/Made%20With-HTML%2FCSS%2FJS-orange)

---

## ✨ Features

### 🔐 Authentication & Profiles
- **Consumer Registration** with full details (name, consumer number, email, password).
- **Secure Login** using email/consumer number and password.
- **Demo Account** pre‑loaded: `demo@voltpay.com` / `demo123`
- All data persists automatically in the browser’s `localStorage`.

### 📊 Live Dashboard
- Real‑time stat cards: current bill, units consumed, payment status, meter reading, last payment, open complaints.
- Animated meter reading counter that simulates incremental updates.

### ⚡ Smart Bill Calculator
- Adjust previous/current readings, rate per unit, fixed charges, fuel charges, and tax rate.
- Instant, automatic recalculation of energy charge, tax, and total amount.
- Quick estimator widget on the landing page.

### 💳 Billing & Payment Flow
- Detailed bill view with all line items (previous/current reading, units, amount, due date).
- One‑click “Pay Now” for pending bills.
- Demo payment gateway supporting UPI, Debit Card, Credit Card, and Net Banking.
- Generates a printable digital receipt with transaction ID and QR code placeholder.

### 📈 Usage Analytics
- Interactive bar chart (Canvas API) showing monthly consumption for the last 6 months.
- Automatically calculates and displays estimated next bill.

### 🔧 Complaint Center
- Submit complaints by type (Power Failure, Meter Fault, High Bill, etc.).
- Track complaint status (Open / Resolved) in a dynamic list.

### 📱 Fully Responsive
- Optimized for desktop, tablet, and mobile devices.
- Fluid grid layouts, sticky navbar, and touch‑friendly inputs.

### 🎨 Premium Dark Electric UI
- Glassmorphism cards with backdrop blur.
- Animated electric particle network canvas background.
- Neon blue + yellow accent palette.
- Smooth page transitions and micro‑interactions.

---

## 🚀 Live Demo

Open `index.html` directly in any modern browser. No server or build step required.

> 💡 **Demo Login**:  
> Email: `demo@voltpay.com`  
> Password: `demo123`

---

## 🛠️ Technology Stack

| Layer        | Technology                          |
| ------------ | ----------------------------------- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript     |
| **Charts**   | Canvas API (no external libraries)  |
| **Storage**  | Browser LocalStorage                |
| **Icons**    | Emoji & Unicode symbols             |
| **Fonts**    | System font stack (`Segoe UI`, `Poppins`) |

> No Bootstrap, Tailwind, React, or any other framework — pure hand‑crafted code.

---

## 📂 Folder Structure
