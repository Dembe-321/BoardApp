# BoardAppDB - Board Management System

**Course:** Software Development 2B (SOD226C)  
**Institution:** Central University of Technology (CUT)  
**Qualification:** Diploma in Information Technology  
**Lecturer:** Mr P Kruger  
**Assessment:** Practical Assessment 2 (2026)

## 📝 Project Overview
This project is an ASP.NET Core MVC web application named **BoardAppDB**. It is designed to manage a database of microcontroller boards. The application replaces the static list from Practical Assessment 1 by implementing a fully functional SQLite database using Entity Framework Core. 

The system allows users to perform full CRUD (Create, Read, Update, Delete) operations on board records while following strict MVC design patterns, the Repository Pattern, and Dependency Injection.

## 👥 Group Members
*CRITICAL: Your student numbers must be in the file headers of your .cs files AND documented here to avoid a 10% deduction.*

| Student Name | Student Number | Role |
| :--- | :--- | :--- |
| [Group Leader Name] | [Student Number] | Group Leader |
| [Group Member 2 Name] | [Student Number 2] | Developer |
| [Group Member 3 Name] | [Student Number 3] | Developer |
*(Ensure the project folder name is the Group Leader's student number as per instructions)*

## ✨ Features Implemented
- **Database Integration:** Connected to a local SQLite database (`BoardAppDB.db`) using Entity Framework Core (.NET 8.0).
- **Repository Pattern:** Utilizes `IBoard` and `BoardRepo` to decouple data access from the controllers.
- **Dependency Injection:** `BoardContext`, `DBInitializerRepo`, and `BoardRepo` are registered and injected via `Program.cs`.
- **Data Seeding:** The `DBInitializerRepo` automatically creates the database and seeds exactly 10 specific boards (e.g., Espressif, STMicroelectronics) if the table is empty.
- **Custom Validation:** Carried over the `VerifyFlashSizeAttribute` from PA1 to validate the Flash size.
- **State Management (ViewBag):** Utilizes `ViewBag.ShowAdd`, `ShowSave`, and `ShowDelete` to dynamically hide buttons after a successful operation, preventing duplicate submissions.
- **Decimal Handling in SQLite:** Implemented `.HasConversion<double>()` in `OnModelCreating` to ensure the `Price` property sorts and compares correctly in SQLite.

## 🛠️ Tech Stack & Architecture
- **Framework:** ASP.NET Core MVC (.NET 8.0)
- **Language:** C#
- **Database:** SQLite
- **ORM:** Entity Framework Core
- **IDE:** Visual Studio 2022 (or later)

## 📁 Project Structure
```text
BoardAppDB/
├── BoardAppDB.sln
├── BoardAppDB/
│   ├── BoardAppDB.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Database/
│   │   └── BoardAppDB.db (Created on first run)
│   ├── Controllers/
│   │   ├── BoardController.cs
│   │   └── HomeController.cs
│   ├── Data/
│   │   └── BoardContext.cs
│   ├── Infrastructure/
│   │   └── VerifyFlashSizeAttribute.cs
│   ├── Interfaces/
│   │   ├── IBoard.cs
│   │   └── IDBInitializer.cs
│   ├── Models/
│   │   ├── Board.cs
│   │   └── ErrorViewModel.cs
│   ├── Repositories/
│   │   ├── BoardRepo.cs
│   │   └── DBInitializerRepo.cs
│   └── Views/
│       ├── Board/ (Create, Delete, Details, Edit, Index)
│       └── Home/

Database Setup Notes
Connection String: Data Source=Database/BoardAppDB.db (Note: using a forward slash / for cross-platform compatibility, as required).

Folder Requirement: The Database folder must be created manually in the project root before running the app.

Decimal Fix: Because SQLite does not natively support decimal, EF Core will store it as text unless configured otherwise. We applied .HasConversion<double>() in BoardContext.cs to allow correct sorting (e.g., ensuring 129.00 comes after 99.00).

How to Run the Application
Prerequisites
Visual Studio 2022 (with the "ASP.NET and web development" workload installed).

.NET 8.0 SDK or later.

Step-by-Step Instructions
1. Open the Solution
Double-click the BoardAppDB.sln file to open the project in Visual Studio.

2. Restore NuGet Packages
Visual Studio should do this automatically. If it doesn't, right-click the solution in the Solution Explorer and select Restore NuGet Packages. Ensure you have the latest versions of Microsoft.EntityFrameworkCore.Sqlite and Microsoft.EntityFrameworkCore.Tools for .NET 8.0.

3. Check the Database Folder
Verify that a folder named Database exists in the root of the BoardAppDB project. If it is missing, create it. (SQLite will create the .db file, but it will fail if the folder does not exist).

4. Run the Application
Press F5 (or click the green "Start" button at the top of Visual Studio) to build and run the application.

The application will automatically create the database, seed the 10 boards, and open in your default web browser.

5. Navigating the App

Click on "Board Maintenance" in the top navigation bar to view the list of boards.

Use the "Add new board", "Edit", "Details", and "Delete" links to test the CRUD functionality.
