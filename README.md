<h1 align="center">🌸 Sakura Journal</h1>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

<p align="center">
  <strong>Sakura Journal</strong> is a mobile-first personal organization application built with React Native and Expo. It features account management, task tracking, and structured note-taking, with local persistence for offline access.
</p>

> *Note: This is one of my early foundational projects, built to explore cross-platform mobile development, local data persistence, and REST API integration. It served as a stepping stone to my later enterprise-grade applications.*

---

## 📖 Overview

**Sakura Journal** is a productivity app designed to help users manage their daily tasks and notes in one place. It uses a component-based React Native architecture with `AsyncStorage` for robust offline persistence. User authentication is handled via an external HTTP backend API, while authentication state is managed through React Context and user preferences and productivity data are persisted locally using `AsyncStorage`.

### 💾 Data Storage Strategy (Local vs. Remote)
To ensure fast performance and offline capabilities, the app uses a hybrid data approach:
- **Remote (HTTP Backend):** User authentication (Sign-in / Sign-up) and profile-image uploads. The backend returns an image URL, and the app stores the URL locally.
- **Local (AsyncStorage):** All Task and Note data, locally stored user ID and authentication state, and App Settings. 
*(Note: Tasks and notes can be created and managed offline on the device. Sign-in, account creation, and profile-image retrieval require the backend).*

## ✨ Key Features

### 🔐 Authentication & Profiles
- Email/password sign-in and account creation.
- Custom profile creation (full name, birthday, avatar upload).
- Restores the locally saved login state between app launches.
- Frontend password-strength validation.

### 📝 Task Management (To-Do)
- Create, edit, complete, and delete tasks.
- Due-date and time tracking with automated overdue detection (runs every 30 seconds while the app is active).
- Swipe actions and animated forms.
- Active, Completed, and Archived task views.
- Immediate permanent deletion upon user confirmation.

### 📚 Note Management
- Create and edit rich text notes.
- Move notes to Archive or Trash (Bin).
- Restore or permanently delete notes.
- Modal-based editing interface.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | React Native, Expo, TypeScript |
| **Navigation** | React Navigation (Native Stack, Bottom Tabs) |
| **Local Storage** | `@react-native-async-storage/async-storage` |
| **UI/UX** | React Native Gesture Handler, Expo Image Picker, Custom Alerts |
| **Backend** | External Java/REST API (via Ngrok during development) |

## 📸 System Showcase

*(Click on any image to view it in full size)*

| Sign In | Sign Up | Active Tasks |
| :---: | :---: | :---: |
| [<img src="assets/signin.png" alt="Sign In" width="240">](assets/signin.png) | [<img src="assets/signup.png" alt="Sign Up" width="240">](assets/signup.png) | [<img src="assets/task-active-screen.png" alt="Tasks" width="240">](assets/task-active-screen.png) |

| Notes Management | Deleted Tasks | Settings |
| :---: | :---: | :---: |
| [<img src="assets/notes-screen.png" alt="Notes" width="240">](assets/notes-screen.png) | [<img src="assets/deleted-tasks-screen.png" alt="Deleted" width="240">](assets/deleted-tasks-screen.png) | [<img src="assets/settings-screen.png" alt="Settings" width="240">](assets/settings-screen.png) |

## 🏗️ System Architecture & Data Flow

The application follows a **client-server, component-based architecture** with a hybrid data storage strategy:

1. **Entry Point (`App.tsx`):** Restores the locally saved login state from `AsyncStorage` and wraps the app in an `AuthContext`.
2. **Routing:** Unauthenticated users are routed to the Sign-In/Sign-Up stack, while authenticated users see the main Bottom Tab navigation.
3. **Authentication Flow (Online):** Sign-in and registration make `POST` requests to a remote Java HTTP backend to verify credentials and fetch profile images. 
4. **Data Persistence (Offline-First):** Tasks and Notes are stored locally as JSON strings in `AsyncStorage`. 
   - **Offline Capability:** Because tasks and notes are stored locally, users can create, edit, and manage their productivity data without an internet connection.
   - **Limitation:** Local storage is device-specific. Changes to tasks and notes do not sync to the backend or across multiple devices. If the app is uninstalled, local data is lost.

## 🗄️ Data Models

### User Profile
- **full_name**: string
- **username**: string
- **email**: string
- **birthday**: string
- **profile_image_url**: string (URL pointing to the image hosted on the backend)

### Task Entity (Stored in AsyncStorage)
- **id**: string
- **title**: string
- **description**: string
- **dueDate**: string
- **status**: "pending" | "completed" | "archived" 
*(Note: Deleting a task permanently removes it from the array; there is no "deleted" or "bin" status for tasks).*

### Note Entity (Stored in AsyncStorage)
- **id**: string
- **title**: string
- **description**: string
- **status**: "active" | "archived" | "bin"

## 🚀 Getting Started

### Prerequisites
- Node.js and npm
- Expo CLI / Expo Go
- Access to the Java REST backend

### Installation

1. Clone the repository.
2. Navigate to the frontend directory (`SakuraJournalv1`).
3. Install dependencies using `npm install`.
4. Configure the backend API URL in the application configuration file (`config.ts`).
5. Start the Expo development server using `npx expo start`.

### Backend Configuration

The application requires the Java REST backend to be running.

For local development, configure the API URL in `config.ts` to point to the backend's accessible address. For physical devices, use the computer's network IP address or an HTTPS tunnel (like Ngrok) rather than `localhost`.

## 🚀 Known Limitations & Future Enhancements

*(Note: As an early foundational project, the following production-level improvements were identified for future iterations).*
- [ ] **Security:** Implement secure session management using JWT or another server-validated authentication mechanism. The current implementation stores user identity locally and does not validate a server-issued token on subsequent authenticated requests.
- [ ] **Security:** Encrypt local `AsyncStorage` data for sensitive user info.
- [ ] **Infrastructure:** Replace the hard-coded Ngrok URL in `config.ts` with dynamic environment variables.
- [ ] **Features:** Add Cloud Sync so tasks and notes synchronize across multiple devices.
- [ ] **UX:** Add a "Trash/Bin" soft-delete flow for Tasks (similar to Notes) instead of immediate permanent deletion.
- [ ] **UX:** Add offline-state handling and confirmation dialogs for permanent deletion.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)