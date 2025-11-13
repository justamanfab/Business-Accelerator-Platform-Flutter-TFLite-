# Business Accelerator Platform (Flutter + TFLite)

A Flutter-based startup assessment and recommendation system that uses an on-device machine learning model (TensorFlow Lite) to score and provide recommendations for early-stage startups.

## Key Features
- Startup assessment form with structured inputs
- On-device ML scoring using TensorFlow Lite model
- Recommendations and growth roadmap based on score
- Role-based authentication (Admin, Reviewer, Founder)
- Analytics dashboards with charts
- Firestore database for assessments and user profiles
- Offline-first scoring (ML runs on device)
- Admin panel for updating scoring criteria

## Tech Stack
- Flutter & Dart
- TensorFlow Lite (on-device inference)
- Firebase Authentication
- Firestore Database
- Riverpod or Bloc for state management
- charts_flutter for analytics visualization

## How to Run (developer quickstart)
1. Clone the project
2. Add `assets/models/startup_model.tflite` to the assets folder
3. Add Firebase config files if using Firebase
4. `flutter pub get`
5. `flutter run`

## Suggested Repo Structure
```
/business_accelerator_app
  /android
  /ios
  /lib
    /src
      /ui
      /providers
      /services
      /models
      /utils
  /assets/models
  /ml
  README.md
```

## Notes
- Include your trained TFLite model in `/assets/models/`.
- Update `pubspec.yaml` to include assets and proper SDK constraints.
