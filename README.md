# React Native Boilerplate

A minimal starting point for Expo apps, with TypeScript, routing, Tailwind styling and a folder structure already set up.

## What's set up

- React Native 0.81 and Expo SDK 54
- TypeScript in strict mode, with import aliases
- Expo Router for file-based navigation
- NativeWind for Tailwind CSS styling
- ESLint with Expo's rules
- Axios and Zustand installed, ready for API calls and state

This is a base version. The files in `src/` are empty placeholders that show where code should go, so there are no ready-made components yet.

## Get started

You need Node.js.

```bash
git clone https://github.com/Sujit-Thapa/React-Native-Boilerplate-Base-Version.git my-app
cd my-app
npm ci
npx expo start
```

Before you build your own app from it:

- Change `name`, `slug` and `scheme` in `app.json`.
- Add your app icon and splash images to `assets/images/`, using the file names in `app.json`. They aren't included, so Expo shows a missing icon warning until you do.

## Project structure

```text
app/              Screens and navigation
src/
  components/     Shared UI components
  constants/      Colours and themes
  hooks/          Custom hooks
  services/       API and storage
  store/          App state
  types/          Shared types
  utils/          Helpers and validation
```

## Import aliases

| Alias | Folder |
| --- | --- |
| `@/` | `src/` |
| `@components/` | `src/components/` |
| `@constants/` | `src/constants/` |
| `@hooks/` | `src/hooks/` |
| `@services/` | `src/services/` |
| `@utils/` | `src/utils/` |

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the development server |
| `npm run ios` | Open in the iOS simulator |
| `npm run android` | Open in an Android emulator |
| `npm run web` | Open in a browser |
| `npm run lint` | Check the code with ESLint |
