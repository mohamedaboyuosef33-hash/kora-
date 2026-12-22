# Kora Booking

A football pitch booking app for Alexandria, built with Flutter and Firebase for our Mobile Programming course at Alexandria National University.

## What it does

**Players** can search pitches, check the location and weather, book an hour and cancel up to 2 hours before it. They can also upload a transfer receipt, look for extra players, chat with the owner and leave a rating.

**Pitch owners** add their pitches, accept or reject booking requests and see their confirmed total.

**Admins** approve new pitches, block users and follow bookings and stats.

Two people can't book the same pitch at the same hour: each slot has one document ID, and the Firestore rules refuse to overwrite it.

## Built with

Flutter, Provider, Firebase (Auth, Firestore, Storage), Open-Meteo, OpenStreetMap and Google ML Kit.

## Running it

You need Flutter, Android Studio and Node.js.

1. Get the packages (the first command is only needed if the Android build files are missing):
   ```
   flutter create . --org com.anu --project-name kora_booking --platforms android
   flutter pub get
   ```
2. Add `<uses-permission android:name="android.permission.INTERNET"/>` above `<application` in `android/app/src/main/AndroidManifest.xml`.
3. Create a Firebase project, enable Email/Password sign-in and create a Firestore database.
4. Run `flutterfire configure`, then publish `firestore.rules` from the Firebase console.
5. Run `flutter run`.

Photo upload needs Firebase Storage (Blaze plan). Without it, paste an image link instead.

## Demo data

Put your `serviceAccountKey.json` in `tool/seed/` (never commit it), then:

```
cd tool/seed
npm install
node seed.mjs
```

This creates sample pitches and three test accounts (admin, owner and player). Their logins are in `seed.mjs`. Change them if the project stays online.

## Tests and APK

```
flutter test
flutter build apk --release
```

## Team

- [Name]
- [Name]
- [Name]
