# SkyBridge Airways - Flight Booking System Specifications

## Overview
The SkyBridge Airways Flight Booking System is a comprehensive web application designed to handle flight searches, reservations, user loyalty programs, and administrative management. 

### Core Features
* **AI Chatbot:** Integrated AI assistant (Gemini-powered) for customer support.
* **Responsive Navigation:** Top navigation bar for desktop; togglable sidebar for mobile.
* **Multi-Language Support:** Language toggle accessible directly from the navbar.
* **Role-Based Access:** The `Admin` page dynamically appears in the navigation bar only for registered Admin/Staff users.
* **Automated Notifications:** Users receive alerts when bookings, modifications, or cancellations are confirmed.

---

## User Roles & Permissions

### Registered Users
* **Navigation:** Navbar displays a `Logout` button.
* **Settings Persistence:** Preferences (and session data) are saved across multiple sessions.
* **Checkout:** Information is pre-filled/saved for faster checkout.
* **Management:** The `Manage` page automatically lists all bookings associated with the user's account.

### Unregistered Users (Guests)
* **Navigation:** Navbar displays a `Login / Sign Up` button.
* **Settings Persistence:** Settings are only saved locally if cookies are accepted.
* **Checkout:** Information is not saved and must be inputted manually.
* **Management:** The `Manage` page requires the user to manually input their Reference Number and Last Name to view/modify an itinerary.

---

## 🖥️ Main Pages

### 1. Homepage

* **Hero Section:** Features a prominent "Where to next?" search card positioned over a background image.
  * Inputs: `From` (Origin), `To` (Destination), and `Departure Date`.
  * Form validation ensures destinations are selected from a valid datalist and departure dates cannot be in the past.
  * Submitting the form redirects the user to the `Book` page with the inputs preserved.

* **Feature Cards:** * **SkyBridge Loyalty:** Dynamically updates based on login status (prompts guests to "Create Account", and gives logged-in users a link to "Go to Loyalty Rewards").
  * **Manage Your Journey:** Quick link to access itineraries.
  * **Need Assistance?:** Quick link to the Help Center / AI Chatbot.

* **Examples:** 

  * [British Airways](https://www.britishairways.com/travel/home/public/en_us/)
    
    <img width="512" height="238" alt="British Airways Example" src="https://github.com/user-attachments/assets/74f5ddf4-e00f-45d2-9b1d-27d33e61f342"/>
    
  * [Etihad Airways](https://www.etihad.com/en-gb/)
    
    <img width="512" height="244" alt="Etihad Airways Example" src="https://github.com/user-attachments/assets/c50aec13-1e9c-486e-96d1-4df68dfce7c9" />



### 2. Book
* **Search Interface:** Displays an expanded version of the homepage search bar.
* **Flight Types:** Supports Round-trip, One-way, and Multi-city bookings.
* **Advanced Filters:**
  * **Layovers:** Filter by max layovers (0 = Direct flight).
  * **Duration:** Sort fastest-to-slowest or set a maximum duration limit.
  * **Price:** Sort low-to-high, set maximum price, or define a price range.
* **Fallback:** If no exact matches are found, the system displays the top 5 closest available options.

* **Examples:** 

  * [Etihad Airways](https://www.etihad.com/en-gb/book)    
    
    <img width="512" height="270" alt="image" src="https://github.com/user-attachments/assets/2e489e29-597c-48fe-81f6-1de951cf7fda" />

    
  * [AerLingus](https://www.aerlingus.com/app/plan/plan)
    
    <img width="512" height="245" alt="image" src="https://github.com/user-attachments/assets/e2111361-2ea6-402d-8a86-7320fa98e441" />

### 3. Manage
* **Access:**
  * *Logged-in:* Lists all active bookings.
  * *Guest:* Prompts for Reference Number + Last Name.
* **Capabilities:** Users can modify passenger details, change flight dates, update seat selections, or cancel their booking entirely.

* **Examples:** 

  * [Gulf Air](https://flights.gulfair.com/mmb )    
    
    <img width="512" height="244" alt="image" src="https://github.com/user-attachments/assets/86df0b01-3074-494e-b709-2f40f5d47ac5" />

### 4. Loyalty Rewards
* **Logged-In View:**
  * Displays the user's current point balance.
  * *Redeemable Rewards:* Section showing rewards the user can afford right now.
  * *Aspirational Rewards:* Section showing rewards up to 1000 points above the user's current balance to encourage further booking.
  * *All Rewards:* Comprehensive catalog.
* **Guest View:**
  * Displays an informative pop-up/disclaimer: *"This is only available to registered users."*
  * Provides a button redirecting to the Login/Signup page.
  * Allows guests to browse the full rewards catalog as a teaser.

### 5. Settings
* **Accessibility Options:** Toggle options to change the website color palette (supporting different types of colorblindness).
* **Screen Reader:** Toggle optimization for screen readers.
* **AI Assistant:** Option to enable/disable the interactive AI assistant widget.

### 6. Help
* **Knowledge Base:** FAQ section and simple instructions for using platform features.
* **AI Support:** Persistent interactive chatbot for flight, baggage, and policy questions.
* **Bug Report Form:** A contact form that sends an email directly to the admin/support team for urgent issues or technical bugs.

### 7. Checkout (Isolated Flow)
* *Note: Not accessible via the main navigation bar.*
* Only accessible after a user has selected a flight and filled in passenger details.
* **Information Required:** Passport Number, Last Name (and Email if checking out as a guest).
* **Review Stage:** Displays a comprehensive summary of all booking choices.
* **Modification:** "Edit" buttons next to selections for last-minute changes.
* **Confirmation:** Requires the user to confirm via a "Are you sure?" pop-up before finalizing the charge.

---

## Management System (Admin Dashboard)

*Only accessible to users with Staff/Admin credentials.*

* **Analytics Dashboard:** Visual representation of system data.
  * *Most Popular Times:* Bar chart showing historical booking times vs. predicted future growth.
  * *Most Popular Routes:* Bar chart showing the most highly trafficked flight paths.
  * *Time Filters:* Ability to filter analytics by the last 7, 30, 90, or 365 days.
* **System Control Actions:**
  * **Manage Flights:** Schedule, monitor, and update active flight itineraries.
  * **Manage Routes:** Configure origin and destination paths for the network.
  * **Manage Staff:** Assign crew members, pilots, and oversee personnel.
* **Reporting:** Generates detailed reports tracking reservations, flight capacities, cancellations, and modifications.

---

## Security & Infrastructure
* **Authentication:** 2-Factor Authentication (2FA) support.
* **Verification:** Mandatory email verification during the sign-up process.
* **Data Protection:** All sensitive user data (specifically passwords) are securely stored using cryptographic hashes.

---

## Database Diagram

<img width="512" height="303" alt="image" src="https://github.com/user-attachments/assets/bb8117fb-1e54-4d2e-b673-a7573989e596" />
