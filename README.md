# احجز ملعبك — Football Pitch Booking

Flutter + Firebase app (Mobile Programming course, Alexandria National University).

## Features
- **Player:** search/filter pitches, map, live weather for the match hour, book an hour (no double booking),
  cancel up to 2 hours before, on-device receipt OCR (ML Kit), open matches to find players,
  chat with the owner (read receipts), ratings.
- **Pitch owner (`PitchOwner` class):** add/edit/delete pitches (photo, map location), confirm/reject bookings,
  confirmed bookings total, chat.
- **Admin:** statistics, approve/reject pitches, block users, see all bookings.
- **Firebase:** Auth, Firestore (real-time + offline cache), Storage, custom security rules,
  FCM + Cloud Functions (optional).
- **External API:** Open-Meteo forecast and geocoding.

## Structure
```
lib/models  lib/services  lib/providers  lib/screens  lib/widgets
```

## طريقة التشغيل على Android Studio

### 1) تجهيز الجهاز (مرة واحدة)
1. نزّل Flutter SDK من docs.flutter.dev وضيف `flutter\bin` للـ PATH.
2. نزّل Android Studio، ومن Settings > Plugins سطّب **Flutter** (هيسطّب Dart معاه).
3. من SDK Manager > SDK Tools علّم على **Android SDK Command-line Tools**.
4. في الترمنال: `flutter doctor --android-licenses` وبعدها `flutter doctor`.
5. نزّل Node.js (لازم لأدوات Firebase).

### 2) فتح المشروع
فك الضغط (في مسار من غير حروف عربي أو مسافات)، افتح الفولدر `kora` من Android Studio، وفي الـ Terminal:
```
flutter create . --org com.anu --project-name kora_booking --platforms android
flutter pub get
```
الأمر الأول بيعمل فولدر `android` ومش بيمسح الكود الموجود.

بعدها افتح `android/app/src/main/AndroidManifest.xml` وضيف فوق سطر `<application`:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

### 3) Firebase
1. من console.firebase.google.com اعمل Project جديد.
2. Authentication > Sign-in method > فعّل **Email/Password**.
3. Firestore Database > Create database (production mode).
4. في الترمنال:
```
npm install -g firebase-tools
firebase login
dart pub global activate flutterfire_cli
flutterfire configure
```
اختار المشروع و Android. ده بيكتب `lib/firebase_options.dart` الحقيقي.
(لو `flutterfire` مش متعرف، ضيف `%LOCALAPPDATA%\Pub\Cache\bin` للـ PATH.)

5. Firestore > Rules: الصق محتوى `firestore.rules` ودوس **Publish**. من غير الخطوة دي التطبيق هيقول مش مسموح.

**صور الملاعب (اختياري):** Firebase Storage بقى محتاج خطة Blaze (فيها بطاقة دفع).
لو فعّلتها الصق `storage.rules`. لو لأ، استخدم خانة "لينك صورة".

### 4) حسابات الأدمن وصاحب الملعب واليوزر
1. Project settings > Service accounts > **Generate new private key**.
2. سمّي الملف `serviceAccountKey.json` وحطه في `tool/seed/`. **متترفعوش على GitHub.**
3. شغّل:
```
cd tool/seed
npm install
node seed.mjs
cd ../..
```

| الدور | الإيميل | الباسورد |
|---|---|---|
| Admin | admin@kora.com | Admin@123456 |
| Owner | owner@kora.com | Owner@123456 |
| Player | player@kora.com | User@123456 |

دي باسوردات تجريبية مكتوبة في الكود، غيّرها لو الريبو public والمشروع فضل شغال.

بديل من غير السكريبت: اعمل حساب من التطبيق، ومن Firestore > users غيّر `role` لـ `admin`.

### 5) التشغيل
- Device Manager > Create Device (مثلًا Pixel 7)، أو وصّل موبايلك وفعّل USB debugging.
- اختار الجهاز من فوق ودوس ▶ (أو `flutter run`).
- الاختبارات: `flutter test`

### 6) ملف APK
```
flutter build apk --release
```
هتلاقيه في `build/app/outputs/flutter-apk/app-release.apk`.

### 7) الإشعارات (اختياري، محتاج Blaze)
```
cd functions && npm install && cd ..
firebase deploy --only functions --project YOUR_PROJECT_ID
```

### مشاكل شائعة
| المشكلة | الحل |
|---|---|
| `Run "flutterfire configure" first` | اعمل الخطوة 3 |
| `permission-denied` | انشر `firestore.rules` |
| خطأ `minSdkVersion` | في `android/app/build.gradle.kts` خلي `minSdk = 23` أو الرقم المطلوب في الرسالة |
| `pub get` فشل بسبب version | `flutter upgrade` وبعدها `flutter pub upgrade --major-versions` |

## GitHub
```
git init
git add .
git commit -m "Initial project"
git remote add origin <repo-url>
git push -u origin main
```
