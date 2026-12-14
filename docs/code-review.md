# Code Review Notes — `flutter_Course_taskes`

> **Scope:** Factual, documentation-only review based on reading every Dart source file, `pubspec.yaml`, `analysis_options.yaml`, and `test/widget_test.dart` across all 13 course task folders. **No code files were modified.** All recommendations below are explicitly marked as **Suggestions**.

---

## 1. Recurring Patterns Across the Repository

### Strengths & Positive Evolution
- **Steady architectural maturation:** Early tasks (`flutter_application_1_welcome_app`) keep a flat `constants/` + `presentation/home/` layout, while later projects (`quiz_app`, `audio_player`, `clock_app`, `shared_perf`) separate `constants/`, `models/`, `helpers/` or `extentions/`, and `presentation/{screens,widgets}` cleanly.
- **Reusable utilities and `BuildContext` extensions:** Starting in `quiz_app` and continuing through `audio_player`, `clock_app`, and `shared_perf`, the codebase introduces `BuildContext` extensions for screen metrics (`MediaQuire`, `MediaQueryExt`, `DeviceSize`), navigation helpers (`NavigatorHelpers`, `Navigation`), spacing helpers (`verticalSpace`/`horizontalSpace`), and a typed `CacheHelper` wrapper for `SharedPreferences`.
- **Consistent Material 3 & linting baseline:** Every Flutter app enables `useMaterial3: true` and includes `package:flutter_lints/flutter.yaml`; `clock_app` and `shared_perf` additionally turn on `prefer_const_constructors: true`.
- **Clean presentation extraction:** Constants (`Routes`, `MyStrings`, `MyText`, `MyImages`, `MyAnimations`) and sub-widgets are separated out of root screen files in almost every Flutter task.

### Repo-Wide Risks & Technical Debt
1. **Unmodified boilerplate widget tests (`9 / 9` Flutter apps):** Every `test/widget_test.dart` still contains the default Flutter counter smoke test (`expect(find.text('0'), findsOneWidget)`). In `business_card_and_news_app` and `all_in_one_app`, `test/widget_test.dart` also fails to compile because it invokes `const MyApp()` while `MyApp` is non-`const` and requires a router parameter (`appRouter` / `router`).
2. **Undisposed controllers & unguarded async callbacks:** `TextEditingController`, `PageController`, `Future.delayed`, and stream subscriptions are created without `dispose()` cleanup or `mounted` guards across `quiz_app`, `audio_player`, `clock_app`, and `shared_perf`.
3. **Unchecked remote image loads:** Six apps (`flutter_application_1_welcome_app`, `business_card_and_news_app`, `calculator_app`, `chat_ui_app`, `all_in_one_app`, `audio_player`) depend on third-party image URLs (`Image.network` / `NetworkImage`) with no `errorBuilder`, `loadingBuilder`, or local fallback asset.
4. **Naming inconsistencies and typos in identifiers/paths:** Examples include `chate_ui_app` (`chat_ui_app/pubspec.yaml`), `massages.dart`, `StroyBox`, `calcuator.dart`, `media_quire.dart`, `extantions/`, `extentions/`, `inti_audio.dart`, `deviceHigh`, `hourMinuetsColor`, and `shared_perf`.
5. **Default `pubspec.yaml` metadata:** All 9 Flutter apps retain `description: "A new Flutter project."` and several sub-project `README.md` files retain template placeholders (`your-username`, generic Firebase/Provider descriptions in the prior root `README.md`).

---

## 2. Per-Task Factual Audit

### `task 1` — Dart Basics CLI (`task 1/task_1.dart`)
- **Strengths:** Cleanly groups all 8 exercises into a `Task1` class with an interactive CLI menu (`printMenu()`) and named parameters (`squareOfNumber`, `ageCalculator`). Correctly uses `const` for `rating1`–`rating3` and `averageRating`.
- **Observed Risks:**
  - `int.parse(stdin.readLineSync()!)` throws on `null` (EOF) or non-integer user input.
  - `ageCalculator` does not guard against `futureYear < birthYear` (produces negative ages).
- **Suggestions:**
  - Use `int.tryParse(stdin.readLineSync() ?? '')` with fallback validation instead of `!` + `int.parse`.
  - Allow user input for the temperature converter or note that values (`37.5°C`, `99.5°F`) are fixed demo inputs.

### `task 2` — Conditionals, Switch & Collections (`task 2/task_2.dart`)
- **Strengths:** Organizes 7 exercises inside `Task2` with clear doc comments mirroring the assignment prompts and named required parameters.
- **Observed Risks / Bugs:**
  - `checkPrimeNumber` initializes `bool isPrime = true;` and loops `for (int i = 2; i < number; i++)`, so `number <= 1` (e.g., `0`, `1`, or negative numbers) is incorrectly reported as prime.
  - `checkVowelOrConsonant` checks only lowercase `'a'`, `'e'`, `'i'`, `'o'`, `'u'`; uppercase vowels (`'A'`) or multi-character/non-letter strings fall into the `consonant` branch.
  - `simpleCalculator` does not check `number2 == 0` for `'/'` (outputs `Infinity` or `NaN` in Dart `double` division).
  - `useOfCollections` uses `for (var element in list)` to build `map`, even though the assignment comment specifies *"without using any loops (for, while, or do-while)"*.
- **Suggestions:**
  - Guard `if (number <= 1) isPrime = false;` and iterate only up to `sqrt(number)` (`i * i <= number`).
  - Normalize character input via `character.trim().toLowerCase()` and validate single alphabetic characters.
  - Replace the `for-in` loop in `useOfCollections` with `Map.fromIterable` / `Map.fromEntries(list.map((e) => MapEntry(e, e * e)))` or a collection-for literal.
  - Check `number2 == 0` before dividing in `simpleCalculator`.

### `task 3` — Loops, Functions & Console To-Do (`task 3/task_3.dart`)
- **Strengths:** Implements all 7 exercises in `Task3`, including an interactive `while (true)` console `todoApp()` supporting add, remove, view, and exit, plus a clean index-mirrored `isPalindrome()`.
- **Observed Risks:**
  - `int.parse(stdin.readLineSync() ?? '')` throws `FormatException` when input is blank or non-numeric (both in `main()` and inside `todoApp()`).
  - `printAreaOfCircle(int radius)` hardcodes `3.14` instead of `dart:math`'s `pi`, and `printPattern()` uses string repetition (`"*" * i`) rather than nested loops as stated in the exercise comment.
  - `todoApp()` removes tasks by exact string equality (`tasks.remove(task)`) without indicating whether the task existed.
- **Suggestions:**
  - Parse menu selections with `int.tryParse` and loop on invalid input.
  - Import `dart:math` for `pi`, accept `double radius`, and show confirmation/not-found feedback on `tasks.remove(task)` (which returns `bool`).

### `task 4` — Dart OOP Classes (`task 4/classes/*.dart`)
- **Strengths:** Covers encapsulation (`_width`, `_height`, private fields in `BankAccount`), getters/setters, computed properties (`Rectangle.area`), abstract base classes (`shap.dart`), and inheritance with `@override` (`shap2.dart`).
- **Observed Risks / Bugs:**
  - `bank_account.dart`:
    - Uses unchecked `stdin.readLineSync()!` and `int.parse`/`double.parse`, plus unchecked `customers[index]` indexing (`RangeError` if user enters an out-of-range index or 1-based number like `2` for a 2-element list).
    - `depositMoney` and `withdrawMoney` do not reject negative amounts (a negative withdrawal would increase `_balanceAmount`).
    - Uses `late` fields assigned in the constructor body instead of an initializer list.
  - `rectangle.dart`: Constructor initializes `_width` and `_height` directly without running the `> 0` check implemented in the `width`/`height` setters, allowing negative dimensions at construction time.
  - `shap.dart`: Method is named `Area()` (UpperCamelCase instead of Dart's `lowerCamelCase` convention); `Shape` uses `late int _width, _height` without declaring an abstract `double area();` contract.
  - `shap2.dart`: `Square` accepts separate `width` and `height` parameters (allowing non-square rectangles) and duplicates `Shape.area()` verbatim.
- **Suggestions:**
  - Validate positive deposit/withdrawal amounts and bounds-check `index` in `bank_account.dart`.
  - Enforce `width > 0` / `height > 0` in `Rectangle`'s constructor (or route through setters/asserts).
  - Declare `double area();` as an abstract method on `Shape` in `shap.dart` (in `lowerCamelCase`) and give `Square` a single `side` parameter forwarding `super(width: side, height: side)`.

---

### `flutter_application_1_welcome_app` — Welcome App
- **Strengths:** Cleanly separates strings (`MyString`), text styles (`MyTextStyle`), app bar (`homeAppBar()`), and drawer (`HomeDrawer`) into dedicated files even for a first Flutter exercise.
- **Observed Risks:**
  - `Image.network(MyString.photoLink)` has no `loadingBuilder` or `errorBuilder`; offline launches throw an unhandled image load exception.
  - `test/widget_test.dart` tests the default counter app instead of `MyHomePage`.
- **Suggestions:**
  - Add `loadingBuilder` and `errorBuilder` to `Image.network`, and convert `homeAppBar()` into a `PreferredSizeWidget` class or inline `AppBar`.
  - Replace the template test with a smoke test verifying `MyString.homePageTitle` and drawer opening.

### `business_card_and_news_app` — Business Card & Flutter News (`name: business_card`)
- **Strengths:** Introduces centralized named routing (`Routes` + `MyAppRouter.onGenerateRoute` with a fallback route), custom bundled `.ttf` fonts (`BungeeSpice`, `DancingScript`), and `RichText` styling on `FlutterNewsPage`.
- **Observed Risks / Bugs:**
  - `MyApp` stores a non-`final` `MyAppRouter appRouter` field and suppresses the lint with `// ignore: must_be_immutable`.
  - `BusinessCardScreen` and `FlutterNewsPage` lay out content in a non-scrollable `Column` with `Spacer`s and fixed image/avatar sizes (`radius: 105`, `height: 200`), risking vertical `RenderFlex` overflow on compact screens or landscape orientation.
  - `test/widget_test.dart` calls `const MyApp()`, which fails to compile because `MyApp` has a required `appRouter` parameter and no `const` constructor.
  - `business_card_screen.dart` hardcodes an unverified external image URL and placeholder phone/email strings with no tap action (`url_launcher` is not used).
- **Suggestions:**
  - Make `appRouter` `final` and add `const MyApp({super.key, required this.appRouter})`.
  - Wrap `BusinessCardScreen` and `FlutterNewsPage` bodies in `SingleChildScrollView` (replacing `Spacer` with `SizedBox` or `LayoutBuilder` + `ConstrainedBox`).
  - Fix `test/widget_test.dart` to pass `MyAppRouter()` and verify navigation between routes.

### `calculator_app` — Integer Calculator
- **Strengths:** Clean visual separation between `HomeScreen` state, `result_box.dart` presentation helpers, and `constants/` (`MysColors`, `MyStrings`, `MyImages`).
- **Observed Risks / Bugs:**
  - **Incorrect exponentiation operator (`home_screen.dart:123`):** `result = number1 ^ number2;` executes Dart's **bitwise XOR**, not exponentiation (e.g., `2 ^ 3` yields `1` instead of `8`).
  - **Division / modulus by zero crash (`home_screen.dart:107, 132`):** Because `number2` initializes to `0`, tapping `÷ Division` (`number1 ~/ number2`) or `% Modulus` (`number1 % number2`) immediately throws `UnsupportedError` / `IntegerDivisionByZeroException`.
  - **Overflow risk on narrow screens:** `addMinusBox()` places two `170px` `SizedBox`es separated by a `40px` `SizedBox` (`380px` total width) inside a `Row`, and `buildResultBox()` uses three fixed `70px` boxes with `fontSize: 40` (multi-digit results overflow horizontally).
  - **Unused empty file:** `lib/test.dart` is completely empty.
  - **Helper functions vs. `StatelessWidget`:** `buildResultBox`, `getOperationIcon`, `equalIcon`, `buildNumberField`, and `addMinusBox` (untyped return) are helper methods/functions rather than `StatelessWidget` classes.
- **Suggestions:**
  - Use `dart:math`'s `pow(number1, number2).toInt()` (or `double` results) for exponentiation, and guard `if (number2 == 0)` with user feedback (e.g., `SnackBar` or error state) before `~/` and `%`.
  - Replace fixed `170px` / `70px` widths with `Expanded` + `FittedBox` so large results and compact viewports never overflow.
  - Remove empty `lib/test.dart` and convert UI builder functions into `const` `StatelessWidget`s.

### `chat_ui_app` — Chat UI Prototype (`name: chate_ui_app`)
- **Strengths:** Demonstrates dark `ThemeData`, `AnimatedSplashScreen`, a dedicated `ChatModel` data class with factory method `getChatModels()`, horizontal `ListView.builder` stories, and `CustomScrollView` slivers.
- **Observed Risks / Bugs:**
  - **Invalid `ParentDataWidget` (`chat_list.dart:14` inside `chat_screen.dart:28`):** `ChatList.build()` returns `Expanded(child: ListView.builder(...))`, and `ChatScreen` mounts `ChatList` inside a `SliverToBoxAdapter`. `Expanded` is only valid as a direct child of `Flex` (`Row`/`Column`), causing a Flutter framework error (`Incorrect use of ParentDataWidget`) in debug mode.
  - **Hardcoded `itemCount: 10`:** Both `ChatList` and `StroyBox` hardcode `itemCount: 10` instead of `chatModel.length`, and `ChatModel.getChatModels()` loops `0..9` over untyped `static const List` arrays (`names`, `massages`, `times`).
  - **Static controls:** `SearchBox` is a non-interactive `Container` + `Text('Search')`, and the `AppBar` call/more `IconButton`s have empty `() {}` handlers.
  - **Typos:** `chate_ui_app`, `massages.dart` / `RandomMassages`, `StroyBox`.
- **Suggestions:**
  - Replace `SliverToBoxAdapter(child: ChatList(...))` with a `SliverList.builder` (removing `Expanded` and `shrinkWrap: true` for better scroll performance too).
  - Type all constant lists as `List<String>` and use `chatModel.length`.
  - Replace `SearchBox` with a `TextField` wired to filter `chatModel`.

### `all_in_one_app` — Consolidated Hub App
- **Strengths:** Combines four earlier screens (`BusinessCardScreen`, `FlutterNewsPage`, `CalculatorHomeScreen`, `ChatScreen`) under a unified `AnimatedSplashScreen` and `MyAppRouter` navigation hub.
- **Observed Risks / Bugs:**
  - **Missing custom font assets:** `BusinessCardScreen` references `fontFamily: 'BungeeSpice'` and `fontFamily: 'DancingScript'`, but `all_in_one_app/pubspec.yaml` declares neither font and the `.ttf` files are absent from `all_in_one_app/`.
  - **Inherited bugs from duplicated code:** Carries over the `calculator_app` XOR (`^`) and divide-by-zero bugs (`calcuator.dart`) and the `chat_ui_app` `Expanded`-inside-`SliverToBoxAdapter` bug (`chat_list.dart` + `chat_screen.dart`).
  - **Stale metadata & broken test:** `MaterialApp.title` is still `'Chat UI App'`; `MyApp` has a mutable `MyAppRouter router` (`// ignore: must_be_immutable`); and `test/widget_test.dart` calls `const MyApp()` which fails to compile.
- **Suggestions:**
  - Copy and declare the `BungeeSpice` and `DancingScript` font assets in `all_in_one_app/pubspec.yaml`, update `MaterialApp.title`, and apply the calculator/chat fixes above.
  - If maintaining both standalone apps and a hub app, extract shared feature screens into local Dart/Flutter packages (`path:` dependencies) instead of copying files.

### `quiz_app` — Timed Quiz App
- **Strengths:** One of the most complete user flows in the repository: bundled logo splash screen, 3-page Lottie onboarding with `SmoothPageIndicator`, regex-validated player name `Form`, `PopScope` back-button lock during gameplay, color-coded countdown `TimerBox`, and clean `models/` (`Questions`, `Answers`).
- **Observed Risks / Bugs:**
  - **Final question never scored (`quiz_screen.dart:118-131`):** In `nextButton()`, when `isLastQuestion` is `true`, the handler calls `endMessage(context: context, score: score)` and `return;` *before* running `if (selectedAnswer == correctAnswer) { score++; }`. As a result, the maximum achievable score is `9 / 10` even with 100% correct answers.
  - **Incorrect trivia answer & uneven choices (`constants/questions.dart:36-41, 54-58`):** Question 7 (*"What is the largest bird in the world?"*) marks `'Owl'` as `isCorrect: true` instead of `'Ostrich'`, and Question 10 (*"What is the smallest ocean in the world?"*) only defines 3 answers instead of 4.
  - **Uncancelled timer loop & missing `mounted` checks (`quiz_screen.dart:158-169`, `splash_screen.dart:14-18`):** `customTimer()` runs an `async` `while (time > 0)` loop calling `setState(() {})` without checking `mounted` or cancelling on `dispose()`. Setting `activeTimer = false` does not stop the loop; it keeps ticking in the background and calls `setState` after leaving the screen. `SplashScreen` similarly calls `context.pushReplacement` after `Future.delayed` without checking `mounted`.
  - **Timer reset exploit (`quiz_screen.dart:113-116`):** `nextButton()` resets `time = 10` *before* checking `if (selectedAnswer == null) return;`, allowing players to reset the timer indefinitely without picking an answer.
  - **Controller leaks:** `userNameController` in `HomeScreen` and `pageController` in `OnBoardingScreen` are never disposed.
  - **Unused route & side-effect in `build()`:** `Routers.quizScreen` is declared in `constants/router.dart` but omitted from `AppRouter.onGenerateRoute` (`HomeScreen` navigates directly with `context.pushReplacement(QuizScreen(...))`). `answerButton()` mutates `correctAnswer` during `build()`.
  - **Low contrast on Onboarding page 2:** `OnBoardingScreen` sets `backgroundColor: Colors.grey[800]` on `index == 1`, while `OnBoardingPageWidget` sets title color to `Colors.black` whenever `!isLastPage`.
- **Suggestions:**
  - Evaluate `if (selectedAnswer == correctAnswer) score++;` *before* the `if (isLastQuestion)` early return, and move `time = 10` *after* the `selectedAnswer == null` guard.
  - Replace `while (time > 0)` + `Future.delayed` with a `Timer.periodic` field cancelled in `dispose()` and on quiz completion, checking `if (!mounted) return;`.
  - Fix Question 7's correct answer to `'Ostrich'`, add a 4th option to Question 10, dispose `TextEditingController` and `PageController`, and compute `correctAnswer` from `questions[index].answers.firstWhere((a) => a.isCorrect)` instead of inside `answerButton()`.
  - Use white title text on both dark onboarding pages (`index > 0`).

### `audio_player` — Local Audio Player
- **Strengths:** Clean dark UI with `ScreenUtilInit` responsiveness, bundled local audio assets (`.m4a` & `.mp3`), Lottie playback animations (`astro`, `lottieMusic`, `playing`), seekable progress `Slider`, and gesture-rich `PlayPauseButton` (tap to play/pause, long-press to stop).
- **Observed Risks / Bugs:**
  - **Index-out-of-bounds crash (`control_unit.dart:28-33`, `control_unit_of_music_screen.dart:21-27`):** Both skip-previous buttons write `if (myIndex >= 0) { myIndex--; }` followed by `musics[myIndex]`. Pressing Skip Previous while on track `0` decrements `myIndex` to `-1` and throws `RangeError`.
  - **Duplicate uncancelled stream listeners & post-dispose `setState` (`inti_audio.dart`, `home_screen.dart:30`, `music_screen.dart:21`):** `intAudio(setState)` subscribes to four `audioPlayer` streams without storing or cancelling `StreamSubscription`s and without checking `mounted`. Calling it in `HomeScreen.initState` and again every time the `MusicScreen` bottom sheet opens leaks listeners and triggers `setState() called after dispose()` once the sheet is dismissed.
  - **`Slider` assertion risk (`slider_and_time_row.dart:23-25`):** `Slider(value: position.inSeconds.toDouble(), min: 0, max: duration.inSeconds.toDouble())` will throw an assertion error if `position > duration` or while `duration` is still `0` during track transitions.
  - **Global mutable state:** Top-level mutable globals (`audioPlayer`, `selectedMusic`, `duration`, `position`, `playerState`, `isPlaying`, `myIndex`) are mutated directly across 7 widget files, making state updates fragile (e.g., `onPlayerStateChanged` updates `playerState` without calling `setState`).
  - **Time formatting assumption:** `position.toString().substring(2, 7)` assumes `H:MM:SS.mmmmmm` formatting and breaks for tracks ≥ 10 hours (and omits hours if ≥ 1 hour).
  - **Unused dependency & unawaited async calls:** `path_provider: ^2.0.11` is declared in `pubspec.yaml` but never imported; `audioPlayer.stop()` is not `await`ed before `audioPlayer.play(...)`.
- **Suggestions:**
  - Change skip-previous guard to `if (myIndex > 0) { myIndex--; }` (or wrap around to `musics.length - 1`).
  - Encapsulate `AudioPlayer` and playback state in a `ChangeNotifier` / controller class with proper `StreamSubscription` management and `dispose()`, rather than top-level globals and `intAudio(setState)`.
  - Clamp slider values (`position.inSeconds.toDouble().clamp(0.0, maxDuration)`) with `maxDuration = duration.inSeconds > 0 ? duration.inSeconds.toDouble() : 1.0`.
  - Remove unused `path_provider` from `pubspec.yaml` and format `Duration` with a helper (`inMinutes` / `inSeconds % 60`).

### `clock_app` — Analog & Digital Clock
- **Strengths:** Clean `ClockWidget` abstraction wrapping `one_clock`'s `AnalogClock` and `DigitalClock`, live color customization for all clock elements, `intl` time formatting (`DateFormat.jms()`), and `prefer_const_constructors: true` enabled in `analysis_options.yaml`.
- **Observed Risks / Bugs:**
  - **Side-effect & timer storm inside `build()` (`home_screen.dart:24-31`):** `if (isSelected) { Future.delayed(const Duration(seconds: 3), () { setState(() { isSelected = false; }); }); }` runs on **every `build()`** while `isSelected` is `true` (e.g., every drag frame of the `Slider`), spawning dozens of overlapping `Future.delayed` timers and calling `setState` without checking `mounted`.
  - **Unwired persistence (`cache_helper.dart`, `main.dart`):** `shared_preferences: ^2.3.4` and `CacheHelper` exist in the project, but `CacheHelper.init()` is never called in `main.dart` and none of the clock settings (`isAnalog`, colors, `clockSize`) are saved or loaded.
  - **`Slider` bounds risk on resize/rotation (`home_screen.dart:15, 79-83`):** `late double clockSize = context.width * 0.5;` initializes once from the initial screen width; if the window shrinks or rotates so `clockSize` falls outside `[context.width * 0.3, context.width * 0.9]`, `Slider` throws a `RangeError`/assertion.
  - **Repeated boilerplate & deprecated API:** Four nearly identical `ListView.builder` color-picker methods (`selectColorOfClock`, `selectColorOfHourMinuets`, `selectColorOfSeconds`, `selectColorOfNumbers`) duplicate the same widget code; `Color.withOpacity(...)` is deprecated in newer Flutter SDKs in favor of `withValues(alpha: ...)`.
- **Suggestions:**
  - Replace the `Future.delayed` inside `build()` with a single debounced `Timer? _fadeTimer` triggered only inside event handlers (`onTap`/`onChanged`), cancelled in `dispose()`, and guarded by `if (!mounted) return;`.
  - Wire `CacheHelper.init()` in `main()` and persist `isAnalog`, `clockSize`, and color `.toARGB32()` / `.value` integers (or remove unused `shared_preferences` + `CacheHelper`).
  - Clamp `Slider` `value` into `[min, max]` and consolidate the four color-picker builders into a single reusable `ColorPickerRow(onColorSelected: ...)` widget.

### `shared_perf` — SharedPreferences Persistence Demo
- **Strengths:** Properly calls `WidgetsFlutterBinding.ensureInitialized();` and `await CacheHelper.init();` before `runApp`, uses Dart/Flutter's `Column(spacing: ...)` / `Row(spacing: ...)`, extracts clean reusable widgets (`AppTextFormField`, `CustomButton`, `ShowMyData`), and enables `prefer_const_constructors: true`.
- **Observed Risks:**
  - **Undisposed `TextEditingController`s (`home_screen.dart:17-19`):** `nameController`, `ageController`, and `countryController` are never disposed in `dispose()`.
  - **Unawaited writes & raw `null` display (`home_screen.dart:96-127`, `show_my_data.dart:17`):** `Save` does not `await` the three `CacheHelper.saveData(...)` calls and does not call `setState`, so displayed values stay stale until `Load` is pressed. Before saving or after `Clear`, `ShowMyData` renders `'Name: null'`, `'Age: null'`, `'Country: null'` because `CacheHelper.getData` returns `null` directly into string interpolation. `Clear` also calls `CacheHelper.clearData()` without `await` and leaves existing text in the input fields.
  - **Misleading title & unused helpers:** The `AppBar` title reads `'Save Objects in SharedPreferences'` while saving three standalone `String` keys (`name`, `age`, `country`), `MaterialApp.title` is `'Flutter Demo'`, and `extentions/device_size.dart` & `extentions/navigation_ext.dart` are unused.
- **Suggestions:**
  - Override `dispose()` to dispose all three `TextEditingController`s.
  - Make `Save` and `Clear` callbacks `async`, `await` `CacheHelper` calls, clear controllers on `Clear`, and update state immediately; format missing values as `CacheHelper.getData(key: myKey) ?? 'Not set'` in `ShowMyData`.
  - If demonstrating object persistence, serialize a model (`UserProfile.toJson()` / `fromJson()`) via `dart:convert` (`jsonEncode`/`jsonDecode`) into a single `SharedPreferences` string key.
  - Remove unused extension files or use them, update `MaterialApp.title`, and write widget tests using `SharedPreferences.setMockInitialValues({})`.
