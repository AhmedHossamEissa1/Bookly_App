# 📚 Bookly
 
**A Flutter app for discovering free books: browse a catalog loaded from the Google Books API, search by title, view a book's details, and open its free preview.**
 
<p align="center">
  <img src="screenshots/1.png" width="260" alt="Screenshot 1" />
  <img src="screenshots/2.png" width="260" alt="Screenshot 2" />
  <img src="screenshots/3.png" width="260" alt="Screenshot 3" />
</p>
 
---
 
## Features
 
- **Animated splash screen** that leads into the home screen
- **Home screen** with two sections loaded live from the [Google Books API](https://developers.google.com/books): a horizontal list of featured books and a vertical list of more books
- **Search by book title** from a dedicated search screen
- **Book details screen:** cover, title and author
- **Free preview:** opens the book's preview link in the browser
- **"You can also like":** similar books suggested from the book's category
- **Loading and error states** with a reusable error widget
- Dark theme with Google Fonts (Inter)
 
## Tech stack
 
| Area | Technology |
|---|---|
| Framework | **Flutter** / **Dart** |
| State management | **Bloc / Cubit** (`flutter_bloc`) |
| Networking | **Dio** → Google Books API (`volumes` endpoint, free ebooks only) |
| Navigation | **go_router** |
| Dependency injection | **get_it** |
| Error handling | **dartz** (`Either<Failure, T>`) |
| UI helpers | `cached_network_image`, `flutter_svg`, `google_fonts`, `font_awesome_flutter` |
| Links | `url_launcher` |
| Value equality | `equatable` |
 
## Architecture
 
The app is organized **feature-first**, and each feature separates data, state and UI:
 
```
lib/
├── core/
│   └── utils/            # ApiService (Dio), service locator, failures, shared widgets
├── features/
│   ├── splash/           # presentation
│   ├── home/
│   │   ├── data/         # models (BookModel...) and repository (HomeRepo + implementation)
│   │   ├── manager/      # cubits: featured, new and similar books
│   │   └── presentation/ # views and widgets
│   └── search/           # presentation
├── routers.dart          # go_router configuration
├── constants.dart  styles.dart  assets.dart
└── main.dart
```
 
**Data flow:** `Widget` → `Cubit` → `HomeRepo` → `ApiService (Dio)` → Google Books API. The repository returns `Either<Failure, List<BookModel>>`, so the UI handles success and failure explicitly without exceptions leaking into widgets.
 
## Getting started
 
**Prerequisites:** [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.5.4`) and an emulator or a connected device. No API key is needed.
 
```bash
git clone https://github.com/AhmedHossamEissa1/Bookly_App.git
cd Bookly_App
 
flutter pub get
flutter run
```
 
## Known limitations and next steps
 
- [ ] Search currently **filters the books already loaded on the home screen** by title. It should query the Google Books API (`q=intitle:...`) with debouncing, so any book can be found
- [ ] Show the real rating and review count from the API
- [ ] Handle books with no category or no preview link gracefully
- [ ] Return proper network errors from `ApiService` instead of an empty result
- [ ] Add pagination and unit / widget tests for the cubits and repository
 
## Author
 
**Ahmed Hossam**
[Portfolio](https://ahmedhossameissa1.github.io/my-portfolio/) · [GitHub](https://github.com/AhmedHossamEissa1) · [LinkedIn](https://www.linkedin.com/in/ahmed-hossam-a426aa2b1/)
 
