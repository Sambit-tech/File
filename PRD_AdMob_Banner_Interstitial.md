# PRD: AdMob Banner + Interstitial Ads

## 1. Goal
App me Google AdMob ke through **Banner ads** aur **Interstitial ads** integrate karna, monetization ke liye, bina user experience ko severely disrupt kiye.

## 2. Scope
**In scope:** Banner ads, Interstitial ads, test/prod ID switching, basic frequency capping.
**Out of scope:** Rewarded ads, Native ads, App Open ads, AdMob Mediation (future phase).

## 3. Dependency
Already present in `build.gradle.kts`:
```kotlin
implementation(libs.play.services.ads)
```
No new dependency add karne ki zarurat nahi.

## 4. AndroidManifest Setup
```xml
<application>
  <!-- Test App ID — replace with real App ID before release -->
  <meta-data
      android:name="com.google.android.gms.ads.APPLICATION_ID"
      android:value="ca-app-pub-3940256099942544~3347511713"/>
</application>
```
Production App ID ko hardcode na karo — `.env` / `.env.example` me daalo (project me already Secrets Gradle Plugin setup hai, usi pattern follow karo).

## 5. SDK Initialization
`Application` class ke `onCreate()` me ek baar:
```kotlin
MobileAds.initialize(this) { /* init status, optional logging */ }
```

## 6. Banner Ad — Logic
- Placement: Main/Home screen ke bottom me, persistent.
- Compose me `AndroidView` ke through `AdView` wrap karo.
- Flow:
  1. `AdView` create karo, `setAdSize(AdSize.BANNER)` ya adaptive banner size.
  2. `adUnitId` set karo.
  3. `AdRequest.Builder().build()` se `loadAd()` call karo.
  4. `AdListener` me `onAdLoaded` / `onAdFailedToLoad` handle karo — fail hone par silently hide kar do, crash nahi.
  5. Activity/Composable lifecycle ke saath `AdView.pause()`, `.resume()`, `.destroy()` call karo (`DisposableEffect` me).

## 7. Interstitial Ad — Logic
- Placement: Natural break points pe — e.g. ek action complete hone ke baad, ya har Nth screen-navigation pe.
- Flow:
  1. **Preload early:** Screen enter hote hi ya app start pe `InterstitialAd.load()` call karo, loaded ad ko state/variable me store karo.
  2. **Trigger pe show:** Jab user trigger action kare, check karo ad loaded hai ya nahi → `interstitialAd.show(activity)`.
  3. `FullScreenContentCallback.onAdDismissedFullScreenContent()` me next ad **immediately reload** karo, taaki next trigger ke liye ready rahe.
  4. **Frequency cap:** Minimum gap (e.g. 60 sec ya kam-se-kam 1 user action) do consecutive interstitials ke beech — har action pe ad mat dikhao, warna user irritate hoga.
  5. Critical flows (payment, recording, form-submit) ke beech interstitial **kabhi mat dikhao**.

## 8. Test Ad Unit IDs (Google official demo IDs)
| Format | Test Ad Unit ID |
|---|---|
| App ID | `ca-app-pub-3940256099942544~3347511713` |
| Banner (fixed size) | `ca-app-pub-3940256099942544/6300978111` |
| Banner (adaptive) | `ca-app-pub-3940256099942544/9214589741` |
| Interstitial | `ca-app-pub-3940256099942544/1033173712` |

Ye IDs sirf testing ke liye hain — production me apne AdMob account ke real Ad Unit IDs use karna mandatory hai, warna account flag/suspend ho sakta hai.

## 9. Test vs Prod ID Switching
`BuildConfig` field ya `.env` ke through:
```kotlin
val bannerAdUnitId = if (BuildConfig.DEBUG)
    "ca-app-pub-3940256099942544/6300978111"
else
    BuildConfig.ADMOB_BANNER_ID   // .env se aayega
```
Same pattern Interstitial ke liye.

## 10. Edge Cases
- No internet / ad fetch fail → app crash nahi hona chahiye, silently skip.
- Emulator/test device pe hamesha test ads aayenge by default.
- Real device pe testing karte waqt test device ID register karo (logcat me mil jayega).
- Release build se pehle test App ID/Ad Unit IDs zaroor replace karo.

## 11. Acceptance Criteria
- [ ] Banner home screen pe load ho raha hai, ad fail hone pe UI break nahi hoti
- [ ] Interstitial sahi trigger point pe show hota hai, frequency cap respect hota hai
- [ ] Debug build test ads dikhata hai, release build real ad unit IDs use karta hai
- [ ] Koi bhi ad call payment/critical flow ko block nahi karti
