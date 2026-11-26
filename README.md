# Not: Notes & Reminders

A lightweight notes app with reminders, built with **React Native**, **Expo** and **TypeScript**. Notes are stored securely on the device, organised into folders, searchable, and can trigger local reminder notifications.

![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue)

## Features

- **Create, edit and delete notes** with a simple card layout
- **Folders** to group related notes
- **Instant search** across your notes
- **Reminders**: schedule local notifications on a dedicated Android "Task Reminders" channel
- **On-device secure storage** with `expo-secure-store` (no account or server needed)
- **Over-the-air updates** through `expo-updates`

## Tech stack

React Native, Expo SDK 54, Expo Router, TypeScript, Zustand (state), expo-notifications, expo-secure-store, React Native Paper.

## Getting started

```bash
git clone https://github.com/novasec-spec/Not.git
cd Not
npm install
npx expo start
```

Open the project in [Expo Go](https://expo.dev/go) or press `a` for an Android emulator.

> Notification behaviour is most reliable in a [development build](https://docs.expo.dev/develop/development-builds/introduction/) or an installed APK.

### Build an APK

```bash
npm install -g eas-cli
eas build -p android --profile preview
```

## Project structure

```
app/          # Screens (Expo Router)
components/   # NoteCard, SearchBar and shared UI
store/        # Zustand note and folder store
lib/          # Secure storage helpers
types/        # Note, Folder and settings types
not.js        # Notification channel, permissions and scheduling helpers
sendnot.js    # Script for sending a test push notification via the Expo Push API
```

## Author

Built by [John Munga (novasec-spec)](https://github.com/novasec-spec).
