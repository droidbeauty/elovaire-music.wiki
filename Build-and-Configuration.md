Elovaire is a Kotlin Android app that targets modern Android while still supporting Android 10 and newer devices.

## Android configuration

The app module uses Compose and BuildConfig generation:

```kotlin
android {
    namespace = AppBuildConfig.packageName
    compileSdk = 37

    defaultConfig {
        applicationId = AppBuildConfig.packageName
        minSdk = 29
        targetSdk = 37
        versionCode = AppBuildConfig.versionCode
        versionName = AppBuildConfig.versionName
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }
}
```

The project compiles with Java 17 bytecode and Kotlin JVM target 17:

```kotlin
compileOptions {
    sourceCompatibility = JavaVersion.VERSION_17
    targetCompatibility = JavaVersion.VERSION_17
}

kotlin {
    compilerOptions {
        jvmTarget = JvmTarget.JVM_17
    }
}
```

## Genius token configuration

The lyrics framework can use Genius when a token is present. The Gradle script reads the token from Gradle properties, environment variables, or `local.properties`:

```kotlin
val geniusAccessToken = providers.gradleProperty("GENIUS_ACCESS_TOKEN").orNull
    ?: System.getenv("GENIUS_ACCESS_TOKEN")
    ?: localProperties.getProperty("GENIUS_ACCESS_TOKEN")
```

The token is passed into generated `BuildConfig`:

```kotlin
buildConfigField(
    "String",
    "GENIUS_ACCESS_TOKEN",
    ""${geniusAccessToken.orEmpty().replace(""", "\"")}"",
)
```

A fork can build without a Genius token. The lyrics framework still has local and non-Genius lookup paths. A fork that wants Genius fallback should set `GENIUS_ACCESS_TOKEN` in `local.properties`, Gradle properties, or the environment.

## Dependencies

Important runtime dependencies include lifecycle runtime/compose, ViewModel, Compose animation/foundation/material3, Navigation Compose, Media3 ExoPlayer/extractor/session/UI, Haze, and Jaudiotagger.

```kotlin
implementation(libs.androidx.lifecycle.runtime.compose)
implementation(libs.androidx.lifecycle.viewmodel.ktx)
implementation(libs.androidx.lifecycle.viewmodel.compose)
implementation(libs.androidx.compose.animation)
implementation(libs.androidx.navigation.compose)
implementation(libs.androidx.media3.exoplayer)
implementation(libs.androidx.media3.session)
implementation(libs.haze)
implementation(libs.jaudiotagger)
```

## Build commands

```bash
./gradlew assembleDebug
```

Debug APKs are written under:

```text
app/build/outputs/apk/debug/
```

Release builds currently keep minification disabled:

```kotlin
release {
    isMinifyEnabled = false
}
```

If a fork enables R8, test Media3 playback/session controls, metadata parsing, lyrics providers, update download/install flow, notification artwork, USB/direct-output logic, and Compose navigation routes.
