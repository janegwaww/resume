# Guo Jian (郭健)

**Target Role: Senior Mobile & Cross-Platform Engineer (React Native · Android · HarmonyOS · AOSP)**

- **Email**: `tiglapiles@gmail.com`
- **GitHub**: [github.com/janegwaww](https://github.com/janegwaww)
- **Phone**: `13049393610`
- **Location**: Fuzhou, China

---

## Professional Summary

- **Full-Spectrum Mobile & System Engineer** with end-to-end ownership spanning cross-platform app architecture (**React Native New Architecture, Android, iOS, HarmonyOS NEXT, Web/PWA**) down to **Android 15 System / AOSP / LineageOS 22.2 (Kotlin, C++ Native, Binder IPC, SELinux)**.
- **Proven Large-Scale Delivery**: Core owner of production enterprise mobile ERP suite `TingHaiYunApp` (**82K+ LOC TypeScript, 480+ screens, 2,200+ commits**) and privileged Android MDM/Device Owner platform `TingHaiYunIntent` (**19.6K+ LOC Kotlin, 1,100+ commits**).
- **4-Platform Unification & Native Ecosystem Mastery**: Shipped Android, iOS, **HarmonyOS NEXT (RNOH with 32+ HAR native libraries)**, and **Web/PWA** from a unified React Native codebase; experienced in patching third-party RN native modules and passing app store compliance reviews.
- **Low-Level Android & On-Device AI**: Skilled in dual Gradle + AOSP Soong (`Android.bp`) build systems, ShadowHook runtime instrumentation, lock-free `mmap` async I/O, C++ Binder daemons, SELinux/MLS policies, and on-device AI/voice integration (ML Kit, Vosk ASR, Piper ONNX TTS).

---

## Technical Skills

- **Cross-Platform & Frontend**: React Native 0.85 (New Architecture, Hermes), TypeScript, React 19, HarmonyOS NEXT (RNOH / ArkTS / BiSheng / HAR), React Native Web (Webpack 5, PWA), UniApp (Vue 3 / H5), Vue 3 & Element Plus, Reanimated v4, Skia, React Navigation v7, Formik / Yup
- **Android Native & MDM**: Kotlin, Java, Android 15 (API 35), DevicePolicyManager (Device Owner), Direct Boot (DE/CE Storage), WorkManager, Room, DataStore, EncryptedSharedPreferences (Tink), Retrofit / OkHttp, Tinder Scarlet WebSocket, PackageInstaller Session API, AMap SDK, Jetpack Compose, Hilt
- **AOSP / LineageOS & Native C++**: LineageOS 22.2 / AOSP Customization, Soong (`Android.bp`), C++17, ShadowHook, Lock-free `mmap` I/O, Android Binder IPC & AIDL, SELinux (`sepolicy`, `mlstrustedsubject`), `init` rc/scripts, Zygote Injection, Private OTA Updater
- **Engineering & Tooling**: Semantic Versioning & Multi-Branch Release Workflows, Android / iOS / HarmonyOS Signing & Store Compliance, Gradle, CocoaPods, Linux / NixOS (Flakes), Mermaid Architecture & KT Documentation

---

## Work Experience

### TingHaiYun (庭海云) | Senior Mobile & Cross-Platform Engineer
**Dec 2024 – Dec 2026** · Wenzhou, China

- Owned architecture, core engineering, and multi-platform release delivery across the company's mobile product suite: enterprise mobile ERP, embedded IM, Android MDM system app, and custom LineageOS ROM components.
- Led React Native New Architecture evolution and expansion to **HarmonyOS NEXT** and **Web/PWA**, resolving native module compatibility, build toolchain, and store review compliance bottlenecks.
- Architected enterprise Android OS customizations on **LineageOS 22.2 / AOSP**, spanning Gradle + Soong dual builds, ROM-level Device Owner pre-provisioning, native C++ Binder/Hook services, and offline voice assistant integration.
- Established cross-project Knowledge Transfer (KT) documentation (`HandoverDocument`) with Mermaid architecture/sequence diagrams, release playbooks, and technical debt/security audits.

---

## Key Projects

### 1. TingHaiYun Enterprise Mobile ERP & Collaborative Office App (`TingHaiYunApp`)
**Role**: Core Mobile Owner (2,220+ Commits) | **Duration**: Dec 2024 – Dec 2026  
**Tech Stack**: React Native 0.85 (New Arch / Hermes), React 19, TypeScript, RNOH (HarmonyOS NEXT), React Native Web, UniApp H5, Vision Camera v4, ML Kit, Aliyun EMAS Push

- **Scale & Domain**: Built and maintained **13 enterprise ERP modules** (CRM, Orders, Production, Inventory & Procurement, Equipment Maintenance, Finance, HR, Outsourcing, Analytics, Cloud Disk, Quotes/Contracts, QR Workflows, Attendance) plus embedded IM across **777 TS/TSX files (82,700+ LOC)**, **480+ screens**, and **96 service modules**, serving both internal staff and external partners via dual navigation trees.
- **4-Platform Delivery (Android, iOS, HarmonyOS NEXT, Web/PWA)**:
  - Evolved React Native `^0.85.3` New Architecture on Android (API 26–36) & iOS (15.5+); maintained patched forks of third-party native modules (e.g., fixing `@bam.tech/react-native-image-resizer` CocoaPods compatibility on RN 0.85.x and `react-native-receive-sharing-intent`).
  - Led **HarmonyOS NEXT** (`TingHaiYunAppHM`) porting via **RNOH (`@react-native-oh/react-native-harmony`)** and BiSheng compiler, integrating **32+ `@react-native-ohos/*` HAR native libraries** (Reanimated, Skia, Vision Camera, WebView, Gesture Handler, Bottom Sheet, Geolocation) and resolving drawer interaction, locale detection, and AppGallery privacy/permission review findings.
  - Delivered **Web / PWA** target (`TingHaiYunAppWeb`) using `react-native-web` + Webpack 5 with native module shims, platform isolation for camera/face-login/barcode screens, and PWA manifest support.
- **Core Subsystems Engineered**:
  - **Lifecycle-Scoped State & RBAC**: Architected layered React Context + `useReducer` providers that mount post-authentication and tear down cleanly on logout; implemented cache-first RBAC permissions and Light/Dark/System theming.
  - **Multi-Tenant Networking & Route-Level Auto-Abort (`routeAbortManager`)**: Built dynamic server `baseURL` switching with Keychain credential storage; bound `AbortSignal` to React Navigation `route.key` to automatically cancel in-flight requests upon screen exit.
  - **Embedded H5 IM & Local Static Server**: Hosted `im-uniapp-main` (Git submodule) via local HTTP server (`127.0.0.1:8866` with SPA `mod_rewrite`), APK asset version-diff auto-extraction, and mutex lifecycle locks (`runExclusive`); integrated WebSocket messaging, remote logout, and Aliyun EMAS + 6 Android vendor push channels with cross-platform badge sync.
  - **On-Device Vision & Dynamic i18n**: Implemented Vision Camera v4 face-recognition login and global QR/barcode scanning; built on-device **ML Kit** real-time translation (`@react-native-ml-kit/translate-text`) with local translation caching.

---

### 2. Enterprise Android MDM & Compliance Management System (`TingHaiYunIntent`)
**Role**: Lead Android System App Engineer (1,129+ Commits) | **Duration**: Jul 2025 – Dec 2026  
**Tech Stack**: Kotlin, Android 15 (API 35), DevicePolicyManager, Direct Boot, WorkManager, Room, Tinder Scarlet WebSocket, Retrofit/OkHttp, PackageInstaller, AMap SDK, AOSP Soong

- **Scale**: Privileged system app (`android.uid.system`) & **Device Owner** running on customized LineageOS / AOSP (Android 15 / API 35), comprising **211 Kotlin/Java files (19,600+ LOC)** and **28 WorkManager `CoroutineWorker`s**.
- **Direct Boot & Resilient Lifecycle Architecture**:
  - Implemented `directBootAware` startup with strict DE/CE storage isolation (`EncryptedSharedPreferences` AES256-SIV/GCM in DE storage with KeyStore fallback), deferred WorkManager initialization post-unlock, and 1-second staggered boot worker orchestration to prevent resource contention.
- **Real-Time C2 & Device Policy Control**:
  - Built a persistent foreground WebSocket client (**Tinder Scarlet + OkHttp**, 30s ping, linear backoff reconnect) dispatching **14 real-time command categories** (remote lock/unlock, reboot/shutdown, app whitelist/blacklist, silent hide/uninstall, risk policy toggles, remote screenshot/recording, silent OTA).
  - Leveraged `DevicePolicyManager` and `PackageInstaller` Session API for app restrictions, silent uninstall, and unattended APK upgrades, paired with dynamic host rewriting and domain-scoped auth header isolation to prevent token leakage.
- **Audio Recording, Resumable Chunked Upload & Scheduled GPS**:
  - Built `VOICE_CALL` call recording and **dual-channel enterprise VoIP recording** capturing RX/TX raw PCM streams, interleaving stereo PCM, and encoding to AAC/M4A (16kHz, 2ch, 32kbps).
  - Implemented bitmask-driven `MediaStore` `ContentObserver` monitoring (images, video, audio, documents) with **resumable chunked OSS uploads** (`init`/`listParts`/`part`/`merge`), Room v2 local persistence, and scheduled **AMap GPS** reporting via exact alarms.
- **Dual Gradle + AOSP Soong Build & ROM Pre-Provisioning**:
  - Maintained parallel Gradle and offline `Android.bp` builds (prebuilt JAR/AARs, `java_genrule` auto-generating `BuildConfig.kt`, `@Keep` R8 rules); authored `on post-fs-data` `init` scripts (`device_owner_2.xml`), custom SELinux policy (`init_device_owner.te`), and dialer secret-code (`*#*#1234#*#*`) stealth launcher recovery.

---

### 3. AOSP / LineageOS 22.2 Custom ROM & Native C++ System Modules (`th_monitor`)
**Role**: AOSP & Native C++ System Engineer (47+ Commits + 5 LineageOS Repos) | **Duration**: Dec 2025 – Nov 2026  
**Tech Stack**: AOSP / LineageOS 22.2, C++17, Soong (`Android.bp`), ShadowHook, mmap, Android Binder / AIDL, SELinux / MLS, tinyxml2

- **Runtime SQLite Hook Shared Library (`libwechat_hook`)**:
  - Built a Zygote-injected C++ shared library using **ShadowHook** to instrument **9 core SQLite/WCDB functions** (`sqlite3_prepare_v2/step/reset/finalize` and 5 `sqlite3_bind_*` hooks) with lazy statement discovery, dynamic column mapping, and contact caching.
  - Engineered a **lock-free 512 KB `mmap` async logger (`MmapHookLogger`)** using atomic `fetch_add` offset reservation for low-latency writes and a background flush thread (3s interval / 75% watermark) writing hourly log files.
- **Privileged Native Binder IPC Daemon (`wechat_reader`)**:
  - Developed an `init`-managed C++ Binder daemon (`wechat_reader_service`) exposing `@hide` AIDL (`IWechatDataReader`) to `system_app`, performing `tinyxml2` XML parsing and passing read-only `ParcelFileDescriptor`s across process boundaries with `dumpsys` diagnostics.
- **SELinux / MLS Policy & Enterprise ROM Customization**:
  - Authored complete SEPolicy rules (`wechat_reader.te`, `file_contexts`, `service_contexts`, `th_monitor.te`), resolving Android MLS isolation via `mlstrustedsubject` and Linux Capabilities (`DAC_OVERRIDE`, `DAC_READ_SEARCH`), plus Binder Fuzzer exemptions.
  - Customized 5 LineageOS 22.2 repositories: private enterprise OTA server & daily auto-check in `Updater`, Developer Options lockdown in `Settings`, system branding in `vendor_lineage`, and custom `sepolicy`.

---

### 4. WorkAI On-Device Offline Voice Assistant & AOSP Integration (`dicio-android`)
**Role**: Android / AOSP Integration Engineer (77+ Commits) | **Duration**: Oct 2026 – Nov 2026  
**Tech Stack**: Kotlin, Jetpack Compose, Hilt, Protobuf, DataStore, Vosk ASR, Piper ONNX TTS, AOSP Soong (`Android.bp`)

- Rebranded and localized open-source offline voice assistant **Dicio** into **WorkAI** for Simplified Chinese voice workflows (e.g., Chinese voice dialing patterns, wake-word localization), integrating **Vosk** offline ASR and **Piper ONNX** TTS (`zh_CN-xiao_ya-medium`).
- Engineered end-to-end **AOSP / LineageOS 22.2 Soong (`Android.bp`)** build integration from scratch for a complex Jetpack Compose + Hilt + Protobuf + DataStore + JNI project, resolving host sentence-compiler prebuilts (`dicio-sentences-compiler`, `dicio-numbers`), native `.so` packaging, library version conflicts, and manifest merging.

---

## Additional Projects & Engineering Practices

- **MDM Web Console (`th-wk-ui`)**: Contributed Vue 3 + Element Plus + TypeScript frontend improvements for enterprise device info views, floating action panels, and SIM management tables.
- **Engineering Governance & KT (`HandoverDocument`)**: Authored comprehensive Knowledge Transfer documentation across mobile, MDM, and native AOSP systems with Mermaid architecture/sequence diagrams, release checklists, and technical debt/security audits.
- **Personal Linux Infrastructure (`nixos-hyprland-emacs-config`)**: Maintained declarative NixOS Flakes + Hyprland + Emacs developer environment on GitHub (125+ commits), demonstrating strong Linux systems and automation fluency.

---

## Education

- **Jimei University (集美大学)** | Bachelor's Degree in Accounting Information Systems | 2008 – 2013
