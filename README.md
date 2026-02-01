🗳️ Electronic Voting System (SRC Elections)
📌 Project Overview

This project is an automated Electronic Voting System designed to improve the efficiency, accuracy, and integrity of SRC elections. The system replaces manual ballot counting with a Java-based desktop application that records votes securely and prevents duplicate voting using unique student numbers.

The application is built using Java Swing (JFrame) and follows a simple but effective design where voters participate using their student numbers, while administrative functions are protected through a separate admin login.

🎯 Key Features

Student number–based voting to prevent duplicate votes

One-vote-per-student enforcement

Separate admin authentication and dashboard

Automated vote recording and tallying

Simple, clean desktop user interface using Java Swing

🧠 System Design

Voter Login: Students enter their student number to proceed to voting. The system checks the database to ensure the student has not already voted.

Admin Login: Administrators authenticate using an admin ID and password to manage the election.

Vote Integrity: Student numbers are stored uniquely in the database to ensure each voter can only vote once.

🛠️ Technologies Used

Java

Java Swing (JFrame)

NetBeans IDE

JDBC

SQLite / MySQL (database)

📂 Application Modules

Voter Login Frame

Admin Login Frame

Voting Frame

Admin Dashboard

Database Management Layer

🚀 How to Run the Project

Clone the repository

Open the project in NetBeans IDE

Configure the database connection

Run the application from the main JFrame

🔒 Security Considerations

Unique student number enforcement prevents multiple voting

Admin access restricted via authentication

Database constraints ensure data integrity

🔮 Future Improvements

Password hashing and encryption

Audit logs for voting activity

Results export (PDF/CSV)

Client-server deployment

Biometric or OTP-based voter verification

👨‍💻 Author

Mulisa Lukoto
Computer Engineering Graduate
