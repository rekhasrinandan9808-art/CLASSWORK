# CLASSWORK

### Study together. Chat together. Learn together.

CLASSWORK is an Android learning and communication platform designed to help students study, collaborate, share resources, and learn with an AI-powered tutor.

It brings student communication and learning tools together in one application.

[Download CLASSWORK v1.6](https://github.com/rekhasrinandan9808-art/CLASSWORK/releases/tag/v1.6) · [View Source Code](https://github.com/rekhasrinandan9808-art/CLASSWORK)

---

## Features

### AI Learning Assistant
- AI-powered learning and doubt clarification.
- Ask questions and receive explanations.
- Learn concepts from foundational to advanced levels.
- Conversational learning experience.

### Student Communication
- Individual conversations.
- Group conversations.
- Connect and communicate with classmates.
- Share learning-related information.

### Study & Learning
- Study materials and learning resources.
- Support for collaborative learning.
- A central place for student learning activities.

### User Accounts
- Email and password authentication.
- Individual student accounts.
- Personal profiles.

### Additional Features
- Modern Android interface.
- Dedicated learning and communication experience.
- Designed for students and academic communities.

*Feature availability depends on the current application build and backend configuration.*

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main programming language |
| Jetpack Compose | Android UI |
| Android Studio | Development environment |
| Supabase | Backend services and authentication |
| Git & GitHub | Source control and project hosting |

---

## Project Structure

```text
CLASSWORK/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/genesyntech/classwork/
│           ├── res/
│           └── AndroidManifest.xml
│
├── supabase/
│   └── functions/
│
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

*The structure above is a simplified overview.*

---

## Getting Started

### Requirements

- Android Studio
- JDK compatible with the project's Gradle configuration
- Android SDK
- Git
- A configured Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/rekhasrinandan9808-art/CLASSWORK.git
```

### 2. Open the project

Open the cloned `CLASSWORK` folder in Android Studio.

Allow Gradle to synchronize the project.

### 3. Configure Supabase

Create or use a Supabase project and configure the required values in your local `local.properties` file.

```properties
SUPABASE_URL=YOUR_SUPABASE_URL
SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
```

Use your own project configuration. Do not commit private credentials, service-role keys, or other secrets to GitHub.

### 4. Build the application

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

### 5. Find the APK

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## Download

**Latest listed release: v1.6**

[Download CLASSWORK v1.6 from GitHub Releases](https://github.com/rekhasrinandan9808-art/CLASSWORK/releases/tag/v1.6)

---

## Backend

CLASSWORK uses Supabase for backend services.

The backend configuration must be completed before using features that depend on authentication, database access, or server-side functions.

Never publish service-role keys, passwords, private certificates, or other sensitive configuration in the repository.

---

## Project Information

| Detail | Information |
|---|---|
| Project | CLASSWORK |
| Package name | `com.genesyntech.classwork` |
| Platform | Android |
| Language | Kotlin |
| UI Framework | Jetpack Compose |
| Backend | Supabase |
| Current listed release | v1.6 |
| Developer brand | GENESYNTECH |

---

## Contributing

Contributions, suggestions, bug reports, and improvements are welcome.

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Submit a pull request.

Please include a clear explanation of any bug fixes or new features.

---

## License

No license has been specified yet. All rights and permissions are reserved by the project owner unless a license is added to this repository.

---

<p align="center">

**CLASSWORK**

*Study together. Learn together.*

Developed under **GENESYNTECH**

</p>
