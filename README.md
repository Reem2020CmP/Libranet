# LibraNet

**HCI Deliverable ** · [Human Computer Interaction] · The British University in Dubai

LibraNet is a responsive, installable web application for a library. It supports separate experiences for students, librarians, and administrators: students can browse books by category, view book details, and make purchase or booking requests, while librarians manage incoming requests from a dashboard.

---

## Table of Contents
- Features
- Where to Start
- Screenshots
- Tech Stack
- Getting Started
- To Access the Application
- Project Structure
- Team
- Course Information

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

## Screenshots

<table>
  <tr>
    <td align="center"><b>Login</b></td>
    <td align="center"><b>Browse Categories</b></td>
  </tr>
  <tr>
    <td><img width="1206" height="750" alt="Login page" src="https://github.com/user-attachments/assets/0c07a456-e5a5-45ed-9a15-5ea51fe7ecc8" /></td>
    <td><img width="1206" height="750" alt="Browse categories page" src="https://github.com/user-attachments/assets/97e019e6-4141-441e-94f5-f99b15a30b31" /></td>
  </tr>
  <tr>
    <td align="center"><b>Book Details</b></td>
    <td align="center"><b>Librarian Dashboard</b></td>
  </tr>
  <tr>
    <td><img width="1440" height="770" alt="Book details page" src="https://github.com/user-attachments/assets/b36e5797-0423-4a91-8a5c-ac66e1cbbdeb" /></td>
    <td><img width="1204" height="727" alt="Librarian dashboard" src="https://github.com/user-attachments/assets/cb697549-151f-4374-bfa8-6b51bd2391d3" /></td>
  </tr>
</table>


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
## To Access the Application

Open **`loginRole.html`** first. It is the application's entry point, and every other page is reached from it.

| Role | Start at | Leads to |
|------|----------|----------|
| Student | `loginStudent.html` | `studentDashboard.html` → browse categories → book details → purchase/booking → confirmation |
| Administrator | `loginAdmin.html` | `index.html` (admin page) → `add-librarian.html` |
| Librarian | `loginLibrarian.html` | `librarianDashboard_responsive.html` → `librarianBookingRequests_responsive.html` |

**Suggested walkthrough**
1. Open `loginRole.html` and choose **Student**.
2. Log in and explore the dashboard, then browse books by category.
3. Open a book, then try the purchase/booking flow.
4. To see the staff side, open `loginLibrarian.html` and view the dashboard and booking requests.

**Demo login credentials**

| Role | Email | Password |
|------|----------|----------|
| Student | [Lyra.Smith@Libranet.ac.ae] | [Lyrasm!th@20221] |
| Librarian | [Adrian.Will@Libranet.ac.ae] | [AdrianLib@2020?] |
| Admin | [Mohammed.Ali@Libranet.ac.ae] | [MoeAli123?] |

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

| Name   |
|------ |
| [Reem Alomar] | 
| [Miriam Haider] |
| [Jana Barrani] |
| [Rand Gazzaz] |
| [Mai Mudathir] |




---

## Course Information

- **Course:** Human Computer Interaction - CS213_APR25
- **University:** The British University in Dubai

---

*This project was developed for academic purposes.*
