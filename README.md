# Wakeup Alarm App

**React · Java · Capacitor · Cloud Firestore**

A mobile alarm application designed to prevent accidental dismissal by requiring cognitive or physical-movement challenges before an alarm can be stopped.

## Features

- **Challenge-to-dismiss flow:** Requires completing **math**, **memory**, or **logic** challenges before an alarm can be dismissed.
- **Physical-movement camera challenges:** Integrates **Android Camera APIs** and **Google Gemini API** for physical-movement / object-verification challenges and a challenge-to-dismiss flow designed to reduce accidental dismissal.
- **Persistent native Android alarms:** Uses **high-importance notification channels**, `WakeLock`, and **native Java audio loops** ([`AlarmSoundService.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java)) for persistent alarm behavior under Android power-management conditions.
- **Cloud sync:** Uses **Cloud Firestore** for storing alarms and dismissal records.

## Tech Stack

- **App Framework:** React, Capacitor
- **Native Android:** Java (Android Camera APIs, Notification Channels, Foreground Service & Audio Loops)
- **AI & Cloud:** Google Gemini API, Cloud Firestore

## Setup & Build

### Prerequisites
- Node.js (v18+)
- Android Studio & Android SDK (for Android builds)

### Run & Build
```sh
npm install
npm run build
npx cap sync android
npx cap open android
```

## Key Files

- [`src/components/AlarmRinging.tsx`](src/components/AlarmRinging.tsx) — Challenge-to-dismiss flow
- [`src/services/challengeService.ts`](src/services/challengeService.ts) — Math, memory, logic, and camera challenges
- [`src/firebase.ts`](src/firebase.ts) — Cloud Firestore configuration
- [`android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java) — High-importance notification channel and native audio loop
- [`android/app/src/main/java/com/wakeupalarm/app/AlarmScheduler.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmScheduler.java) — Alarm scheduling
