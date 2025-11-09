
# Service Desk MERN Application

Welcome to the **Service Desk MERN (MongoDB, Express, React, Node.js)** application!
This project is developed by **Himanshu Patro** and provides a complete support ticket management system built using the MERN stack.

---

## 📚 Table of Contents

* [Description](#description)
* [Features](#features)
* [Installation](#installation)
* [Usage](#usage)
* [Technologies Used](#technologies-used)
* [Contributing](#contributing)
* [License](#license)

---

## 🧾 Description

The **Service Desk MERN Application** is a web-based support system designed to streamline ticket management for users and administrators.
It enables users to raise service or support tickets while allowing admins to manage, update, and resolve them efficiently — all through a clean and responsive interface.

---

## ✨ Features

* 🔐 **User Authentication & Authorization** (JWT-based login/signup)
* 🎫 **Create, View & Manage Tickets**
* 🧑‍💼 **Admin Dashboard for Ticket Management**
* 🕒 **Real-Time Ticket Status Updates**
* 📱 **Responsive and Modern UI using React & Tailwind CSS**
* 💬 **Alerts and Notifications for Key Actions**

---

## ⚙️ Installation

Follow these steps to run the application locally:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/hopstreax/Service_Desk_Application.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd Service_Desk_Application
   ```

3. **Install dependencies for both client and server:**

   ```bash
   # Install server dependencies
   npm install

   # Move into client directory and install frontend dependencies
   cd client
   npm install
   ```

4. **Set up environment variables:**

   * Rename `.env.example` to `.env` in both the `server` and `client` directories.
   * Add your configuration values:

     ```bash
     MONGO_URI = your_mongodb_connection_string
     JWT_SECRET = your_jwt_secret_key
     PORT = 5000
     ```

5. **Run the development server (from root directory):**

   ```bash
   # Run both client and server concurrently
   npm run dev

   # OR start individually
   npm run server   # for backend
   npm run client   # for frontend
   ```

6. **Access the app:**
   Open your browser and visit → [http://localhost:3000](http://localhost:3000)

---

## 🧑‍💻 Usage

* Register or login to access the dashboard.
* Create a new ticket with issue details.
* Track your ticket’s progress and view status updates.
* Admin users can view, assign, update, or close tickets.
* Get notified about status changes and updates in real time.

---

## 🛠️ Technologies Used

* **MongoDB** – NoSQL database for data storage
* **Express.js** – Backend framework for API handling
* **React.js** – Frontend library for building the UI
* **Node.js** – Runtime environment for server-side logic
* **Tailwind CSS** – Styling and responsive design
* **bcrypt.js** – Password hashing for security
* **JWT (JSON Web Tokens)** – Authentication and authorization

---

## 🤝 Contributing

Contributions are welcome!
If you’d like to improve the app, fix a bug, or suggest new features, feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

### 👋 Developed by

**Himanshu Patro**
*Computer Science & Information Technology Student @ ITER, SOA University*

