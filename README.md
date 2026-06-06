<h1 align="center">🚗 GoTogether Smart Ride Sharing System</h1>

<p align="center">
A Java and MySQL based ride-sharing platform that enables passengers and drivers to connect, book rides, manage trips, and support efficient shared transportation.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Java-Swing-orange">
<img src="https://img.shields.io/badge/MySQL-Database-blue">
<img src="https://img.shields.io/badge/JDBC-Connectivity-green">
<img src="https://img.shields.io/badge/GitHub-Version%20Control-black">
</p>

<hr>

<h2>📌 Table of Contents</h2>

<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#business-problem">Business Problem</a></li>
<li><a href="#features">Features</a></li>
<li><a href="#tools-and-technologies">Tools & Technologies</a></li>
<li><a href="#project-structure">Project Structure</a></li>
<li><a href="#database-structure">Database Structure</a></li>
<li><a href="#er-diagram">ER Diagram</a></li>
<li><a href="#screenshots">Screenshots</a></li>
<li><a href="#login-information">Login Information</a></li>
<li><a href="#how-to-run">How To Run</a></li>
<li><a href="#future-improvements">Future Improvements</a></li>
<li><a href="#team-members">Team Members</a></li>
<li><a href="#contact">Author & Contact</a></li>
</ul>

<hr>

<h2 id="overview">📖 Overview</h2>

<p>
GoTogether is a Smart Ride Sharing System designed to facilitate ride booking and ride management for passengers and drivers.
</p>

<p>
The platform allows drivers to publish rides, manage ride details, track bookings, and update ride status. Passengers can search available rides, book seats, manage bookings, and provide ratings and feedback.
</p>

<p>
The system is implemented using Java Swing for the user interface and MySQL for data storage, with JDBC used for database connectivity.
</p>

<p>
The application supports three primary user roles:
</p>

<ul>
<li>👨‍💼 Admin</li>
<li>🚗 Driver</li>
<li>👤 Passenger</li>
</ul>

<p>
The system promotes cost-effective travel, reduces traffic congestion, and encourages efficient vehicle utilization through shared rides.
</p>

<hr>

<h2 id="business-problem">💼 Business Problem</h2>

<p>
Daily commuting often suffers from:
</p>

<ul>
<li>High transportation costs</li>
<li>Traffic congestion</li>
<li>Underutilized vehicle capacity</li>
<li>Difficulty finding trusted ride-sharing options</li>
<li>Lack of centralized ride management</li>
</ul>

<p>
GoTogether addresses these challenges by providing:
</p>

<ul>
<li>Ride scheduling and management</li>
<li>Passenger-driver matching</li>
<li>Online ride booking</li>
<li>Seat availability tracking</li>
<li>Rating and feedback system</li>
<li>Secure role-based access control</li>
</ul>

<hr>

<h2 id="features">✨ Features</h2>

<h3>👨‍💼 Admin</h3>

<ul>
<li>Manage users</li>
<li>Monitor ride activity</li>
<li>View platform information</li>
<li>Maintain system records</li>
<li>Monitor bookings and rides</li>
</ul>

<h3>🚗 Driver</h3>

<ul>
<li>Publish rides</li>
<li>Manage rides</li>
<li>View booking requests</li>
<li>Track ride details</li>
<li>Update ride information</li>
<li>View passenger information</li>
</ul>

<h3>👤 Passenger</h3>

<ul>
<li>Search available rides</li>
<li>Book seats</li>
<li>Cancel bookings</li>
<li>View ride history</li>
<li>Provide ratings and reviews</li>
<li>Track booking status</li>
</ul>

<hr>

<h2 id="tools-and-technologies">🛠️ Tools & Technologies</h2>

<table>
<tr>
<th>Technology</th>
<th>Purpose</th>
</tr>

<tr>
<td>Java</td>
<td>Core Application Development</td>
</tr>

<tr>
<td>Java Swing</td>
<td>GUI Development</td>
</tr>

<tr>
<td>MySQL</td>
<td>Database Management</td>
</tr>

<tr>
<td>JDBC</td>
<td>Database Connectivity</td>
</tr>

<tr>
<td>IntelliJ IDEA</td>
<td>Development Environment</td>
</tr>

<tr>
<td>Git & GitHub</td>
<td>Version Control & Project Hosting</td>
</tr>

<tr>
<td>SQL Triggers</td>
<td>Database Automation</td>
</tr>
</table>

<hr>

<h2 id="project-structure">📁 Project Structure</h2>

<pre>
gotogether-smart-ride-sharing-system/
│
├── docs/
│   ├── screenshots/
│   │   ├── HomePage.png
│   │   ├── DriverLogin.png
│   │   ├── DriverDashboard.png
│   │   ├── PassengerDashboard.png
│   │   ├── BookingPage.png
│   │   ├── AdminDashboard.png
│   │   └── ErDiagram.png
│   │
│   └── ER_diagram.pdf
│
├── sql/
│   ├── schema.sql
│   └── triggers.sql
│
├── src/
│   ├── db/
│   ├── service/
│   ├── ui/
│   └── Main.java
│
├── lib/
├── README.md
└── GoTogetherProject.iml
</pre>

<hr>

<h2 id="database-structure">🗄️ Database Structure</h2>

<h3>Database Name</h3>

<ul>
<li><b>gotogether_db</b></li>
</ul>

<h3>Main Tables</h3>

<ul>
<li>USER</li>
<li>USER_PHONE</li>
<li>PASSENGER</li>
<li>DRIVER</li>
<li>ADMIN</li>
<li>ADMIN_MANAGES_USER</li>
<li>VEHICLE</li>
<li>RIDE</li>
<li>BOOKING</li>
<li>PAYMENT</li>
<li>RATING</li>
</ul>


<h3>Implemented Triggers</h3>

<h4>🚗 Reduce Seats After Booking</h4>

<p>
Automatically decreases available ride seats whenever a passenger successfully books a ride.
</p>

<h4>🚗 Check Seat Availability Before Booking</h4>

<p>
Prevents passengers from booking more seats than currently available.
</p>

<h4>🚗 Restore Seats After Cancellation</h4>

<p>
Automatically restores ride seats when a confirmed booking is cancelled.
</p>

<hr>

<h2 id="er-diagram">📊 ER Diagram</h2>

<p align="center">
<img src="docs/screenshots/ErDiagram.png" width="900">
</p>

<p>
The ER Diagram represents the complete ride-sharing ecosystem including users, drivers, passengers, rides, bookings, vehicles, payments, ratings, and administrative controls.
</p>

<hr>

<h2 id="screenshots">🖥️ Screenshots</h2>

<h3>🏠 Home Page</h3>

<img src="docs/screenshots/HomePage.png" width="900">

<h3>🔐 Driver Login Page</h3>

<img src="docs/screenshots/DriverLogin.png" width="900">

<h3>🚗 Driver Dashboard</h3>

<img src="docs/screenshots/DriverDashboard.png" width="900">

<h3>👤 Passenger Dashboard</h3>

<img src="docs/screenshots/PassengerDashboard.png" width="900">

<h3>📖 Ride Booking Page</h3>

<img src="docs/screenshots/BookingPage.png" width="900">

<h3>👨‍💼 Admin Dashboard</h3>

<img src="docs/screenshots/AdminDashboard.png" width="900">

<hr>

<h2 id="login-information">🔑 Login Information</h2>

<p>
The application supports three types of users:
</p>

<ul>
<li>Admin</li>
<li>Driver</li>
<li>Passenger</li>
</ul>

<h3>👨‍💼 Admin Login</h3>

<pre>
Admin ID    : 101
</pre>

<h3>🚗 Driver Login IDs</h3>

<pre>
1
2
6
10
</pre>

<h3>👤 Passenger Login IDs</h3>

<pre>
3
4
5
7
8
9
</pre>

<p>
Use the sample records inserted through schema.sql for testing and demonstration purposes.
</p>

<hr>

<h2 id="how-to-run">🚀 How To Run</h2>

<h3>Requirements</h3>

<ul>
<li>Java 17 or later</li>
<li>MySQL Server</li>
<li>IntelliJ IDEA (Recommended)</li>
<li>MySQL JDBC Driver</li>
</ul>

<h3>Step 1: Clone Repository</h3>

<pre>
git clone https://github.com/parveenbuilds/gotogether-smart-ride-sharing-system.git
</pre>

<h3>Step 2: Create Database</h3>

<p>
Open MySQL Workbench and execute:
</p>

<pre>
CREATE DATABASE gotogether_db;
USE gotogether_db;
</pre>

<h3>Step 3: Execute Database Schema</h3>

<p>
Run:
</p>

<pre>
sql/schema.sql
</pre>

<p>
This will create:
</p>

<ul>
<li>All Tables</li>
<li>Primary Keys</li>
<li>Foreign Keys</li>
<li>Constraints</li>
<li>Indexes</li>
<li>Sample Data</li>
</ul>

<h3>Step 4: Execute Triggers</h3>

<p>
Run:
</p>

<pre>
sql/triggers.sql
</pre>

<p>
This will create:
</p>

<ul>
<li>Reduce Seat Trigger</li>
<li>Seat Validation Trigger</li>
<li>Restore Seat Trigger</li>
</ul>

<h3>Step 5: Configure Database Connection</h3>

<p>
Open the database connection file and update:
</p>

<pre>
Database URL
Username
Password
</pre>

<p>
Example:
</p>

<pre>
jdbc:mysql://localhost:3306/gotogether_db
</pre>

<h3>Step 6: Open Project</h3>

<p>
Open the project using IntelliJ IDEA.
</p>

<h3>Step 7: Run Application</h3>

<p>
Run:
</p>

<pre>
Main.java
</pre>

<p>
The GoTogether Smart Ride Sharing System will launch successfully.
</p>

<hr>
<h2 id="future-improvements">📈 Future Improvements</h2>

<ul>
<li>Real-time ride tracking using GPS integration</li>
<li>Online payment gateway integration</li>
<li>Mobile application support (Android & iOS)</li>
<li>Ride recommendation system</li>
<li>Chat system between drivers and passengers</li>
</ul>

<hr>

<h2 id="team-members">👥 Team Members</h2>

<p>
This project was developed as a group project by a team of 3 members.
</p>

<table>
<tr>
<th>Name</th>
<th>Roll Number</th>
</tr>

<tr>
<td>Parveen Pal</td>
<td>2024409</td>
</tr>

<tr>
<td>Saransh Kumar Gupta</td>
<td>2024508</td>
</tr>

<tr>
<td>Raj Singh</td>
<td>2024452</td>
</tr>

</table>

<p>
<b>Team Size:</b> 3 Members
</p>

<hr>

<h2 id="contact">👤 Author & Contact</h2>

<p>
<b>Parveen Pal</b><br>
Computer Science Student @ IIIT Delhi<br>
</p>

<p>
📧 Email:
<a href="mailto:parveen29092000@gmail.com">
parveen29092000@gmail.com
</a>
</p>

<p>
💻 GitHub:
<a href="https://github.com/parveenbuilds">
parveenbuilds
</a>
</p>

<hr>

<h2>🎯 Key Learning Outcomes</h2>

<ul>
<li>Database Design & Normalization</li>
<li>ER Modeling</li>
<li>SQL Constraints & Triggers</li>
<li>JDBC Connectivity</li>
<li>Java Swing GUI Development</li>
<li>Role-Based System Design</li>
<li>Team Collaboration & Software Development</li>
</ul>

<hr>

<p align="center">
⭐ If you found this project useful, consider giving it a star!
</p>

<p align="center">
Made with ❤️ by Team GoTogether
</p>


