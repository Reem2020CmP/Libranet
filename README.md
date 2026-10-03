# LibraNet

**HCI Deliverable 3** · [Course code and name] · The British University in Dubai

LibraNet is a responsive, installable web application for a library. It supports separate experiences for students, librarians and administrators: students can browse books by category, view book details and make purchase or booking requests, while librarians manage incoming requests from a dashboard.

> **Live demo:** [add your GitHub Pages link here]

---

## Table of Contents
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Team](#team)
- [Course Information](#course-information)

---

## Features

**Students**
- Login through a dedicated student page
- Browse books by category (e.g. Mathematics)
- View book details, then purchase or book
- Booking confirmation page
- Student dashboard and purchase history
- Notifications

**Librarians**
- Dedicated librarian login
- Librarian dashboard
- Booking request management

**Administrators**
- Dedicated admin login
- Add new librarian accounts

**General**
- Responsive layout for desktop and mobile
- Progressive Web App (PWA): web manifest and service workers for installability and offline support
- Client-side storage of book data using IndexedDB

---

## Screenshots

<!-- Replace these with real screenshots saved in a /screenshots folder -->

| Login | Browse Categories |
|-------|-------------------|
| ![Login](screenshots/login.png) | ![Browse](screenshots/browse-categories.png) |

| Book Details | Librarian Dashboard |
|--------------|---------------------|
| ![Book details](screenshots/book-details.png) | ![Dashboard](screenshots/librarian-dashboard.png) |

---

## Tech Stack

- HTML5
- CSS3 (responsive design)
- JavaScript (vanilla)
- IndexedDB for client-side data storage
- Service Workers and Web App Manifest (PWA)

---

## Getting Started

No installation or build step is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
   cd REPO-NAME
   ```
2. Open `loginRole.html` or `index.html` in your browser.

For the best experience, and so the service worker and IndexedDB work correctly, serve the folder through a local server instead of opening the file directly. For example, with the VS Code **Live Server** extension, or:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Project Structure

```
.
├── index.html                  # Admin page
├── login*.html                 # Role-based login pages (student, librarian, admin)
├── studentDashboard.html       # Student dashboard
├── studentPurchases_responsive.html
├── browseCategories.html       # Browse books by category
├── mathCategory.html           # Mathematics category
├── book_details_page.html      # Book details
├── buy_page_2.html             # Purchase / booking
├── confirmed_page_2.html       # Confirmation
├── librarianDashboard_responsive.html
├── librarianBookingRequests_responsive.html
├── add-librarian.html
├── notifications.html
├── css/                        # Stylesheets
├── js/                         # Page scripts
├── assets/, icons/             # Images and icons
├── manifest.json               # PWA manifest
└── service-worker*.js          # Service workers
```

---

## Team

| Name | Role |
|------|------|
| [Name] | [e.g. UI design / Front-end development] |
| [Name] | [Role] |

---

## Course Information

- **Course:** [Code and name]
- **Instructor:** [Name]
- **Semester:** [Term and year]
- **University:** The British University in Dubai

---

*This project was developed for academic purposes.*
