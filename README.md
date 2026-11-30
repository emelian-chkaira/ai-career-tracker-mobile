<h1 align="center"><img src="docs/media/title.svg" width="100%" alt="AI Career Tracker: jobs and internships, with IND recognised sponsor badges for the Netherlands, straight from the source, from employers' own career pages and optional LinkedIn, Indeed, Glassdoor and Bayt searches"></h1>

<p align="center">
  <a href="https://github.com/emelian-chkaira/ai-career-tracker-mobile/actions/workflows/ci.yml"><img src="https://github.com/emelian-chkaira/ai-career-tracker-mobile/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter_3.47-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart_3-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/flutter__bloc-Cubit-1f7a6d" alt="Cubit">
  <img src="https://img.shields.io/badge/Dio-5-3b82f6" alt="Dio">
  <img src="https://img.shields.io/badge/get__it-DI-0175C2" alt="get_it">
  <img src="https://img.shields.io/badge/secure__storage-Keychain_%C2%B7_Keystore-7c3aed" alt="Secure storage">
  <img src="https://img.shields.io/badge/fl__chart-charts-16a34a" alt="fl_chart">
  <img src="https://img.shields.io/badge/talker-logging-6b7280" alt="talker">
</p>

The Flutter app of **AI Career Tracker**: job and internship search, market charts, an application pipeline, a Gmail-based inbox and CV tools. It is a feature-first app with Cubit state management, a single Dio client with token rotation, and no code generation.

It talks to the AI Career Tracker REST API over HTTPS. The server lives in its [own repository](https://github.com/emelian-chkaira/ai-career-tracker); this README covers only the app. There is also a [web demo](https://ai-career-tracker-gmwn.onrender.com) and my [portfolio](https://emelianchkaira.netlify.app).

<details>
<summary><strong>📋 Table of Contents</strong></summary>

1. [Features Overview](#1-features-overview)
2. [Installation & Setup](#2-installation--setup)
3. [Architecture](#3-architecture)
4. [Core Features](#4-core-features)
   - [4.1. State Management](#41-state-management)
   - [4.2. Session and Authentication](#42-session-and-authentication)
   - [4.3. API Client and Interceptors](#43-api-client-and-interceptors)
   - [4.4. Error Handling and the Executer Pattern](#44-error-handling-and-the-executer-pattern)
   - [4.5. Dependency Injection](#45-dependency-injection)
   - [4.6. Navigation and App Shell](#46-navigation-and-app-shell)
   - [4.7. Storage, Theme and Shared Widgets](#47-storage-theme-and-shared-widgets)
   - [4.8. Long-Running and File Flows](#48-long-running-and-file-flows)
   - [4.9. Logging](#49-logging)
5. [Development Tools](#5-development-tools)
6. [Best Practices](#6-best-practices)
7. [Known Limits](#7-known-limits)
8. [Contributing](#8-contributing)

</details>

---

## 1. Features Overview

<table>
<tr>
<td align="center" width="25%"><img src="docs/screenshots/jobs-light.png" alt="Jobs, light"><br><sub><b>Jobs</b></sub></td>
<td align="center" width="25%"><img src="docs/screenshots/jobs-dark.png" alt="Jobs, dark"><br><sub><b>Dark mode</b></sub></td>
<td align="center" width="25%"><img src="docs/screenshots/internships.png" alt="Internships"><br><sub><b>Internships</b></sub></td>
<td align="center" width="25%"><img src="docs/screenshots/market.png" alt="Market"><br><sub><b>Market</b></sub></td>
</tr>
</table>

### 📱 App Features

| Feature | Folder | What it does | Account needed |
|---|---|---|---|
| **Jobs / Internships** | `jobs` | Search (hybrid, keyword or semantic), filters, infinite scroll, job detail | Only to track a job |
| **Companies** | `companies` | Searchable, paginated list of hiring companies | No |
| **Market** | `dashboard` | KPI tiles and charts with `fl_chart` | No |
| **Pipeline** | `pipeline` | Tracked jobs, change stage, swipe to remove | Yes |
| **Inbox** | `inbox` | Connect Gmail, sync, accept or dismiss found events | Yes |
| **Alerts** | `alerts` | Saved searches, alert frequency, notifications | Yes |
| **CV tools** | `cv` | Import, tailor to a job, cover letter, LaTeX and PDF | No |
| **Account** | `auth`, `profile` | Sign in and up, Google, password reset, e-mail check, profile | |

### 🛠 Technical Features

- **Cubit** state management with one shared `FeatureState` shape
- **Dio** client with bearer token, single-flight refresh and error mapping interceptors
- **Executer** wrapper, so cubits only ever see one exception type
- **get_it** dependency injection
- **Keychain / Keystore** token storage
- **Light, dark and system** themes, remembered on the device
- **Build-time configuration** with `--dart-define`

---

## 2. Installation & Setup

You need Flutter (checked with **3.47.2**, Dart 3.13) and a running AI Career Tracker API.

### Step 1: Clone the repository
```bash
git clone https://github.com/emelian-chkaira/ai-career-tracker-mobile.git
cd ai-career-tracker-mobile
```

### Step 2: Install dependencies
```bash
flutter pub get
```

No code generation step: models and DI are written by hand.

### Step 3: Start an API
```bash
git clone https://github.com/emelian-chkaira/ai-career-tracker.git
cd ai-career-tracker && ./setup.sh
```

This serves the API on `http://localhost:8787`.

### Step 4: Run the app
```bash
flutter run --dart-define=API_URL=http://localhost:8787
```

| Target | `API_URL` |
|---|---|
| iOS Simulator | `http://localhost:8787` (the default) |
| Android emulator | `http://10.0.2.2:8787` |
| Real phone | your computer's LAN IP, or a deployed `https://…` URL |

### Build-time configuration

Read in [`lib/core/config/app_config.dart`](lib/core/config/app_config.dart). There is no `.env` file.

| Define | Default | Purpose |
|---|---|---|
| `API_URL` | `http://localhost:8787` | Server base URL; `/api/v1` is added by the app |
| `GOOGLE_IOS_CLIENT_ID` | empty | iOS OAuth client ID for Google sign-in |
| `API_LOGS` | `true` | Log failed requests |

<details>
<summary><strong>🔑 Sign in with Google (optional)</strong></summary>

The button appears only when the server reports a Google web client ID (`GET /auth/config`).

1. Set up Firebase and the OAuth clients as described in [`docs/FIREBASE.md`](https://github.com/emelian-chkaira/ai-career-tracker/blob/main/docs/FIREBASE.md) in the server repository.
2. iOS: add the reversed client ID as a URL scheme in `ios/Runner/Info.plist` and build with `--dart-define=GOOGLE_IOS_CLIENT_ID=<iOS client ID>`.
3. Android: create an Android OAuth client with package `nl.careertracker.career_tracker` and your signing key's SHA-1.

</details>

---

## 2.1. Bootstrapping

Start-up is short enough to live in [`lib/main.dart`](lib/main.dart):

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  Dependencies.register();              // 1. get_it registrations
  await ThemeController.instance.load(); // 2. saved theme, so the first frame is right
  runApp(const MyApp());                // 3. MyApp starts AppWrapperCubit.appStarted()
}
```

`AppWrapper` shows a spinner while the session is restored, then the tabbed home as a guest or a signed-in user.

---

## 3. Architecture

Feature-first folders, with the same layers inside each feature. Dependencies point one way: view → cubit → repo → API client.

```mermaid
flowchart TB
    subgraph feature["One feature"]
        V["View<br/>widgets"] -->|calls methods| C["Cubit"]
        C -->|emits state| V
        C --> R["Repo"]
        R --> M["Models<br/>fromJson"]
    end
    subgraph core["core/"]
        E["Executer"] --> A["ApiClient (Dio)"]
        A --> I["Interceptors<br/>request · refresh · error"]
        S["SecureStorage"]
    end
    R --> E
    I --> S
    C -.session.-> S
    I --> API(["REST API"])
```

| Layer | Responsibility | Rule |
|---|---|---|
| **View** | Draws state, forwards user actions | No Dio, no JSON parsing; it goes through a cubit (one exception: *Resend email* calls the auth repo) |
| **Cubit** | Holds screen state, decides what happens | Server failures arrive as `CustomDioException` |
| **Repo** | One method per server call | Wrapped in `Executer`, returns models or plain values |
| **Core** | HTTP, errors, storage, routing, theme | Knows nothing about screens, except the router and DI registration |

<details>
<summary><strong>🏗 Project Structure</strong></summary>

```
lib/
├── app/
│   ├── features/
│   │   ├── auth/
│   │   │   ├── app_wrapper_cubit/   # who is signed in (one for the whole app)
│   │   │   ├── cubit/               # sign-in forms, password and e-mail flows
│   │   │   ├── models/
│   │   │   ├── repo/
│   │   │   └── view/
│   │   ├── jobs/                    # cubit · models · repo · view
│   │   ├── companies/               # cubit · repo · view (uses the jobs models)
│   │   ├── dashboard/               # cubit · models · repo · view
│   │   ├── pipeline/                # cubit · repo · view
│   │   ├── inbox/                   # cubit · models · repo · view
│   │   ├── alerts/                  # cubit · models · repo · view
│   │   ├── cv/                      # cubit · repo · view
│   │   ├── profile/                 # cubit · view (uses the auth repo)
│   │   └── my/                      # view: Pipeline and Inbox tabs
│   └── global/widgets/              # StatusView, TryAgain, Loading, EmptyView, SignInPrompt, Pill, Section
├── core/
│   ├── api/
│   │   ├── api_client.dart
│   │   ├── endpoints.dart
│   │   ├── errors/                  # CustomDioException, Executer
│   │   └── interceptors/            # request, refresh, error
│   ├── base_states/                 # Status, FeatureState, PaginatedState
│   ├── config/                      # --dart-define values
│   ├── database/secure/             # SecureStorage
│   ├── logging/                     # Talker instance
│   ├── routes/                      # AppRouter
│   ├── styles/                      # theme and ThemeController
│   └── utils/                       # get_it registration, formatting
├── app_wrapper.dart                 # splash, bottom navigation, lazy tabs
└── main.dart
```

</details>

---

## 4. Core Features

### 4.1. State Management

Every screen state extends one base class in [`base_states.dart`](lib/core/base_states/base_states.dart):

```dart
enum Status { initial, loading, loaded, failed }

abstract class FeatureState extends Equatable {
  final Status status;
  final CustomDioException? error;
}
```

`PaginatedState<T>` adds `items`, `total` and `hasReachedMax`. `StatusView` turns any of them into a spinner, a *Try again* panel or the content.

<details>
<summary><strong>🔧 A basic cubit</strong></summary>

```dart
class DashboardCubit extends Cubit<DashboardState> {
  DashboardCubit({required this.repo}) : super(const DashboardState());
  final DashboardRepo repo;

  Future<void> load({int? days}) async {
    final d = days ?? state.days;
    emit(DashboardState(status: Status.loading, days: d, data: state.data));
    try {
      emit(DashboardState(status: Status.loaded, days: d, data: await repo.overview(days: d)));
    } on CustomDioException catch (e) {
      emit(DashboardState(status: Status.failed, error: e, days: d));
    }
  }
}
```

</details>

<details>
<summary><strong>📊 Patterns used in the lists</strong></summary>

**Stale responses are dropped.** `JobsCubit` and `CompaniesCubit` number each new search, so a slow old answer cannot replace a newer one:

```dart
final t = ++_token;
final r = await repo.search(f);
if (t != _token) return;
```

**Infinite scroll.** The list asks for the next page near the bottom. A failed page keeps what is already shown, and scrolling again retries.

**Independent search state.** Jobs and Internships each get their own `JobsCubit`, created with a different `JobFilters`.

**One filter object.** `JobFilters` builds the search query and is also what a saved search stores.

**Optimistic update.** Accepting or dismissing an inbox event removes the card at once and reloads if the server refuses.

</details>

### 4.2. Session and Authentication

`AppWrapperCubit` is the single source of truth for who is signed in: `unknown`, `guest` or `authenticated`.

```mermaid
stateDiagram-v2
    [*] --> unknown
    unknown --> guest: no stored session, or /auth/me fails
    unknown --> authenticated: /auth/me succeeds
    guest --> authenticated: sign in, register, Google
    authenticated --> guest: sign out, or refresh fails
```

- **Guests can browse.** Screens that need an account show `SignInPrompt` instead.
- **Offline start keeps the tokens.** If the server cannot be reached, the app opens as a guest and tries again at the next start.
- **Google:** the native account picker returns an ID token, which the app posts to `/auth/google`.
- **Password reset and e-mail check:** the e-mail links open the web app, so on mobile you paste the link or its code.

### 4.3. API Client and Interceptors

`ApiClient` is a singleton around Dio (20 s connect timeout, 60 s receive timeout). Paths are listed in `endpoints.dart` (the inbox repo still writes its `/mail` paths inline), and a call can opt out of the token with `withToken: false`.

| Interceptor | Job |
|---|---|
| `RequestInterceptor` | Adds `Authorization: Bearer …` |
| `RefreshInterceptor` | On 401, rotates the refresh token and replays the request once |
| `ErrorInterceptor` | Converts any `DioException` into `CustomDioException` |

Several requests can hit 401 at the same moment. They share one refresh call, so the rotating token is used only once:

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant F as RefreshInterceptor
    participant S as Server
    A->>S: GET (expired token)
    B->>S: GET (expired token)
    S-->>A: 401
    S-->>B: 401
    A->>F: onError
    B->>F: onError
    F->>S: POST /auth/refresh (once)
    S-->>F: new access and refresh tokens
    F->>S: replay A and B
```

```dart
final ok = await (_inFlight ??= _refresh().whenComplete(() => _inFlight = null));
```

If the refresh fails, the tokens are cleared and `onSessionExpired` returns the app to guest mode.

### 4.4. Error Handling and the Executer Pattern

Repos wrap every call, so a cubit has exactly one thing to catch:

```dart
Future<JobModel> detail(int id) => Executer.execute(
    () async => JobModel.fromJson(await _api.request(Endpoints.job(id))),
    name: 'jobDetail');
```

`Executer` passes `CustomDioException` through, converts other Dio errors, and turns anything unexpected (a parsing bug, for example) into `ErrorType.unknown` after logging the stack trace.

<details>
<summary><strong>🧯 Status to error type</strong></summary>

| Cause | `ErrorType` |
|---|---|
| Timeout or no connection | `noInternet` |
| 400 | `badRequest` |
| 401 | `unauthorized` |
| 403 | `forbidden` |
| 404 | `notFound` |
| 409 | `conflict` |
| 422 | `validation` |
| 429 | `tooManyRequests` |
| 500 and above | `server` |
| Anything else | `unknown` |

The message shown to the user is the server's `detail` when there is one, otherwise a short default.

</details>

### 4.5. Dependency Injection

All registrations are in [`dependencies.dart`](lib/core/utils/dependencies.dart):

| What | Registration | Why |
|---|---|---|
| `SecureStorage`, repos | lazy singleton | Stateless services |
| `AppWrapperCubit` | lazy singleton | One session for the app |
| Other cubits | factory | Fresh state for each screen |
| `JobsCubit` | factory with parameter | Takes its starting filters |

```dart
BlocProvider(create: (_) => getIt<JobsCubit>(param1: const JobFilters(kind: 'internship')), ...)
```

`ApiClient` is a Dart factory singleton and is not registered in get_it.

### 4.6. Navigation and App Shell

- Four tabs: **Jobs**, **Market**, **My search**, **Me**.
- A tab is built the first time you open it and then kept alive in an `IndexedStack`.
- `HomeShell` is keyed by the user ID, so signing in or out rebuilds every tab with clean state.
- Named routes live in `AppRouter`, which also creates each screen's cubit:

```dart
Navigator.of(context).pushNamed(AppRouter.jobDetail, arguments: job.id);
```

Routes: `/login`, `/register`, `/forgot`, `/reset`, `/verify`, `/job`, `/cv`, `/pipeline`, `/companies`. Alerts is opened from the bell with a direct `MaterialPageRoute`.

### 4.7. Storage, Theme and Shared Widgets

- **Tokens** are kept with `flutter_secure_storage` (iOS Keychain, Android Keystore). The app has no local database and no offline cache.
- **Theme:** `ThemeController` is a `ValueNotifier<ThemeMode>` that cycles system → light → dark and saves the choice.
- **Look:** Material 3 with a flat warm palette, a teal accent, serif headings and thin borders, defined in `style.dart`.
- **Shared widgets:** loading, empty, retry and sign-in states are written once in `app/global/widgets`.

### 4.8. Long-Running and File Flows

<details>
<summary><strong>📬 Gmail connect and sync</strong></summary>

1. The app asks the server for a Google consent URL and opens it in the external browser (`url_launcher`). The app never sees a Google password.
2. After allowing access, you return and pull to refresh.
3. **Sync now** starts a server task. `InboxCubit` polls it every 2 seconds and shows its progress until it is `done` or `failed`.

</details>

<details>
<summary><strong>📄 CV tools</strong></summary>

1. `file_picker` reads a PDF, DOCX, TXT, TEX or MD file, and the bytes are uploaded as a stream.
2. The extracted CV lives only in `CvCubit`; it is not saved on the device.
3. From a job, the app can tailor the CV, draft a cover letter or ask for an AI rewrite, which needs consent. Suggested changes are shown before you apply them.
4. The PDF returns as base64, is written to a temporary folder (`path_provider`) and shared with `share_plus`. A public LaTeX service is used only after you tick the consent box.

</details>

### 4.9. Logging

One `Talker` instance in `core/logging`. `Executer` logs failed and unexpected operations, and `ApiClient` logs method, path and status for failed requests.

---

## 5. Development Tools

```bash
flutter analyze
```

```bash
flutter test
```

```bash
flutter build apk --dart-define=API_URL=https://your-api.example.com
```

```bash
flutter build ios --dart-define=API_URL=https://your-api.example.com
```

- **Lints:** `flutter_lints` (`analysis_options.yaml`).
- **Tests:** [`test/job_model_test.dart`](test/job_model_test.dart) covers the filter-to-query mapping and the job and search-result parsing.
- **CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `flutter pub get` and `flutter analyze` on every push and pull request, with Flutter pinned to 3.47.2.
- **Platforms:** iOS 15.0 or newer, and Android with Flutter's default minimum SDK.

---

## 6. Best Practices

<details>
<summary><strong>➕ Adding a feature</strong></summary>

1. Create `lib/app/features/<name>/` with `models`, `repo`, `cubit` and `view`.
2. Add the paths to `endpoints.dart`.
3. Write the repo methods, each wrapped in `Executer.execute`.
4. Make the state extend `FeatureState` (or use `PaginatedState<T>`) and list new fields in `props`.
5. Register the repo and cubit in `dependencies.dart`.
6. Render with `StatusView`, and add a route in `AppRouter` if it is a full screen.

</details>

- **State:** emit new immutable states; catch `CustomDioException`, not `Exception`.
- **Errors:** screens that load data show a *Try again* action, usually through `StatusView`.
- **Security:** tokens only in secure storage, and nothing secret in the source or in `--dart-define` values, which can be read from a built app.
- **Code organisation:** a feature may use another feature's models or repo; shared UI goes to `app/global`.

---

## 7. Known Limits

- **Verified on the iOS Simulator only.** Android builds, Google sign-in against a live client, and CV import and export on a physical device are not verified.
- **Plain HTTP is allowed** on Android and iOS to make local development easy. Restrict this before a store release.
- **Android release builds use the debug signing key.** Add your own signing config before publishing.
- **Tests are small:** model and filter unit tests only, with no cubit or widget tests, and CI does not run them yet.
- **No offline mode and no push notifications.** Alerts are read inside the app.
- **Choosing the AI model** that reads your mail is done in the web app.

---

## 8. Contributing

- Follow the layer rules in [Architecture](#3-architecture).
- Keep `flutter analyze` and `flutter test` clean before opening a pull request.
- One change per pull request, with a short note on how you checked it.

---

<p align="center"><sub>👤 Built by Emelian Chkaira: <a href="https://emelianchkaira.netlify.app">portfolio website</a></sub></p>
