# IKI Mall — Android App

Native Android shopping app for **IKI Mall** (ikimall.com, Karachi, Pakistan), with a Laravel 11 REST API backend. Customers can browse the live catalogue, search, filter, order and track purchases; the same backend also powers the store's product data.

**Current version:** v1.0.11 (versionCode 12)

## What the app does

- Browse 36+ live products across Beauty, Fresh, Care, Tech, Health and Customised categories
- Universal search with a live suggestions dropdown (product photo + price while you type)
- Category and subcategory browsing, filters that persist across navigation, with Reset
- Product detail pages with real photos, prices, discounts and customer reviews
- Cart and checkout — orders are placed against the live backend and visible in the admin panel
- In-app notifications, order history and status tracking

## Tech stack

| Layer | Technology |
|---|---|
| Android app | Kotlin, Jetpack Compose, Material 3 |
| Backend API | Laravel 11 (PHP), REST |
| Database | MySQL |
| Images | Server-side WebP optimisation with thumbnails |
| Build | Gradle, automated with GitHub Actions |

## How this repository is organised

The app source is stored in this repo as base64 parts (`part-00` … `part-08`) and is unpacked automatically by the GitHub Actions workflow on every push:

```
cat part-* > src.b64
base64 -d src.b64 > src.tar.xz
tar -xJf src.tar.xz
```

The workflow (`.github/workflows/build-apk.yml`) then builds the release APK with Java 17 and the Android SDK, uploads it as a build artifact and publishes it to Releases.

To work on the source locally, run the three commands above and open the unpacked project in Android Studio.

## Backend

The app talks to the production API at:

```
https://plucky-white-nightingale-80.hostingersite.com/api/v1/
```

Responses are cached (60s server cache with `Cache-Control` headers), product images are served with optimised thumbnails, and subcategory requests fall back to the parent category so no category ever opens empty by mistake.

## Release history

- **v1.0.11** — notifications moved to the top; universal search with photo + price suggestions; filters fixed (persist across navigation, Reset button, "Filtered" indicator); empty categories show "No products in this category yet."
- **v1.0.10** — fixed stale product lists when switching categories (loading state first)
- **v1.0.9** — fixed the production API address (earlier builds pointed at a local emulator address); thumbnails, API caching, subcategory fallback, search-bar fix

> Note: the GitHub Release for the current build still carries the older `v1.0.9` tag from the workflow's original naming — the APK inside it is v1.0.11.

## Related projects

- **IKI Mall website** — Furnexa-style storefront with PHP API and admin dashboard (private repo: `rehzan-dev/iki-website`)
- Store: [ikimall.com](https://ikimall.com) · Contact: info@ikimall.com · +92 325 4544541
