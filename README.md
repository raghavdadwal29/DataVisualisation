# 🚀 PULSE — Live Sales Operations Dashboard

A modern, responsive **real-time sales analytics dashboard** built using **HTML, CSS, JavaScript, and Chart.js**. The dashboard simulates a live e-commerce sales environment by generating synthetic transaction data and visualizing key business metrics with interactive charts.

---

## 📌 Features

* 📊 **Live KPI Cards**

  * Revenue
  * Orders
  * Average Order Value (AOV)
  * Conversion Rate

* 📈 **Real-Time Revenue Chart**

  * Rolling 60-second revenue stream
  * Updates every 2 seconds

* 🌍 **Regional Sales Distribution**

  * Doughnut chart showing live order volume by region

* 🛍 **Sales by Category**

  * Bar chart displaying units sold across product categories

* 📦 **Order Status Analytics**

  * Fulfilled
  * Pending
  * Failed

* 📋 **Live Transaction Report**

  * Displays the latest transactions
  * Includes Order ID, Region, Category, Amount, Status, and Time

* 📢 **Live Sales Ticker**

  * Continuously scrolling stream of recent sales

* ⏰ **Real-Time System Clock**

* 📤 **Data Export**

  * Export transactions as **CSV**
  * Export complete dashboard data as **JSON**

* 📱 **Responsive Design**

  * Optimized for desktop and tablet devices

---

## 🛠 Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Chart.js 4.x
* Google Fonts

  * Space Grotesk
  * Inter
  * JetBrains Mono

---

## 📂 Project Structure

```
project/
│
├── dashboard.html
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/pulse-dashboard.git
```

### 2. Open the project

Simply open `dashboard.html` in your preferred web browser.

No installation or build process is required.

---

## 📊 Dashboard Components

### KPI Cards

Displays important business metrics including:

* Revenue
* Orders
* Average Order Value
* Conversion Rate

---

### Revenue Stream

A live-updating line chart that visualizes revenue fluctuations over time.

---

### Region Split

Shows the distribution of orders across multiple regions:

* North America
* Europe
* Asia Pacific
* Latin America
* Middle East & Africa (MEA)

---

### Sales by Category

Displays sales performance for:

* Electronics
* Apparel
* Home & Garden
* Sports
* Beauty
* Toys
* Books
* Grocery

---

### Order Status

Tracks:

* Fulfilled Orders
* Pending Orders
* Failed Orders

---

### Transaction Report

A live table showing the latest transactions with:

* Order ID
* Region
* Category
* Amount
* Status
* Timestamp

---

## 📤 Export Functionality

The dashboard supports exporting generated data as:

* **CSV**
* **JSON**

These files are generated entirely on the client side.

---

## 🔄 Data Simulation

This project uses randomly generated synthetic e-commerce data to simulate a live sales environment.

The dashboard refreshes every **2 seconds**, updating:

* Revenue
* Orders
* Charts
* Transaction Table
* Sales Ticker

No backend or database is required.

---

## 🎯 Future Improvements

* Backend integration (Node.js / Express)
* Real database connectivity
* Authentication
* Dark/Light theme toggle
* Date range filters
* Product search
* Customer analytics
* Profit and expense tracking
* Live WebSocket updates
* PDF export

---

## 📸 Preview

Open `dashboard.html` in your browser to experience the live dashboard.

---

## 📄 License

This project is open source and available under the **MIT License**.

---

## 👨‍💻 Author

Created as a front-end dashboard project demonstrating real-time data visualization using HTML, CSS, JavaScript, and Chart.js.
