# Feri - AI Voice Assistant

An intelligent voice assistant for Android, similar to Siri, Google Assistant, and Gemini.

## Features

- Voice activation with "Hey Feri" wake phrase
- Natural language understanding
- Phone control (open apps, flashlight, volume, etc.)
- Productivity (alarms, reminders, notes, to-do lists)
- Math calculations
- Media control
- Dark/Light theme
- Conversation history

## Build Instructions

### Option 1: Using GitHub Actions (Recommended)

1. **Create GitHub Account**
   - Go to [github.com](https://github.com)
   - Sign up for free

2. **Create New Repository**
   - Click the "+" icon → "New repository"
   - Name it: `feri-assistant`
   - Make it **Public**
   - Click "Create repository"

3. **Upload Code**
   - Download or clone this project
   - Upload all files to your GitHub repository
   - Or use GitHub Desktop app

4. **Build APK**
   - Go to "Actions" tab in your repository
   - Click "I understand my workflows, go ahead and enable them"
   - The build will start automatically
   - Wait 5-10 minutes
   - Click on the build job
   - Download APK from "Artifacts" section

### Option 2: Android Studio

1. Download [Android Studio](https://developer.android.com/studio)
2. Open the project folder
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**
4. Find APK at `app/build/outputs/apk/debug/app-debug.apk`

### Option 3: Command Line

```bash
# Install Android SDK first, then:
cd feri-assistant
chmod +x gradlew
./gradlew assembleDebug
```

## Project Structure

```
feri/
├── .github/workflows/    # GitHub Actions CI
├── app/src/main/
│   ├── java/com/feri/assistant/
│   │   ├── data/          # Database, repositories
│   │   ├── domain/        # Models, use cases
│   │   ├── di/            # Dependency injection
│   │   ├── service/       # Voice, TTS, commands
│   │   ├── ui/            # Compose screens
│   │   └── util/          # Helpers
│   └── res/               # Resources
├── build.gradle.kts
└── settings.gradle.kts
```

## Permissions Required

- Microphone (voice recognition)
- Internet (online features)
- Contacts (call/message)
- Camera (flashlight)
- Calendar (alarms/reminders)
- Storage (file access)

## License

MIT License
