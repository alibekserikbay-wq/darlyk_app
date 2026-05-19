# Darlyk

`Darlyk` is a Flutter + Firebase MVP for deposit-free apartment rentals in Kazakhstan.

The core app flow now works end-to-end:

- sign in with Google or email/password via Firebase Auth
- keep the user logged in after restart
- store users, apartments, guarantees, contracts, and email jobs in Firestore
- let landlords create, read, update, and delete apartment listings
- let renters open an apartment, pass KYC, simulate Kaspi Pay, and generate a signed digital contract
- let landlords see incoming signed contracts inside the app

## What is a README

A `README.md` file is the main project guide in a GitHub repository.  
It explains what the project does, how to run it, how to configure it, and what technologies it uses.

## Tech Stack

- Flutter
- Firebase Auth
- Cloud Firestore
- Firebase Storage
- Google Sign-In
- Firebase Trigger Email extension

## Project Structure

```text
lib/
  app/
  core/
    theme/
  data/
    services/
  features/
    apartments/
    auth/
    dashboard/
    guarantees/
    home/
    profile/
    shared/
```

## Firestore Collections

```text
users/{uid}
apartments/{apartmentId}
guarantees/{guaranteeId}
contracts/{contractId}
mail/{mailId}
```

## Firebase Setup

### 1. Create Firebase project

Create a Firebase project named something like `darlyk-app`.

### 2. Add Android app

Use this package name:

```text
com.darlyk.app
```

Download `google-services.json` and place it here:

```text
android/app/google-services.json
```

### 3. Enable Authentication

In Firebase Console:

- enable `Email/Password`
- enable `Google`

For Google Sign-In, add your SHA-1 and SHA-256 fingerprints in Firebase project settings.

### 4. Create Firestore database

Create Firestore in production or test mode.

Recommended starter rules for MVP:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /apartments/{apartmentId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null
        && request.resource.data.ownerId == request.auth.uid;
    }

    match /guarantees/{guaranteeId} {
      allow read, write: if request.auth != null;
    }

    match /contracts/{contractId} {
      allow read, write: if request.auth != null;
    }

    match /mail/{mailId} {
      allow create: if request.auth != null;
      allow read, update, delete: if false;
    }
  }
}
```

### 5. Create Storage

Enable Firebase Storage because avatar upload uses it.

Starter rules:

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /avatars/{userId}/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### 6. Install Trigger Email extension

Install Firebase extension:

```text
Trigger Email
```

Use the `mail` collection as the extension collection path.

The app already writes welcome email jobs into:

```text
mail/
```

### 7. Optional but recommended indexes

If Firestore asks for indexes, create them for:

- `apartments` ordered by `createdAt desc`
- `guarantees` filtered by `renterId` and ordered by `createdAt desc`
- `contracts` filtered by `ownerId` and ordered by `createdAt desc`
- `contracts` filtered by `renterId` and ordered by `createdAt desc`

## Local Run

```bash
flutter pub get
flutter run
```

## Generate App Icon

```bash
dart run flutter_launcher_icons
```

## Build APK

If your local Java is not configured, use Android Studio JDK:

```bash
JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home" flutter build apk --debug
```

For release:

```bash
JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home" flutter build apk --release
```

## GitHub Publishing

1. Create a new repository on GitHub.
2. Initialize git if needed.
3. Commit the project.
4. Push to GitHub.

Example:

```bash
git init
git add .
git commit -m "Build Darlyk Firebase MVP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/darlyk.git
git push -u origin main
```

## Main Defense Checklist Covered

- Firebase Auth with Google
- Firebase Auth with email/password
- Firestore as main database
- registration email job for Firebase Trigger Email
- session persistence
- apartment CRUD
- guarantee CRUD
- digital contract creation
- custom Android icon
- consistent branding
- responsive screens

## Important Note

The Egov, Kaspi Pay, and insurance integrations are implemented here as a functional MVP flow with Firestore state changes, not with real external production APIs.  
For a real public launch, those integrations must be connected to official providers.
