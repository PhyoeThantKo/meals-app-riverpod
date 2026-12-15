# Meals App (Riverpod Edition)

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-00A8E8?logo=flutter&logoColor=white)

An app for browsing meal categories, viewing recipes, saving favourites, and filtering meals by dietary needs — refactored from [meals-app](https://github.com/PhyoeThantKo/meals-app) to use **Riverpod** for app-wide state management.

## Screenshots

| Categories | Meal Details | Favourites | Filters |
|:---:|:---:|:---:|:---:|
| ![Categories](screenshots/categories.png) | ![Meal Details](screenshots/meal_details.png) | ![Favourites](screenshots/favourites.png) | ![Filters](screenshots/filters.png) |

## Features

- Browse meal categories in a grid
- View meals per category with image, duration, complexity, and cost
- Meal details with ingredients and steps
- Add and remove favourites from anywhere with reactive star icon & snackbar feedback
- Tab-based bottom navigation and a side drawer
- Filter meals (gluten-free, lactose-free, vegetarian, vegan) without passing callbacks or `PopScope` results between screens
- App-wide state managed cleanly with Riverpod providers

## What I Learned

New concepts I picked up while refactoring this app to Riverpod:

| Concept | Used for |
|---|---|
| `ProviderScope` | Wrapping the root `App` widget so providers work everywhere |
| `Provider` (`mealsProvider`) | Exposing static meal data (`dummyMeals`) without direct imports |
| `ConsumerWidget` & `ConsumerStatefulWidget` | Accessing `WidgetRef` (`ref`) in stateless and stateful screens |
| `ref.watch` vs `ref.read` | Listening to state changes in `build` vs triggering actions in callbacks |
| `StateNotifier` & `StateNotifierProvider` | Managing mutable-over-time lists & maps (`favoriteMealsProvider`, `filtersProvider`) |
| Immutable state updates | Replacing state (`[...state, meal]`, `{...state, filter: isActive}`) to trigger rebuilds |
| Dependent providers (`filteredMealsProvider`) | Connecting `mealsProvider` and `filtersProvider` to compute filtered meals automatically |
| Local + provider state | Keeping UI-only state (`_selectedPageIndex`) local while sharing app state via Riverpod |

## Tech

- Flutter & Dart
- State management with `flutter_riverpod`
- `google_fonts` & `transparent_image`

## Run It

```bash
git clone https://github.com/PhyoeThantKo/meals-app-riverpod.git
cd meals-app-riverpod
flutter pub get
flutter run
```
