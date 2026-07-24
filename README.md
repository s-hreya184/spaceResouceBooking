# Space-Resource Booking System
A database-first Java Swing desktop application designed for convenient meeting room, conference hall, and equipment booking.
This project was built to demonstrate robust RDBMS features, transaction integrity, normalization, and relational query design.
---
## 📺 Demo
[Watch the Project Demo Video](https://drive.google.com/file/d/1z0lvKEV80YmjESTtp-gDf9dGviXsgGvC/view?usp=sharing)
---
## Key Features
* **User Dashboard**: Standard users can search for available spaces/resources, make real-time combined bookings, view and pay for bookings, and submit reviews.
* **Admin Panel**: Administrators can manage resource inventory, update hourly rates, and clean up historical maintenance schedules.
* **Conflict Prevention**: Built-in validation checks for scheduling conflicts and resource quantity availability.
* **Analytical Reporting**: Admin reports dashboard showcasing monthly revenue, unused resources, and top-rated spaces.
---
## Tech Stack
* **Language**: Java SE 21 (Swing GUI)
* **Database**: MySQL 8.x
* **Driver**: MySQL Connector/J
---
### Entity-Relationship (ER) Diagram
```mermaid

2. Run the SQL statements inside [schema.sql](schema.sql). This will build the database (`spacebooking`), create all tables, stored procedures, views, triggers, and seed initial test data.
3. Open `SpaceResourceBooking/DBManager.java` and edit your database credentials:
   ```java
   private static final String USERNAME = "root";
   private static final String PASSWORD = "your_mysql_password";
   ```
### 3. Running the Project
#### Option A: Running in Eclipse IDE
1. Open Eclipse.
2. Import the project: **File -> Import... -> General -> Existing Projects into Workspace** -> Point to the root directory and click **Finish**.
3. Configure Build Path: Ensure the MySQL Connector JAR is added to your project's build path libraries.
4. Run [AuthGUI.java](SpaceResourceBooking/AuthGUI.java) as a Java Application.
#### Option B: Running in VS Code
1. Open the project folder in VS Code.
2. Ensure you have the **Extension Pack for Java** installed.
3. Add the MySQL Connector JAR to the **Referenced Libraries** in the Java Projects panel.
4. Navigate to [AuthGUI.java](SpaceResourceBooking/AuthGUI.java) and click **Run**.
#### Option C: Running via Command Line
1. Place your `mysql-connector-j-8.x.x.jar` in the root folder.
2. Compile the source:
   ```bash
   mkdir bin
   javac -d bin -cp "mysql-connector-j-8.x.x.jar" SpaceResourceBooking/*.java
   ```
3. Run the compiled application:
   ```bash
   java -cp "bin;mysql-connector-j-8.x.x.jar" SpaceResourceBooking.AuthGUI
   ```
---
## Demo Login Credentials
Seed accounts created during setup:
* **Admin User**: `admin@booking.com` (Password: `admin123`)
* **Standard User**: `john@booking.com` (Password: `john123`)
---
## Team Members
* **Shreya Babar** - [@s-hreya184](https://github.com/s-hreya184)
* **Srushti Kotgire**
* **Vidhisha Kulkarni**
* **Gauri Patil**
