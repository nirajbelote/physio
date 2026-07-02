# Physio | Clinic & Home Visit Management Platform

An offline-first, mobile-responsive rehabilitation management system built for **Dr. Sakshi** at **AntiGravity Physiotherapy**. Designed with **Material Design 3**, this application operates completely client-side in the web browser, saving patient details permanently inside the local database.

---

## 🚀 Key Features

*   **🔒 Security & Administrative Lock**: Guards patient records with a 4-digit PIN authentication pad (Default PIN is `1234`).
*   **💾 Permanent Local Storage**: Utilizes IndexedDB (`localForage`) to save records on the client machine. Supports exporting database states as JSON backup files and importing them to restore data.
*   **🏥 Clinic vs. 🏠 Home Visits**: Handles independent fee schedules, travel charges, session reports, and revenue counters.
*   **📊 Dynamic SVG Dashboards**: Live counts of active patients, daily/monthly revenues, pending payments, and interactive stacked bar charts reflecting revenue trends and caseload diagnostics.
*   **📁 Patient Dossiers & Document Uploader**: Tracks demographic details, full medical/surgical history, exercise programs, chronological session details (pain 0-10 before/after), and features a local base64 file uploader for X-rays and MRI scans.
*   **🗺️ Google Maps Navigation**: One-tap links that launch navigation routes in Google Maps for home visit appointments.
*   **💬 WhatsApp Reminders**: Direct links that initiate pre-formatted messages to patients regarding appointments and outstanding fees.
*   **🖨️ Clinical Printing Letterheads**: Print-ready stylesheets (`@media print`) that format invoices, receipts, and prescriptions.

---

## 🛠️ Tech Stack

*   **Framework**: [Vite](https://vite.dev/) + [React](https://react.dev/)
*   **Styling**: Pure CSS (custom Material Design 3 theme system, variables, dark mode support)
*   **Icons**: [Lucide React](https://lucide.dev/)
*   **Database**: [localForage](https://localforage.github.io/localForage/) (IndexedDB wrapper)

---

## ⚙️ Quick Start Installation

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/physio.git
    cd physio
    ```

2.  **Install Package Dependencies**:
    ```bash
    npm install
    ```

3.  **Run Development Server**:
    ```bash
    npm run dev
    ```
    Once started, the application will be hosted at `http://localhost:5173`.

4.  **Local Network (Mobile) Access**:
    To access the application on your mobile device, expose the host:
    ```bash
    npm run dev -- --host
    ```
    Open the mobile browser and navigate to the Network URL (e.g., `http://192.168.1.15:5173`) over the same Wi-Fi connection.

---

## 📂 Project Structure

```text
├── index.html          # Main HTML skeleton and SEO tags
├── package.json        # Dependencies configuration
├── src/
│   ├── main.jsx        # React DOM render entry point
│   ├── App.jsx         # App routing, navigation, backups, and dark mode toggles
│   ├── index.css       # MD3 design variables, responsive layouts, print styles
│   ├── db.js           # IndexedDB transactions, data exports/imports, initial seeds
│   ├── assets/
│   │   └── logo.svg    # Custom clinic logo & favicon
│   └── components/
│       ├── AuthLock.jsx          # Security PIN passcode entry pad
│       ├── Dashboard.jsx         # Summaries, action modals, SVG revenue charts
│       ├── PatientManagement.jsx # Database directories, filters, and editor sheets
│       ├── PatientProfile.jsx    # Demographics tabs, payment registers, file uploads
│       ├── Appointments.jsx      # Calendar schedules, maps links, WhatsApp templates
│       ├── Reports.jsx           # Revenue breakdowns, diagnosis metrics, CSV downloaders
│       └── ReceiptPrint.jsx      # printable invoices, prescriptions, and receipts
```

---

## 🛡️ License

This project is configured privately for **AntiGravity Physiotherapy**. All patient data remains securely encrypted and stored locally on the host browser database.
