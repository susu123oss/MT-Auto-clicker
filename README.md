<p align="center">
  <img src="assets/icon.png" width="108" alt="MT AutoClicker Icon" />
</p>

<h1 align="center">MT AutoClicker</h1>

<p align="center">
  <strong>iOS Persistent Visual Recognition, Multi-Gesture Touch &amp; On-Device Automation Runtime</strong>
</p>

<p align="center">
  From HUD-excluded screen capture, template image matching, color scanning, UI node picking, and local PP-OCRv6<br>
  to multi-point touch gestures, macro recording, conditional flows, and scheduled execution—<br>
  turning repetitive manual screen work into a persistent, adaptive on-device automation workflow.
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MT-Auto-clicker/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MT-Auto-clicker?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 14+" src="https://img.shields.io/badge/iOS-14.0%2B-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64%20%7C%20arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-TrollStore%20%7C%20Rootless%20%7C%20RootHide%20%7C%20Rootful-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="Co-Built with Google Gemini" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#download--installation">Download</a> ·
  <a href="#what-is-mt-autoclicker">Overview</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#typical-automation-workflow">Workflow</a> ·
  <a href="#visual-perception--recognition-engine">Visual Engine</a> ·
  <a href="#independent-runtime-hud--dual-input">Runtime HUD</a> ·
  <a href="#compatibility--runtime-boundaries">Compatibility</a> ·
  <a href="#getting-started-path">Getting Started</a> ·
  <a href="#mt-family-ecosystem">MT Family</a>
</p>

> [!NOTE]
> **MT AutoClicker** is a general-purpose on-device touch automation and visual UI testing runtime designed strictly for personal productivity, UI regression testing, accessibility workflows, and authorized technical scenarios. Please comply with applicable laws and target application terms.

---

## Download &amp; Installation

Download the package matching your iOS environment from [**GitHub Releases**](https://github.com/susu123oss/MT-Auto-clicker/releases) (where full version history and bilingual release notes are maintained):

<p align="center">
  <a href="https://github.com/susu123oss/MT-Auto-clicker/releases/latest"><strong>⬇ Download Latest Release</strong></a>
</p>

| Environment Type | Package &amp; Scheme | Supported iOS Range | Representative Tools | Characteristics &amp; Selection Notes |
| :--- | :--- | :--- | :--- | :--- |
| **TrollStore**<br>*(No Jailbreak)* | `MT-AutoClicker-*.tipa`<br>`arm64` Standalone App | `iOS 14.0 – 16.6.1`<br>`16.7 RC` / `17.0` | • **TrollStore** / **TrollStore 2**<br>• *Also recommended for **Bootstrap / Serotonin / NathanLR** semi-jailbreaks* | Installs permanently via CoreTrust without a full jailbreak. Best choice for stock TrollStore devices and semi-jailbreak setups. |
| **Rootless Jailbreak** | `MT-AutoClicker-*-rootless.deb`<br>`iphoneos-arm64` (`/var/jb`) | `iOS 15.0+` | • **Dopamine** *(Standard)*<br>• **palera1n (Rootless)** / **meowbrek2**<br>• **XinaA15 v2** / **Fugu15 Max** | Mainstream iOS 15+ jailbreak standard. Keeps the sealed system root volume untouched and isolates files under `/var/jb`. |
| **RootHide Jailbreak** | `MT-AutoClicker-*-roothide.deb`<br>`iphoneos-arm64e` (`.jbroot`) | `iOS 15.0+`<br>*(arm64e devices)* | • **Dopamine (RootHide)**<br>• **Relaxin** / **Relaxin Lite** | Stealth-focused jailbreak using randomized `.jbroot` directories to conceal jailbreak traces; requires `iphoneos-arm64e` packages. |
| **Rootful Jailbreak** | `MT-AutoClicker-*-rootful.deb`<br>Legacy Rootful (`/Applications`) | `iOS 14.0 – 14.8.1`<br>*(plus `palera1n` FakeFS)* | • **Taurine** / **unc0ver**<br>• **checkra1n** / **Odysseyra1n**<br>• **palera1n (Rootful / FakeFS)** | Classic rootful layout (traditionally tagged `iphoneos-arm` in package managers) installed via Sileo, Cydia, or Zebra. |

> [!IMPORTANT]
> - **Quick Selection Rule**: Stock TrollStore or semi-jailbreak (`Bootstrap` / `Serotonin` / `NathanLR`) → choose **`.tipa`**; standard Rootless (`Dopamine` / `palera1n` / `XinaA15 v2`) → choose **`-rootless.deb`**; stealth RootHide (`Dopamine RootHide` / `Relaxin`, tagged `iphoneos-arm64e`) → choose **`-roothide.deb`**; classic Rootful (`Taurine` / `unc0ver` / `checkra1n`) → choose **`-rootful.deb`**. Do not cross-install mismatched formats.
> - **About Architecture Tags**: Package manager tags (`iphoneos-arm` for legacy rootful, `iphoneos-arm64` for rootless, `iphoneos-arm64e` for RootHide) denote the **jailbreak packaging scheme**, not your iPhone's physical CPU model.

---

## What Is MT AutoClicker

Simple auto-tappers stop at repeating fixed screen coordinates on a timer. **MT AutoClicker** is architected around a full closed loop of **screen perception, conditional evaluation, and persistent touch execution**:

| Stage | Objective | How MT AutoClicker Solves It |
| :--- | :--- | :--- |
| **1. Capture Cleanly** | Read real foreground screen state | Built-in screen capture service automatically excludes MT's own floating HUD so overlays never pollute recognition |
| **2. Perceive Targets** | Adapt to dynamic UI changes | Template image matching, multi-point color scanning, UI node picking, and local **PP-OCRv6** text recognition |
| **3. Decide Next Step** | Handle branches &amp; dynamic delays | Condition evaluation, hit/miss branching, wait/retry policies, region constraints, and loop counters |
| **4. Execute Touch** | Dispatch natural device gestures | Tap, double tap, long press, swipe, drag, multi-finger gestures, and recorded touch macro playback |
| **5. Organize &amp; Schedule** | Reuse &amp; time-trigger workflows | Structured profiles, configuration backup/sharing, and scheduled automatic profile execution |
| **6. Run Persistently** | Survive app switching &amp; dismissal | Independent Runtime HUD continues executing smoothly even if the main app is dismissed from the App Switcher |

Viewed step by step, **MT AutoClicker** operates as a self-contained **iOS On-Device Visual Recognition &amp; Touch Automation Runtime** rather than a mere coordinate timer.

---

## Core Capabilities

### 1. Multi-Point Touch &amp; Rich Gesture Engine

| Dimension | Supported Scope |
| :--- | :--- |
| **Gesture Types** | Single Tap · Double Tap · Long Press · Linear &amp; Curved Swipe · Drag &amp; Drop · Multi-Point / Multi-Finger Simultaneous Touch |
| **Timing &amp; Pacing** | Configurable tap interval, press duration, swipe duration, cycle count, execution timeout, and humanized coordinate/timing offsets |
| **Orientation &amp; Feedback** | Automatic `Portrait` / `Landscape` touch coordinate adaptation plus optional real-time touch point and swipe trail visual indicators |

### 2. Touch Macro Recording &amp; Playback

When complex multi-step gestures are awkward to plot point by point, record your real finger interactions directly on screen and replay them with preserved spatial trajectories and relative timings—or combine recorded sequences with recognition steps inside a profile.

### 3. Clean Screen Capture &amp; Template Image Matching

- **HUD-Excluded Capture**: Captures the active foreground app without rendering MT AutoClicker's own floating ball or control panel into the frame.
- **High-Speed Template &amp; Feature Matching**: C/C++ accelerated grayscale band, integral-image, and multi-scale matching with last-hit region fast paths for rapid repeated checks.
- **Interactive Cropper &amp; Magnifier**: Crop template images directly on device with pinch-to-zoom, pan gestures, and a pixel-level magnifier.

### 4. Multi-Point Color Matching &amp; Region Scanning

- **Single &amp; Multi-Point Color Signatures**: Anchor relative color offsets to distinguish exact UI states, badges, or button enabled/disabled transitions with far fewer false positives than single-pixel checks.
- **Configurable Tolerance &amp; Search Regions**: Fine-tune color similarity thresholds and restrict scans to targeted screen rectangles to minimize latency and thermal load.

### 5. On-Device PP-OCRv6 Text Recognition

- **Offline Local Inference**: Powered by an embedded **PP-OCRv6** ONNX recognition pipeline—zero network uploads, zero cloud API latency, and complete screen privacy.
- **Hardware-Aware Acceleration**: Automatically utilizes **CoreML / Apple Neural Engine** on supported modern devices while routing older non-ANE devices directly to a stable **CPU** execution path.
- **Fast / Accurate Modes &amp; Frame Caching**: Choose between rapid polling and high-accuracy text recognition, backed by frame-and-region text caching to avoid redundant OCR passes.

### 6. UI Node Picking &amp; Element Matching

Alongside pixel-based image, color, and OCR recognition, use the interactive **Node Picker Overlay** to inspect accessible foreground UI elements and trigger actions by structural element attributes.

### 7. Structured Automation Flows, Profiles &amp; Scheduling

- **Condition-Driven Actions**: Chain *Capture → Image / Color / Text / Node Check → Hit / Miss Action → Tap / Swipe / Wait / Retry / Jump* into cohesive multi-step profiles.
- **Profile Management &amp; Scheduled Runs**: Organize profiles per app or scenario, test individual recognition rules with live visual overlays, and configure **Scheduled Tasks** to trigger profiles at designated times.

### 8. Visual Coordinate Picker &amp; Live Recognition Overlay

- **On-Screen Precision Tools**: Drag crosshairs, resize rectangular detection zones, inspect exact pixel coordinates/colors via the magnifier, and run one-tap **Live Recognition Tests** that highlight matched bounding boxes and confidence scores directly over the target screen.

---

## Typical Automation Workflow

```mermaid
flowchart LR
    A["Launch Runtime HUD"] --> B["Clean Screen Capture"]
    B --> C1["Image / Color Match"]
    B --> C2["Local PP-OCRv6 / UI Node"]
    C1 --> D["Condition & Branch Check"]
    C2 --> D
    D --> E["Touch / Gesture / Macro"]
    E --> F["Wait / Retry / Next Step"]
    F --> B
```

In practice, building a reliable adaptive workflow follows a straightforward loop:

```text
Open Target App with Floating Runtime HUD
  ↓  Pick Coordinates, Crop Image Templates, Sample Colors, or Set OCR Keywords
  ↓  Verify Accuracy Instantly with the Live Recognition Test Overlay
  ↓  Configure Hit / Miss Actions, Gestures, Intervals, and Stop Conditions
  ↓  Save Profile (Optional: Attach a Scheduled Trigger)
  ↓  Start Execution & Monitor / Pause / Stop Anytime from the Floating Ball
```

Instead of blindly tapping fixed pixels when an interface lags or shifts, **the runtime sees the current screen state first and acts only when conditions match.**

---

## Visual Perception &amp; Recognition Engine

Designed from the ground up to stay fast, cool, and stable during extended mobile runs:

- **Zero Self-Interference**: The capture service strips MT's floating HUD windows at capture time, preventing false self-matches without flickering the floating ball on screen.
- **Hot-Path Native Execution**: Pixel scanning, color tolerance evaluation, integral-image precomputation, and region cropping execute in tight C/C++ paths rather than heavy UIKit redraws.
- **Memory-Bounded Caching**: Short-lived frame and region caches accelerate multi-rule checks on the same screen while automatically releasing buffers under system memory pressure.

---

## Independent Runtime HUD &amp; Dual Input

Engineered so configuration and long-running execution never get in each other's way:

- **Decoupled Persistent Runtime**: The floating Runtime HUD runs in its own independent lifecycle. Even if you swipe the main **MT AutoClicker** app away from the iOS App Switcher, the floating ball, recognition engine, and running tasks stay alive until you explicitly close the HUD.
- **Dual Input System**:
  - **Full iOS System Keyboard**: Supports native Chinese/English keyboards, third-party keyboard extensions, globe-key switching, landscape keyboard geometry, and zero-switch background clipboard copy/paste directly inside floating modals.
  - **Built-in Pinyin &amp; Numeric Keypads**: Includes a self-contained Pinyin / Shuangpin / Emoji keyboard and quick numeric keypad for fast parameter entry anywhere.
- **Themes &amp; Interactive Companion**: Synchronizes dynamically between **Light** and **Dark** appearance without restarting the HUD, and includes an optional interactive floating pet mode capable of linking with [**MT Agent**](https://github.com/susu123oss/MT-Agent) on the same device.

---

## Compatibility &amp; Runtime Boundaries

| Item | Current Scope &amp; Behavior |
| :--- | :--- |
| **System** | iOS 14.0+ |
| **Architecture** | `iphoneos-arm64` (TrollStore / Rootful / Rootless); `iphoneos-arm64e` packaging for RootHide |
| **Installation** | TrollStore (`.tipa`) or Jailbreak Package Manager (`.deb`) |
| **UI Language** | Simplified Chinese (`简体中文`) in-app interface |
| **Runtime Lifecycle** | Independent floating HUD persists after dismissing the main app; exits cleanly when closed from HUD |
| **Touch Routing** | Dedicated compatibility paths for `iOS 14` and `iOS 15+` across portrait &amp; landscape orientations |
| **On-Device OCR** | Embedded `PP-OCRv6` ONNX engine (`CoreML / ANE` on modern devices; automatic `CPU` path on older hardware) |
| **Theme Support** | Live `Light / Dark` dynamic appearance synchronization across main app and floating HUD |

> [!TIP]
> Touch dispatch and hardware OCR capabilities vary across iOS versions (`iOS 14` vs. `iOS 15+`) and SoC generations. MT AutoClicker automatically probes device capabilities at startup to select the matching touch pipeline and OCR execution provider without manual tuning.

---

## Getting Started Path

1. Install the package matching your TrollStore or jailbreak environment and launch **MT AutoClicker**.
2. Toggle on the **Floating Runtime HUD** and switch to your target app.
3. Start with a simple **Single / Multi-Point Tap or Swipe** profile to familiarize yourself with floating start/pause/stop controls.
4. Use the **Region &amp; Template Picker** to add an **Image Match**, **Color Match**, or **PP-OCRv6 Text** rule, and click **Test** to preview live recognition hits.
5. Combine recognition rules with **Conditional Actions** or **Recorded Touch Macros** so workflows adapt automatically to loading screens and popups.
6. Organize your workflows into named **Profiles** and enable **Scheduled Execution** for hands-free recurring tasks.

---

## MT Family Ecosystem

**MT AutoClicker** is part of the **MT Family**—four specialized iOS engineering tools sharing unified design craft and cross-tool workflows:

| Product | Positioning | Target Environment | Public Releases |
| :--- | :--- | :--- | :--- |
| [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 Dynamic Memory Analysis, Hardware Breakpoint &amp; Automation Workbench | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 14.0+`) | [Releases](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| [**MT MemoryToolkit Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) | High-iOS Sideload `arm64e` Dynamic Memory Analysis &amp; Hardware Breakpoint Workbench | Sideload `.tipa / .ipa` · No JB · No TrollStore (`iOS 17.0–18.7.1` · `26.0–26.0.1`) | [Releases](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| [**MT Agent**](https://github.com/susu123oss/MT-Agent) | Native iOS/iPadOS AI Engineering Workstation (Codex, Runtimes, Git, ReverseTools &amp; Live MT MCP) | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 15.0+`) | [Releases](https://github.com/susu123oss/MT-Agent/releases/latest) |
| **MT AutoClicker** *(Current)* | Persistent Visual Recognition (`PP-OCRv6` / Image / Color / Node) &amp; Touch Automation Runtime | **`TrollStore` · `Rootless` · `RootHide` · `Rootful`** (`iOS 14.0+`) | [**Releases**](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## Responsible Use &amp; Safety

- Use **only** on devices, applications, and testing scenarios you own, manage, or hold explicit permission to automate.
- Do not use to disrupt service fairness, bypass security controls, harass others, operate third-party accounts without authorization, or violate laws and platform terms.
- Automated touch gestures perform real inputs against foreground apps—always configure clear stop conditions and verify recognition zones before unattended runs.

---

## A Final Word

Making mobile automation feel effortless on a single iPhone—keeping the floating HUD alive independently, excluding overlays cleanly from captures, routing landscape keyboards and clipboard paste without hiccups, and running OCR smoothly across both old and new chips—took relentless iteration on real hardware.

Guided by real-world usability, co-engineered alongside **Google Gemini** to refine every layer from C-level image scanning to system-level HUD interaction, and shaped by user feedback, **MT AutoClicker** is built to hand repetitive work over to a dependable runtime so you can focus on what matters.

---

<p align="center">
  <strong>MT AutoClicker</strong><br>
  Observe cleanly, recognize accurately, and automate persistently on device.<br>
  <sub>Co-engineered &amp; built together with <strong>Google Gemini</strong></sub>
</p>
