<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=210&section=header&text=Flutter%20Course%20Tasks&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Dart%20Fundamentals%20%E2%80%A2%209%20Progressive%20Flutter%20Apps&descSize=18&descAlignY=62&animation=fadeIn" alt="Flutter Course Tasks Header" width="100%" />

<!-- Stack & Repository Badges (Actual Stack Only) -->
<p>
  <img src="https://img.shields.io/badge/Dart-3.4%2B%20%E2%80%93%203.6%2B-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart SDK 3.4+ to 3.6+" />
  <img src="https://img.shields.io/badge/Flutter-Material%203-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter Material 3" />
  <img src="https://img.shields.io/badge/Course%20Tasks-13%20Folders-79ADAD?style=for-the-badge&logoColor=ffffff&labelColor=21384A" alt="13 Course Task Folders" />
  <img src="https://img.shields.io/badge/Flutter%20Apps-9%20Standalone-79ADAD?style=for-the-badge&logoColor=ffffff&labelColor=21384A" alt="9 Standalone Flutter Apps" />
</p>

<p>
  <img src="https://img.shields.io/badge/audioplayers-6.1.0-396685?style=flat-square&labelColor=21384A" alt="audioplayers" />
  <img src="https://img.shields.io/badge/lottie-3.2%20%E2%80%93%203.3-396685?style=flat-square&labelColor=21384A" alt="lottie" />
  <img src="https://img.shields.io/badge/shared__preferences-2.3.4-396685?style=flat-square&labelColor=21384A" alt="shared_preferences" />
  <img src="https://img.shields.io/badge/flutter__screenutil-5.9.3-396685?style=flat-square&labelColor=21384A" alt="flutter_screenutil" />
  <img src="https://img.shields.io/badge/one__clock-2.0.1-79ADAD?style=flat-square&labelColor=21384A" alt="one_clock" />
  <img src="https://img.shields.io/badge/smooth__page__indicator-1.2.0%2B3-79ADAD?style=flat-square&labelColor=21384A" alt="smooth_page_indicator" />
  <img src="https://img.shields.io/badge/animated__splash__screen-1.3.0-79ADAD?style=flat-square&labelColor=21384A" alt="animated_splash_screen" />
  <img src="https://img.shields.io/badge/intl-0.19.0-79ADAD?style=flat-square&labelColor=21384A" alt="intl" />
</p>

<!-- Quick Navigation -->
<p>
  <a href="#overview">Overview</a> •
  <a href="#tasks--apps-catalog">Tasks Catalog</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#code-review-notes">Code Review</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Flutter Course Tasks** is a progressive learning monorepo containing **4 standalone Dart CLI / OOP exercise folders** (`task 1` through `task 4`) and **9 independent Flutter applications** built across a Flutter training track.

Rather than sharing a single root `pubspec.yaml`, each Flutter task is a complete, self-contained Flutter project with multi-platform scaffolding (`android`, `ios`, `web`, `linux`, `macos`, `windows`), illustrating step-by-step progression through:

- **Dart Fundamentals & OOP** — variables, type conversion, conditionals, `switch`, loops, functions, collections, encapsulation, inheritance, and method overriding.
- **Core Flutter UI & Navigation** — `Scaffold`, `AppBar`, `Drawer`, `Column`/`Row`/`Stack`, custom `.ttf` typography (`BungeeSpice`, `DancingScript`), `onGenerateRoute` named routing, and `CustomScrollView` slivers.
- **Interactive Apps & Media** — stateful integer calculator, animated splash screens, Lottie onboarding with `PageView` + `SmoothPageIndicator`, validated forms, timed multiple-choice quizzes, and local audio playback with seek controls.
- **Responsive UI & Persistence** — `flutter_screenutil` sizing, live analog/digital clocks via `one_clock` + `intl`, and key-value persistence using `shared_preferences`.

---

## Tasks & Apps Catalog

### Part 1 — Dart Fundamentals & OOP (`task 1` – `task 4`)

| Folder | Type | Verified Purpose (From Code) | Key Symbols / Libraries |
| :--- | :--- | :--- | :--- |
| [`task 1`](./task%201/) | Dart CLI | Menu-driven console script (`Task1`) covering 8 introductory exercises: variable printing, two-int output, `pow()` squaring, Celsius/Fahrenheit conversion, `const` 3-rating average, age calculator, `String` → `int`, and `num` → `int`. Includes `task 1.pdf`. | `Task1`, `dart:io`, `dart:math` (`pow`) |
| [`task 2`](./task%202/) | Dart CLI | Menu-driven console script (`Task2`) covering 7 control-flow & collection exercises: odd/even, vowel/consonant, sign check, prime check, 4-op `switch` calculator, list first+last sum + `.add(18)`, and `List`/`Set`/`Map` squaring. Includes `task 2 (1).pdf`. | `Task2`, `dart:io`, `List`, `Set`, `Map` |
| [`task 3`](./task%203/) | Dart CLI | Menu-driven console script (`Task3`) covering 7 loop & function exercises: filter elements `< 5`, print `1..100` skipping `41`, interval evens, circle area (`3.14 * r * r`), interactive console to-do list, palindrome check, and star pattern. Includes `task3 .pdf`. | `Task3`, `todoApp()`, `isPalindrome()`, `dart:io` |
| [`task 4`](./task%204/) | Dart OOP | 5 OOP class files in `classes/`: `BankAccount` (encapsulated getters/setters, deposit, withdraw with `1000` min balance + interactive `main()`), `Car`, `Rectangle` (validated setters & computed `area`), `abstract class Shape` (`Rectangle`/`Triangle` + `main()`), and `Shape` override (`Rectangle`/`Square` with `color`). Includes `Task 3 OOP (1).pdf`. | `BankAccount`, `Car`, `Rectangle`, `Shape`, `Triangle`, `Square`, `dart:io` |

### Part 2 — Standalone Flutter Applications (9 Projects)

| Folder | Pubspec Name | Verified Purpose (From Code) | Notable Screens, Widgets & Packages |
| :--- | :--- | :--- | :--- |
| [`flutter_application_1_welcome_app`](./flutter_application_1_welcome_app/) | `flutter_application_1_welcome_app` | Introductory single-screen welcome app displaying a centered animated network GIF inside a `Scaffold` with a custom `AppBar` and `Drawer`. | `MyHomePage`, `homeAppBar()`, `HomeDrawer`, `Image.network`, `cupertino_icons` |
| [`business_card_and_news_app`](./business_card_and_news_app/) | `business_card` | Two-feature launcher using named routes (`MyAppRouter`): a developer business card screen with custom fonts and contact cards, plus a Cyberpunk 2077 news article screen with `RichText` header and social icons. | `MyHomePage`, `BusinessCardScreen`, `FlutterNewsPage`, `MyAppRouter`, custom fonts `BungeeSpice` & `DancingScript` |
| [`calculator_app`](./calculator_app/) | `calculator_app` | Dark-themed two-operand integer calculator with `+`/`-` operand steppers, framed live equation box (`buildResultBox`), 6 operation buttons (`+`, `-`, `x`, `÷`, `^`, `%`), and a circular network-GIF `Reset All` button. | `HomeScreen`, `buildResultBox()`, `IconButton.outlined`, `CircleAvatar`, `ElevatedButton` |
| [`chat_ui_app`](./chat_ui_app/) | `chate_ui_app` | Dark-themed messaging UI prototype with a 3-second animated splash screen, search bar mockup, horizontal story avatar strip, and 10-item chat list built from `ChatModel.getChatModels()`. | `SplashScreen`, `ChatScreen`, `SearchBox`, `StroyBox`, `ChatList`, `CustomScrollView`, `animated_splash_screen` |
| [`all_in_one_app`](./all_in_one_app/) | `all_in_one_app` | Consolidated showcase app bundling `BusinessCardScreen`, `FlutterNewsPage`, `CalculatorHomeScreen`, and `ChatScreen` behind an `AnimatedSplashScreen` and `MyHomePage` route menu (`MyAppRouter`). | `SplashScreen`, `MyHomePage`, `MyAppRouter`, `CalculatorHomeScreen`, `BusinessCardScreen`, `FlutterNewsPage`, `ChatScreen`, `animated_splash_screen` |
| [`quiz_app`](./quiz_app/) | `quiz_app` | Timed 10-question general-knowledge quiz app featuring a logo splash screen, 3-page Lottie onboarding with worm indicator, regex-validated player name entry form, and a 10-second per-question countdown quiz with result/timeout dialogs. | `SplashScreen`, `OnBoardingScreen`, `HomeScreen`, `UserNameTextFormField`, `QuizScreen`, `TimerBox`, `PopScope`, `lottie`, `smooth_page_indicator` |
| [`audio_player`](./audio_player/) | `audio_player` | Dark-themed local music player bundling 7 audio tracks (`.m4a`/`.mp3`) and 3 Lottie animations, with a scrollable playlist, mini playback control bar, and an expandable `MusicScreen` bottom sheet featuring cover art, skip/play/pause/long-press-stop, and a seekable time slider. | `HomeScreen`, `MusicScreen`, `ListOfMusic`, `ControlUnit`, `PosterWidget`, `SliderAndTimeRow`, `audioplayers`, `lottie`, `flutter_screenutil`, `path_provider` *(declared, unused)* |
| [`clock_app`](./clock_app/) | `clock_app` | Live customizable clock app switching between `AnalogClock` and `DigitalClock` via a translucent-on-edit `Drawer` with `Colors.primaries` color pickers (frame, hands, seconds, numbers) and a size `Slider`. Includes a `CacheHelper` class (not yet wired). | `HomeScreen`, `ClockWidget`, `PickColor`, `ColorBox`, `one_clock`, `intl`, `flutter_screenutil`, `shared_preferences` *(helper present, unwired)* |
| [`shared_perf`](./shared_perf/) | `shared_perf` | Local key-value persistence app initializing `CacheHelper.init()` at startup to Save, Load, and Clear `Name`, `Age`, and `Country` fields in `SharedPreferences` with `SnackBar` notifications and responsive `ScreenUtilInit` layout. | `HomeScreen`, `AppTextFormField`, `CustomButton`, `ShowMyData`, `CacheHelper`, `shared_preferences`, `flutter_screenutil` |

---

## Tech Stack

Every technology and package listed below is verified directly from the repository's `.dart` files and `pubspec.yaml` manifests.

| Category | Technology / Package | Version Constraint(s) | Used In |
| :--- | :--- | :--- | :--- |
| **Language** | Dart SDK | `>=3.4.1 <4.0.0`, `^3.5.4`, `^3.6.0` | All 13 task folders |
| **UI Framework** | Flutter (Material 3) | SDK (`flutter`) | All 9 Flutter apps |
| **Responsive Layout** | [`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil) | `^5.9.3` | `audio_player`, `clock_app`, `shared_perf` |
| **Animations** | [`lottie`](https://pub.dev/packages/lottie) | `^3.2.0`, `^3.3.0` | `quiz_app`, `audio_player` |
| **Splash Transitions** | [`animated_splash_screen`](https://pub.dev/packages/animated_splash_screen) | `^1.3.0` | `chat_ui_app`, `all_in_one_app` |
| **Onboarding Indicator** | [`smooth_page_indicator`](https://pub.dev/packages/smooth_page_indicator) | `^1.2.0+3` | `quiz_app` |
| **Audio Playback** | [`audioplayers`](https://pub.dev/packages/audioplayers) | `^6.1.0` | `audio_player` |
| **Clock Widgets** | [`one_clock`](https://pub.dev/packages/one_clock) | `^2.0.1` | `clock_app` |
| **Date / Time Formatting** | [`intl`](https://pub.dev/packages/intl) | `^0.19.0` | `clock_app` (`DateFormat.jms()`) |
| **Local Persistence** | [`shared_preferences`](https://pub.dev/packages/shared_preferences) | `^2.3.4` | `shared_perf`, `clock_app` *(helper defined)* |
| **Icons** | [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) | `^1.0.6`, `^1.0.8` | All 9 Flutter apps |
| **Declared (Unused)** | [`path_provider`](https://pub.dev/packages/path_provider) | `^2.0.11` | `audio_player` (`pubspec.yaml` only) |
| **Linting & Testing** | `flutter_lints`, `flutter_test` | `^3.0.0` / `^4.0.0` / `^5.0.0` | All 9 Flutter apps |
| **Bundled Assets** | Custom TTF Fonts, Lottie JSON, Local Audio (`.m4a`/`.mp3`), PNG Logo | — | `business_card_and_news_app`, `quiz_app`, `audio_player` |

---

## Project Structure

```text
flutter_Course_taskes/
├── README.md
├── docs/
│   └── code-review.md                      # Detailed per-task factual code review & suggestions
│
├── task 1/                                 # Dart basics CLI (8 exercises) + task 1.pdf
│   └── task_1.dart
├── task 2/                                 # Conditionals, switch & collections CLI + task 2 (1).pdf
│   └── task_2.dart
├── task 3/                                 # Loops, functions & console to-do CLI + task3 .pdf
│   └── task_3.dart
├── task 4/                                 # Dart OOP exercises + Task 3 OOP (1).pdf
│   └── classes/
│       ├── bank_account.dart               # BankAccount + interactive main()
│       ├── car.dart                        # Car class
│       ├── rectangle.dart                  # Rectangle with validated setters & area getter
│       ├── shap.dart                       # Abstract Shape + Rectangle/Triangle + main()
│       └── shap2.dart                      # Shape base + Rectangle/Square overrides
│
├── flutter_application_1_welcome_app/      # Standalone Flutter project (6 platforms)
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart
│       ├── constants/                      # string.dart, text_style.dart
│       └── presentation/home/              # app_bar.dart, drawer.dart, home_page.dart
│
├── business_card_and_news_app/             # Standalone Flutter project (pubspec name: business_card)
│   ├── pubspec.yaml
│   ├── assets/                             # BungeeSpice-Regular.ttf, DancingScript-VariableFont_wght.ttf
│   └── lib/
│       ├── main.dart & router.dart
│       ├── constants/                      # images.dart, routes.dart, text.dart
│       └── presentation/screens/           # home_page.dart, business_card_screen.dart, flutter_news_page.dart
│
├── calculator_app/                         # Standalone Flutter project
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart & test.dart (empty)
│       ├── constants/                      # colors.dart, images.dart, strings.dart
│       └── presentation/
│           ├── screens/home_screen.dart
│           └── widgets/result_box.dart
│
├── chat_ui_app/                            # Standalone Flutter project (pubspec name: chate_ui_app)
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart
│       ├── constants/                      # images.dart, massages.dart, names.dart, times.dart
│       ├── models/chat_model.dart
│       └── presentation/
│           ├── screens/                    # splash_screen.dart, chat_screen.dart
│           └── widgets/                    # chat_list.dart, search_box.dart, stroy_box.dart
│
├── all_in_one_app/                         # Combined hub app (Business Card, News, Calculator, Chat)
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart & router.dart
│       ├── constants/                      # colors, images, routes, strings, text, chat/*
│       ├── models/chat_model.dart
│       └── screens/                        # splash_screen, home_page, calc_app/*, card_app/*, chat/*, widgets/*
│
├── quiz_app/                               # Timed 10-question quiz app
│   ├── pubspec.yaml
│   ├── assets/                             # quizLogo.png, lottie1.json, lottie2.json, lottie3.json
│   └── lib/
│       ├── main.dart
│       ├── constants/                      # on_boarding_info.dart, questions.dart, router.dart
│       ├── helpers/                        # app_router.dart, media_quire.dart, navigator.dart
│       ├── models/                         # answers.dart, questions.dart
│       └── presentation/                   # splash/, onBoarding/, home/, quiz/
│
├── audio_player/                           # Local audio player app
│   ├── pubspec.yaml
│   ├── assets/
│   │   ├── audios/                         # 6 .m4a tracks + 1 .mp3 track
│   │   └── lottie/                         # astro.json, lottieMusic.json, playing.json
│   └── lib/
│       ├── main.dart
│       ├── constants/                      # animations.dart, audio.dart, images.dart, musics.dart
│       ├── extantions/media_quiry.dart
│       ├── models/music.dart
│       └── presentation/                   # screens/ (home, music), widgets/ (home/*, music/*)
│
├── clock_app/                              # Analog & digital clock customization app
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart
│       ├── helpers/                        # DataBase/cache_helper.dart, extensions/device_size.dart
│       └── presentation/                   # screens/home_screen.dart, widgets/ (clock_widget, pick_color)
│
└── shared_perf/                            # SharedPreferences Save/Load/Clear demo app
    ├── pubspec.yaml
    └── lib/
        ├── main.dart
        ├── constants/keys.dart
        ├── extentions/                     # device_size.dart, navigation_ext.dart
        ├── helper/                         # cache_helper.dart, spacing.dart
        └── presentation/                   # home_screen.dart, widgets/ (app_text_form_field, custom_button, show_my_data)
```

---

## Getting Started

### Prerequisites

- **Dart SDK** — `>=3.4.1` for earlier tasks; **`^3.6.0`** to run all projects including `audio_player`, `clock_app`, and `shared_perf`.
- **Flutter SDK** — compatible with the Dart SDK constraint of the app you want to run, plus a configured target device/emulator (Android, iOS, Web, Linux, macOS, or Windows).
- **Internet access** *(recommended)* — `flutter_application_1_welcome_app`, `business_card_and_news_app`, `calculator_app`, `chat_ui_app`, `all_in_one_app`, and `audio_player` load avatars, banners, GIFs, or cover art from external URLs via `NetworkImage` / `Image.network`.

### 1. Clone the Repository

```bash
git clone https://github.com/omarek386/flutter_Course_taskes.git
cd flutter_Course_taskes
```

### 2. Run a Dart CLI / OOP Task (`task 1` – `task 4`)

These folders contain standalone `.dart` files with no `pubspec.yaml`:

```bash
# Menu-driven Dart basics, conditionals, and loops tasks
dart run "task 1/task_1.dart"
dart run "task 2/task_2.dart"
dart run "task 3/task_3.dart"

# Executable OOP tasks in task 4 (have a main() entry point)
dart run "task 4/classes/bank_account.dart"
dart run "task 4/classes/shap.dart"
```

> **Note:** `task 4/classes/car.dart`, `rectangle.dart`, and `shap2.dart` define reusable classes without a `main()` function.

### 3. Run Any Flutter App

There is **no root `pubspec.yaml`** — navigate into any individual Flutter app directory, fetch its dependencies, and launch it:

```bash
# Example: run the Quiz App
cd quiz_app
flutter pub get
flutter run
```

Replace `quiz_app` with any of the 9 standalone Flutter project directories:

- `flutter_application_1_welcome_app`
- `business_card_and_news_app`
- `calculator_app`
- `chat_ui_app`
- `all_in_one_app`
- `quiz_app`
- `audio_player`
- `clock_app`
- `shared_perf`

---

## Screenshots

The screenshots below are sourced directly from the existing sub-project `README.md` files in this repository. (`all_in_one_app`, `clock_app`, and `shared_perf` do not currently include screenshots in the repository.)

<details open>
<summary><strong>Audio Player</strong> — Home & Music Player Screens (<code>audio_player</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/6ef0bee2-1e1e-4c67-9205-5beea7231fac" width="240" alt="Audio Player Home Screen" />
  <img src="https://github.com/user-attachments/assets/0feb5e37-dcea-486f-b04a-535df5d05b1a" width="240" alt="Audio Player Music Screen" />
</p>
</details>

<details>
<summary><strong>Quiz App</strong> — Splash, Onboarding, Home & Quiz Screens (<code>quiz_app</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/cbc59caf-c370-436d-a800-aba7db10b82c" width="200" alt="Quiz App Screen 1" />
  <img src="https://github.com/user-attachments/assets/cd5a02a6-6585-401e-b3cb-fc8460bb0ae6" width="200" alt="Quiz App Screen 2" />
  <img src="https://github.com/user-attachments/assets/1df0d806-6576-4b64-8636-b7edfa6770e5" width="200" alt="Quiz App Screen 3" />
  <img src="https://github.com/user-attachments/assets/5f9d77a4-e205-4ce3-9d69-bf505bab78a6" width="200" alt="Quiz App Screen 4" />
  <img src="https://github.com/user-attachments/assets/51760ea1-456f-4547-81ed-0071fce513a7" width="200" alt="Quiz App Screen 5" />
  <img src="https://github.com/user-attachments/assets/c93079f7-0157-416a-8838-34ea9041082b" width="200" alt="Quiz App Screen 6" />
  <img src="https://github.com/user-attachments/assets/38d539da-7518-4eb5-943e-0eadda4f799e" width="200" alt="Quiz App Screen 7" />
  <img src="https://github.com/user-attachments/assets/588d447a-9684-4ead-90ec-f4b608eba306" width="200" alt="Quiz App Screen 8" />
</p>
</details>

<details>
<summary><strong>Chat UI App</strong> — Splash & Chats Screen (<code>chat_ui_app</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/ae24e9dc-f480-4c1a-afda-c5bcfd7bd364" width="240" alt="Chat UI Splash Screen" />
  <img src="https://github.com/user-attachments/assets/7754454d-0034-48c0-8239-1366532194fc" width="240" alt="Chat UI Chats Screen" />
</p>
</details>

<details>
<summary><strong>Calculator App</strong> — Main Screen (<code>calculator_app</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/ee3a361d-311f-454b-bc97-9504378ab0f6" width="240" alt="Calculator App Screen" />
</p>
</details>

<details>
<summary><strong>Business Card &amp; Flutter News App</strong> — Home, Business Card &amp; News Screens (<code>business_card_and_news_app</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/28a11116-e682-4429-9879-5269ed2276d7" width="220" alt="Business Card & News Screen 1" />
  <img src="https://github.com/user-attachments/assets/74bb6a72-f11f-40b4-8f4f-c10f0aa7263e" width="220" alt="Business Card & News Screen 2" />
  <img src="https://github.com/user-attachments/assets/4564e116-6437-4462-836d-a32876077082" width="220" alt="Business Card & News Screen 3" />
</p>
</details>

<details>
<summary><strong>Welcome App</strong> — Home &amp; Drawer Screens (<code>flutter_application_1_welcome_app</code>)</summary>
<br />
<p align="center">
  <img src="https://github.com/user-attachments/assets/ef5ce99e-f57f-47b9-ba39-7b9f0ef35874" width="240" alt="Welcome App Home" />
  <img src="https://github.com/user-attachments/assets/1907b218-adc4-4be6-9380-8afd200c1161" width="240" alt="Welcome App Drawer" />
</p>
</details>

---

## Code Review Notes

A thorough, factual, file-by-file review of all 13 course tasks — covering per-task strengths, recurring architectural patterns, concrete bugs/risks verified in the code, and clearly labeled improvement suggestions — is documented in **[`docs/code-review.md`](./docs/code-review.md)**. *(Documentation-only audit: no application code was altered.)*

### High-Level Audit Highlights

| Area | Key Verified Findings |
| :--- | :--- |
| **Clear Progression** | Noticeable architectural growth across the course: early single-screen apps evolve into `constants/`, `models/`, `helpers/`, `extensions/`, and `presentation/{screens,widgets}` layers with custom `BuildContext` extensions and `flutter_screenutil`. |
| **Logic & Runtime Risks** | **1)** `calculator_app` & `all_in_one_app` use bitwise XOR (`^`) for exponentiation and lack zero guards on `~/` and `%`. **2)** `chat_ui_app` & `all_in_one_app` nest `Expanded` inside `SliverToBoxAdapter`. **3)** `quiz_app` exits before scoring the final question, marks `'Owl'` as the largest bird, and runs an uncancelled `while` timer loop without `mounted` checks. **4)** `audio_player` decrements `myIndex` to `-1` when skipping back from index `0` and registers uncancelled stream listeners on every bottom-sheet open. **5)** `clock_app` schedules `Future.delayed(..., setState)` inside `build()` on every rebuild while `isSelected` is true, and leaves `CacheHelper` unwired. |
| **Repo-Wide Patterns** | All 9 `test/widget_test.dart` files retain the default Flutter counter smoke test (none match the actual UIs; `business_card_and_news_app` and `all_in_one_app` tests won't compile due to required router args). Controllers (`TextEditingController`, `PageController`) are rarely disposed, and remote `Image.network` widgets lack error/loading fallbacks. |

> Read the complete per-task breakdown and labeled suggestions in **[`docs/code-review.md`](./docs/code-review.md)**.

---

## Author

<div align="center">

### Omar Khalifa

<p>
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&logo=github&logoColor=ffffff&labelColor=21384A" alt="GitHub" />
  </a>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Website-omarkhalifa.me-79ADAD?style=for-the-badge&logo=googlechrome&logoColor=ffffff&labelColor=21384A" alt="Website" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=ffffff&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&logo=gmail&logoColor=ffffff&labelColor=21384A" alt="Email" />
  </a>
</p>

<!-- Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=120&section=footer&text=Flutter%20Course%20Tasks%20%E2%80%A2%20Omar%20Khalifa&fontSize=18&fontColor=ffffff&fontAlignY=68" alt="Flutter Course Tasks Footer" width="100%" />

</div>
