# Saylani Rider System

One system with two separately managed applications:

- `backend/` — the existing Saylani Manager Next.js backend and its PostgreSQL integration. This is the single backend and source of truth.
- `rider-mobile/mobile/` — the Expo React Native Rider app. It calls the Manager APIs and never connects directly to PostgreSQL.

The Manager web application continues to use its existing browser session cookies. Native Rider sessions use the Manager mobile-auth routes and secure token storage on the device.

## Local setup

1. Install Node.js 20.9 or newer and npm.
2. Configure `backend/.env.local` from `backend/.env.example`. Set the existing development database connection and `AUTH_SECRET` only in this ignored file. Do not copy credentials into mobile environment files.
3. In `rider-mobile/mobile/.env`, set `EXPO_PUBLIC_API_URL` to `http://<computer-LAN-IP>:3000` for Expo Go on the same Wi-Fi, or to the deployed Manager HTTPS origin. This is a public API URL, not a secret.
4. Install backend packages in `backend/` with `npm ci` and mobile packages in `rider-mobile/mobile/` with `npm ci`.
5. Start the Manager backend from `backend/` using `npm run dev`.
6. Start Expo from `rider-mobile/mobile/` with `npx expo start --go --lan` and open the QR code in Expo Go.

For Android emulator use the host address reachable from that emulator. Do not use a local IP in an APK intended for release.

## Database safety

The native login flow requires `backend/database/migrate_mobile_sessions.sql`. This migration is additive and is **not confirmed as applied**. Apply it only to an approved development/staging database after verifying the target and backup; do not apply it to production without explicit approval. Its rollback file drops the table and signs out native sessions.

Do not run `seed_demo.sql` against production. Real Rider login and mobile/web round-trip testing still require an approved Rider test account and environment.

## Checks

From `backend/`:

```powershell
npm run lint
npx tsc --noEmit
npm run test:mobile-auth
npm run test:rider-cash
npm run test:rider-ui
npm run test:rider-notifications-ui
npm run build
```

From `rider-mobile/mobile/`:

```powershell
npx expo-doctor
npx expo export --platform android
```

An Expo export verifies the JavaScript Android bundle; it does not generate an APK.

## Android APK

`rider-mobile/mobile/eas.json` has an internal `preview` profile that builds an APK. Before building, link the app to the owner's EAS project and configure the EAS `production` environment with:

- `EXPO_PUBLIC_API_URL` — deployed Manager backend HTTPS URL.
- `EXPO_PUBLIC_PRIVACY_POLICY_URL` — published privacy policy HTTPS URL.
- `EXPO_PUBLIC_EAS_PROJECT_ID` — linked EAS project UUID.

Then run from `rider-mobile/mobile/`:

```powershell
npx eas-cli build --platform android --profile preview
```

The profile rejects missing or placeholder release settings. No APK is included in this repository; EAS credentials and an actual cloud build are still required.

## Notifications and release limits

The app currently supports the authenticated in-app task notification feed. Remote push delivery has not been integrated into the Manager backend and is not claimed as working. Before publishing, complete the migration and real-account acceptance tests, publish the privacy policy, verify release environment settings, and test an installed APK on a physical Android device.
