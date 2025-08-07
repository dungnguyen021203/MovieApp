# Movie Appp — Beginner-Friendly Android App
Modern movie viewing application uses The Movie Database (TMDB) API to display movie listings and details. The app is built with Jetpack Compose and MVVM + Clean Architecture.
# 🛠️ Tech Stack
  - Programming Language: [Kotlin](https://kotlinlang.org/)
  - Architecture: [MVVM](https://viblo.asia/p/tim-hieu-ve-mo-hinh-mvvm-maGK7vW95j2) with [Clean Architecture](https://viblo.asia/p/clean-architecture-Ljy5VMYzlra)
  - UI: [Jetpack Compose](https://developer.android.com/compose), [Material 3](https://m3.material.io/)
  - Dependency Injection: [Dagger Hilt](https://www.youtube.com/watch?v=bbMsuI2p1DQ)
  - Networking: [Retrofit](https://www.youtube.com/watch?v=t6Sql3WMAnk&t=1072s), OkHttp
  - Cloud Sync: [Cloud Firestore](https://firebase.google.com/)
  - Image Loading: [Coil](https://coil-kt.github.io/coil/compose/)
  - Navigation: [Jetpack Navigation Compose](https://developer.android.com/develop/ui/compose/navigation)
  - Asynchronous: [Kotlin Coroutines](https://developer.android.com/kotlin/coroutines?hl=vi), [Flow](https://www.youtube.com/watch?v=wurR2PCNgxE&list=PLy1MhTvkr6qKZqWzBZfUjcrBQuUwx-410)
# 🏗️ Package Structure
```
com.example.sneakerpuzzapp/
  ├── di/ 
  ├── common/
  ├── data/        
  │   ├── mapper_impl/
  │   ├── repository_impl/
  │   └── remote
  ├── domain/
  │   ├── models/
  │   ├── repository/
  ├── ui/
  │   ├── components/
  │   ├── navigation/
  │   ├── home/
  │   ├── details/
  ├── utils/
  ├── SneakerPuzzApplication.kt
  └── MainActivity.kt
```
# 🚀 Getting Started
- Prerequisites
  - Android Studio Meerkat | 2024.3.2 or latest version.
  - JDK 11+.
  - Android SDK API 24+.
  Installation
- Clone Repository: git clone ```https://github.com/dungnguyen021203/MovieApp.git```
# 🤝 Contributing
Contributions are welcome! Please follow these steps:
  - Fork the repository.
  - Create a new branch: git checkout -b feature/your-feature
  - Commit your changes: git commit -am 'Add some feature'
  - Push to the branch: git push origin feature/your-feature
  - Open a pull request.
# 📝 License
This project is developed for educational and personal purposes.
