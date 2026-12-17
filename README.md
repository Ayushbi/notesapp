# Firebase Notes App
x-----------------------x

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![State Management](https://img.shields.io/badge/State_Management-Riverpod-00A8E8)
![Backend](https://img.shields.io/badge/Backend-Firebase_Firestore_%7C_Functions-FFCA28?logo=firebase&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Android_%7C_iOS-3DDC84?logo=android&logoColor=white)

A cross-platform notes app where you can create, update, and delete rich-text notes in real time, organize important items in a dedicated Favorites list, customize your theme, and use a modular structure prepared for future FCM and Firebase Cloud Functions push notifications.

---

## Live Proof (APK & Source)
- **Android Release APK:** [Download Latest APK (GitHub Releases)](https://github.com/Ayushbi/notesapp/releases/tag/v1.0.0)
- **Source Code:** [GitHub Repository](https://github.com/Ayushbi/notesapp)
<!-- - **20-Second App Walkthrough:** [Watch Video Demo](<video-demo-url>) -->

## App Screenshots

| Signup Page | Login Page | Main Page |
| :---: | :---: | :---: |
| <img src="images/signup.jpg" width="220" alt="Signup Page" /> | <img src="images/login.jpg" width="220" alt="Login Page" /> | <img src="images/main_page.jpg" width="220" alt="Main Page" /> |

| Editor Page | Settings Page |
| :---: | :---: |
| <img src="images/editor.jpg" width="220" alt="Editor Page" /> | <img src="images/setting.jpg" width="220" alt="Settings Page" /> |

---

## Core Features
- **Real-Time Rich-Text CRUD:** Create, edit, and delete formatted notes in real time with `flutter_quill` (`QuillSimpleToolbar` + `QuillEditor.basic`), Quill Delta JSON serialization, and Cloud Firestore sync.
- **Dedicated Favorites List:** Save important notes to a Favorites list for quick access and focused viewing.
- **Persistent Theme Customization:** Switch between light and dark themes with state saved across app restarts via `shared_preferences` and Riverpod.
- **Planned Push Notification Structure:** Defined project structure and service/function hooks prepared for future Firebase Cloud Messaging (FCM) and Firebase Cloud Functions push notifications.

## Tech Stack & Keywords
- **Framework & Language:** Flutter, Dart (Cross-Platform Mobile Development)
- **State Management:** Riverpod (`flutter_riverpod`)
- **Backend & Cloud:** Firebase Authentication, Firebase Cloud Firestore, Firebase Cloud Functions (planned/scaffolded), Firebase Cloud Messaging (`firebase_messaging` – planned/scaffolded)
- **Local Persistence & Rich Text:** `shared_preferences`, `flutter_quill` (Quill Delta JSON serialization)
- **Tooling & Deployment:** Git, Firebase CLI, GitHub Releases (Android Release APK)
---

## Architecture & Engineering Highlights
- **State & Navigation:** Used Riverpod for state management and a common navigation bar to switch cleanly across views (such as notes, favorites, and settings), keeping UI widgets separate from data logic.
- **Rich-Text Editor & Data Model:** Connected `QuillSimpleToolbar` and `QuillEditor.basic` through a shared `QuillController`, and used a consistent note model to read and save notes in the same format with Cloud Firestore.
- **Persistent Theme & Favorites:** Saved the selected light/dark theme permanently using `shared_preferences` with Riverpod, and filtered favorited notes into a dedicated Favorites view so only selected notes appear there.

## Project Structure
```text
lib/
├── model/          # Note data models and rich-text formatting mapping
├── providers/      # Riverpod providers for notes, favorites, and theme state
├── screens/        # Notes list, rich-text editor, favorites, and settings screens
├── services/       # Firebase Auth, Cloud Firestore CRUD, and FCM service hooks
└── main.dart       # App entry point, shared_preferences startup load, and ProviderScope