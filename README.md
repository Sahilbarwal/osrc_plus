# OSRC Plus – Workforce Management & Attendance Tracker

A Flutter-based workforce management application designed to simplify employee management, attendance tracking, construction-site organisation and salary calculations.

OSRC Plus provides separate interfaces for administrators and workers, helping organise day-to-day workforce operations through a mobile application.

## 1. Project Overview

Managing construction workers across different activities requires keeping track of employee details, daily attendance, advances and salary calculations.

OSRC Plus aims to bring these activities together in one application, reducing dependence on scattered manual records and making workforce information easier to organise.

## 2. Application Screenshots

The following screenshots demonstrate the user interface and key functionalities of OSRC Plus.

### Worker Management

<p align="center">
  <img src="Osrc_Results%28outputs%29/3.jpeg" width="300" alt="Workers List">
</p>

### Attendance Management

<p align="center">
  <img src="Osrc_Results%28outputs%29/5.jpeg" width="300" alt="Attendance Management">
</p>

### Salary Management

<p align="center">
  <img src="Osrc_Results%28outputs%29/6.jpeg" width="300" alt="Monthly Salary Report">
</p>

### Construction Site Management

<p align="center">
  <img src="Osrc_Results%28outputs%29/8.jpeg" width="300" alt="Sites Screen">
</p>

<p align="center">
  <img src="Osrc_Results%28outputs%29/9.jpeg" width="300" alt="Add New Site">
</p>

## 3. Key Features

### User Authentication
- Login and registration screens.
- Separate Admin and Worker roles.
- Role-based dashboard navigation.
- Logout functionality.

### Worker Management
- Add and manage worker records.
- Store worker names and phone numbers.
- Set daily salary rates.
- Categorise workers, including Labour, Electrician, Carpenter, Mason, Plumber, Painter and Supervisor.

### Attendance Management
- Mark worker attendance.
- Record attendance dates and times.
- Capture attendance photographs using the device camera.
- Store attendance records locally using Hive.
- View worker attendance history.
- Delete individual attendance records.

### Construction Site Management
- Add construction sites with optional location details.
- Maintain site records.
- Select images from the gallery or capture them using the camera.
- Select or record videos.
- Preview and organise site media.

*Note: The current site-media upload implementation is a placeholder and does not yet upload files to Firebase Storage.*

### Salary Management
- Calculate salary using attendance records and daily salary rates.
- Generate monthly salary reports.
- View effective attendance days.
- Account for full-day and half-day attendance.
- Track advance payments.
- Calculate net payable amounts.

### Advance Management
- Record advances issued to workers.
- Add optional notes explaining advances.
- View advance history.
- Calculate total advances and remaining salary.

## 4. User Roles

| Administrator | Worker |
|---|---|
| Manage workers | Mark attendance |
| Manage construction sites | View attendance history |
| Review attendance | Access worker dashboard |
| Generate salary reports | |
| Manage workforce records | |

## 5. Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter |
| Programming Language | Dart |
| State Management | Provider |
| Local Database | Hive |
| Cloud Database Dependency | Cloud Firestore |
| Firebase Integration Dependency | Firebase Core |
| File and Image Handling | Image Picker |
| Permissions | Permission Handler |
| PDF Generation | PDF |
| Printing | Printing |
| CSV Processing | CSV |
| Date Formatting | Intl |

## 6. Application Architecture

The project follows a modular Flutter architecture.

```text
OSRC Plus
   |
   ├── Screens
   |    ├── Authentication
   |    ├── Admin Dashboard
   |    ├── Worker Dashboard
   |    ├── Attendance
   |    ├── Worker Management
   |    ├── Site Management
   |    └── Salary Management
   |
   ├── Providers
   |    ├── Auth Provider
   |    ├── Attendance Provider
   |    ├── Site Provider
   |    └── Salary Provider
   |
   ├── Models
   |    ├── User Model
   |    ├── Attendance Model
   |    ├── Site Model
   |    └── Salary Model
   |
   ├── Services
   |    ├── Authentication
   |    ├── Attendance
   |    ├── Site
   |    └── Salary
   |
   ├── Utils
   |    ├── Image Helper
   |    ├── Storage Helper
   |    └── Permission Helper
   |
   └── Widgets
        ├── Custom Text Fields
        ├── Buttons
        └── Reusable Cards
```

## 7. Local Storage

The application uses Hive for local attendance persistence.

Attendance records include:
- Worker name
- Attendance date
- Attendance time
- Local image file path

Worker, site and advance information currently use in-memory collections in parts of the application. These records are not yet backed by a fully implemented cloud database.

## 8. Salary Calculation

The salary calculation uses the following logic:

- Present day = 1 full attendance day.
- Half day = 0.5 attendance day.

**Gross Salary**

`Effective Attendance Days × Daily Salary Rate`

**Net Pay**

`Gross Salary − Total Advances`

The monthly salary report uses the selected month and year to calculate attendance-based salary.

## 9. Getting Started

### Prerequisites
- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Android emulator or physical Android device

### Clone the Repository

```bash
git clone https://github.com/Sahilbarwal/osrc_plus.git
cd osrc_plus
```

### Install Dependencies

```bash
flutter pub get
```

### Run the Application

```bash
flutter run
```

## 10. Future Enhancements

- Integrate Firebase Authentication.
- Implement Firestore-based cloud persistence.
- Integrate Firebase Storage for site photographs and videos.
- Synchronise attendance records across devices.
- Improve salary and payment reporting.
- Add PDF and CSV export workflows.
- Strengthen role-based access and data security.

## 11. Project Links

**GitHub Repository:** https://github.com/Sahilbarwal/osrc_plus

---

*OSRC Plus – Simplifying workforce management, attendance and salary tracking.*
