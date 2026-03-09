# iOS Development Build for Physical Device
## Guide based on Expo official documentation

---

## Prerequisites

Before starting, you must have:

- **Apple Developer Account** — paid membership at [developer.apple.com](https://developer.apple.com) ($99/year)
- **Developer Mode enabled** on your iPhone (iOS 16 and above)
  - Go to **Settings → Privacy & Security → Developer Mode → Turn On**
- **EAS CLI installed and logged in**
  ```bash
  npm install -g eas-cli
  eas login
  ```

---

## Step 1 — Register Your iOS Device

Run this command inside your project directory:

```bash
eas device:create
```

Follow the prompts:
- Confirm your Expo account
- Enter your **Apple ID**
- Select **"Website"** — this generates a registration URL

Open the URL on your iPhone browser → tap **Download Profile** → go to **Settings** and install the profile.

---

## Step 2 — Create the Development Build

Make sure your `eas.json` has the development profile:

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    }
  }
}
```

Then build:

```bash
eas build --platform ios --profile development
```

During the build you will be prompted to:
- Set your **iOS bundle identifier** (e.g. `com.yourname.appname`)
- Log in to your **Apple account**
- Generate a new **Apple Distribution Certificate**
- Select which **registered device(s)** to install the build on

---

## Step 3 — Install the Build on Your Device

Two ways to install:

**Option A — Expo Orbit (recommended)**
- Connect iPhone to your Mac via USB
- Open **Expo Orbit** app
- Select your device
- Click **"Open with Orbit"** on the EAS dashboard

**Option B — QR Code**
- On EAS dashboard → Build artifact → click **Install**
- A QR code appears
- Scan with your iPhone camera → tap the link → install

---

## Step 4 — Run the App

Start the dev server:

```bash
npx expo start
```

On your iPhone:
- Open the installed dev build app
- Log in with your Expo account
- Tap **"Fetch development servers"**
- Select your running server from the list

---

## Key Things to Remember

| Item | Detail |
|------|--------|
| Apple Developer Account | Required — $99/year |
| Developer Mode | Must be enabled on iOS 16+ |
| Build format | `.ipa` for physical devices |
| Provisioning profile | Must be installed on device before building |
| Push notifications | Only work on physical device, not simulator |
| Distribution Certificate | EAS generates automatically on first build |

---

## Summary

```
Register Apple Developer Account ($99/year)
      ↓
Enable Developer Mode on iPhone
      ↓
Run eas device:create → install provisioning profile
      ↓
Run eas build --platform ios --profile development
      ↓
Install .ipa on device via Orbit or QR code
      ↓
Run npx expo start → connect from device
      ↓
Push notifications work ✅
```