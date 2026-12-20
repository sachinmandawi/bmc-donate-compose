# bmc-donate-compose

Reusable, animated **Buy Me a Coffee** Donate screen for **Jetpack Compose** Android apps — extracted from [Notispool](https://github.com/sachinmandawi/Notispool) so any open-source or indie Android app can drop it in within 2 minutes.

## Features

- **Animated Hero Card:** Rotating `SweepGradient` border, pulsing warm glow, floating mini hearts, 4-point sparkles, bobbing cup badge with rising steam wisps, and a gliding sheen on the CTA button
- **OEM-safe silky motion:** Vsync-aligned `withFrameNanos` clock scoped to `Lifecycle.State.RESUMED` — stays smooth at 60/90/120Hz even on ROMs with `ANIMATOR_DURATION_SCALE = 0`, stops in background, and triggers **zero recompositions per frame**
- **Theme-ready:** Built-in `DonatePalette.light()`, `dark()`, `amoled()`, and `fromColorScheme(MaterialTheme.colorScheme, isDark)`
- **Accessible:** Proper `Role.Button` semantics, click labels, heading semantics, and high contrast (`14.27:1` ink on `#FFDD00`)
- **Zero-bloat:** Only standard Compose, Material 3, `material-icons-extended`, and `lifecycle-runtime-compose` — no third-party SDKs, no ads, no trackers
- **Optional sections:** `Support Link` tap-to-copy row + `Free Ways to Help` (**Star on GitHub**, **Share App**, **Report a Bug**)

## Files

```text
bmc-donate-compose/
├── compose/src/main/java/com/sachinmandawi/donate/
│   ├── DonateColors.kt      # Theme palette helpers
│   └── DonateScreen.kt      # DonateScreen (with top bar) & DonateContent (embeddable)
└── res/drawable/
    ├── ic_buymeacoffee.xml  # Vector cup icon
    ├── ic_upi.xml           # NPCI UPI dual-triangle vector icon
    └── ic_binance.xml       # Binance diamond vector icon
```

## Quick Integration

1. Copy the two Kotlin files into your module (e.g. `app/src/main/java/com/sachinmandawi/donate/`).
2. Copy `res/drawable/ic_buymeacoffee.xml` into your module's `res/drawable/`.
3. Ensure your module depends on:
   - `androidx.compose.material3:material3`
   - `androidx.compose.material:material-icons-extended`
   - `androidx.lifecycle:lifecycle-runtime-compose`
4. Use `DonateScreen` (standalone) or `DonateContent` (inside your existing Settings header):

```kotlin
DonateScreen(
    config = DonateConfig(
        appName = "Notispool",
        buyMeACoffeeUrl = "https://buymeacoffee.com/smandavi202",
        githubRepoUrl = "https://github.com/sachinmandawi/Notispool",
        description = "100% local, open-source & ad-free. If the app helps you, your support keeps updates coming.",
        otherMethods = listOf(
            DonateMethodPresets.upi("yourname@upi", R.drawable.ic_upi),
            DonateMethodPresets.binancePay("YOUR_BINANCE_ID", R.drawable.ic_binance)
        )
    ),
    coffeeIconRes = R.drawable.ic_buymeacoffee,
    palette = DonatePalette.fromColorScheme(
        scheme = MaterialTheme.colorScheme,
        isDark = isDarkTheme
    ),
    onBack = { navController.popBackStack() },
    onOpenUrl = { url -> openInBrowser(url) },
    onCopyLink = { url -> copyToClipboard("Support link", url) },
    onCopyMethod = { label, value -> copyToClipboard(label, value) },
    onShareApp = { shareApp() },
    onReportBug = { openNewIssue() }
)
```

### Using with custom themes (e.g. [antigem-themes](https://github.com/sachinmandawi/antigem-themes))

Pass `cardAlpha = 0.90f` inside `DonatePalette.fromColorScheme(...)` when displaying over wallpaper art so text stays sharp and frosted.

## License

[MIT](LICENSE)
