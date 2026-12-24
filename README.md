# Hotel Management System

A desktop application for running a hotel, built with Java and JavaFX on an Oracle database.

## What it does

**For hotel staff**
- Sign in and manage a profile
- Search for available rooms
- Register clients and create reservations

**For administrators**
- Dashboard with totals for rooms, staff and clients
- Add and edit rooms
- Add and edit staff accounts
- View clients, reservations and a staff leaderboard

## Built with

- Java and JavaFX (FXML views)
- Oracle Database through JDBC
- ControlsFX and AnimateFX for the interface

## Project structure

| Folder | Contents |
|---|---|
| `src/Main` | Application entry point, data classes and database connection |
| `src/Controllers` | Screen controllers for administrators and staff |
| `src/Resources/VIEW` | FXML screens |
| `Reference Library`, `lib` | Bundled libraries |

## Running it

1. Start a local Oracle database (the app expects `localhost:1521`, service `xe`).
2. Create the tables from `src/gestion_hotel.sql`.
3. Set your database user and password in `src/Main/DataBaseConnection.java`.
4. Open the project in an IDE, add the bundled libraries, and run `src/Main/App.java`.
