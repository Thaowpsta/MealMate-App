<p align="center">
  <img src="app/src/main/res/playstore-icon.png" alt="MealMate Logo" width="120" height="120" style="border-radius: 24px;" />
</p>

<h1 align="center">MealMate — Comprehensive Android Meal Planner & Recipe Discovery App</h1>

<p align="center">
  <strong>Your culinary companion for smart recipe discovery, weekly meal planning, and interactive cooking experiences.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android_7.0%2B_(API_24%2B)-3DDC84?logo=android&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Java_11-007396?logo=openjdk&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/UI-XML_Views_&_Material_Design-4285F4?logo=android&logoColor=white" alt="UI" />
  <img src="https://img.shields.io/badge/Architecture-MVP_(Model--View--Presenter)-blueviolet" alt="Architecture" />
  <img src="https://img.shields.io/badge/Persistence-Room_%2B_SharedPreferences-orange" alt="Persistence" />
  <img src="https://img.shields.io/badge/Backend-Firebase_Auth_%2B_Firestore-FFCA28?logo=firebase&logoColor=black" alt="Backend" />
  <img src="https://img.shields.io/badge/Reactive-RxJava3_%2B_RxAndroid-CC0000?logo=reactivex&logoColor=white" alt="Reactive" />
  <img src="https://img.shields.io/badge/Version-1.0.0-blue" alt="Version" />
</p>

---

## 📖 About

**MealMate** is a modern, feature-rich Android application designed to deliver an effortless culinary experience. Built with **Java** and clean **MVP (Model-View-Presenter) architecture**, MealMate features recipe discovery powered by **TheMealDB REST API**, asynchronous reactive data pipelines using **RxJava3**, local caching with **Room Database** and **SharedPreferences**, and cloud synchronization via **Firebase Authentication** and **Cloud Firestore**. Whether you explore recipes by cuisine, main ingredient, or category, plan your daily meal schedule for the entire week, or watch step-by-step YouTube cooking tutorials, MealMate empowers food lovers to elevate their home cooking seamlessly.

---

## ✨ Features at a Glance

| Feature | Description |
| :--- | :--- |
| 🍲 **Meal of the Day & Discovery** | Daily featured random meal recommendation, top categories carousel, and cuisine quick links on the main home dashboard. |
| 🔍 **Smart Search & Filtering** | Search recipes by keyword and apply robust filters by Category, Area (Cuisine), or Main Ingredient. |
| 📅 **Weekly Meal Planner** | Plan Breakfast, Lunch, and Dinner across an interactive weekly calendar with date-based scheduling. |
| 💖 **Favorites & Cloud Sync** | Save favorite meals locally using **Room Database** and sync them across devices via **Firebase Firestore**. |
| 📖 **Detailed Recipe Breakdown** | Complete recipe view featuring measure-ingredient pairs, step-by-step instructions, and embedded **YouTube Player API** video tutorials. |
| 🔐 **Multi-Provider Authentication** | Secure user login via Email/Password, **Google Sign-In**, **Facebook Login**, or quick access using **Guest Mode**. |
| 🌐 **Localization & RTL** | Full dual-language support (**English** and **Arabic**) with complete Right-to-Left (RTL) layout adaptation. |
| 🌙 **Dark & Light Theme** | Customizable theme engine supporting Dark Mode and Light Mode with saved preference persistence. |
| 📡 **Offline Caching** | Graceful offline status notifications and Room database fallbacks to access saved plans and favorites without internet. |
| 👤 **User Profile Management** | Manage profile details, update passwords, toggle settings, or perform account logout safely. |

---

## 🖼️ Screenshots

<p align="center">
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.04.37%E2%80%AFAM.png" alt="Home Dashboard & Meal of Day" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.04.53%E2%80%AFAM.png" alt="Search & Filtering Options" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.05.02%E2%80%AFAM.png" alt="Categories Overview" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.05.10%E2%80%AFAM.png" alt="Filtered Recipe List" width="24%" />
</p>

<p align="center">
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.07.01%E2%80%AFAM.png" alt="Recipe Details & YouTube Player" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.07.45%E2%80%AFAM.png" alt="Weekly Meal Planner" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.09.08%E2%80%AFAM.png" alt="Favorites Collection" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.09.29%E2%80%AFAM.png" alt="Profile & Preferences" width="24%" />
</p>

<p align="center">
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.09.50%E2%80%AFAM.png" alt="User Authentication" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.10.07%E2%80%AFAM.png" alt="Guest Access Warning Dialog" width="24%" />
  <img src="docs/screenshots/Screenshot%202026-11-26%20at%2011.10.16%E2%80%AFAM.png" alt="Arabic RTL Support" width="24%" />
</p>

---

## 🏗️ Architecture

MealMate adheres to **Model-View-Presenter (MVP)** pattern combined with **RxJava3** streams for reactive asynchronous processing. The architecture guarantees a clear separation of concerns: Views delegate user interactions to Presenters, Presenters fetch data asynchronously through Repositories, and Repositories mediate between local storage (Room DB & SharedPreferences) and remote endpoints (Retrofit & Firebase).

### Module & Layer Dependency Graph

```
┌─────────────────────────────────────────────────────────┐
│                          View                           │
│   (Fragments, Activities, Adapters, XML Layouts, Lottie)│
└────┬───────────────────────────────────────────────┬────┘
     │                                               │
     ▼                                               ▼
┌─────────────────────────┐              ┌────────────────────────┐
│        Presenter        │              │     Infrastructure     │
│  (HomePresenter,        │ ◀─────────── │   (SharedPreferences,  │
│   PlannerPresenter, etc)│              │   RxJava Schedulers,   │
└────────────▲────────────┘              │   NetworkUtils)        │
             │                           └────────────────────────┘
             │                                    
┌────────────┴────────────┐                        
│          Data           │                        
│ (MealRepository,        │                        
│  UserRepository, Room,  │                        
│  Retrofit, Firestore)   │                        
└─────────────────────────┘                        
```

### Layer Responsibilities

| Layer / Component | Responsibility | Depends On |
| :--- | :--- | :--- |
| **`View`** | XML layouts, Fragments (`HomeFragment`, `MealDetailsFragment`, `PlannerFragment`, `FavoritesFragment`, `ProfileFragment`, `LoginFragment`), Activities (`MainActivity`, `SplashActivity`), custom adapters | Presenters, Android UI Components |
| **`Presenter`** | Presenters (`HomePresenterImp`, `MealDetailsPresenterImp`, `PlannerPresenterImp`, `FavoritesPresenterImp`, `ProfilePresenterImp`), handles user events, invokes repository flows, updates View interface state | Repositories, RxJava Schedulers |
| **`Data`** | Local database (`MealDatabase`, `MealDAO`), DTOs (`MealDTO`, `PlannedMealDTO`), Remote API services (`MealService`, `RetrofitClient`), Firebase Auth & Firestore, Repositories (`MealRepository`, `UserRepository`) | Retrofit, Room, Firebase SDKs |
| **`Infrastructure`** | App preferences & local cache management (`SharedPreferencesManager`), network connection monitoring, Lottie animations | SharedPreferences, Android Context |

### MVP Data Flow

```
User Action ──▶ View (Fragment) ──▶ Presenter ──▶ MealRepository ──▶ Local Room / SharedPreferences / Remote API / Firestore
                                       │                                                 │
                                       ◀────────── RxJava Single / Flowable ──────────────┘
                                       │
                                  ┌────┴────┐
                                  ▼         ▼
                              Show Data   Show Error /
                             (e.g., UI)   Toasts
                                  │
                                  ▼
                              UI Render
```

---

## 📂 Project Structure

```
MealMate-App/
├── app/
│   ├── build.gradle.kts                  # App module dependencies & build configuration
│   ├── google-services.json              # Firebase configuration file
│   ├── proguard-rules.pro                # ProGuard rules for release builds
│   └── src/
│       ├── androidTest/                  # Instrumentation integration tests
│       │   └── java/com/example/mealmate/
│       │       └── ExampleInstrumentedTest.java
│       │
│       └── main/
│           ├── AndroidManifest.xml       # App permissions, Activities & OAuth configurations
│           ├── java/com/example/mealmate/
│           │   ├── data/                 # Data Layer & Storage Sources
│           │   │   ├── SharedPreferencesManager.java # SharedPrefs & JSON caching helper
│           │   │   ├── categories/       # Category models & remote source
│           │   │   │   ├── dataSource/remote/CategoryRemoteDataSource.java
│           │   │   │   └── model/ (Category.java, CategoryResponse.java)
│           │   │   ├── db/               # Room Database configuration
│           │   │   │   └── MealDatabase.java
│           │   │   ├── meals/            # Meal DAOs, DTOs & Models
│           │   │   │   ├── datasource/local/ (MealDAO.java, MealDTO.java, PlannedMealDTO.java)
│           │   │   │   ├── datasource/remote/MealRemoteDataSource.java
│           │   │   │   └── models/ (Meal.java, MealPlannerItem.java, Ingredient.java...)
│           │   │   ├── network/          # Retrofit REST API services
│           │   │   │   ├── MealService.java
│           │   │   │   └── RetrofitClient.java
│           │   │   └── repositories/     # Data Repositories (Central Coordinator)
│           │   │       ├── MealRepository.java
│           │   │       └── UserRepository.java
│           │   │
│           │   └── ui/                   # Presentation Layer (MVP Architecture)
│           │       ├── auth/             # Login & Sign-Up screens
│           │       │   ├── login/ (LoginFragment, LoginPresenterImp, LoginView)
│           │       │   └── sign_up/ (SignUpFragment, SignUpPresenterImp, SignUpView)
│           │       ├── categories/       # Categories list view
│           │       │   ├── presenter/ (CategoriesPresenterImp)
│           │       │   └── view/ (CategoriesFragment, CategoriesAdapter)
│           │       ├── favorites/        # Saved favorite meals
│           │       │   ├── presenter/ (FavoritesPresenterImp)
│           │       │   └── view/ (FavoritesFragment, FavoritesAdapter)
│           │       ├── home/             # Main home dashboard
│           │       │   ├── presenter/ (HomePresenterImp)
│           │       │   └── view/ (HomeFragment)
│           │       ├── main/             # Single-activity host & bottom navigation
│           │       │   └── MainActivity.java
│           │       ├── meal_details/     # Recipe instructions & YouTube video tutorial
│           │       │   ├── presenter/ (MealDetailsPresenterImp)
│           │       │   └── view/ (MealDetailsFragment, IngredientsAdapter, InstructionsAdapter)
│           │       ├── meals/            # Filtered meals listing view
│           │       │   ├── presenter/ (MealsPresenterImp)
│           │       │   └── view/ (MealFragment, MealsAdapter)
│           │       ├── plans/            # Weekly meal calendar & planner
│           │       │   ├── presenter/ (PlannerPresenterImp)
│           │       │   └── view/ (PlannerFragment, PlannerAdapter, WeekCalendarAdapter)
│           │       ├── profile/          # User profile & theme/language settings
│           │       │   ├── presenter/ (ProfilePresenterImp)
│           │       │   └── view/ (ProfileFragment)
│           │       └── splash/           # Splash screen & Lottie intro
│           │           └── view/ (SplashActivity.java, SplashFragment.java)
│           │
│           └── res/                      # Drawables, layouts, navigation graphs, Lottie assets
│
└── README.md                             # Repository documentation
```

---

## 🔐 Data & Networking Flow

MealMate communicates with **TheMealDB REST API** via standard `Retrofit2`, `Gson`, and `RxJava3` observables:

```
┌─────────────────────────┐      API Request (REST)    ┌─────────────────────────┐
│     Search / Filter     │ ─────────────────────────▶ │     MealRepository      │
│   User Action (View)    │                            └────────────┬────────────┘
└─────────────────────────┘                                         │
                                                                    ▼
                                                       ┌─────────────────────────┐
                                                       │   TheMealDB REST API    │
                                                       │   (www.themealdb.com)   │
                                                       └────────────┬────────────┘
                                                                    │
                                                                    ▼
                                                       ┌─────────────────────────┐
                                                       │      MealResponse       │
                                                       │     (Retrofit DTO)      │
                                                       └────────────┬────────────┘
                                                                    │
                                                                    ▼
                                                       ┌─────────────────────────┐
                                                       │   Room DB Caching &     │
                                                       │   Firestore Cloud Sync  │
                                                       └────────────┬────────────┘
                                                                    │
                                                                    ▼
                                                       ┌─────────────────────────┐
                                                       │  RxJava Single/Flowable │
                                                       │  (Presenter ➔ View UI)  │
                                                       └─────────────────────────┘
```

---

## 📱 Screen-by-Screen Breakdown

### 1. Splash & Authentication
- Lottie-animated Splash Screen initialization.
- Authentication supporting Email & Password, Google Sign-In, and Facebook OAuth login.
- Guest Mode login option allowing immediate app exploration with appropriate restriction dialogs.

### 2. Home Dashboard
- Daily "Meal of the Day" recommendation card.
- Categories horizontal carousel for instant meal filtering.
- Quick navigation to filter meals by Cuisine Area or Main Ingredients.

### 3. Recipe Discovery & Search
- Real-time search bar to search recipes globally by title.
- Multicriteria filtering by Category, Cuisine Area (e.g., Italian, Egyptian, Japanese), or Main Ingredient.

### 4. Recipe Details & YouTube Tutorial
- Detailed dish layout featuring image thumbnail, area badge, and category tags.
- Ingredients list paired with precise measurement metrics.
- Step-by-step cooking instructions with clear formatting.
- Integrated **YouTube Player API** frame for interactive video cooking tutorials.
- Direct quick actions to save to Favorites or schedule into the Weekly Planner.

### 5. Weekly Meal Planner
- Weekly calendar view with single-tap date selection.
- Scheduled meal slots for Breakfast, Lunch, and Dinner.
- One-tap removal of planned meals and automated past plans cleanup.

### 6. Favorites & Offline Management
- Saved favorite recipes backed locally by **Room Database**.
- Cloud synchronization with **Firebase Firestore** whenever connected.
- Full offline availability for saved recipes.

### 7. Profile & Preferences
- Display current user name, email, and account status.
- **Theme Toggle**: Switch between Light and Dark interface modes.
- **Language Switcher**: Toggle between English and Arabic (with full RTL layout adaptation).
- Account security controls (update profile name, change password, or logout).

---

## 🧩 Tech Stack & Dependencies

### Frameworks & SDKs

| Framework | Version | Purpose |
| :--- | :--- | :--- |
| ![Android](https://img.shields.io/badge/Android-7.0%2B_(API_24%2B)-3DDC84?logo=android&logoColor=white) | `API 24+` | Target Android Platform (Compile SDK 36, Target SDK 36) |
| ![Java](https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white) | `Java 11` | Primary programming language |
| ![Material Design](https://img.shields.io/badge/UI-Material_Components-4285F4?logo=android&logoColor=white) | `Material 3` | Native XML Layouts & Material UI components |
| ![Room](https://img.shields.io/badge/Room-2.6.1-blue) | `2.6.1` | Local SQLite ORM database for favorite dishes & planned meals |
| ![Firebase](https://img.shields.io/badge/Firebase-Auth_%2B_Firestore-FFCA28?logo=firebase&logoColor=black) | `BoM` | Remote authentication & Firestore document synchronization |
| ![RxJava](https://img.shields.io/badge/RxJava-3.1.8-CC0000?logo=reactivex&logoColor=white) | `3.1.8` | Reactive programming framework for asynchronous data handling |

### Third-Party Libraries

| Library | Version | Purpose |
| :--- | :--- | :--- |
| **Retrofit 2** | `2.11.0` | Type-safe HTTP client for Android to consume TheMealDB REST APIs |
| **Gson Converter** | `2.11.0` | JSON response mapping and DTO serialization |
| **RxAndroid** | `3.0.2` | Android-specific main thread bindings for RxJava3 |
| **Glide** | `4.16.0` | Image loading and caching library for meal thumbnails |
| **Lottie** | `6.4.0` | Vector animation engine for loading & splash screens |
| **Facebook Login SDK** | `17.0.0` | OAuth authentication integration via Facebook |
| **Google Play Services Auth** | `21.2.0` | OAuth authentication integration via Google |

---

## 🛠️ Architecture & Core Components

| Component | Class | Purpose |
| :--- | :--- | :--- |
| **Main Activity Host** | `MainActivity` | Single activity managing fragment navigation & theme configurations |
| **Presenters** | `HomePresenterImp`, `MealDetailsPresenterImp`, `PlannerPresenterImp`, `FavoritesPresenterImp`, `ProfilePresenterImp` | MVP Presenters managing UI logic and RxJava subscriptions |
| **Central Repository** | `MealRepository` | Mediates between local Room DB, SharedPreferences, and remote REST APIs |
| **User Repository** | `UserRepository` | Coordinates Firebase Auth, Google/Facebook sign-in, and Firestore sync |
| **Local Database** | `MealDatabase` | Room database provider exposing `MealDAO` for favorites and plans |
| **Network Client** | `RetrofitClient` & `MealService` | REST client interface consuming TheMealDB API endpoints |
| **Local Cache Manager** | `SharedPreferencesManager` | Manages JSON caching, language preferences, and user state |

---

## 🌍 Localization & Accessibility

MealMate provides native dual-language support:

- 🇺🇸 **English**
- 🇸🇦 **Arabic** (`العربية`)

Includes dynamic layout adaptation supporting **RTL (Right-to-Left)** layout directions when Arabic language is selected using Android layout mirroring and localized string resources.

---

## 🎨 Design System

MealMate features a custom **Material Design System**:

- **Color Palette**: Vibrant food accents, crisp card boundaries, and dark mode themes (`values-night/colors.xml`).
- **Lottie Animations**: Smooth vector animations (`splash_animation.json`, `food_loading_animation.json`).
- **Typography & Fonts**: Custom typography utilizing `fredoka_bold.ttf` and `fredoka_light.ttf`.

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** (Iguana / 2023.2.1 or newer)
- **JDK 11** or newer
- **Android Device or Emulator** running API Level 24 (Android 7.0) or higher
- **Firebase Project** configured with Authentication & Cloud Firestore

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Thaowpsta/MealMate.git
   cd MealMate-App
   ```

2. **Configure Firebase & OAuth**
   - Go to the [Firebase Console](https://console.firebase.google.com/) and create a project.
   - Add an Android app with package name: `com.example.mealmate`.
   - Download `google-services.json` and place it in the `app/` directory.
   - Enable **Email/Password**, **Google**, **Facebook**, and **Anonymous** sign-in providers in Firebase Auth.
   - Create a Firestore Database with appropriate user read/write security rules.

3. **Open in Android Studio**
   Open Android Studio and choose **Open an Existing Project**, then select the `MealMate-App` directory.

4. **Sync & Build**
   Sync project with Gradle files (`File > Sync Project with Gradle Files`) and press `Shift + F10` (or click **Run**) to build and launch MealMate.

---

## 📐 Development Guidelines

### Branch Naming Convention
```
<type>/<description>       e.g. feature/meal-planner
<type>/<ticket>-<desc>     e.g. feature/MEAL-101-firestore-sync
```
Types: `feature/` · `bugfix/` · `hotfix/` · `refactor/` · `docs/` · `test/` · `chore/`

### Coding Standards
- ✅ Adhere to Clean MVP boundaries — Views must only speak to Presenters via Interfaces
- ✅ Use RxJava3 Schedulers (`Schedulers.io()` and `AndroidSchedulers.mainThread()`) for reactive execution
- ✅ Use `MealRepository` as the single source of truth for recipes and meal plans
- ✅ Ensure all user-visible strings use XML string resources (`R.string.id`) for full dual-language RTL localization support

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project was developed as part of the **ITI (Information Technology Institute)** program.

---

<p align="center">
  <b>Built with ❤️ using Java, RxJava3, Room, and Firebase</b>
</p>
