# المفتاح ٹائم (Al-Miftah Time) — مکمل ورژن (v2)

- **ایپ کا نام:** المفتاح ٹائم (Al-Miftah Time)
- **مرتب / About:** حکیم مفتی امین صفدر
- **رابطہ ای میل:** maminbal7@gmail.com

## اس بنڈل میں شامل فائلیں
1. `flutter_app/pubspec.yaml` — ضروری پیکجز
2. `flutter_app/lib/main.dart` — ہوم ڈیش بورڈ، اردو/انگریزی، ڈارک/لائٹ تھیم، لائیو ٹکر پٹی، مسجد سلیکٹر، کتب خانہ، اور About
3. `flutter_app/lib/widgets/live_ticker_bar.dart` — مسلسل چلنے والی لائیو پٹی (Ticker Ribbon)
4. `flutter_app/lib/widgets/mosque_selector_card.dart` — مسجد سلیکٹر ڈراپ ڈاؤن اور اوقات کارڈ
5. `flutter_app/lib/services/global_location_service.dart` — عالمی شہروں اور آٹو GPS لوکیشن سروس
6. `android/app/src/main/res/layout/al_miftah_widget.xml` — ہوم اسکرین ویجٹ لے آؤٹ
7. `android/app/src/main/kotlin/com/almiftah/time/AlMiftahWidgetProvider.kt` — ہوم اسکرین ویجٹ پرووائیڈر
8. `android/app/src/main/res/xml/al_miftah_widget_info.xml` — ویجٹ میٹا ڈیٹا
9. `.github/workflows/build-apk.yml` — GitHub Actions سے خودکار APK بلڈ
10. `assets/icon/app_icon.svg` — پروفیشنل ایپ آئیکن

## موبائل میں انسٹال کرنے کا آسان طریقہ
1. GitHub پر نیا Repository بنائیں اور یہ تمام فائلیں اپ لوڈ کریں۔
2. **Actions** ٹیب میں **Build Android APK** چلائیں۔
3. بلڈ مکمل ہونے پر Artifacts سے `app-release.apk` ڈاؤن لوڈ کر کے موبائل میں انسٹال کریں۔
