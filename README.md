# SnowMates

SnowMates is a small winter experience for making a snowman with a friend, partner, or family member. The main page uses a front-facing 2.5D illustration and a large accessory picker.

**Live site:** [https://snowmates-845e1.web.app/](https://snowmates-845e1.web.app/)

## Features

- Solo snowman builder with hats, scarves, faces, noses, buttons, mittens, decorations, lights, and colours.
- Together rooms with anonymous Firebase sign-in and Realtime Database syncing.
- Snowman name and two signatures, plus a tall story image that can be downloaded or shared from supported browsers.
- Day and night scenes, with optional whimsical sound.
- Responsive accessory panel and local look persistence.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Keep the development server running while testing. Room invites for other people require the hosted HTTPS site.

## Firebase

The browser app uses Firebase web configuration in `index.html`. Web app configuration is client-side; do not add service account keys or other server credentials to this repository. Anonymous Authentication must be enabled, and Realtime Database rules are in `database.rules.json`.

Build and deploy Hosting plus the database rules with:

```sh
npm run build
firebase deploy --only hosting,database
```

## Project notes

The live experience is the standalone `index.html` page served and built by Vite. The `src/` directory contains an earlier React Three Fiber prototype and is not the page currently used by `index.html`.
