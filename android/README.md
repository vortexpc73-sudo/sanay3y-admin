# Sanay3y Android app

Android WebView wrapper for the Sanay3y customer PWA.

- Package: `com.sanay3y.egypt`
- Minimum Android: API 24
- Customer app URL: https://vortexpc73-sudo.github.io/sanay3y-admin/app/

Build with JDK 17 and Gradle 8.9:
```bash
gradle :app:bundleRelease
```

The generated AAB is unsigned unless a release signing configuration is added. Before Google Play submission, complete device testing, privacy/data-safety declarations, store assets, and policy review. A WebView-only app may not meet Google Play's limited-functionality requirements without sufficient app-specific value.
