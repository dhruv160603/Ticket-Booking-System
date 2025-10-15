# 🎟 Ticket Booking System

A full-stack web application for booking tickets (movies, concerts, travel, etc.) built with **Spring Boot (Backend)** and **React.js (Frontend)**.  
The system uses **multithreading and concurrency control** to ensure fair seat allocation — preventing multiple users from booking the same seat at the same time.

---

## 🚀 Features
- 🔐 User Authentication – Register, login, and manage accounts.
- 📅 Event Management – View upcoming events with available seats.
- 🎫 Real-Time Seat Locking – A seat can only be selected by one user at a time.
- 💳 Booking & Payment Simulation – Confirm reservations and simulate payments.
- 🛠 Admin Panel – Manage events, bookings, and users.
- ⚡ Concurrency Handling – Multithreading ensures no double-booking.

---

## 🏗 Tech Stack
- **Frontend:** React.js
- **Backend:** Spring Boot, Java Concurrency (Locks/Synchronized)  
- **Database:** MySQL
- **Tools:** Maven, Postman, Git

---

## 📂 Project Structure
```
ticket-booking-system/
│
├── backend/ # Spring Boot backend
│ ├── src/main/java/... # Controllers, Services, Models
│ ├── src/main/resources/ # application.properties
│ └── pom.xml # Maven dependencies
│
├── frontend/ # React frontend
│ ├── public/ # Static files
│ ├── src/ # Components, Pages, API calls
│ └── package.json # Dependencies
│
└── README.md # Project documentation
```


---

## 🖥 How It Works
1. **Users browse events** → Select available seats.  
2. **Seat Locking Mechanism** → Once a seat is selected, it’s locked using Java multithreading until the user confirms or releases it.  
3. **Booking Confirmation** → System checks availability and stores the booking in the database.  
4. **Admin Management** → Admin can add events, monitor bookings, and manage users.


---

## 🎯 Future Enhancements
- ✅ JWT-based authentication & authorization  
- ✅ Online payment gateway integration  
- ✅ Email/SMS booking confirmation  
- ✅ Microservices-based architecture for scalability

