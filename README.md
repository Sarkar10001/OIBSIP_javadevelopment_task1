# OIBSIP_javadevelopment_task1
Here’s a GitHub-ready detailed README.md for the updated version of your OnlineReservationSystem code.


---

# 🚆 Online Reservation System (Java)

## 📌 Overview
The **Online Reservation System** is a simple console-based Java application that simulates train ticket booking and cancellation.  
Users must log in with a predefined **Login ID** and **Password** before accessing the system.

This program demonstrates:
- Basic **Java programming**
- **User input handling** with `Scanner`
- **Data storage** with `HashMap`
- **Menu-driven console applications**

---

## 🛠 Features
1. **Login Authentication**
   - Predefined credentials:  
     ```
     Login ID: Anirban
     Password: Sarkar123
     ```
   - Prevents unauthorized access.

2. **Train Reservation**
   - Inputs:
     - PNR Number
     - Passenger Name
     - Train Number & Name
     - Class Type
     - Date of Journey
     - Source & Destination
   - Stores details in memory.

3. **Cancellation**
   - Search by PNR number.
   - Displays booking details before deletion.
   - Confirms cancellation from the user.

4. **Menu-Driven Interface**
   - Easy navigation between Reservation, Cancellation, and Exit.

---

## 💻 Technologies Used
- **Java (Core Java)**
- `Scanner` — for reading user inputs.
- `HashMap` — for storing reservations in key-value pairs.

---

## 📂 Project Structure

📁 OnlineReservationSystem ├── OnlineReservationSystem.java └── README.md

---

## ▶️ How to Run

### 1. Save the Program
Save the code as `OnlineReservationSystem.java`.

### 2. Compile
```bash
javac OnlineReservationSystem.java

3. Run

java OnlineReservationSystem


---

📽 Demonstration

Login

Enter Login ID: Anirban
Enter Password: Sarkar123

✅ Successful login takes you to the main menu.


---

Making a Reservation

1. Reservation
2. Cancellation
3. Exit
Enter choice: 1
Enter PNR Number: 1001
Enter Name: Rahul Roy
Enter Train Number: 12345
Enter Train Name: Duronto Express
Enter Class Type: AC 2-Tier
Enter Date of Journey: 20-08-2025
From: Kolkata
To: Delhi
Reservation Successful.


---

Cancelling a Reservation

Enter choice: 2
Enter PNR Number: 1001
Details: Rahul Roy, 12345, Duronto Express, AC 2-Tier, 20-08-2025, Kolkata to Delhi
Confirm cancellation? (yes/no): yes
Cancellation Successful.


---

👨‍💻 Author

Anirban Sarkar
📍 Kolkata, India
🎓 Computer Engineering Student
hashtag
#oasisinfobyte
