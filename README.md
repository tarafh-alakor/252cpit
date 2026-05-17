# Weam - Inclusive Care Coordination Platform

Weam is a Java Swing desktop application focused on the mother dashboard for organizing child care information, appointments, reports, notifications, and the child care team.

## Main Features

- Mother-only dashboard
- Mother profile management
- Child profile management with edit and add another child
- Reports management
- Appointment management
- Notifications dashboard
- Care team page with add member feature
- Strategy-based report search

## Design Patterns Used

| Pattern | Category | Usage in Weam |
|---|---|---|
| Factory Method | Creational | Creates the mother user object and keeps object creation separate from the UI |
| Facade | Structural | Gives the UI one simple class to access system operations |
| Observer | Behavioral | Updates the notification panel automatically when changes happen |
| Strategy | Behavioral | Allows searching reports by content, author, role, or child name |

## How to Run

Run the main class:

```text
app.CareConnectApp
```

Or using Maven:

```bash
mvn exec:java
```

## Java Version

Java 17 is used for better compatibility.

## Professional Improvements Added

- Added real Strategy Pattern integration inside the Search page.
- Added `SearchContext` to make the Strategy Pattern clearer.
- Added more search strategies: content, author, role, and child name.
- Added input validation to prevent empty fields and invalid numbers.
- Protected repository lists using unmodifiable lists.
- Replaced Settings with a Profile page for mother information.
- Added editable mother profile information.
- Added editable child profile information and the ability to add another child.
- Added Care Team member creation for Doctor, Speech Therapist, Father, Teacher, Shadow Teacher, and Other.
- Removed State Pattern from the active project scope to keep the project simpler and focused.
- Added this clean README file for documentation.
