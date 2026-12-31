# NaviSense

**An experimental Android prototype for assistive navigation: speak your destination, point the phone's camera at the street, and receive guidance and hazard cues as distinct vibration patterns instead of continuous voice instructions.**

---

## Table of Contents

1. [What Is NaviSense](#1-what-is-navisense)
2. [Why This Project Exists](#2-why-this-project-exists)
3. [Our Objectives](#3-our-objectives)
4. [How the App Works](#4-how-the-app-works)
5. [Haptic Feedback System](#5-haptic-feedback-system)
6. [Project Directory Explained](#6-project-directory-explained)
7. [Current Implementation Status](#7-current-implementation-status)
8. [Tech Stack](#8-tech-stack)
9. [Getting Started](#9-getting-started)
10. [Permissions](#10-permissions)
11. [UI and Accessibility Expectations](#11-ui-and-accessibility-expectations)
12. [Safety and Limitations](#12-safety-and-limitations)
13. [Roadmap](#13-roadmap)

---

## 1. What Is NaviSense

NaviSense is a smartphone-based assistive navigation application designed primarily for visually impaired and blind individuals. Its main purpose is to help visually impaired people navigate their surroundings with greater independence, confidence and environmental awareness.

We believe navigation is not just about knowing which direction to take to reach a destination. It is also about understanding what is happening around you while moving. For a visually impaired person, everyday activities such as walking through streets, navigating crowded areas, identifying nearby vehicles and avoiding obstacles can be challenging. They may need to depend on another person or continuously listen to audio instructions.

Traditional mobility aids and existing assistive technologies provide important support. NaviSense does not compete with them; it explores an additional approach built on commonly available smartphone technology.

NaviSense aims to combine:

- **Real-time camera-based object detection** — the phone's rear camera watches the scene ahead and recognises supported objects such as cars, buses, trucks, motorcycles and bicycles.
- **Voice-based destination input** — the user speaks the destination instead of typing it on a small visual keyboard.
- **Navigation direction guidance** — the app produces turn-by-turn style instructions (turn left, turn right, continue straight, stop).
- **Haptic feedback through vibration** — those instructions are delivered as distinguishable vibration patterns the user can feel, not read or listen to.
- **Environmental and potential hazard awareness** — the app is intended to notice changes in the scene (for example, a vehicle appearing to grow larger across frames) and raise a hazard alert that takes priority over ordinary navigation cues.

The central idea is to communicate useful information through vibration patterns instead of relying entirely on spoken instructions, so the user can keep listening to the real world around them.

**What the repository contains today:** a Kotlin + Jetpack Compose single-activity app with a working CameraX rear-camera preview, working voice destination input through Android's `SpeechRecognizer`, a scripted demo navigation flow emitted as a Kotlin `Flow`, and a modular vibration engine with three implemented patterns. Object detection and hazard analysis are not yet integrated. The exact state of every feature is documented honestly in sections 4, 5 and 7.

## 2. Why This Project Exists

The motivation comes from the challenges visually impaired individuals experience when independently navigating everyday environments. One distinction drives the whole design:

**Knowing where to go and knowing what is happening around you are two different things.**

A conventional navigation application may guide someone toward a destination, but it does not necessarily provide sufficient awareness of nearby vehicles, obstacles or changing surroundings. A routing app can say "turn right in 50 metres" while a car is pulling out right next to the walker. NaviSense explores whether a smartphone camera and intelligent software can provide an additional layer of environmental awareness.

The second motivation is the cost of audio. Constant voice announcements compete with the environmental sounds a visually impaired person deliberately listens to: traffic flow, footsteps, other people, echoes. Continuously listening to spoken instructions is distracting precisely when attention matters most. NaviSense therefore uses a small vocabulary of distinct vibration patterns to communicate the essentials silently:

- **One long vibration:** move left.
- **Two short vibrations:** move right.
- **Strong double vibration:** stop, or potential hazard detected.
- **No vibration (neutral cue):** continue straight, depending on implementation.

The user should be able to understand these signals without looking at the phone screen at all.

Third, affordability: the device is the smartphone the user already owns, not specialised hardware costing hundreds of dollars.

Finally, and most importantly: **this project is not a replacement for a white cane or a guide dog.** It is an exploration of an additional technological support layer that could improve accessibility and independence. See section 12 for the full list of claims this project explicitly does not make.

## 3. Our Objectives

The project has six primary objectives:

1. **Independence.** Help visually impaired individuals navigate with less dependence on another person. Everyday trips that currently require a companion should become possible alone, with the phone providing the cues a sighted helper would otherwise give.
2. **Environmental awareness.** Detect selected objects — initially vehicles such as cars, buses, trucks, motorcycles and bicycles — and communicate potential hazards through a priority alert channel.
3. **Accessible interaction.** Allow users to interact through voice rather than visual controls. Buttons exist and are large, but the primary input path is speaking, and the primary output path is touch.
4. **Non-audio guidance.** Communicate navigation directions through vibration patterns that are distinguishable from one another by feel alone, keeping the user's ears free for the environment.
5. **Affordability.** Use a smartphone as the primary device rather than requiring expensive specialised hardware. Everything in the prototype runs on a normal Android phone.
6. **Future development.** Explore wearable haptic devices (for example a wristband or vest motor) that connect to the smartphone through Bluetooth, so vibrations can be delivered somewhere more noticeable than a pocket.

## 4. How the App Works

The intended user journey has six steps. Each is explained below together with its **current implementation state** in this repository.

### Step 1 — Open the application

*Implemented.*

The user opens NaviSense on an Android smartphone. The launcher entry is `MainActivity` (declared in the manifest with the `MAIN` / `LAUNCHER` intent filter). On launch, the activity requests the camera permission if it is not already granted, constructs the haptics stack (`PhoneVibrationAdapter` wrapped in a `HapticEngine`), initialises speech recognition if the microphone permission is available (requesting it otherwise), and then renders a single Jetpack Compose screen inside `NaviSenseTheme`: a black, full-height column containing the camera preview at the top, two full-width 56 dp buttons (**🎤 Speak Destination** and **Start Navigation**, both yellow with black text), the recognised destination, a status line, and a large headline showing the current navigation instruction. The interface is intentionally simple: one screen, no menus, no navigation between pages.

### Step 2 — Enter the destination through voice

*Implemented.*

The user presses **🎤 Speak Destination** and speaks the destination name. Android's `SpeechRecognizer` converts the spoken input into text:

- `MainActivity.initializeSpeech()` creates the recognizer with `SpeechRecognizer.createSpeechRecognizer(this)` and an intent configured for `RecognizerIntent.ACTION_RECOGNIZE_SPEECH`, free-form language model, and the device default locale.
- A `RecognitionListener` is attached inside a Compose `LaunchedEffect`. `onResults` takes the first recognition match and stores it as the recognised destination, updating the on-screen status to "Destination received" (or "No result" if the match list was empty). `onError` sets the status to `"Speech error: <code>"` — note this surfaces the raw speech error code rather than a human-readable message.
- If the recognizer is not initialised (microphone permission missing), pressing the button sets the status to "Microphone permission not granted" instead of crashing.
- The microphone permission is requested through the modern `registerForActivityResult(ActivityResultContracts.RequestPermission())` launcher; when granted, speech recognition is initialised lazily.

### Step 3 — Start navigation

*Partially implemented — demo route only.*

The user presses **Start Navigation**. If no destination has been spoken yet, the app responds with the status "Speak destination first" and does nothing else. With a destination present, a coroutine is launched from the Compose scope which collects a `Flow<NavigationStep>` produced by `NavigationEngine.startNavigationTo(destination)` and displays each emitted step. For the current prototype, navigation is a **simulated sequence**: the destination string is logged (`println`) and the engine then replays a fixed demo route — Straight → Left → Straight → Right → Stop — emitting one step every two seconds. There is no routing service, no geocoding, and no positioning; the spoken destination does not influence the route. There is also no stop/cancel button, and pressing Start Navigation repeatedly can launch overlapping collection flows.

### Step 4 — Camera-based environmental detection

*Preview implemented; detection planned.*

The smartphone camera captures the scene using CameraX. In `MainActivity.CameraPreview()`, a Compose `AndroidView` hosts a CameraX `PreviewView`; when its factory runs, the app obtains the `ProcessCameraProvider` future, builds a `Preview` use case bound to the preview view's surface provider, selects the default back camera, unbinds any previous use cases, and binds the preview to the activity lifecycle so the camera is started and stopped automatically with the screen. The rear-camera preview is therefore rendered live inside the Compose UI.

What is **not** there yet: there is no `ImageAnalysis` use case, no frame analyzer, and no TensorFlow Lite / MobileNet SSD dependency or model file anywhere in the project. Frames are previewed but never analysed, so the supported vehicle categories (cars, buses, trucks, motorcycles, bicycles) are not currently detected.

### Step 5 — Process detected objects

*Planned.*

The intended design analyses detected objects and their bounding boxes across consecutive frames. A change in bounding-box size between frames can be used as an **experimental indicator** that an object is approaching. This is only a rough heuristic — it is not distance measurement and not collision prediction, and this documentation never describes it as such. The system should use that analysis to decide whether a hazard alert is appropriate. No implementation exists today; the only code path that raises a hazard vibration is the demo route's Straight and Stop steps (see section 5).

### Step 6 — Receive haptic feedback

*Partially implemented.*

Each emitted navigation step triggers a vibration pattern on the phone through the haptics stack: `NavigationEngine` maps each step to a `HapticEngine` trigger, which forwards to the `HapticOutput` interface, which `PhoneVibrationAdapter` implements using `Vibrator`/`VibratorManager` and `VibrationEffect.createWaveform`. Turn-left and turn-right have distinct patterns. Straight and Stop currently reuse the hazard pattern, so they are not distinguishable from a hazard alert by touch — a known gap detailed in section 5. Hazard priority and cooldown behaviour are also only nominal today. The user never needs to look at the screen to receive cues; the screen text mirrors each instruction for sighted observers and development.

## 5. Haptic Feedback System

### Required vocabulary (project target)

| Event | Intended vibration pattern |
|---|---|
| Turn left | One long vibration |
| Turn right | Two short vibrations |
| Stop / potential hazard | Strong double pulse |
| Continue straight | No vibration, or a neutral cue |

Requirements attached to this table: patterns must be distinguishable; hazard alerts must override ordinary navigation cues; repeated vibrations must be avoided; cooldown/debounce logic must prevent alert spam; vibration logic must stay separate from object detection and navigation logic; phone vibration is supported initially; and the architecture must stay ready for external Bluetooth vibration motors.

### What is actually implemented

Waveforms are defined in `haptics/PhoneVibrationAdapter.kt`. Each pattern is a `LongArray` passed to `VibrationEffect.createWaveform(pattern, -1)`, where the array is a repeating *duration-on, duration-off* sequence beginning with a 0 ms delay, and `-1` means "play once, do not repeat".

| Event | Waveform in code | What the user feels |
|---|---|---|
| Turn left | `longArrayOf(0, 500)` | One long 500 ms pulse |
| Turn right | `longArrayOf(0, 200, 100, 200)` | Two short 200 ms pulses separated by a 100 ms gap |
| Stop / potential hazard | `longArrayOf(0, 400, 150, 400)` | Two strong 400 ms pulses separated by a 150 ms gap |
| Continue straight | *(no dedicated pattern)* | Currently reuses the hazard waveform above |

### Known gaps, stated plainly

- **Straight and Stop share the hazard pattern.** `NavigationEngine.triggerHaptic` calls `hapticEngine.triggerHazard()` for both `NavigationStep.Straight` and `NavigationStep.Stop`, so three waveforms cover four instructions, and a "go straight" cue feels identical to a hazard alert. The intended neutral/no-vibration cue for "continue straight" is not implemented.
- **Hazard priority is nominal, not effective.** `HapticEngine` guards `triggerLeft()`/`triggerRight()` behind an `isHazardActive` flag, but `triggerHazard()` sets the flag, vibrates, and resets it within the same synchronous call, so direction cues are never actually suppressed. Today the only source of hazard cues is the demo route's Straight and Stop steps; there is no hazard detection yet to prioritise.
- **No cooldown or debounce.** The only pacing is the fixed 2-second `delay(2000)` between demo steps. Nothing prevents repeated alerts in a short window.
- **No vibration-hardware check.** The adapter does not call `hasVibrator()`; on a device without a vibrator the calls silently do nothing and the app does not report the missing hardware.
- **Modularity is the bright spot.** The stack is cleanly layered (`HapticOutput` interface ← `HapticEngine` ← `NavigationEngine`), and the navigation and haptics packages have no Android UI dependencies, which keeps the door open for a Bluetooth motor adapter implementing `HapticOutput` and for unit-testing the mapping logic.

## 6. Project Directory Explained

This section documents every meaningful file in the repository. It is written for team members who are new to Android: read it top to bottom and you should always be able to answer "which file does what".

### 6.1 Annotated repository tree

```
NaviSense/                                       # repository root (Gradle root project)
├── README.md                                    # this document
├── settings.gradle                              # Gradle settings: repositories, toolchain plugin, modules
├── build.gradle                                 # root build file: declares plugin aliases for all modules
├── gradle.properties                            # project-wide Gradle/AndroidX/Kotlin flags
├── gradlew                                      # Gradle wrapper script (macOS/Linux)
├── gradlew.bat                                  # Gradle wrapper script (Windows)
├── local.properties                             # LOCAL ONLY (gitignored): Android SDK path for this machine
├── .gitignore                                   # root ignore rules (build output, IDE files, internal folders)
├── gradle/
│   ├── libs.versions.toml                        # version catalog: every plugin/library version in one place
│   ├── gradle-daemon-jvm.properties             # JVM toolchain (JDK 21) for the Gradle daemon, with
│   │                                            #   Foojay download URLs per OS/architecture
│   └── wrapper/
│       ├── gradle-wrapper.jar                   # wrapper bootstrap JAR that downloads/starts Gradle 9.2.1
│       └── gradle-wrapper.properties            # pinned Gradle distribution (9.2.1) + SHA-256 checksum
└── app/                                          # the single Android application module
    ├── build.gradle                             # module build config: SDK levels, dependencies, Compose
    ├── proguard-rules.pro                       # empty template of release-shrinking keep rules
    ├── .gitignore                               # ignores app/build output
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml              # permissions, camera feature flag, application + launcher activity
        │   ├── java/com/example/navisense/      # ALL application Kotlin source (see 6.5)
        │   │   ├── MainActivity.kt
        │   │   ├── navigation/
        │   │   │   ├── NavigationEngine.kt
        │   │   │   └── NavigationStep.kt
        │   │   ├── haptics/
        │   │   │   ├── HapticEngine.kt
        │   │   │   ├── HapticOutput.kt
        │   │   │   └── PhoneVibrationAdapter.kt
        │   │   └── ui/theme/
        │   │       ├── Color.kt
        │   │       ├── Theme.kt
        │   │       └── Type.kt
        │   └── res/                              # all non-code resources (see 6.6)
        │       ├── drawable/                     # launcher icon vectors (template artwork)
        │       ├── layout/activity_main.xml      # UNUSED template layout (see 6.6)
        │       ├── mipmap-anydpi/                # adaptive launcher icon XML definitions
        │       ├── mipmap-mdpi … mipmap-xxxhdpi/ # pre-rendered launcher icons per screen density
        │       ├── values/                       # colors.xml, strings.xml, themes.xml
        │       └── xml/                          # backup_rules.xml, data_extraction_rules.xml
        ├── test/java/com/example/navisense/
        │   └── ExampleUnitTest.kt                # template local unit test (see 6.7)
        └── androidTest/java/com/example/navisense/
            └── ExampleInstrumentedTest.kt        # template on-device test (see 6.7)
```

Two folders exist on disk inside the repository root but are **not** part of the project and are gitignored: `NaviSense 1,2,3,4/` (and its nested copy) contain only leftover IntelliJ `.idea` caches from earlier saves of the project, and `.agents/` holds internal task briefs and audit reports used to write this documentation. Neither is compiled, referenced by the build, or committed.

### 6.2 Root configuration files

**`settings.gradle`** — read by Gradle *before* any build script; it defines what the build universe looks like. In this project it does four things:

1. `pluginManagement { repositories { ... } }` — where Gradle looks for build plugins: the `google()` repository filtered with `includeGroupByRegex` to `com.android.*`, `com.google.*` and `androidx.*` groups, plus `mavenCentral()` and the Gradle Plugin Portal.
2. Applies the **Foojay toolchain resolver convention plugin** (`org.gradle.toolchains.foojay-resolver-convention` version 1.0.0). This lets Gradle automatically download a suitable JDK when the machine does not have the version the build asks for (see `gradle-daemon-jvm.properties` below), so a fresh contributor does not have to install a specific Java version manually.
3. `dependencyResolutionManagement` with `RepositoriesMode.FAIL_ON_PROJECT_REPOS` and the `google()` + `mavenCentral()` repositories — every dependency must come from these declared repositories; a module trying to declare its own repository fails the build. This keeps dependency sourcing in one auditable place.
4. Names the build (`rootProject.name = "NaviSense"`) and includes the single module: `include ':app'`. Everything the app ships lives in that one module.

**`build.gradle`** (root) — deliberately tiny. It only declares, with `apply false`, the plugin aliases that modules will apply themselves: `alias(libs.plugins.android.application)` (the Android Gradle Plugin, which turns a module into an APK) and `alias(libs.plugins.kotlin.compose)` (the Kotlin Compose compiler plugin, which compiles `@Composable` functions). No dependencies or configuration live here. The aliases resolve against `gradle/libs.versions.toml`.

**`gradle.properties`** — project-wide flags consumed by Gradle and the Android toolchain. As actually present:

- `org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8` — gives the Gradle daemon process 2 GB of heap and UTF-8 file encoding.
- `android.useAndroidX=true` — the app uses the AndroidX (Jetpack) library namespace rather than the legacy Support Library. Required by every dependency in this project.
- `kotlin.code.style=official` — canonical Kotlin formatting/code-style marker.
- `android.nonTransitiveRClass=true` — each library's generated `R` class contains only its own resources, not those of its dependencies, which keeps the class small.
- `org.gradle.parallel=true` is present only as a commented-out option (parallel build mode is currently off).

**`gradlew` / `gradlew.bat`** — the Gradle wrapper scripts for macOS/Linux and Windows respectively. Running them uses exactly the Gradle version pinned in the wrapper properties, so every machine builds with the same Gradle regardless of what is installed locally. This is why the command-line instructions in section 9 use `gradlew`, never a locally installed `gradle`.

**`.gitignore`** (root) — keeps the repository clean of machine-specific and generated files: built artifacts (`*.apk`, `*.aab`, `*.dex`, `*.class`), Gradle build/output directories (`.gradle/`, `build/`, `app/build/`), `local.properties`, IDE state (`.idea/`, `*.iml`, `captures/`, `.navigation/`), Kotlin daemon sessions (`.kotlin/`), `DS_Store`, the leftover nested project-copy folder `/NaviSense 1,2,3,4/`, and the internal `.agents/` task material.

**`local.properties`** — exists only on the development machine (gitignored). Android Studio writes the path to this machine's Android SDK into it. Never commit or edit it by hand; never rely on it in documentation.

### 6.3 The `gradle/` folder

**`gradle/libs.versions.toml`** — the Gradle **version catalog**, the single source of truth for versions. Declared versions: `agp = "9.0.1"`, `coreKtx = "1.17.0"`, `junit = "4.13.2"`, `junitVersion = "1.3.0"` (AndroidX test ext), `espressoCore = "3.7.0"`, `lifecycleRuntimeKtx = "2.10.0"`, `activityCompose = "1.12.4"`, `kotlin = "2.0.21"`, `composeBom = "2024.09.00"`. Declared libraries (accessors like `libs.androidx.core.ktx`): AndroidX `core-ktx`, JUnit 4, AndroidX test ext JUnit, Espresso core, `lifecycle-runtime-ktx`, `activity-compose`, the Compose BOM platform, `ui`, `ui-graphics`, `ui-tooling`, `ui-tooling-preview`, `ui-test-manifest`, `ui-test-junit4`, and `material3`. Declared plugins: `android-application` (`com.android.application`, version `agp`) and `kotlin-compose` (`org.jetbrains.kotlin.plugin.compose`, version `kotlin`). Notably there is **no** `org.jetbrains.kotlin.android` plugin entry in the catalog — the only Kotlin plugin applied anywhere is the Compose compiler plugin.

**`gradle/wrapper/gradle-wrapper.properties`** — pins the build's Gradle distribution: `gradle-9.2.1-bin.zip`, its SHA-256 checksum (`distributionSha256Sum`, enabling integrity verification), a 10-second network timeout, and wrapper cache locations under `GRADLE_USER_HOME`.

**`gradle/wrapper/gradle-wrapper.jar`** — the small bootstrap JAR the wrapper scripts execute; it reads the properties file, downloads the pinned Gradle 9.2.1 distribution once, and then runs the build with it.

**`gradle/gradle-daemon-jvm.properties`** — generated by Gradle's "updateDaemonJvm" tooling. It sets `toolchainVersion=21` (the Gradle daemon runs on JDK 21) and lists Foojay Disco download/redirect URLs for that JDK per operating system and CPU architecture (Linux, macOS, Windows, FreeBSD, UNIX — x86_64 and AARCH64 variants). Together with the Foojay resolver plugin in `settings.gradle`, this is what lets a machine without JDK 21 still run the build.

### 6.4 The `app` module — build configuration

**`app/build.gradle`** — the module build script. What it actually contains:

- **Plugins applied:** `alias(libs.plugins.android.application)` and `alias(libs.plugins.kotlin.compose)`. The first configures the module as an Android app (produces an APK); the second enables the Kotlin Compose compiler for `@Composable` code.
- **Identity:** `namespace 'com.example.navisense'` (the package used for generated `BuildConfig`/R classes) and `applicationId "com.example.navisense"` (the app's installed package name).
- **SDK levels:** a `compileSdk` block of `version = release(36) { minorApiLevel = 1 }` (compile against Android 16, minor API level 1), `minSdk 26` (installs on Android 8.0 and newer), `targetSdk 36` (optimised for Android 16 behaviour).
- **Versioning:** `versionCode 1`, `versionName "1.0"`.
- **Test runner:** `testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"` — the runner used by the `androidTest` source set.
- **Build types:** a single `release` block with `minifyEnabled false`, referencing the default `proguard-android-optimize.txt` rules plus the module's `proguard-rules.pro`. Because shrinking is disabled, those rules currently have no effect.
- **Java compatibility:** `sourceCompatibility`/`targetCompatibility` Java 11.
- **Compose:** `buildFeatures { compose true }` and `composeOptions { kotlinCompilerExtensionVersion '1.5.3' }` — a leftover from the pre-Kotlin-2.0 Compose setup; with Kotlin 2.0.21 and the dedicated Compose compiler plugin, this extension version setting coexists redundantly with the plugin-managed compiler.
- **Dependencies, verbatim coordinates:** CameraX at 1.2.3 (`androidx.camera:camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`); catalog entries for `androidx-core-ktx`, `androidx-lifecycle-runtime-ktx`, `androidx-activity-compose`, the Compose BOM platform, Compose `ui`, `ui-graphics`, `ui-tooling-preview` and `material3`; CameraX at 1.3.1 (the same four artifacts); `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3`; test dependencies (`junit` for `testImplementation`; AndroidX test ext JUnit, Espresso core, the Compose BOM platform and Compose UI test JUnit4 for `androidTestImplementation`; Compose `ui-tooling` and `ui-test-manifest` as `debugImplementation`s).
- **Quirks worth knowing:** the four CameraX artifacts are declared in **three separate blocks** — one pinned to 1.2.3 and two identical blocks pinned to 1.3.1 — so the build resolves the newer 1.3.1 versions while the 1.2.3 lines sit unused, and duplication invites future version drift. There is also no `packagingOptions`/`packaging` block and no `testOptions` block in this file; the only test-related settings are the instrumentation runner and the test dependencies listed above.

**`app/proguard-rules.pro`** — the template keep-rules file referenced from the release build type. Every rule inside it is commented out; it contains no project-specific rules.

**`app/.gitignore`** — one line, `/build`, excluding the module's build output directory from version control.

### 6.5 The manifest

**`app/src/main/AndroidManifest.xml`** declares, element by element:

- `<uses-feature android:name="android.hardware.camera" android:required="false" />` — the app uses the camera when available but must remain installable on camera-less devices, so the feature is optional rather than required.
- `<uses-permission android:name="android.permission.CAMERA" />` — declared **twice** (once near the top with the vibration/record permissions' comments, once again further down). Harmless to the build, but a hygiene issue to clean up; runtime permission logic lives in `MainActivity`.
- `<uses-permission android:name="android.permission.VIBRATE" />` — needed to play the navigation/hazard waveforms.
- `<uses-permission android:name="android.permission.RECORD_AUDIO" />` — needed by `SpeechRecognizer` to capture the spoken destination.
- The `<application>` element with `allowBackup="true"` (participate in Android backup/restore), `dataExtractionRules="@xml/data_extraction_rules"` and `fullBackupContent="@xml/backup_rules"` (pointing at the two rule files under `res/xml/`), `icon="@mipmap/ic_launcher"` and `roundIcon="@mipmap/ic_launcher_round"`, `label="@string/app_name"`, `supportsRtl="true"`, and `theme="@style/Theme.NaviSense"`.
- A single `<activity android:name=".MainActivity">` with `exported="true"` and the launcher intent filter (`android.intent.action.MAIN` + category `LAUNCHER`) — this is what puts NaviSense in the device's app drawer and makes `MainActivity` the entry point.

### 6.6 Kotlin source, package by package

All application code lives under `app/src/main/java/com/example/navisense/`. There are exactly nine Kotlin files.

#### `MainActivity.kt` (package `com.example.navisense`)

The single entry activity and, today, also the entire UI layer — there is no ViewModel, fragment, or separate UI class. Responsibilities and notable members:

- `class MainActivity : ComponentActivity` — the launcher activity.
- `hapticEngine`, `speechRecognizer`, `speechIntent` — private fields wired up in `onCreate`: the app constructs `PhoneVibrationAdapter(this)`, wraps it in `HapticEngine`, creates the `SpeechRecognizer` and its recognition intent (`initializeSpeech()`), and constructs `NavigationEngine(hapticEngine, demoMode = true)`.
- `audioPermissionLauncher` — a `registerForActivityResult(ActivityResultContracts.RequestPermission())` field; on grant it calls `initializeSpeech()`. This is the modern permission API and it is used for the microphone only.
- `onCreate(...)` — calls `enableEdgeToEdge()`; checks and requests the **camera** permission using the deprecated `requestPermissions(arrayOf(CAMERA), 100)` path with **no result callback**, so a denial is never observed or reported; initialises haptics; checks/requests the microphone permission; installs the Compose UI via `setContent { NaviSenseTheme { NaviSenseUI(...) } }`.
- `initializeSpeech()` — builds the recognizer and the free-form recognition intent with the default locale.
- `onDestroy()` — destroys the `SpeechRecognizer` if it was initialised, avoiding leaked recognition sessions.
- `@Composable NaviSenseUI(navigationEngine, scope)` — the whole screen inside a `Scaffold`. Local state: `recognizedText` (spoken destination), `currentStep` (latest `NavigationStep` or null), `systemStatus` (human-readable status line, starting at "System Idle"). A `LaunchedEffect(Unit)` registers the `RecognitionListener` described in section 4, Step 2. The layout is a black-background column, centred, with 24 dp outer padding containing, in order: `CameraPreview()`, the **🎤 Speak Destination** button (56 dp tall, yellow), the **Start Navigation** button (56 dp tall, yellow, with a `semantics { contentDescription = "Start navigation to the spoken destination" }` block — the only explicit accessibility semantics in the app), a `Destination:` text (white), a `Status:` text (cyan), and a headline-large instruction text mapping `currentStep` to "⬅ Turn Left", "Turn Right ➡", "⬆ Go Straight", "🛑 Stop" or "Waiting...". The navigation button guards on a non-empty destination and otherwise only updates the status text.
- `@Composable CameraPreview()` — a `AndroidView`-based interop composable (250 dp tall) whose factory creates a `PreviewView`, obtains the `ProcessCameraProvider` future, builds a `Preview` use case with the view's surface provider, and binds the default back camera to the activity lifecycle on the main executor. It renders the live rear-camera feed and nothing more — no analyzer is attached.

Who calls what: only the Android framework instantiates `MainActivity`; it in turn constructs every engine and is the sole consumer of `NavigationEngine`'s Flow.

#### `navigation/NavigationStep.kt`

- `sealed class NavigationStep` with four `object` cases: `Left`, `Right`, `Straight`, `Stop`. A sealed class means the compiler enforces exhaustive `when` handling over the cases, which is exactly how both the navigation engine and the UI consume it. The file documents itself as "Represents all possible navigation instructions."

#### `navigation/NavigationEngine.kt`

- `class NavigationEngine(private val hapticEngine: HapticEngine, private val demoMode: Boolean = true)` — takes the haptics engine it will trigger per step and a demo flag. In this repository it is always constructed with `demoMode = true` from `MainActivity`.
- `demoRoute` — the private scripted route: Straight → Left → Straight → Right → Stop.
- `startNavigation(): Flow<NavigationStep>` — builds a cold Kotlin `Flow` with the `flow { ... }` builder. When demo mode is on it iterates the demo route; for each step it emits the step, calls `triggerHaptic(step)`, and waits `delay(2000)` before the next. When `demoMode` is false the route list is empty and the flow completes immediately without emitting anything — there is no real routing path behind the flag yet.
- `startNavigationTo(destination: String): Flow<NavigationStep>` — logs the destination with `println` and returns `startNavigation()`; the spoken destination currently has no effect on the emitted route.
- `private triggerHaptic(step)` — maps `Left`/`Right` to `hapticEngine.triggerLeft()/triggerRight()` and maps both `Straight` and `Stop` to `triggerHazard()` (the reuse documented in section 5).

#### `haptics/HapticOutput.kt`

- `interface HapticOutput` with three methods: `vibrateLeft()`, `vibrateRight()`, `vibrateHazard()`. This is the deliberate abstraction seam: any vibration-producing device (phone vibrator today, Bluetooth wearable motor later) implements this interface, and the rest of the app never changes.

#### `haptics/HapticEngine.kt`

- `class HapticEngine(private val output: HapticOutput)` plus a private `isHazardActive` flag. Public triggers: `triggerLeft()` and `triggerRight()` call the corresponding output method only when no hazard is active; `triggerHazard()` sets the flag, calls `output.vibrateHazard()`, and clears the flag in the same synchronous call — which is why the priority guard currently has no practical effect (vibration calls are asynchronous, so the flag is already false again by the time any direction cue fires).

#### `haptics/PhoneVibrationAdapter.kt`

- `class PhoneVibrationAdapter(context: Context) : HapticOutput` — the concrete phone implementation. On Android 12+ (`SDK_INT >= S`) it obtains the default `Vibrator` through the `VibratorManager` system service; on older versions it fetches the `Vibrator` service directly. Overrides the three interface methods with the waveform arrays documented in section 5: left `longArrayOf(0, 500)`, right `longArrayOf(0, 200, 100, 200)`, hazard `longArrayOf(0, 400, 150, 400)`. Private `vibratePattern(...)` plays them with `VibrationEffect.createWaveform(pattern, -1)` on API 26+ (`O`) and falls back to the deprecated `vibrator.vibrate(pattern, -1)` overload below that — unreachable in practice since `minSdk` is 26, but kept as a compatibility path.

#### `ui/theme/Color.kt`, `Theme.kt`, `Type.kt`

- **`Color.kt`** — six template palette colours (`Purple80`, `PurpleGrey80`, `Pink80`, `Purple40`, `PurpleGrey40`, `Pink40`) as Compose `Color` values. The app's actual screen colours are hardcoded in `MainActivity` (black background, yellow buttons, white/cyan text), so these values are currently unused by the screens.
- **`Theme.kt`** — defines `NaviSenseTheme`, the Material 3 composable theme wrapper applied in `setContent`. It selects a dynamic colour scheme from the system wallpaper on Android 12+, otherwise a dark or light colour scheme built from the Color.kt palette, and applies the `Typography` from `Type.kt`. Both `darkColorScheme`/`lightColorScheme` blocks retain commented-out "other defaults" sections from the template.
- **`Type.kt`** — defines the `Typography` object with a customised `bodyLarge` text style (default font family, normal weight, 16 sp size, 24 sp line height, 0.5 sp letter spacing); other Material text roles remain template defaults (several appear only as commented-out overrides).

### 6.7 Resource folders (`app/src/main/res/`)

- **`drawable/`** — two vector drawables, `ic_launcher_background.xml` (the template launcher background: a green `#3DDC84` square with faint grid strokes on a 108 dp canvas) and `ic_launcher_foreground.xml` (the white Android robot artwork drawn as vector paths with a gradient shadow). Both are Android Studio template artwork referenced only by the adaptive launcher icons.
- **`layout/activity_main.xml`** — a single-element layout whose root is a `androidx.camera.view.PreviewView` filling the screen. It is an **unused template leftover**: because the app's UI is Jetpack Compose, `MainActivity` never calls `setContentView` and nothing inflates this layout; the live preview is built in code by the `CameraPreview` composable. It can be deleted once the team confirms nothing references it.
- **`mipmap-anydpi/`** — `ic_launcher.xml` and `ic_launcher_round.xml`, each an `<adaptive-icon>` combining the drawable background/foreground layers (plus a monochrome layer for themed icons on Android 13+). These XML definitions are what modern Android uses for the launcher icon.
- **`mipmap-mdpi/`, `mipmap-hdpi/`, `mipmap-xhdpi/`, `mipmap-xxhdpi/`, `mipmap-xxxhdpi/`** — pre-rendered `.webp` launcher icons (`ic_launcher.webp`, `ic_launcher_round.webp`) at each screen density, for Android versions/devices that want a raster icon instead of the adaptive one.
- **`values/colors.xml`** — eight template colour resources (`purple_200/500/700`, `teal_200/700`, `black`, `white`). Nothing in the Compose UI references them; they exist from the project template and are currently unused.
- **`values/strings.xml`** — declares exactly one string: `<string name="app_name">NaviSense</string>`, consumed by the manifest for the app and activity labels. All user-visible strings inside the app ("🎤 Speak Destination", "Start Navigation", "System Idle", "Listening...", "Destination: …", "Status: …", the instruction texts and status messages) are hardcoded directly in `MainActivity.kt` rather than referenced from this file — a localisation and accessibility gap noted in section 7.
- **`values/themes.xml`** — defines the single style `Theme.NaviSense` with parent `android:Theme.Material.Light.NoActionBar`. This XML theme is what the manifest applies to the activity; it is the window chrome behind the Compose UI (which then draws its own Material 3 theme on top).
- **`xml/backup_rules.xml`** — the legacy full-backup-content rules referenced by `android:fullBackupContent` for devices older than API 31. As present it contains only commented-out sample `<include>`/`<exclude>` snippets, i.e. it imposes no custom rules; backup behaviour is Android's default.
- **`xml/data_extraction_rules.xml`** — the newer rules file referenced by `android:dataExtractionRules` for Android 12+. It defines an empty `<cloud-backup>` element (its include/exclude content is a TODO comment) and a commented-out `<device-transfer>` section, so again no custom backup/transfer rules are expressed yet.

There is **no `assets/` folder** anywhere under `app/src/main/` — which is where a TensorFlow Lite model would need to live once object detection is integrated.

### 6.8 Test source sets

- **`app/src/test/java/com/example/navisense/ExampleUnitTest.kt`** — a local JVM unit test class with one test, `addition_isCorrect()`, asserting `2 + 2 == 4`. It is the Android Studio template test; it exercises no NaviSense code.
- **`app/src/androidTest/java/com/example/navisense/ExampleInstrumentedTest.kt`** — an on-device instrumented test (`@RunWith(AndroidJUnit4::class)`) with one test, `useAppContext()`, which asserts the app under test's package name equals `"com.example.navisense"`. It verifies the test harness wiring only. Both tests are placeholders: the navigation/haptics mapping logic, which is pure Kotlin and easy to unit test, currently has no tests.

## 7. Current Implementation Status

The project is tracked against ten requirements. "Missing" means not wired into the app flow, not merely absent files.

| # | Requirement | Expected functionality | Status | Files responsible | Notes / issues |
|---|---|---|---|---|---|
| 1 | Android foundation | Studio project, Kotlin UI, dependencies, permissions | Complete | `app/build.gradle`, `settings.gradle`, `AndroidManifest.xml`, `MainActivity.kt` | Kotlin + Compose single-activity app; CAMERA/VIBRATE/RECORD_AUDIO declared. Minor hygiene: CAMERA permission declared twice in the manifest; CameraX artifacts declared at both 1.2.3 and 1.3.1 in `app/build.gradle` (overlapping/duplicated blocks). |
| 2 | Camera integration | CameraX preview, permission handling, frame pipeline | Partially Complete | `MainActivity.kt` (`CameraPreview` composable), `app/build.gradle` | Back-camera preview bound to the activity lifecycle. No `ImageAnalysis`/analyzer pipeline, so no frames are processed. Camera permission uses the deprecated `requestPermissions(..., 100)` with no result handling — denial or camera failure produces no status message. |
| 3 | Object detection | TensorFlow Lite + MobileNet SSD, vehicle categories, results surfaced | Missing | — | No TFLite dependency, no model file (no `app/src/main/assets`), no detection or analyzer code anywhere. |
| 4 | Hazard awareness | Cross-frame analysis, heuristic, alert cooldown, testable logic | Missing | — | No frame analysis exists, hence no bounding-box heuristic and no cooldown/debounce. `HapticEngine.triggerHazard()` exists but is only invoked by the demo route. |
| 5 | Navigation and voice input | SpeechRecognizer, destination text, start/stop flow, simulated instructions | Partially Complete | `MainActivity.kt`, `navigation/NavigationEngine.kt`, `navigation/NavigationStep.kt` | Speech input works end to end and gates navigation. Destination is only logged and the demo route replayed; there is no stop/cancel control, and repeat presses can start overlapping navigation flows. |
| 6 | Haptic feedback | Left/right/hazard patterns, vibration APIs, hazard priority, modularity | Partially Complete | `haptics/HapticEngine.kt`, `haptics/HapticOutput.kt`, `haptics/PhoneVibrationAdapter.kt` | Three distinct waveforms via `VibrationEffect` (API 26+ path) with `VibratorManager` handling on Android 12+. Straight/Stop reuse the hazard pattern; hazard-priority guard never fires (see section 5); no debounce/cooldown; no `hasVibrator()` check. |
| 7 | Architecture and interface | Clean separation, lifecycle-aware state, accessible UI | Partially Complete | `MainActivity.kt`, `navigation/`, `haptics/`, `ui/theme/` | Good package separation (navigation and haptics have no Android dependencies and are unit-testable). No MVVM: no ViewModel/StateFlow/Hilt; UI state lives in Compose `remember` inside MainActivity; engines are plain objects from `onCreate`. UI strings are hardcoded rather than in `strings.xml`; large 56 dp buttons and one `contentDescription` exist, but accessibility coverage is partial. |
| 8 | Demo mode and fail-safe behaviour | Demo toggle, simulated events, clear indication, clear failure states | Partially Complete | `navigation/NavigationEngine.kt` (`demoMode` flag), `MainActivity.kt` | Demo mode is a constructor flag hardcoded to `true` — no UI toggle and no on-screen indication that navigation is simulated. Speech errors and mic denial produce status messages; camera denial/failure, missing vibrator, and navigation interruption do not. |
| 9 | Platform requirements | minSdk 26, stable AGP/SDK, Kotlin, CameraX, TFLite, coroutines, lifecycle components | Partially Complete | `gradle/libs.versions.toml`, `app/build.gradle` | minSdk 26, Kotlin 2.0.21, AGP 9.0.1, CameraX, coroutines present. TensorFlow Lite absent; lifecycle-awareness limited to camera binding. `composeOptions.kotlinCompilerExtensionVersion '1.5.3'` coexists with the Kotlin 2.0 Compose compiler plugin. |
| 10 | Future hardware integration | Output abstraction, phone adapter, documented Bluetooth path, runtime selection, fallback | Partially Complete | `haptics/HapticOutput.kt`, `haptics/PhoneVibrationAdapter.kt` | The `HapticOutput` interface plus phone adapter gives the right seam for a Bluetooth motor adapter, but no such adapter, runtime selection, or fallback logic exists. |

## 8. Tech Stack

Actual versions from `gradle/libs.versions.toml`, the Gradle wrapper properties and `app/build.gradle`:

- **Language:** Kotlin 2.0.21, applied together with the Compose compiler plugin `org.jetbrains.kotlin.plugin.compose`.
- **Build:** Android Gradle Plugin 9.0.1, Gradle 9.2.1 via the wrapper (with SHA-256 checksum verification), version catalog (`gradle/libs.versions.toml`), Java 11 source/target compatibility, Foojay toolchain resolver provisioning JDK 21 for the Gradle daemon.
- **SDK levels:** minSdk 26 (Android 8.0), targetSdk 36, compileSdk 36 with minor API level 1.
- **UI:** Jetpack Compose with Material 3, Compose BOM 2024.09.00; embedded CameraX `PreviewView` via `AndroidView` interop.
- **Camera:** CameraX core/camera2/lifecycle/view — declared at both 1.2.3 and 1.3.1 in `app/build.gradle` (the 1.3.1 block appears twice; 1.3.1 wins resolution).
- **Async:** kotlinx-coroutines-android 1.7.3 (navigation steps emitted as a cold Kotlin `Flow`).
- **Other:** AndroidX Core KTX 1.17.0, Lifecycle Runtime KTX 2.10.0, Activity Compose 1.12.4.
- **Tests (template only):** JUnit 4.13.2, AndroidX test ext JUnit 1.3.0, Espresso core 3.7.0, Compose UI test JUnit4.
- **Platform APIs:** `SpeechRecognizer` (voice input), `Vibrator`/`VibratorManager` + `VibrationEffect` (haptics).

Planned, not yet present as dependencies or code:

- **TensorFlow Lite** and a **MobileNet SSD** detection model.
- ViewModel/StateFlow state management and Hilt dependency injection.

## 9. Getting Started

### Prerequisites

- **Android Studio** (a recent stable version) — the easiest way to open, sync, and run the project.
- A **JDK usable by Gradle**. The project targets Java 11 bytecode compatibility for the app and runs the Gradle daemon on JDK 21 via `gradle/gradle-daemon-jvm.properties`; because `settings.gradle` applies the Foojay resolver, Gradle can provision the required JDK automatically if your machine does not have it.
- An **Android device or emulator running Android 8.0 (API 26) or newer**. A rear camera and working speech recognition services are needed for the camera preview and voice destination features; a vibrator is needed to feel the cues.

### Clone

```bash
git clone https://github.com/SuyAsh-V/NaviSense.git
cd NaviSense
```

### Build and run

**Android Studio:** open the cloned folder, let the Gradle sync finish (this also downloads the pinned Gradle 9.2.1 distribution and dependencies), pick a device or emulator, and press Run.

**Command line — Windows:**

```powershell
.\gradlew.bat assembleDebug
```

**Command line — macOS/Linux:**

```bash
./gradlew assembleDebug
```

Install the resulting debug APK on a connected device with USB debugging enabled:

```bash
adb install app\build\outputs\apk\debug\app-debug.apk
```

### First launch

On first launch, grant the camera and microphone permissions when prompted. Without the microphone permission the Speak Destination flow will not start (the button reports "Microphone permission not granted"); without the camera permission the preview area stays blank, currently with no explanatory message. To run the template tests: `gradlew test` (local JVM) and `gradlew connectedAndroidTest` (on a connected device).

## 10. Permissions

| Permission | Reason | How it is used |
|---|---|---|
| `android.permission.CAMERA` | Opens the rear camera for the live CameraX preview of the scene ahead. | Requested at runtime in `onCreate` (via the deprecated `requestPermissions` path); declared twice in the manifest. |
| `android.permission.RECORD_AUDIO` | Captures the spoken destination for `SpeechRecognizer`. | Requested at runtime through the modern permission launcher; on grant, speech recognition is initialised. |
| `android.permission.VIBRATE` | Plays the vibration patterns used for navigation and hazard cues. | Normal permission — granted at install; no runtime request is needed. |

The manifest marks the camera hardware feature as optional (`android:required="false"`), so the app installs on camera-less devices even though the preview will show nothing there.

## 11. UI and Accessibility Expectations

The application is meant to look modern, minimal, accessible and professional — not like a complicated technical dashboard. The interface should be usable by someone with limited vision, while voice interaction and haptic feedback remain central to the experience. Priorities:

- **Large, clearly labelled buttons** — implemented: both buttons are full-width and 56 dp tall, comfortably above the 48 dp minimum touch target.
- **High-contrast colours** — implemented in spirit: yellow buttons with black text on a black background; white destination and instruction text; cyan status line.
- **Simple navigation** — implemented: a single screen with no menus or page navigation.
- **Large touch targets (at least 48 dp)** — met by the current buttons.
- **Clear application status** — implemented as a single status line ("System Idle", "Listening...", "Destination received", "Navigating...", speech errors, permission messages), though some failure paths produce no message at all (see section 12).
- **Visible microphone and camera states** — partially implemented: speech state changes surface in the status line; the camera state (permission denied, camera unavailable) is not surfaced anywhere.
- **Clear indication of navigation and Demo Mode** — not implemented: there is no visible Demo Mode badge, and nothing marks navigation events as simulated.
- **Simple error messages** — partial: speech errors are shown as raw numeric codes, and several failure paths are silent.
- **Minimal unnecessary animation or visual clutter** — implemented: the screen has no animations and only the elements listed above.

Also worth fixing for accessibility: every user-visible string is hardcoded in `MainActivity.kt` instead of living in `strings.xml`, and only the Start Navigation button carries a `contentDescription`. Adding screen-reader labels for the destination/status/instruction texts and moving strings into resources are concrete next steps.

## 12. Safety and Limitations

NaviSense is an **experimental assistive technology prototype**. It does **not** provide:

- Guaranteed obstacle avoidance.
- Accurate real-time distance measurement.
- Guaranteed collision prediction or hazard detection.
- Safety-grade navigation accuracy.
- Any replacement for a white cane, a guide dog, or any other established mobility aid.

Additional current limitations, stated so nobody over-reads the demo:

- **No environmental detection at all yet.** Camera frames are previewed but never analysed; object detection and hazard awareness are not implemented, so no detection claim of any kind can be made today.
- **Navigation is simulated.** The app runs a scripted demo route (Straight → Left → Straight → Right → Stop every two seconds). The spoken destination does not influence the route, and no positioning source exists. Simulated Demo Mode events currently trigger the same vibration that a hazard alert would use, with nothing on screen distinguishing simulation from real detection.
- **Ambiguous haptics.** "Continue straight" and "stop" share the hazard vibration pattern, so a user cannot tell an ordinary instruction from a hazard alert by touch.
- **Silent failure paths.** Camera permission denial, camera unavailability, model loading failure (no model exists yet), missing vibration hardware, Bluetooth connection failure (no Bluetooth feature exists yet), and navigation interruption are not surfaced; only speech errors and microphone denial produce status messages. No application state should ever be read as confirmation of a safe route.

## 13. Roadmap

Priorities drawn from the project brief and the gaps confirmed by the audit in section 7:

1. **Integrate TensorFlow Lite with a MobileNet SSD model** — add the dependency and the model under `app/src/main/assets`, attach an `ImageAnalysis` use case with a frame analyzer to the existing CameraX preview, and detect the supported vehicle categories (cars, buses, trucks, motorcycles, bicycles).
2. **Implement the experimental hazard heuristic** — analyse bounding-box growth across consecutive frames as a rough approaching-object indicator (explicitly not distance measurement and not collision prediction), kept in a separate, testable component.
3. **Add alert cooldown/debounce** — prevent repeated hazard vibrations within a short window so alerts stay meaningful.
4. **Complete the haptic vocabulary** — give Straight a neutral/no-vibration cue and Stop its own pattern so all four instructions plus hazards are distinguishable, and make hazard suppression of direction cues actually effective in `HapticEngine`.
5. **Demo Mode toggle with clear UI indication** — replace the hardcoded `demoMode = true` with a visible switch and a persistent "Demo Mode" label, and keep simulated cues visually distinct from real detections once detection exists.
6. **Real navigation input** — use the spoken destination (geocoding/routing, or at minimum a destination-driven route), add start/stop/cancel controls, and guard against overlapping navigation flows.
7. **Architecture refactor toward MVVM** — move UI state out of MainActivity into a ViewModel exposing StateFlow, and consider Hilt for engine wiring.
8. **Harden failure paths** — handle camera permission denial, camera unavailability, human-readable speech errors, missing vibrator hardware, and navigation interruption with clear status messages, never letting an error look like a confirmed safe route.
9. **Project hygiene** — remove the duplicate CAMERA permission from the manifest, collapse the duplicated CameraX dependency blocks to one pinned version, delete the unused `activity_main.xml` layout, move UI strings into `strings.xml`, and replace the template tests with real unit tests for the navigation/haptics mapping.
10. **Bluetooth vibration adapter** — implement the `HapticOutput` interface for wearable haptic motors, allow runtime output selection between phone and wearable, and fall back gracefully to phone vibration when the external device is disconnected or unavailable.

Longer term, the vision is a broader affordable assistive ecosystem: richer environmental object detection, improved obstacle awareness, better navigation integration, more reliable hazard assessment, Bluetooth-connected wearable vibration motors, situation-specific haptic patterns, and a more personalised, accessible experience that helps visually impaired individuals interact with and navigate their surroundings more independently.
