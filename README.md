# PullToRefresh

Ekta custom Material 3 style pull-to-refresh widget for Android, animated indicator shoho.

## Installation

**Step 1.** `settings.gradle.kts` e JitPack add koro:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

**Step 2.** `app/build.gradle.kts` e dependency add koro:

```kotlin
dependencies {
    implementation("com.github.TomarUsername:RepoName:1.0.0")

    // Required (LoadingIndicator wala Material version)
    implementation("com.google.android.material:material:MATERIAL_VERSION")
}
```

> Material er jei version e `LoadingIndicator` ache seta-i dite hobe.

## Usage

### XML

Widget er vitore **ekta-i child** rakho (scrollable view):

```xml
<com.suvo.widgets.PullToRefresh
    android:id="@+id/ptr"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</com.suvo.widgets.PullToRefresh>
```

### Java

```java
PullToRefresh ptr = findViewById(R.id.ptr);

ptr.setOnRefreshListener(() -> {
    // data load koro
    // load shesh hole:
    ptr.setRefreshing(false);
});
```

### Kotlin

```kotlin
val ptr = findViewById<PullToRefresh>(R.id.ptr)

ptr.setOnRefreshListener {
    // data load koro
    ptr.setRefreshing(false)
}
```

## Methods

| Method | Kaj |
|---|---|
| `setOnRefreshListener(listener)` | Refresh trigger hole call hoy |
| `setRefreshing(boolean)` | Code theke refresh shuru/bondho kore |
| `isRefreshing()` | Ekhon refresh cholche kina |
| `setPtrEnabled(boolean)` | Pull gesture on/off kore |

## Attributes (optional)

```xml
<com.suvo.widgets.PullToRefresh
    xmlns:app="http://schemas.android.com/apk/res-auto"
    app:ptr_triggerDistance="96dp"
    app:ptr_contentDownMaxDistance="200dp"
    app:ptr_contentDownTightness="0.5"
    app:ptr_indicatorDownTightness="0.1"
    app:ptr_indicatorGroupMargin="24dp" />
```

| Attribute | Default | Meaning |
|---|---|---|
| `ptr_triggerDistance` | 96dp | Koto tanle refresh trigger hobe |
| `ptr_contentDownMaxDistance` | 200dp | Content maximum koto niche nambe |
| `ptr_contentDownTightness` | 0.5 | Content er drag resistance |
| `ptr_indicatorDownTightness` | 0.1 | Indicator er drag speed |
| `ptr_indicatorGroupMargin` | 24dp | Indicator er top margin |

## Requirements

- minSdk 21
- AndroidX AppCompat
- Material Components (LoadingIndicator support kore emon version)

## Credits

Powered by Suvo [@nice_osei]