Elovaire uses Jetpack Compose for UI. The UI is artwork-led and motion-heavy, with root chrome, player surfaces, navigation transitions, overlays, blur, and Haze effects.

## Activity setup

```kotlin
setContent {
    val themeMode = container.preferenceStore.themeMode.collectAsStateWithLifecycle()
    val textSizePreset = container.preferenceStore.textSizePreset.collectAsStateWithLifecycle()

    ElovaireTheme(
        themeMode = themeMode.value,
        textSizePreset = textSizePreset.value,
    ) {
        ElovaireRoot(container = container)
    }
}
```

## Motion helpers

The app uses shared motion helpers:

```kotlin
themeOverlayAlpha.animateTo(
    targetValue = 0f,
    animationSpec = ElovaireMotion.emphasizedEnterSpec(),
)
```

Splash visibility uses shared specs:

```kotlin
ElovaireAnimatedVisibility(
    visible = showSplash,
    enter = fadeIn(animationSpec = ElovaireMotion.fadeMedium()),
    exit = fadeOut(animationSpec = ElovaireMotion.offsetSoft(durationMillis = 320)) +
        scaleOut(targetScale = 1.02f, animationSpec = ElovaireMotion.offsetSoft(durationMillis = 320)),
)
```

## System animation scale

```kotlin
val motionDurationScale = rememberSystemAnimationScale()
delay(ElovaireMotion.scaleDurationMillis(1_500L, motionDurationScale))
```

New animation should respect Android animator duration scale.

## Root file caution

`ElovaireRoot.kt` still imports many animation, gesture, permission, rendering, and media APIs. Treat it as a high-risk integration file. Prefer extracting route contracts, screen content, and reusable components rather than expanding root responsibilities.

## Rules for UI work

- Keep route composables thin.
- Keep screen composables mostly stateless.
- Keep gestures and animation state in Compose.
- Use shared `ElovaireMotion` helpers.
- Do not collect progress or lyrics active-line state at root.
- Avoid animating large blurred/artwork-heavy trees.
- Verify system animation scale 1x, 0.5x, and disabled when feasible.
