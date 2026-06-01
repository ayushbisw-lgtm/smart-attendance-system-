# Smart Face Recognition Attendance System - Documentation

## 1. Project Overview
The **Smart Face Recognition Attendance System** is a modern, high-security personnel management solution. It utilizes artificial intelligence to automate attendance tracking via facial biometrics, eliminating proxy attendance and manual entry errors.

---

## 2. Technology Stack

### **Frontend (The User Interface)**
- **React.js**: The core framework for building a fast, reactive single-page application.
- **Vite**: A lightning-fast build tool that handles hot module replacement and project bundling.
- **Tailwind CSS (v4)**: Used for the "Nexus AI" theme, providing a futuristic, dark-mode aesthetic with neon accents.
- **Shadcn UI & Radix UI**: Accessible, high-quality components used for tables, dialogs, and navigation.
- **Framer Motion**: Handles all the smooth transitions and card animations on the dashboard.

### **Artificial Intelligence (The "Brain")**
- **face-api.js**: A powerful browser-based AI library built on **TensorFlow.js**. 
  - **SSD Mobilenet v1**: Used for high-accuracy face detection.
  - **Face Landmarks**: Detects 68 distinct points on the face to ensure the user is looking at the camera.
  - **Face Recognition**: Generates a unique 128-float vector (biometric signature) for each user to match them against the database.

### **Backend & Storage (The "Heart")**
- **Firebase Authentication**: Secures the Admin Command Center with encrypted login.
- **Firebase Realtime Database**: A NoSQL cloud database that stores member profiles, attendance logs, and biometric descriptors with millisecond latency.
- **QR Code API**: Generates unique identification codes for every registered member as a secondary verification method.

---

## 3. Key Features
1. **Live Face Scanner**: Real-time detection and recognition with a 5-minute cooldown to prevent duplicate entries.
2. **Personnel Database**: Full CRUD (Create, Read, Update, Delete) capability for managing members.
3. **Automated Reports**: Generates daily attendance logs with one-click export to PNG/PDF and CSV.
4. **Command Overview**: A live dashboard showing total enrollment, daily presence, and weekly attendance trends using **Recharts**.
5. **Zero-Setup Photos**: Photos are stored directly in the database as Base64 strings, ensuring the system works without complex cloud storage configurations.

---

## 4. Architecture Design
- **Monorepo Structure**: The project is organized into `artifacts` (apps) and `lib` (shared libraries) using **pnpm workspaces**.
- **Security-First**: Only verified Admins (like the provided UID) can access sensitive management pages.
- **Offline Resilience**: The AI models are stored locally within the app, allowing the scanner to function even if the internet is slow (once loaded).

---

## 5. How to Export this to PDF
To get this documentation as a PDF:
1. Open this file (`PROJECT_DOCUMENTATION.md`) in any Markdown viewer.
2. Press **Ctrl + P** (Print).
3. Select **"Save as PDF"** as your printer.
