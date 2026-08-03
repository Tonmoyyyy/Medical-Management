# MEDI-LIFE — Medical Management System

A desktop application built with Java Swing for managing basic hospital/clinic operations — patient records, medicine inventory, and user accounts.

## Features
- **Sign Up / Sign In** — user account creation and login
- **Home Page** — central navigation hub (About, Companies, Sign In, Sign Up)
- **Patient Info & Patient List** — add, view, and manage patient records in a table view
- **Medicine** — manage medicine records (add/delete) in a table view
- **Profile** — user profile management
- **About / Companies** — informational pages with company/team details
- Data persistence via local file storage (`FileWriter`/`FileReader`)

## Tech Stack
- Java
- Java Swing (GUI) — `JFrame`, `JPanel`, `JTable`, `JTextField`, etc.
- File I/O for data storage

## Project Structure
```
src/
 ├── Main.java            # entry point
 ├── HomePage.java         # main navigation page
 ├── SIGN_IN.java          # login
 ├── SIGN_UP.java          # registration
 ├── Patient_INFO.java     # patient record entry
 ├── PatientLIST.java      # patient records table/list
 ├── Medicine.java         # medicine records
 ├── Profile.java          # user profile
 ├── About.java            # about page
 ├── Companies.java        # companies/info page
 └── Details.java
```

## How to Run
1. Open the project in IntelliJ IDEA (or any Java IDE)
2. Make sure JDK is configured
3. Run `Main.java`

## Note
This project was built as a coursework/learning project to practice Java Swing GUI development and file-based data handling.
