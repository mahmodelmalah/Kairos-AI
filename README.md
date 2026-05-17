<div align="center">

# 🗓️ Kairos AI

### Intelligent Calendar Assistant

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Google Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*AI scheduling assistant with a natural-language chatbot interface, automated conflict detection, and Google Calendar integration via Flutter.*

</div>

---

## 📋 Overview

**Kairos AI** is a smart scheduling companion that allows users to manage their calendars using natural language. Instead of manually filling out forms for events, users can simply chat with the assistant (e.g., "Schedule a meeting with John next Tuesday at 3 PM"), and the AI handles the scheduling, conflict resolution, and synchronization with Google Calendar.

## ✨ Features

- 💬 **Natural Language UI** — Chat-based interface powered by the Gemini API
- 📅 **Google Calendar Integration** — Seamlessly syncs events with the user's Google Calendar
- 🚫 **Conflict Detection** — Automatically identifies scheduling conflicts and suggests alternatives
- ☁️ **Firebase Backend** — Secure authentication and real-time database
- 📱 **Cross-Platform** — Built with Flutter for iOS and Android support

## 🗂️ Project Structure

```
Kairos-AI/
├── lib/
│   ├── main.dart
│   ├── core/
│   │   ├── utils/
│   │   └── theme/
│   ├── models/                  # Event and User models
│   ├── services/
│   │   ├── gemini_service.dart  # NLP parsing service
│   │   ├── calendar_service.dart # Google Calendar API integration
│   │   └── auth_service.dart    # Firebase authentication
│   └── ui/
│       ├── chat_screen.dart     # Conversational UI
│       └── calendar_view.dart   # Visual calendar representation
├── pubspec.yaml
├── LICENSE
└── README.md
```

## 🚀 Quick Start

```bash
git clone https://github.com/mahmodelmalah/Kairos-AI.git
cd Kairos-AI

# Install dependencies
flutter pub get

# Setup Firebase and Google Calendar API keys in .env
# Run on device
flutter run
```

## 📬 Contact

**Mahmoud Elmalah** — [mahmodcool5@gmail.com](mailto:mahmodcool5@gmail.com)

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
