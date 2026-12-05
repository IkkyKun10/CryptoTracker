<div align="center">

# 🪙 CryptoTracker

**A modern, adaptive Android cryptocurrency market tracker built with Jetpack Compose, Material 3, Clean Architecture, and MVI.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.20-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-2024.09.02-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Material 3](https://img.shields.io/badge/Material%203-Adaptive-38693C?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-26%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/about/versions/oreo)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-35-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/about/versions/15)
[![Ktor](https://img.shields.io/badge/Ktor-2.3.12-087CFA?style=for-the-badge&logo=ktor&logoColor=white)](https://ktor.io/)
[![Koin](https://img.shields.io/badge/Koin-3.5.6-FF6F00?style=for-the-badge)](https://insert-koin.io/)

<br />

<img src="docs/images/hero_showcase.jpg" alt="CryptoTracker Hero Showcase — Coin List, Coin Detail, and Adaptive Tablet UI" width="100%" />

<p><em>UI illustrations crafted directly from the Jetpack Compose implementation across Dark Mode, Light Mode, and Adaptive Tablet layouts.</em></p>

</div>

---

## ✨ Overview

**CryptoTracker** fetches live cryptocurrency market data and historical price trends from the **CoinCap v3 REST API**, presenting them through a responsive, edge-to-edge Material 3 interface. Designed with **Clean Architecture** and **MVI (Model-View-Intent)** principles, the app adapts seamlessly from compact phones to foldables and landscape tablets using `NavigableListDetailPaneScaffold`.

---

## 📱 UI Showcase (Code-Driven Illustrations)

### 1. Coin List Screen — Light & Dark Mode
> Implemented in [`CoinListScreen.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_list/CoinListScreen.kt), [`CoinListItem.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_list/components/CoinListItem.kt), and [`PriceChange.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_list/components/PriceChange.kt).

<p align="center">
  <img src="docs/images/coin_list_screen.jpg" alt="CryptoTracker Coin List Screen in Dark and Light Mode" width="90%" />
</p>

- **Vector Coin Icons**: Mapped dynamically via `coinCodeToResource` (`CoinCodeToResource.kt`) and tinted with `MaterialTheme.colorScheme.primary`.
- **Formatted Market Prices**: Locale-aware `DisplayableNumber` formatting for USD prices and 24-hour percentage changes.
- **Status Pills**: Rounded `PriceChange` badges dynamically switch between positive green (`#119B00` / `Color.Green`) with an upward arrow and `errorContainer` red with a downward arrow.

---

### 2. Coin Detail & Interactive Line Chart
> Implemented in [`CoinDetailScreen.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_detail/CoinDetailScreen.kt), [`InfoCard.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_detail/components/InfoCard.kt), and [`LineChart.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/presentation/coin_detail/LineChart.kt).

<p align="center">
  <img src="docs/images/coin_detail_screen.jpg" alt="CryptoTracker Coin Detail Screen with InfoCards and Interactive LineChart" width="90%" />
</p>

- **Metric InfoCards**: A responsive `FlowRow` of sharp-cornered cards with `1.dp` primary green borders and ambient green elevation shadows displaying **Market Cap**, **Price**, and **Change last 24h** (with `AnimatedContent` transitions).
- **Custom Canvas `LineChart`**: Smooth cubic Bézier price curve drawn on Jetpack Compose `Canvas`, featuring:
  - Dynamic Y-axis price scaling and horizontal helper grid lines
  - Responsive X-axis timestamp labels (`6-hour` intervals from CoinCap history)
  - Interactive touch/drag selection highlighting the active `DataPoint` and its formatted value

---

### 3. Adaptive List-Detail Layout (Tablets & Foldables)
> Implemented in [`AdaptiveCoinListDetailPane.kt`](app/src/main/java/com/plcoding/cryptotracker/navigation/AdaptiveCoinListDetailPane.kt).

<p align="center">
  <img src="docs/images/adaptive_tablet_screen.jpg" alt="CryptoTracker Adaptive Tablet Dual-Pane Layout" width="90%" />
</p>

- Powered by **Material 3 Adaptive Navigation** (`NavigableListDetailPaneScaffold` + `AnimatedPane`).
- Automatically renders a **single-pane** push flow on phones and a **side-by-side dual-pane** workspace on expanded screens (tablets, foldables, desktop windows).

---

## 🚀 Key Features

- **Live Market Data**: Fetches top cryptocurrency assets (`/assets`) and historical 6-hour price points (`/assets/{coinId}/history`) using **Ktor CIO**.
- **Custom Interactive Charting**: Built from scratch with Compose `Canvas` and `Path.cubicTo`—zero third-party charting libraries required.
- **Adaptive Multi-Form-Factor UI**: Seamless phone-to-tablet responsiveness with `material3-adaptive`.
- **Material 3 Green Theme**: Full Light (`#F7FBF2` / `#38693C`) and Dark (`#101410` / `#9ED49D`) color schemes with medium and high-contrast variants (`Color.kt`, `Theme.kt`).
- **Type-Safe Error Handling**: Functional `Result<D, NetworkError>` wrapper maps HTTP & network exceptions (`REQUEST_TIMEOUT`, `TOO_MANY_REQUESTS`, `NO_INTERNET`, `SERVER_ERROR`, `SERIALIZATION`) to localized user-friendly `Toast` events via `ObserveAsEvent`.
- **Clean Dependency Injection**: Modular Koin setup (`AppModule.kt`) wiring `HttpClient`, `RemoteCoinDataSource`, and `CoinListViewModel`.

---

## 🏗️ Architecture & Data Flow

CryptoTracker follows **Clean Architecture** combined with unidirectional **MVI** state management in the presentation layer:

```mermaid
flowchart LR
    UI["AdaptiveCoinListDetailPane\n(CoinListScreen & CoinDetailScreen)"]
    VM["CoinListViewModel\n(StateFlow<CoinListState> + Channel<CoinListEvent>)"]
    DS["CoinDataSource\n(Domain Interface)"]
    RDS["RemoteCoinDataSource\n(Ktor HttpClient)"]
    API["CoinCap v3 REST API\n(/assets & /assets/:id/history)"]

    UI -- "CoinListAction (OnCoinClick)" --> VM
    VM -- "State & One-Time Events" --> UI
    VM -- "Suspending Calls" --> DS
    DS -. "Implemented by" .-> RDS
    RDS -- "HTTP GET + kotlinx.serialization" --> API
    API -- "DTOs -> CoinMapper -> Result<T, NetworkError>" --> VM
```

---

## 🛠️ Tech Stack

| Category | Technology / Library | Version |
| :--- | :--- | :--- |
| **Language** | Kotlin | `2.0.20` |
| **UI Toolkit** | Jetpack Compose (BOM) + Material 3 | `2024.09.02` |
| **Adaptive Navigation** | Material 3 Adaptive (`adaptive-navigation`) | `1.0.0` |
| **Networking** | Ktor Client (`cio`, `content-negotiation`, `logging`) | `2.3.12` |
| **Serialization** | `kotlinx-serialization-json` | `2.0.20` |
| **Dependency Injection** | Koin (`koin-core`, `koin-android`, `koin-androidx-compose`) | `3.5.6` |
| **Date & Time** | `java.time.ZonedDateTime` via `desugar_jdk_libs` | `2.1.2` |
| **Build System** | Android Gradle Plugin (`agp`) | `8.5.2` |

---

## 📂 Project Structure

```text
app/src/main/java/com/plcoding/cryptotracker/
├── CryptoAndroidApp.kt                  # Application class & Koin initialization
├── MainActivity.kt                      # Edge-to-edge Scaffold host
├── di/
│   └── AppModule.kt                     # Koin module (HttpClient, DataSource, ViewModel)
├── navigation/
│   └── AdaptiveCoinListDetailPane.kt    # NavigableListDetailPaneScaffold integration
├── core/
│   ├── data/networking/                 # HttpClientFactory, safeCall, responseToResult, constructUrl
│   ├── domain/util/                     # Result, Error, NetworkError
│   └── presentation/util/               # CoinCodeToResource, ObserveAsEvent, NetworkErrorToString
├── crypto/
│   ├── domain/                          # Coin, CoinPrice, CoinDataSource
│   ├── data/
│   │   ├── mappers/                     # CoinMapper (DTO -> Domain)
│   │   └── networking/                  # RemoteCoinDataSource & DTOs
│   └── presentation/
│       ├── coin_list/                   # CoinListScreen, CoinListViewModel, State/Action/Event, components
│       ├── coin_detail/                 # CoinDetailScreen, LineChart, ChartStyle, DataPoint, InfoCard
│       └── models/                      # CoinUi & DisplayableNumber formatters
└── ui/theme/                            # Color.kt, Type.kt, Theme.kt
```

---

## ⚙️ Getting Started

### Prerequisites
- **Android Studio** Ladybug (2024.2.1) or newer
- **JDK 17+** (Gradle compiles with Java 8 source/target + Core Library Desugaring)
- **Android SDK 35** (`minSdk = 26`, `targetSdk = 35`)

### Build & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/IkkyKun10/CryptoTracker.git
   cd CryptoTracker
   ```

2. **Open in Android Studio**
   - Let Gradle sync dependencies automatically.
   - Or build from the terminal:
   ```bash
   ./gradlew assembleDebug
   ```

3. **Run on Emulator or Device**
   - Select your target phone, foldable, or tablet emulator and click **Run** (`Shift + F10`).

> [!NOTE]
> The app connects to `https://rest.coincap.io/v3/` (configured in `app/build.gradle.kts` via `BuildConfig.BASE_URL`). For production builds or forks, consider moving the CoinCap API key in [`RemoteCoinDataSource.kt`](app/src/main/java/com/plcoding/cryptotracker/crypto/data/networking/RemoteCoinDataSource.kt) into `local.properties` and exposing it securely through `BuildConfig`.

---

## 👤 Author

**Riezky Maisyar** ([@IkkyKun10](https://github.com/IkkyKun10))

---

<div align="center">
  <sub>Built with ❤️ using Jetpack Compose & Material 3</sub>
</div>
