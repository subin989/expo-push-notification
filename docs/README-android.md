# Expo Push Notification Flow
## Integration Guide

---

## Architecture Overview

```mermaid
flowchart TD
    A([User Opens App]) --> B[Login]
    B --> C[Request Notification Permission]
    C --> D{Permission Granted?}
    D -- No --> E([Notifications Disabled])
    D -- Yes --> F[Get ExpoPushToken]
    F --> G[Save Token to Backend DB]

    G --> H([Any Event Triggered\ne.g. approval, message, order update])
    H --> I[POST to your backend API]
    I --> J[Save Event to DB]
    J --> K[Fetch User PushToken from DB]
    K --> L[Call Expo Push API\nhttps://exp.host/--/api/v2/push/send]

    L --> M{Expo Servers}
    M -- Android --> N[FCM\nFirebase Cloud Messaging]
    M -- iOS --> O[APNs\nApple Push Notification Service]

    N --> P([Android Device\nReceives Notification ✅])
    O --> Q([iOS Device\nReceives Notification ✅])

    P --> R{User Taps Notification?}
    Q --> R
    R -- Yes --> S[Navigate to Relevant Screen]
    R -- No --> T[Notification Dismissed]
```

---

## What We Manage vs What Expo Manages

```mermaid
flowchart LR
    subgraph WE ["We Handle"]
        A[Get ExpoPushToken\nin app]
        B[Save token\nto your DB]
        C[Call Expo Push API\nfrom backend]
    end

    subgraph EXPO ["Expo Handles Automatically"]
        D[FCM - Android]
        E[APNs - iOS]
        F[Token Management]
        G[Delivery Retries]
        H[Platform Differences]
    end

    WE --> EXPO
```

---

## Required Config Files

### `app.json` — Required in your project
Add the following to your `app.json`:
- `expo-notifications` under plugins
- `android.package` — your app's unique package name (e.g. `com.yourname.appname`)
- `extra.eas.projectId` — auto-added after running `eas init`

This file lives in your project and is committed to your repo.

---

### `google-services.json` — Required for build only
- Download from **Firebase Console → Project Settings → General tab → scroll down to "Your Apps" → click your Android app → Download google-services.json**
- Place it in your **project root**
- EAS uses it internally during the build process
- You do **not** write any Firebase code — it's just needed for the Android build to work
- ⚠️ This file should start with `"project_info": {` — if it starts with `"type": "service_account"` you have downloaded the **wrong file**

---

### Service Account JSON (Firebase Private Key) — One-time setup only
- Download from **Firebase Console → Project Settings → Service Accounts tab → Generate new private key**
- Used **only once** during `eas credentials` setup — upload it via terminal under **FCM V1**
- After upload, **delete this file from your project** — it contains a private key and must not be committed to git
- You **never reference this file** in your app code — EAS stores it on their servers

---

## Setup Checklist

| Step | Task | Where |
|------|------|-------|
| 1 | Create Expo account | expo.dev |
| 2 | Run `eas login` | Terminal |
| 3 | Run `eas init` | Terminal |
| 4 | Enable FCM V1 in Firebase | Firebase Console |
| 5 | Run `eas credentials` → upload Service Account JSON | Terminal |
| 6 | Run `eas build --profile development --platform android` | Terminal |
| 7 | Install APK on device | Device |
| 8 | Get & save ExpoPushToken on login | App code |
| 9 | Store token in DB per user | Backend |
| 10 | Call Expo Push API on any event | Backend |

---

## Key Rules

- Always **update token on every login** — tokens can change
- Handle **null tokens** — user might deny permission
- For **multiple devices** per user, store an array of tokens
- Token format is always `ExponentPushToken[xxxxxx]`
- No need to touch **Firebase SDK**, **FCM**, or **APNs** directly — Expo handles it all
- Works for **any event** — approvals, messages, orders, alerts, reminders, etc.

---

## Summary

```
Any event happens in your app
     ↓
Your Backend → Expo Push API (exp.host)
     ↓
Expo Servers → FCM (Android) / APNs (iOS)
     ↓
Device → Notification ✅
```

> You never touch Firebase or APNs directly. Expo sits in the middle and handles everything, regardless of your use case.