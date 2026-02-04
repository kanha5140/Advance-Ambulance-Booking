# 🚑 Advanced Ambulance Booking System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5.3-7952b3.svg)](https://getbootstrap.com/)
[![JS](https://img.shields.io/badge/JavaScript-ES6+-f7df1e.svg)](https://www.javascript.com/)

An advanced, mobile-responsive web application designed for **instant emergency medical assistance**. This platform bridges the gap between patients and emergency responders by providing high-accuracy GPS tracking, automated WhatsApp dispatching, and life-saving accessibility features.

---

## 🌟 Key Features

* **📍 High-Accuracy GPS Integration:** One-tap location fetching using the browser's Geolocation API with live Google Maps preview.
* **📲 Automated WhatsApp Dispatch:** Generates a structured emergency payload (Name, Phone, Emergency Type, GPS coordinates) sent directly to dispatchers.
* **📢 Emergency Voice & Haptic Alert:** A dedicated accessibility feature that loops voice commands ("Emergency! Ambulance required here") and haptic vibration patterns to alert bystanders.
* **🏥 Hospital Finder:** Integrated logic to instantly locate the nearest trauma centers based on the user's current coordinates.
* **📊 Dynamic Progress Tracking:** Visual feedback for users to understand the booking stage during high-stress situations.
* **📱 Responsive UI/UX:** Built with Bootstrap 5, featuring a clean, "emergency-first" design with high-contrast elements.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript (ES6)
* **Framework:** Bootstrap 5.3
* **Icons:** FontAwesome 6.0
* **APIs Used:**
    * **Google Maps JavaScript API:** Mapping & Visualization
    * **Web Speech API:** Voice Synthesis
    * **Vibration API:** Haptic Feedback
    * **Geolocation API:** Coordinate tracking

---

## 🚀 Getting Started

### Prerequisites
To use the live mapping features, you will need a **Google Maps API Key**.

### Installation
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/ambulance-booking-system.git](https://github.com/your-username/ambulance-booking-system.git)
    ```
2.  **Navigate to the directory:**
    ```bash
    cd ambulance-booking-system
    ```
3.  **Configure API Key:**
    Open `index.html` and replace `YOUR_API_KEY` with your actual Google Maps API key:
    ```html
    <script src="[https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY](https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY)"></script>
    ```
4.  **Launch:**
    Open `index.html` in any modern web browser.

---

## 🛡️ Privacy & Safety
* **Data Consent:** The application requires explicit user consent before sharing location data.
* **Direct Dial:** Includes quick-action buttons for local emergency services (112) to ensure users aren't reliant solely on the web app.

---

## 🤝 Contributing
Contributions make the open-source community an amazing place to learn, inspire, and create.
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License
Distributed under the MIT License.

## ✉️ Contact
**Developed by Omm Technology Solutions** Website: [omm-technology-solutions-unit.netlify.app](https://omm-technology-solutions-unit.netlify.app/)

---
**Disclaimer:** *This application is a tool to facilitate communication. In a life-threatening emergency, always prioritize calling local emergency services directly.*
