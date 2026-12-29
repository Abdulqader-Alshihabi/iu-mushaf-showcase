<div align="center">

# IU Mushaf — Islamic University of Madinah

### The First Institutional Quran App Supporting All 10 Qira'at (20 Riwayat)

**Flutter `3.47.9` &amp; Dart `3.9` &middot; Complete UI/UX Redesign &amp; Stack Modernization &middot; `604` King Fahd Complex Per-Page Fonts &middot; `145` Automated Test Suites**

<p>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.47.9-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3.9-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
  <img alt="BLoC" src="https://img.shields.io/badge/State-BLoC_%2F_Cubit_9.1-0F766E?style=for-the-badge"/>
  <img alt="Qiraat" src="https://img.shields.io/badge/Qira%27at-10_Canonical_(20_Riwayat)-10B981?style=for-the-badge"/>
  <img alt="Platforms" src="https://img.shields.io/badge/Android_%7C_iPhone_%7C_iPad-EN_%26_AR-8B5CF6?style=for-the-badge"/>
</p>

<p>
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.1-0f766e?style=flat-square"/>
  <img alt="Commits" src="https://img.shields.io/badge/engineering_commits-198-38bdf8?style=flat-square"/>
  <img alt="Tests" src="https://img.shields.io/badge/test_suites-145_passing-22c55e?style=flat-square"/>
  <img alt="Riwayat" src="https://img.shields.io/badge/riwayat-7_live_%7C_13_staged-f59e0b?style=flat-square"/>
  <img alt="Architecture" src="https://img.shields.io/badge/runtime-100%25_offline_core-6366f1?style=flat-square"/>
  <img alt="Source" src="https://img.shields.io/badge/source-private-64748b?style=flat-square"/>
</p>

[Project Lineage](#project-lineage-and-institutional-modernization) &nbsp;|&nbsp; [Screens](#interface-walkthrough) &nbsp;|&nbsp; [10 Qira'at Engine](#the-10-qiraat-and-20-riwayat-rendering-engine) &nbsp;|&nbsp; [Architecture &amp; QA](#clean-architecture-and-145-test-suites) &nbsp;|&nbsp; [Modernized Stack](#modernized-library-stack)

</div>

---

## Project Lineage and Institutional Modernization

**IU Mushaf** began as an academic **graduation project built by a previous student cohort** at the **Islamic University of Madinah**. Recognizing its strategic academic potential, our team took over the legacy codebase and carried out a comprehensive institutional transformation:

1. **Complete Visual &amp; UX Redesign:** Redesigned the home 3D Riwayat shelf, distraction-free reading pages, night reading mode, inline Qira'at difference highlights, Ayah proof sheets, Khatma planner, audio bar, and responsive phone / iPad two-page spread / foldable layouts.
2. **Full Stack &amp; Dependency Modernization:** Upgraded the entire application onto **Flutter `3.47.9` / Dart `3.9`** with modern `flutter_bloc 9.1.1`, `get_it 9.3.0`, `just_audio 0.10.6`, `flutter_local_notifications 18.0`, and a locally patched `third_party/flutter_qiblah` eliminating retired `jcenter` build failures.
3. **Institutional Distinction — First App Supporting All 10 Qira'at:** Engineered in alignment with the **College of the Holy Quran** at the Islamic University of Madinah as the **first institutional Mushaf application supporting all 10 Canonical Qira'at (20 Riwayat)** — complete with classical scholarly proofs from **Al-Shatibiyyah (`ش:`)** and **Al-Durrah (`د:`)**, College-verified corrections across all `30` Ajza, and **`145` automated test suites** across **`198` engineering commits**.

<div align="center">
  <img src="assets/diagrams/diagram-1-lineage-modernization.png" alt="IU Mushaf Lineage: Continuing a Previous Cohort Graduation Project Into a Redesigned Institutional 10-Qiraat Platform" width="100%"/>
</div>

---

## Interface Walkthrough

<table>
<tr>
<td width="25%" align="center"><img src="assets/screenshots/riwayat.jpg" alt="IU Mushaf home screen with 3D Riwayat shelf"/><br/><sub><b>Riwayat Home.</b> Visual shelf of Mushaf editions with instant resume and chain of transmission.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/mushaf.jpg" alt="Authentic Madinah Mushaf page"/><br/><sub><b>Madinah Mushaf.</b> Dedicated per-page King Fahd Complex fonts matching printed line breaks.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/differences.jpg" alt="Inline color-highlighted Qiraat differences"/><br/><sub><b>Qira'at Highlights.</b> Variant words highlighted in color directly inside the reading page.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/ayah.jpg" alt="Ayah details bottom sheet with Qiraat, Shawahid, Tafsir and Recitation"/><br/><sub><b>Ayah Proof Sheet.</b> Readings, Al-Shatibiyyah &amp; Al-Durrah proofs, Tafsir, and Ayah audio.</sub></td>
</tr>
<tr>
<td width="25%" align="center"><img src="assets/screenshots/khatma.jpg" alt="Khatma planner with daily target and reminders"/><br/><sub><b>Khatma Planner.</b> Daily reading portions, progress tracking, and scheduled reminders.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/tools.jpg" alt="Muslim Tools: Prayer Times, Qibla and Daily Athkar"/><br/><sub><b>Muslim Tools.</b> Prayer times (<code>adhan</code>), Qibla compass, Hijri calendar, and daily Athkar.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/audio.jpg" alt="Surah audio recitations with background playback"/><br/><sub><b>Background Audio.</b> Full Surah &amp; Ayah recitations powered by <code>just_audio_background</code>.</sub></td>
<td width="25%" align="center"><img src="assets/screenshots/night.jpg" alt="Night reading mode"/><br/><sub><b>Night Mode.</b> High-contrast dark Mushaf surface engineered for extended low-light reading.</sub></td>
</tr>
</table>

---

## The 10 Qira'at and 20 Riwayat Rendering Engine

Rendering authentic Quranic Riwayat on mobile is fundamentally harder than displaying plain Arabic Unicode text: line endings must match the physical printed Madinah Mushaf, word-level differences must map unambiguously to exact Qira'at groups, and scholarly text revisions must be governed strictly by institutional approval.

<div align="center">
  <img src="assets/diagrams/diagram-2-ten-qiraat-engine.png" alt="10 Qiraat and 20 Riwayat Engine: 604 QCF Fonts, 8 Base Texts + Deltas, Shatibiyyah/Durrah Proofs and Approval Gates" width="100%"/>
</div>

- **Dual-Mode Authentic Typography:**
  - **Hafs (`604` Dedicated Fonts):** Renders exact King Fahd Complex page glyphs (`p2001.ttf`–`p2604.ttf`) paired with lookahead pre-fetching (`page_font_prefetcher.dart`) and authentic Hizb markers.
  - **Other Riwayat (`8` Base Texts + `derived_deltas.json`):** Synthesizes derived Riwayat dynamically inside `riwayah_page_data_service.dart` and breaks lines via `riwayah_line_breaks.dart` so every line ends identically to the printed page.
- **College of the Holy Quran Governance:** **7 Riwayat** are officially open and verified (`Hafs`, `Shu'bah`, `Qalun`, `Warsh`, `Al-Bazzi`, `Al-Duri from Abu 'Amr`, `Al-Susi`), while the remaining **13 Riwayat** have their structured data integrated and cleanly gated behind `comingSoonIds` pending formal College text approval — unlocking each Riwayah requires removing a single ID with zero architectural rewrite.
- **Classical Proof &amp; Tafsir Integration:** Tapping any highlighted word opens canonical readings, poetic evidence from **Al-Shatibiyyah (`ش:`)** and **Al-Durrah (`د:`)**, **Al-Tafsir Al-Muyassar**, and recitation playback.

---

## Clean Architecture and 145 Test Suites

<div align="center">
  <img src="assets/diagrams/diagram-3-architecture-and-qa.png" alt="Feature-First BLoC and GetIt Architecture, Deferred Startup, 145 Test Suites and Multi-Device Support" width="100%"/>
</div>

- **Offline-First, Zero-Account Design:** All Mushaf text, Riwayat metadata, Tafsir, Athkar, bookmarks, and Khatma state persist strictly on-device (`Cache` / `SharedPreferences`) with zero backend server dependency and backwards-compatible storage migration.
- **Fast Cold-Start Scheduling:** Registers core services via `get_it`, opens the home view immediately, defers Qira'at differences and notification scheduling post-first-frame, and lazy-loads Tafsir on first open.
- **145 Automated Verification Suites (`Audit v3`):** Covers pinned College of Quran text accuracy across all 30 Ajza, lone-group and split-verse delta guards, gold/secondary WCAG contrast ratios, large accessibility text scaling, reduced motion compliance, minimum touch targets, iPad two-page spreads, and background audio controls.

---

## Modernized Library Stack

| Engineering Domain | Modernized Packages &amp; Implementations |
| :--- | :--- |
| **Framework &amp; Language** | `Flutter 3.47.9`, `Dart 3.9.2`, `flutter_localizations` (Full Arabic RTL &amp; English LTR) |
| **State &amp; Dependency Injection** | `flutter_bloc 9.1.1` (`GlobalCubit`, `MushafCubit`, `KhatmaCubit`), `get_it 9.3.0` |
| **Audio &amp; Media** | `just_audio 0.10.6`, `just_audio_background 0.0.1-beta.13`, shared `MediaPlayer` coordinator |
| **Islamic Utilities &amp; Alerts** | `adhan 2.0.0+1`, locally patched `flutter_qiblah` (jcenter-free), `location 10.0.2`, `flutter_local_notifications 18.0.1`, `timezone 0.10.1` |
| **UI &amp; Responsive Design** | `flutter_screenutil 5.9.3`, `flutter_svg 2.0.10`, `ReadexPro` + `UthmanicHafs` + `604` QCF fonts, phone/iPad/foldable layouts |
| **CI/CD &amp; Release Hygiene** | `codemagic.yaml` dual Android (`sa.edu.iu.mushaf`) &amp; iOS store pipelines, ProGuard notification rules |

---

<div align="center">

### Showcase Scope &amp; Contact

This public repository is an **architectural and visual showcase** of our institutional modernization work. The full source code (`iu_mushaf`) remains strictly private.

[GitHub Profile](https://github.com/Abdulqader-Alshihabi) &nbsp;|&nbsp; [Interactive 3D Portfolio](https://abdulqader-alshihabi.github.io/) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/)

<sub>&copy; 2026 Abdulqader Alshihabi. All rights reserved.</sub>

</div>
