# Smart Study Planner

## Project Scope

**Group Name:** shark  
**Team Members:** Sahil Patel, Gustavo Sanchez

---

### Project Summary

Smart Study Planner is a Kotlin-based Android application developed using Jetpack Compose and RoomDB. The app helps students plan, track, and manage study tasks with structured input, calendar visualization, and timely reminders. It is fully offline-first, using RoomDB for local persistence, and optionally supports Firebase login and task syncing in Sprint 3.

The app targets Android API 26 (medium phone AVD) and is developed incrementally across three sprints. Each sprint delivers specific user stories and functional modules.

---

### Key Features

- Add, edit, and delete study tasks with subjects, descriptions, and priorities
- View upcoming tasks in a weekly calendar layout
- Filter tasks by subject, priority, or completion status
- Mark tasks as completed, and monitor overdue items
- Receive deadline reminders using Android notifications
- Track weekly completion rates and cumulative task statistics
- Store data locally via RoomDB
- Implement MVVM architecture for maintainable structure
- Integrate Firebase Authentication and Firestore sync in Sprint 3 (optional module)

---

### Database Implementation (RoomDB)

Room is used for local persistence, wrapping SQLite with type safety and observable queries via `Flow`. A single entity defines the study task table.

#### Table: `study_tasks`

| Field         | Type     | Notes                         |
| ------------- | -------- | ----------------------------- |
| id            | Int      | Primary key (auto-generated)  |
| title         | String   | Task title                    |
| subject       | String   | Custom-defined label or tag   |
| description   | String   | Optional                      |
| due_date      | DateTime | Stored in ISO 8601 format     |
| priority      | Int      | 1 (Low), 2 (Medium), 3 (High) |
| is_completed  | Boolean  | `true` if task is complete    |
| created_at    | DateTime | Timestamp of creation         |

Indexes will be applied to `due_date` and `is_completed` to optimize calendar filtering and statistics.

---

### Web Service Integration (Sprint 3 – Firebase)

Firebase services will be introduced as a Sprint 3 enhancement. These modules are optional but demonstrate external service integration.

- **Authentication**: User registration/login via Firebase Auth (email/password)
- **Cloud Sync**: Firestore stores tasks under user ID for remote backup and portability

Planned functionality:

- Login UI using Firebase Auth SDK
- Firestore-backed repository mirroring Room data
- Sync logic with timestamp-based conflict resolution

Official Firebase SDKs will be used directly—no mock APIs.

---

### Application Architecture

Smart Study Planner follows the MVVM pattern and modular clean architecture.

- `ui/` – Jetpack Compose screens and navigation
- `viewmodel/` – State management with `StateFlow`
- `domain/` – Use cases, validation logic
- `data/` – Repositories, DAOs, and Room entities
- `network/` – Firestore integration

Navigation is handled via `androidx.navigation.compose` with screen-level ViewModel scoping.

---

### User Interface Design

UI modules include:

- **Task List Screen**: Chronological view with color-coded indicators
- **Calendar View**: Weekly grid showing task count per day
- **Task Editor**: Create/edit screen with validation
- **Analytics Dashboard**: Displays total tasks, overdue count, completion rate

Jetpack Compose’s Material 3 components ensure consistency and accessibility.

---

### Target Development Environment

| Setting             | Value                          |
|---------------------|--------------------------------|
| IDE                 | Android Studio (latest stable) |
| Emulator Target     | Pixel 3a, API 26               |
| Operating System    | Windows 11                     |
| JDK Version         | Java 17 (embedded)             |
| Gradle Version      | 8.2+ with Kotlin DSL           |
| Compile SDK         | 34                             |
| Minimum SDK         | 26                             |
| Language            | Kotlin                         |
| UI Framework        | Jetpack Compose (Material 3)   |
| Architecture        | MVVM                           |
| Local Storage       | RoomDB                         |
| Extended Services   | Firebase Auth + Firestore      |
| Version Control     | GitHub (repo: `shark`)         |

---
