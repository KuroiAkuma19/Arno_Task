# ArnoTask (`Arno_Task`)

A native **Android task management application** built with **Kotlin**, **MVVM architecture**, and **Room Database**. Unifies daily tasks, notes, location-aware tagging, system notifications, and automated SMS reminders in one streamlined interface.

<p>
  <img src="https://img.shields.io/badge/Kotlin-Android-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Architecture-MVVM-3DDC84?style=flat-square&logo=android&logoColor=white" alt="MVVM" />
  <img src="https://img.shields.io/badge/Database-Room-4285F4?style=flat-square" alt="Room Database" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

---

## Features

- **Comprehensive Task Management:** Create, edit, search, and delete tasks and notes with smooth scrolling lists.
- **Location Tagging:** Automatically retrieves geographical context to attach location stamps to tasks.
- **Automated SMS Reminders:** Integrated `BroadcastReceiver` sends scheduled SMS alerts to a designated phone number.
- **High-Priority Notifications:** Time-sensitive system alerts so important tasks are never missed.
- **Personalized Themes:** Switch seamlessly between **Dark** and **Light** modes.
- **Progress Tracking:** Visual progress bar and completion percentage indicator.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Kotlin |
| Architecture | MVVM (Model–View–ViewModel) |
| Local Persistence | Room Database (with migration support) |
| UI Components | ViewBinding, `RecyclerView`, `SwipeRefreshLayout` |
| Build System | Gradle (Kotlin DSL) |

---

## Android Permissions Used

| Permission | Purpose |
| :--- | :--- |
| `ACCESS_FINE_LOCATION` | Precise location context for task tagging |
| `SEND_SMS` | Automated SMS reminder delivery |
| `POST_NOTIFICATIONS` | Task alert notifications |
| `SCHEDULE_EXACT_ALARM` | Accurate timing for scheduled reminders |

---

## Installation (via Android Studio)

1. Clone this repository:
   ```bash
   git clone https://github.com/KuroiAkuma19/Arno_Task.git
   ```
2. Open the project in **Android Studio** and allow Gradle sync to complete.
3. Connect a physical Android device via USB (with **USB Debugging** enabled) or start an Android Emulator.
4. Click the green **Run** button to build and install the APK automatically.

---

## Screenshots

See the [`Screenshots/`](Screenshots/) folder in the repository for app previews.

---

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))
