# Wakeup Alarm App

**React · Java · Capacitor · Cloud Firestore**

A mobile alarm application for Android and Web designed to prevent accidental dismissal by requiring cognitive or physical-movement challenges before an alarm can be stopped.

## Features

- **Challenge-to-dismiss flow:** Requires completing **math**, **memory**, or **logic** challenges before an alarm can be dismissed.
- **Physical-movement camera challenges:** Integrates Android Camera APIs with local/AI-assisted object and movement verification so the user must physically get up and interact with their surroundings.
- **Persistent native Android alarms:** Uses high-importance notification channels (`IMPORTANCE_HIGH`), `AlarmManager` exact-alarm scheduling, `WakeLock`, and native Java audio loops ([`AlarmSoundService.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java)) to keep alarms reliable under Android Doze and power-management conditions.
- **Cloud sync & analytics:** Stores alarm schedules and dismissal stats in **Cloud Firestore** with Firebase Auth.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS
- **Mobile & Native Bridge:** Capacitor 8, Native Android (**Java**)
- **Backend & Storage:** Firebase (**Cloud Firestore**, Auth), local SQLite
- **Camera / AI Challenges:** Android Camera APIs, TensorFlow.js (COCO-SSD), Google Gemini API

## Setup & Build

### Prerequisites
- Node.js (v18+)
- Android Studio & Android SDK (for Android builds)

### Web Development
```sh
npm install
npm run dev
```

### Android Build (Capacitor + Java)
```sh
npm run build
npx cap sync android
npx cap open android
```

## Key Native & App Files

- [`src/components/AlarmRinging.tsx`](src/components/AlarmRinging.tsx) — Challenge-to-dismiss UI flow
- [`src/services/challengeService.ts`](src/services/challengeService.ts) — Math, memory, logic, and camera challenge logic
- [`src/firebase.ts`](src/firebase.ts) — Cloud Firestore and Auth configuration
- [`android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmSoundService.java) — High-importance foreground service, WakeLock, and audio loop
- [`android/app/src/main/java/com/wakeupalarm/app/AlarmScheduler.java`](android/app/src/main/java/com/wakeupalarm/app/AlarmScheduler.java) — Exact alarm scheduling
