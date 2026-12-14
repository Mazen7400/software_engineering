# MediClinic & Pharmacy Portal — Online Medicine Shopping Website

**Course:** Software Engineering (CSC3201) — Level 3  
**Institution:** Egyptian Chinese University (ECU) — Faculty of Computers and Information  
**Academic Year:** 2025/2026 (Fall-2025)  

---

## Project Overview
The **MediClinic & Pharmacy Portal** is an offline-capable web application for clinic dispensaries and online medicine ordering. It enforces strict prescription verification workflows between patients and doctors, supports real-time catalog filtering, manages shopping carts and stock levels, and persists order logs (`orders.csv`) and username-indexed digital prescription images directly to a local Desktop backend folder.

---

## Key Features & Implemented Modules
1. **User Authentication & Profile Management (`FR-01`):**
   - Role-based login system with dedicated **Patient** and **Doctor** portals.
   - Patient profile management (Full Name, Phone Number) and multiple saved delivery addresses.
2. **Medicine Catalog, Search & Details (`FR-03`, `FR-04`):**
   - Real-time search by brand name, generic chemical name, or active ingredient.
   - Filter by therapeutic category or medication type (`Rx Required` vs. `OTC`).
   - Detailed product modals displaying active ingredients, dosage, and usage guidelines.
3. **Prescription Restriction Gate & Digital Upload (`FR-05`, `FR-08`):**
   - Automatically blocks checkout and cart addition for restricted prescription-only (`Rx`) medications (*Augmentin 1g*, *Concor 5mg*, and *Ventolin Inhaler*) until a valid prescription is approved.
   - Digital prescription image upload saved directly to the connected Desktop backend folder named with the patient's username (`<username>_prescription_<id>.jpg`).
4. **Doctor Prescription Verification Portal (`FR-05`, `FR-08`):**
   - Clinical review queue for the Doctor account to inspect uploaded prescription images and approve or reject them, dynamically unlocking `Rx` medications for patient checkout.
5. **Shopping Cart, Checkout & Desktop CSV Backend (`FR-07`, `FR-09`, `FR-10`, `FR-11`):**
   - Shopping cart with live stock validation, quantity updates, delivery address selection, and Cash on Delivery (COD) / Credit Card payment options.
   - Automatic stock deduction upon order placement, real-time order history tracking, and automated export of all orders and timestamps to `orders.csv` on the Desktop.

---

## Demo Login Credentials

| Role | Username | Password | Access Scope |
| :--- | :--- | :--- | :--- |
| **Patient** | `mazen_ahmed` | `12345678` | Browse catalog, upload digital prescriptions, manage cart/profile, place & track orders |
| **Doctor** | `doctor` | `12345678` | Review uploaded patient prescriptions, approve/reject `Rx` requests, view order logs |

---

## How to Run the Application

1. **Open the Portal:**
   - Double-click `online_clinic.html` to launch it in **Google Chrome** or **Microsoft Edge** (recommended for File System Access API support).
2. **Connect Desktop Backend Folder:**
   - Log in as `mazen_ahmed` (`12345678`).
   - Click **`Desktop DB Folder: Click to Connect`** in the top header and select (or create) a folder on your Desktop.
   - All uploaded prescription images and `orders.csv` records will automatically save inside this folder.
3. **Execute Prescription Workflow:**
   - Attempt to add a restricted `Rx` medicine (e.g., *Augmentin 1g*) — the system blocks the purchase and redirects to the **Digital Prescriptions (Rx)** tab.
   - Upload a prescription image; it saves as `mazen_ahmed_prescription_<id>.jpg` in your Desktop folder with status `Pending`.
   - Click **Logout**, sign in as `doctor` (`12345678`), and click **Approve & Apply Prescription**.
   - Log back in as `mazen_ahmed`, add the `Rx` items to the cart, and complete checkout. Open `orders.csv` in your Desktop folder to verify the logged order and timestamp.

---

## Resetting Local Database State
To clear stored browser data (`localStorage`) for a fresh test run:
1. Open Developer Tools (`F12`) -> **Console**.
2. Type `allow pasting` and press **Enter** (if prompted by Chrome).
3. Run:
   ```javascript
   localStorage.removeItem("mediclinic_desktop_backend_v2"); location.reload();