# Full-screen Android Auto port — source review

## Current architecture

- `AndroidManifest.xml` declares `com.aatorque.stats.CarService` with the legacy Google Auto projection categories.
- `CarService.java` extends `com.google.android.apps.auto.sdk.CarActivityService` and returns `MainCarActivity`.
- `MainCarActivity` owns the legacy `CarActivity`, creates the dashboard Fragment, and attaches it to `fragment_container`.
- `DashboardFragment` owns the dashboard view lifecycle and Torque refresh lifecycle.

## Why the proposed change is not a manifest-only modification

The requested `androidx.car.app.category.NAVIGATION`, `NavigationTemplate`, `AppManager.setSurfaceCallback()` and `SurfaceContainer` APIs belong to the Android for Cars App Library. This project currently uses `com.google.android.apps.auto.sdk.CarActivityService`; adding AndroidX permissions and a category alone will not expose the existing Activity/Fragment on the navigation surface.

A complete implementation requires a new AndroidX `CarAppService` / `Session` / `Screen` entry point plus a lifecycle-safe renderer bridge. The present dashboard is made of Fragments (`DashboardFragment`, `TorqueGauge`, `TorqueDisplay`, and `TorqueChart`) that depend on a Fragment host, parent ViewModels, view lifecycle owners, and data binding. A `Presentation` is not itself a `FragmentActivity`, so putting the existing Fragment container directly into it is not a valid drop-in operation. A placeholder surface would compile without actually rendering the AA Torque dashboard; this review deliberately avoids claiming otherwise.

## Navigation-category constraint

Android's documentation describes `NavigationTemplate` as a navigation-app template, requires the `androidx.car.app.category.NAVIGATION` category on a `CarAppService`, and says the navigation template permission is for navigation apps. AA Torque is a telemetry dashboard rather than a turn-by-turn navigation app. Declaring it as Navigation solely to obtain a larger canvas may not pass Android Auto category/host validation.

## Surface API note

The `VirtualDisplay` + `Presentation` technique itself is documented for rendering Views into a host-provided Android Auto surface. What is missing here is a valid way to host the current dashboard Fragment lifecycle in that Presentation. The migration must preserve Torque connection start/stop, dashboard state, themes, screen switching, alarms, and cleanup.

## Status

This commit adds the BMW Torque PID import file and an independent APK build workflow. It does not change the Android Auto service/category or claim full-screen support. The full-screen migration needs to be implemented and tested as a separate AndroidX renderer change.
