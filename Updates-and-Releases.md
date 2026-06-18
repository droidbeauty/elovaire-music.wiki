Elovaire has an in-app update manager that checks GitHub releases, downloads APK assets, and launches Android’s package installer.

## Update state

```kotlin
data class AppUpdateUiState(
    val availableRelease: AppReleaseInfo? = null,
    val isChecking: Boolean = false,
    val isDownloading: Boolean = false,
    val isInstalling: Boolean = false,
    val downloadProgress: Float? = null,
    val errorMessage: String? = null,
)

private val _uiState = MutableStateFlow(AppUpdateUiState())
val uiState: StateFlow<AppUpdateUiState> = _uiState.asStateFlow()
```

## Automatic throttling

```kotlin
fun checkForUpdates(force: Boolean = false) {
    if (_uiState.value.isChecking || _uiState.value.isDownloading || _uiState.value.isInstalling) return
    if (!force) {
        val nowMs = System.currentTimeMillis()
        val elapsedMs = nowMs - preferenceStore.lastAutomaticUpdateCheckAtMs()
        if (elapsedMs in 0 until AUTOMATIC_CHECK_INTERVAL_MS) return
        preferenceStore.setLastAutomaticUpdateCheckAtMs(nowMs)
    }
}
```

## Download/install

```kotlin
fun startUpdate() {
    val release = _uiState.value.availableRelease ?: return
    if (downloadJob?.isActive == true) return
    downloadJob = scope.launch {
        _uiState.update { it.copy(isDownloading = true, downloadProgress = 0f) }
        val apkFile = withContext(Dispatchers.IO) { downloadReleaseApk(release) }
        launchPackageInstaller(apkFile)
    }
}
```

Forks must keep FileProvider authority, release URL/owner/repo, asset matching, and install intent behavior aligned with package changes.
