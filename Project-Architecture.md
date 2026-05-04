<!-- obsidian --><p>Elovaire is organized as a native Android app with a single application module.</p>
<p>The project keeps the build setup intentionally simple: a root Gradle project, one Android app module, a version catalog for dependency versions, and <code>buildSrc</code> for shared build constants.</p>
<h2 data-heading="High-level structure">High-level structure</h2>
<pre><code class="language-text">elovaire-music/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/ or kotlin source packages
│       └── res/
├── buildSrc/
│   └── src/main/kotlin/AppBuildConfig.kt
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
</code></pre>
<h2 data-heading="Module layout">Module layout</h2>
<p>The project currently includes one Gradle module:</p>
<pre><code class="language-kotlin">include(":app")
</code></pre>
<p>This means the application code, resources, Compose screens, playback integration, storage handling, update flow, and app-level configuration live inside the <code>app</code> module.</p>
<p>This is a good fit for a compact app because it keeps navigation, UI, playback, and data access close together. If the project grows significantly, possible future split points could include:</p>
<ul>
<li><code>core:ui</code></li>
<li><code>core:media</code></li>
<li><code>core:storage</code></li>
<li><code>feature:player</code></li>
<li><code>feature:library</code></li>
<li><code>feature:settings</code></li>
<li><code>feature:updates</code></li>
</ul>
<p>For now, the single-module structure is easier to clone, build, and understand.</p>
<h2 data-heading="Application identity">Application identity</h2>
<p>The app package/application ID is centralized in <code>buildSrc/src/main/kotlin/AppBuildConfig.kt</code>.</p>
<pre><code class="language-kotlin">const val packageName = "elovaire.music.app"
</code></pre>
<p>The <code>app</code> module reads this value for both <code>namespace</code> and <code>applicationId</code>, so package changes should be made in one place rather than duplicated across Gradle files.</p>
<h2 data-heading="Build configuration ownership">Build configuration ownership</h2>
<p>Important build values are split across these files:</p>

File | Responsibility
-- | --
settings.gradle.kts | Root project name, included modules, repositories
gradle/libs.versions.toml | Plugin and library versions
buildSrc/src/main/kotlin/AppBuildConfig.kt | Package name, versionCode, versionName
app/build.gradle.kts | Android SDK config, Compose enablement, dependencies, output naming


<h2 data-heading="Runtime entry points">Runtime entry points</h2>
<p>The Android manifest declares:</p>
<ul>
<li><code>.ElovaireApp</code> as the application class</li>
<li><code>.MainActivity</code> as the launcher activity</li>
<li><code>androidx.core.content.FileProvider</code> for file sharing/install flow support</li>
<li><code>.data.update.AppUpdateInstallReceiver</code> for package replacement/update handling</li>
</ul>
<p>The launcher activity is configured as portrait-only and uses <code>singleTop</code>, which helps avoid duplicate activity instances when relaunching from notifications or external flows.</p>
<h2 data-heading="Design direction">Design direction</h2>
<p>From an architecture perspective, Elovaire is best understood as four connected systems:</p>
<ol>
<li>
<p><strong>Library system</strong><br>
Reads and organizes local audio metadata from Android media/storage APIs.</p>
</li>
<li>
<p><strong>Playback system</strong><br>
Uses Android Media3 / ExoPlayer and media-session integration for playback, queueing, notification controls, and system media controls.</p>
</li>
<li>
<p><strong>UI system</strong><br>
Uses Jetpack Compose and Material 3 to present the library, now-playing experience, settings, equalizer controls, and update surfaces.</p>
</li>
<li>
<p><strong>Update/release system</strong><br>
Checks GitHub Releases and supports APK update installation through Android package-install flows.</p>
</li>
</ol>
<h2 data-heading="Developer guidance">Developer guidance</h2>
<p>When making changes, try to keep responsibilities separated:</p>
<ul>
<li>UI composables should display state and send user actions upward.</li>
<li>Playback state should not be duplicated across many screens.</li>
<li>Storage/media scanning should be isolated from visual UI code.</li>
<li>Release/version values should remain centralized.</li>
<li>Update/install flows should be tested carefully because Android permissions and file URI handling can be strict.</li>
</ul>