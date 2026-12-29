<div align="center">

# AURA

White-label e-commerce mobile application built with Flutter, Clean Architecture, and Cubit.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Laravel API](https://img.shields.io/badge/Laravel%20API-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-0B3B2C?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-006C49?style=for-the-badge)

</div>

---

## Overview

Aura is a white-label e-commerce product engineered to be rebranded and delivered to new clients quickly. Brand colors, typography, spacing tokens, and API configuration are isolated from business logic so teams can deploy tailored client storefronts without rewriting core commerce flows.

The Aura ecosystem consists of three connected components:

| Component | Description | Role |
| :--- | :--- | :--- |
| **Customer App** *(this repository)* | Flutter mobile application targeting Android and iOS | Storefront browsing, wishlist, bag, checkout, order tracking, and account management |
| **Admin Dashboard** *(companion project)* | Web-based store management interface | Sales overview, order fulfillment, catalog/banner control, and customer management |
| **Backend** *(Laravel REST API)* | Centralized RESTful API (`/api/v1/`) | Authentication, catalog, cart, vouchers, orders, reviews, and data synchronization |

Because both the customer app and the admin dashboard consume the same Laravel REST API, any order placed in the mobile app appears in the admin dashboard immediately.

---

## Screenshots

### Customer App

| Home | Wishlist | Bag |
| :---: | :---: | :---: |
| <img src="docs/screenshots/home.png" alt="Home Screen" width="220" /> | <img src="docs/screenshots/wishlist.png" alt="Wishlist Screen" width="220" /> | <img src="docs/screenshots/bag.png" alt="Bag Screen" width="220" /> |

| Order Tracking | Orders | Sign In |
| :---: | :---: | :---: |
| <img src="docs/screenshots/tracking.png" alt="Order Tracking Screen" width="220" /> | <img src="docs/screenshots/orders.png" alt="Orders List Screen" width="220" /> | <img src="docs/screenshots/login.png" alt="Sign In Screen" width="220" /> |

### Admin Dashboard (Companion Project)

<div align="center">
  <img src="docs/screenshots/dashboard.png" alt="Aura Admin Dashboard Overview" width="760" />
</div>

---

## Demo

<div align="center">

### Experience AURA in Action

<a href="https://drive.google.com/file/d/10r-dXmvVjzlq58OGqkR5mV3Xx920tHkX/view?usp=sharing">
  <img src="docs/screenshots/home.png" alt="AURA App Demo" width="800" />
</a>

**▶ Watch the Full Application Demo**

</div>

---

## Features

### Customer App (This Repository)

- **Authentication and Profile Management**: Sign in, account registration with country dial-code selection (`country_code_picker`), forgot password and OTP reset flow, automatic `401` token refresh with concurrent request queuing (`ApiInterceptor`), profile editing, avatar upload and removal (`image_picker`), phone OTP verification, password change, saved delivery addresses, account deletion, and client-side form validation (`AuthValidationHelper`, `ProfileValidators`).
- **Categories and Search**: Browse store categories and sub-departments with quick filter pills, live category search (`CategoryCubit.searchCategories`), category detail product grids, and API-level product query filtering (`search`, `category_id`, price range, stock status, and sorting).
- **Wishlist with Move-to-Bag**: Save and remove favorite products, filter saved items by category, sort by price, review total wishlist value, move a single item directly into the bag, or batch-move all available items to the bag in one tap.
- **Bag, Coupons, and Cash-on-Delivery Checkout**: Adjust item quantities, remove or clear items, track free-shipping thresholds fetched from store settings, validate and apply percentage coupon/voucher codes (`POST coupons/validate`), choose or save shipping addresses, add delivery notes, and place Cash on Delivery (`cod`) orders (`POST orders`).
- **Order History, Tracking Milestones, and Invoice**: View orders filtered by status (`All`, `Pending`, `In Transit`, `Delivered`), cancel eligible orders, view in-app order confirmation receipts, follow five status-driven transit milestones (`TrackingMilestonesStepper`), and trigger order invoice retrieval via the backend endpoint (`GET orders/{id}/invoice`).
- **Product Details and Reviews**: Inspect product media, descriptions, variants, and quantity controls, browse customer reviews filtered by star rating (`All`, 5 Stars, 4 Stars) with consensus summaries, and submit new ratings and written reviews.
- **Offline-First Data and Image Caching**: Local JSON persistence via `SharedPreferences` (`CacheHelper`) across feature repositories with automatic fallback to cached data when offline or when remote requests fail, combined with persistent disk image caching via `AuraImageCacheManager` (`flutter_cache_manager`, 30-day retention, up to 500 cached objects, and host-agnostic path keys) and `AppCachedImage`.
- **Animated Splash and Light Mode**: Multi-controller animated splash screen (`SplashView`) featuring fade/scale logo transitions, golden shimmer sweep, particle canvas animation, and token-aware routing into a unified Material 3 light theme (`AppTheme.lightTheme`).
- **Shimmer Loading Skeletons**: Dedicated skeleton loaders (`shimmer`) for home, categories, product details, product reviews, wishlist, bag, orders, order tracking, profile, and network image placeholders.

### Admin Dashboard (Companion Project)

- **Store Overview**: Key metrics for total revenue, order count, product count, user count, latest orders, and best-selling products.
- **Real-Time Order Management**: View incoming customer orders immediately after checkout and manage order fulfillment statuses.
- **Catalog and Content Management**: Create, update, and manage products, categories, and promotional banners.
- **User Access Control**: Manage registered customer accounts with activate and block controls.

---

## Architecture

Aura follows **Clean Architecture** combined with **Cubit** (`flutter_bloc`) for predictable unidirectional state management, **GetIt** (`lib/core/di/injection_container.dart`) for dependency injection, and **dartz** (`Either<Failure, T>`) for explicit error handling without uncaught exceptions leaking into the UI.

```mermaid
flowchart LR
    P["Presentation (Views, Widgets, Cubits)"] --> D["Domain (Entities, UseCases, Repository Contracts)"]
    D --> DA["Data (Repository Implementations, Models)"]
    DA --> R["Remote Data Source (DioConsumer, Laravel REST API)"]
    DA --> L["Local Data Source (CacheHelper, SharedPreferences, Image Cache)"]
```

### Why This Architecture Fits a White-Label Product

- **Centralized Theme Tokens**: All brand colors, typography styles, spacing scales, and app constants live in `lib/core/theme/` (`app_colors.dart`, `app_typography.dart`, `app_theme.dart`) and `lib/core/utils/app_constants.dart`. Rebranding for a new client requires updating tokens and assets rather than editing feature screens.
- **Isolated Data Layer**: Networking (`DioConsumer`, `ApiInterceptor`, `EndPoint`), connectivity checks (`NetworkInfoImpl`), and offline caching (`CacheHelper`, `AuraImageCacheManager`) are decoupled behind abstract repository interfaces. Connecting to a new client's backend or adjusting payload mapping does not impact domain use cases or presentation widgets.
- **Independent Feature Modules**: Each commerce vertical (`auth`, `home`, `category`, `product`, `wishlist`, `cart`, `checkout`, `orders`, `profile`, `splash`) is self-contained under `lib/features/`, allowing teams to customize, extend, or toggle individual modules per client engagement.

---

## Project Structure

```text
lib/
├── main.dart
├── aura_app.dart
├── core/
│   ├── databases/
│   │   └── cache/              # SharedPreferences wrapper (CacheHelper)
│   ├── di/                     # GetIt service locator (injection_container.dart)
│   ├── errors/                 # Failure types, exceptions, and API error models
│   ├── network/
│   │   ├── api/                # ApiConsumer, DioConsumer, ApiInterceptor, EndPoint
│   │   └── connection/         # NetworkInfo connectivity and local host checks
│   ├── routing/                # AppRouter, named Routes, MainTabController
│   ├── theme/                  # AppColors, AppTypography, AppSpacing, AppTheme
│   ├── usecase/                # Base UseCase and UseCaseNoParams contracts
│   ├── utils/
│   │   └── functions/          # SnackBar helpers, multipart image upload utility
│   └── widgets/
│       └── shimmer/            # Shared shimmer primitives and feature skeletons
└── features/
    ├── auth/                   # data/, domain/, presentation/
    ├── cart/                   # data/, domain/, presentation/
    ├── category/               # data/, domain/, presentation/
    ├── checkout/               # data/, domain/, presentation/
    ├── home/                   # data/, domain/, presentation/
    ├── orders/                 # data/, domain/, presentation/
    ├── product/                # data/, domain/, presentation/
    ├── profile/                # data/, domain/, presentation/
    ├── splash/                 # presentation/
    └── wishlist/               # data/, domain/, presentation/
```

---

## Tech Stack

| Category | Package / Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Flutter / Dart SDK | `>=3.0.0 <4.0.0` | Cross-platform Android and iOS application |
| **State Management** | `flutter_bloc` | `^8.1.3` | Cubit-based state management across features |
| **Dependency Injection** | `get_it` | `^7.6.0` | Service locator for repositories, use cases, and cubits |
| **Functional Programming** | `dartz` | `^0.10.1` | `Either<Failure, T>` error and result handling |
| **Value Equality** | `equatable` | `^2.0.5` | Immutable state, entity, and failure comparison |
| **Networking** | `dio` | `^5.4.0` | HTTP client, interceptors, token refresh, and failover |
| **Multipart Uploads** | `http_parser` | `any` | MIME `MediaType` headers for avatar file uploads |
| **Connectivity** | `internet_connection_checker` | `^3.0.1` | Network reachability checks alongside socket probes |
| **Local Storage** | `shared_preferences` | `^2.5.5` | Auth token storage and offline JSON response caching |
| **Image Caching** | `cached_network_image`, `flutter_cache_manager` | `^4.0.3`, `^3.4.1` | Persistent 30-day disk image caching with host-agnostic keys |
| **UI & Typography** | `google_fonts`, `cupertino_icons` | `^6.1.0`, `^1.0.8` | `Inter` and `Cormorant Garamond` typography and icons |
| **UI Components** | `carousel_slider`, `shimmer`, `country_code_picker` | `^5.1.2`, `^4.0.0`, `^3.4.1` | Hero banners, skeleton loaders, and dial-code selection |
| **Media Picking** | `image_picker` | `^1.1.2` | Camera and gallery image selection for user avatars |
| **Tooling & Linting** | `flutter_lints`, `flutter_launcher_icons` | `^6.0.0`, `^0.14.4` | Static analysis rules and adaptive launcher icon generation |

---

## Getting Started

### Prerequisites

- Flutter SDK (with Dart SDK `>=3.0.0 <4.0.0`)
- Android Studio / Android SDK (for Android builds) or Xcode (for iOS builds on macOS)
- Running instance of the Aura Laravel REST API backend

### 1. Clone the Repository

```bash
git clone https://github.com/M-I-Fekry/aura_commerce.git
cd aura_commerce
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure the API Base URL

Open [`lib/core/network/api/end_points.dart`](lib/core/network/api/end_points.dart) and update `serverUrl` (and `fallbackLanBaseUrl` if testing over a local network):

```dart
class EndPoint {
  static const String serverUrl = "http://127.0.0.1:8000";
  static const String baseUrl = "$serverUrl/api/v1/";
  static const String fallbackLanBaseUrl = "http://192.168.1.4:8000/api/v1/";
}
```

When running the Laravel backend locally on port `8000` with an Android emulator or USB-connected Android device, forward the port with ADB:

```bash
adb reverse tcp:8000 tcp:8000
```

If `127.0.0.1` times out or is unreachable, `ApiInterceptor` (`lib/core/network/api/api_interceptors.dart`) automatically fails over to `EndPoint.fallbackLanBaseUrl`.

### 4. Run the App

```bash
flutter run
```

### 5. Release Builds

Android APK:

```bash
flutter build apk --release
```

Android App Bundle (Google Play):

```bash
flutter build appbundle --release
```

iOS (requires macOS and Xcode signing configuration):

```bash
flutter build ios --release
```

---

## Roadmap

### Completed

- [x] Authentication and profile management with validation
- [x] Product catalog, categories, and product details
- [x] Wishlist with single and batch move-to-bag
- [x] Bag management and coupon discounts
- [x] Order tracking with milestones and invoice
- [x] Product reviews and ratings
- [x] Offline-first data and image caching
- [x] Real-time sync with the admin dashboard

### Planned

- [ ] Real payment gateway integration (Paymob or Kashier)
- [ ] Push notifications
- [ ] Production hosting for backend and admin dashboard
- [ ] Unified Arabic and English localization

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome. Fork the repository, create a feature branch from `main`, follow the existing Clean Architecture folder conventions and `flutter_lints` rules, and open a pull request with a clear summary of your changes.

---

## Author

Built and maintained by [M-I-Fekry](https://github.com/M-I-Fekry).
