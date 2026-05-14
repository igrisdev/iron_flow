# iron_flow - Gym Tracker App

## Project Type
New Flutter project using Clean Architecture (empty lib/ folder).

## Stack
- **Framework**: Flutter (Dart)
- **Database**: Isar (local, for complex relations)
- **State**: Riverpod (latest version)
- **Charts**: fl_chart (body weight + strength progression)
- **Architecture**: Clean Architecture (Domain → Data → Presentation)

## Architecture Layers (to create)
```
lib/
├── core/           # Shared utilities, constants, DI
├── domain/         # Entities, repository interfaces, use cases
├── data/           # Isar collections, repository implementations
└── presentation/   # UI screens, widgets, providers
```

## Required Patterns
1. **Repository Pattern** - Isar queries abstracted in Data layer
2. **Dependency Injection** - Riverpod providers for repos → use cases → controllers
3. **Observer Pattern** - Riverpod for reactive UI (timer, active session)
4. **Singleton** - Single Isar instance (init once, use everywhere)

## Key Features
- Workout sessions with progressive overload (+)
- Smart rest timer (auto-starts on set check, adjustable)
- Persistent session state (app can close mid-workout)
- Body weight tracking with charts
- Exercise library with technique media (URL/local path)

## Commands
- `flutter run` - Run app
- `flutter pub run build_runner build` - Generate Isar code
- `flutter analyze` - Lint + typecheck
- `dart run isar` - Isar CLI tools

## Models (Isar Collections)
- `Exercise` - name, unit (kg/lb), defaultIncrement, mediaPathOrUrl
- `WorkoutDay` - dayName, focus, exercises (links)
- `DayExercise` - exercise (link), targetSets, targetReps
- `WorkoutSession` - date, workoutDay (link), performedSets (links)
- `SetRecord` - dayExercise (link), repsDone, weightUsed, incrementNextWeek
- `BodyWeightRecord` - date, weight