# SparFinder (AngebotsFuchs)

A Flutter app that aggregates weekly deals from German supermarkets so you can compare prices across stores before you shop. Published under the name **AngebotsFuchs** ("deals fox").

## Why this idea

Grocery deal flyers in Germany are scattered across each supermarket's own app or PDF circular, which makes comparing the same product across chains tedious. This app pulls weekly offers from multiple supermarkets into one searchable, filterable feed. The repo name (`sparfinder`, "savings finder") came first and the pubspec description already reads "AngebotsFuchs" — this looks like the working codebase for AngebotsFuchs, the user's published German supermarket deals app, carried through under its original project name. The long commit history (German and English commit messages, AdMob monetization added incrementally, Firebase Crashlytics, Play Store assets) shows it went through a real shipping cycle rather than staying a prototype.

## How it works

- **Architecture**: a domain/data/presentation split — `domain/entities` and `domain/usecases` (`get_weekly_deals`, `search_offers`, `compare_prices`) are plain Dart, with `data/repositories/offers_repository.dart` implementing them against a remote source.
- **Data source**: `data/sources/marktguru_remote_source.dart` queries the Marktguru deals API via `dio`. Weekly deals are fetched by iterating ~35 grocery category keywords (milk, meat, produce, etc.), batched 5 at a time to limit concurrent requests, with each keyword's failure isolated so one bad request doesn't take down the whole feed. Search uses the same API with pagination (up to 3 pages of 200 results).
- **State management**: `flutter_riverpod` providers (`home_providers.dart`, `search_providers.dart`) tie the UI to the repository layer.
- **UI**: an orange-themed home feed of offer cards with shimmer loading placeholders, a supermarket filter (category filtering was tried and later removed in favor of just filtering by store), price comparison widgets, and a saved-offers screen using `shared_preferences`.
- **Monetization & observability**: `google_mobile_ads` provides banner, interstitial, and app-open ads (tuned over several commits — e.g. showing an interstitial every 5 product taps instead of 3), and Firebase Analytics + Crashlytics track usage and crashes in production.

## Running it

```bash
flutter pub get
flutter run
```
