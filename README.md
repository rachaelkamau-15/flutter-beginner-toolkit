
# Flutter Beginner’s Toolkit – Prompt-Powered Learning

This project is part of the **Moringa AI Capstone**, where I used Generative AI to learn a new technology, build a minimal working example, and document the process.  
For this capstone, I chose **Flutter**, a modern UI toolkit for building cross-platform applications.

##  Project Overview

This repository contains:

- A minimal **Flutter Hello World app**  
- Step-by-step setup instructions  
- The **AI prompts** used to learn Flutter  
- Troubleshooting notes & solutions  
- A toolkit designed to help any beginner start with Flutter confidently

##  Project Goal

1. Learn Flutter using Generative AI assistance  
2. Set up a working Flutter environment  
3. Build and run a simple sample application  
4. Document the learning process for easy replication

##  About Flutter

Flutter is a UI SDK by Google that enables developers to build **Android, iOS, Web, and Desktop apps** from one codebase. It uses the **Dart** programming language and a widget-based architecture.

##  Getting Started

### 1️⃣ Install Flutter
Follow the official installation guide for your OS:

➡️ https://docs.flutter.dev/get-started/install

After installing, verify:

```bash
flutter doctor
```

Install any missing components (Android Studio, SDKs, licenses, emulators).

### 2️⃣ Clone This Repository

```bash
git clone https://github.com/rachaelkamau-15/flutter-beginner-toolkit.git
cd flutter-beginner-toolkit
```


### 3️⃣ Run the App

Make sure an emulator or phone is connected.

```bash
flutter run
```

## 📁 Project Structure

```
hello_flutter/
│
├── lib/
│   └── main.dart
│
├── android/
├── ios/
├── web/
├── test/
└── pubspec.yaml
```

##  Minimal Working Example

The main file that displays the “Hello Flutter” screen is:  
`lib/main.dart`

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text("Hello Flutter")),
        body: const Center(
          child: Text(
            "Welcome to my first Flutter app!",
            style: TextStyle(fontSize: 24),
          ),
        ),
      ),
    );
  }
}
```

##  AI Prompt Journal

Below are some of the prompts used during development:

### Prompt 1
> “Explain Flutter in simple terms and show me how to install it.”

### Prompt 2
> “Generate a minimal Flutter Hello World app with comments.”

### Prompt 3
> “How do I fix the Flutter doctor Android licenses error?”

### Prompt 4
> “Explain what the main.dart code does in Flutter.”

AI helped clarify confusing parts, troubleshoot errors, and simplify setup.

##  Common Issues & Fixes

| Issue | Fix |
|------|-----|
| `flutter: command not found` | Add Flutter/bin to PATH |
| Android licenses error | Run `flutter doctor --android-licenses` |
| Emulator not launching | Enable virtualization (Intel VT-x / AMD-V) |
| Gradle build failed | Use JDK 17 |
| No device detected | Start emulator or connect device via USB |

##  References

- Flutter Docs → https://docs.flutter.dev  
- Dart Language → https://dart.dev  
- Flutter Widget Catalog  
- YouTube: Flutter crash course by Fireship  

##  Status

✔ Project complete  
✔ Code tested  
✔ Documentation ready  
✔ Meets Moringa AI Capstone criteria  

##  Contributions

Feel free to fork this project, submit PRs, or extend the app with additional widgets, navigation, or themes.

##  Author
**Rachael Kamau**  
Beginner Flutter Developer  
Moringa School AI Capstone Project
