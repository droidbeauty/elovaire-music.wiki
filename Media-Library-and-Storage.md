<!-- obsidian --><p>Elovaire is designed around local, offline music playback. The media library is based on Android-native storage and media APIs rather than a cloud account or streaming service.</p>
<h2 data-heading="Core idea">Core idea</h2>
<p>The app should treat the device as the source of truth for local music.</p>
<p>That means library data generally comes from Android media indexing, file metadata, and local access permissions. The UI then organizes that local data into album, artist, playlist, and playback surfaces.</p>
<h2 data-heading="Android media access">Android media access</h2>
<p>The README describes local library scanning through Android <code>MediaStore</code>.</p>
<p><code>MediaStore</code> is Android’s indexed media database. For a music player, it is usually used to query audio files and metadata such as:</p>
<ul>
<li>track title</li>
<li>artist</li>
<li>album</li>
<li>album artist</li>
<li>duration</li>
<li>content URI</li>
<li>artwork information, when available</li>
<li>modified/added timestamps, when available</li>
</ul>
<h2 data-heading="Storage permissions">Storage permissions</h2>
<p>The manifest declares both modern and legacy audio read permissions:</p>
<pre><code class="language-xml">&#x3C;uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
&#x3C;uses-permission
    android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
</code></pre>
<p>This split matters because Android storage permissions changed across platform versions.</p>

Android version | Permission behavior
-- | --
Android 13+ | Use READ_MEDIA_AUDIO
Android 12L and below | Use READ_EXTERNAL_STORAGE, capped with maxSdkVersion="32"


<p>When changing library scanning, always test on both newer and older supported Android versions when possible.</p>
<h2 data-heading="Storage Access Framework">Storage Access Framework</h2>
<p>The README also lists Android Storage Access Framework support. SAF is useful when the app needs user-granted access to files or locations outside normal indexed media access.</p>
<p>Typical developer considerations:</p>
<ul>
<li>SAF returns <code>Uri</code> values, not direct file paths.</li>
<li>Persisted URI permissions may be needed depending on the flow.</li>
<li>File names, metadata, and stream access may need to be resolved through <code>ContentResolver</code>.</li>
<li>Do not assume every <code>Uri</code> maps to a normal filesystem path.</li>
</ul>
<h2 data-heading="FileProvider">FileProvider</h2>
<p>The manifest declares an <code>androidx.core.content.FileProvider</code>:</p>
<pre><code class="language-xml">&#x3C;provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    &#x3C;meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
&#x3C;/provider>
</code></pre>
<p>This is commonly used when the app needs to expose a local file to another Android component or system installer without using unsafe <code>file://</code> URIs.</p>
<p>For Elovaire, this is especially relevant to update/install flows.</p>
<h2 data-heading="Library scanning guidance">Library scanning guidance</h2>
<p>When working on media scanning:</p>
<ul>
<li>Prefer content URIs over raw file paths.</li>
<li>Expect metadata to be incomplete or inconsistent.</li>
<li>Expect duplicated album names across different artists.</li>
<li>Avoid blocking the main thread during scanning.</li>
<li>Treat artwork as optional.</li>
<li>Handle missing duration, missing artist, unknown album, or unusual encodings gracefully.</li>
<li>Be careful with Android version-specific permission behavior.</li>
</ul>
<h2 data-heading="Testing recommendations">Testing recommendations</h2>
<p>Use real local audio files with varied metadata:</p>
<ul>
<li>complete tags</li>
<li>missing album art</li>
<li>missing album artist</li>
<li>multiple discs</li>
<li>duplicate track names</li>
<li>very long albums</li>
<li>non-English characters</li>
<li>files from different folders</li>
<li>large libraries</li>
</ul>
<p>Also test these flows:</p>
<ul>
<li>first launch with no permission</li>
<li>first launch after permission is granted</li>
<li>adding new music while the app is installed</li>
<li>deleting music while the app is installed</li>
<li>revoking permission from Android Settings</li>
<li>upgrading the app between versions</li>
</ul>