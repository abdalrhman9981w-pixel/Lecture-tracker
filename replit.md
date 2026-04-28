# Lecture Tracker

A mobile-first Expo app (Arabic UI) for jotting down each day's lectures offline and auto-syncing them to a user-owned Notion database when the device is online.

## Artifacts

- `artifacts/lectures` — Expo Router app (mobile primary, web preview supported), preview path `/`.
- `artifacts/api-server` — default scaffold; **not used** by the lectures app (frontend-only build).
- `artifacts/mockup-sandbox` — design canvas scaffold (unused).

## Features

- **Google sign-in** via Clerk (Replit-managed, white-label). Required on app launch.
- **Today screen**: empty input slots; each filled line auto-saves to a local queue.
- **Offline-first**: lectures persist via `AsyncStorage`; nothing is lost without network.
- **Auto-sync**: when network comes back online and Notion settings are configured, pending lectures are uploaded to the user's Notion database via `https://api.notion.com/v1/pages`. Manual sync button is also available.
- **History**: archive grouped by date with sync status badges (pending / synced / failed).
- **Settings**: stores the Notion integration token in `expo-secure-store`, lists databases the integration has access to, lets the user pick the target database, and detects the title/date properties automatically.

## Stack

- Expo SDK 54, Expo Router, React Native 0.81, React Compiler enabled.
- `@clerk/expo` with `tokenCache` from `@clerk/expo/token-cache`; OAuth via `useSSO({ strategy: "oauth_google" })` and `expo-auth-session` (`scheme: lectures`).
- `@react-native-async-storage/async-storage` for the lecture queue and saved Notion schema.
- `expo-secure-store` for the Notion token (per-user secret).
- `@react-native-community/netinfo` to drive auto-sync triggers.
- Inter font (4 weights), `@expo/vector-icons` (Feather) for all icons.

## Notion integration (user-supplied)

Notion is **not** a Replit native integration on the free tier, so users bring their own credentials:

1. Create an Internal Integration at <https://www.notion.so/my-integrations> and copy its secret.
2. Open the target database page in Notion → menu → "Add connections" → grant the integration access.
3. Paste the secret into Settings; the app calls `POST /v1/search` to list databases, then `GET /v1/databases/:id` to detect the title and (optional) date property names. New rows are created with `POST /v1/pages`.

## Environment variables

Provisioned by `setupClerkWhitelabelAuth()`:

- `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` (server-side)
- `VITE_CLERK_PUBLISHABLE_KEY` (unused in this artifact)
- The dev script forwards `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=$CLERK_PUBLISHABLE_KEY` to Metro.
- `scripts/build.js` also forwards `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY` and constructs `EXPO_PUBLIC_CLERK_PROXY_URL` for production bundles.

The Notion token is **never** sent to a Replit secret — it is stored only on-device via `expo-secure-store`.

## Source layout

```
artifacts/lectures/
  app/
    _layout.tsx                # Providers (Clerk, Settings, Lectures, Query, Keyboard, GestureHandler)
    index.tsx                  # Auth gate (redirects to /(auth)/sign-in or /(home))
    (auth)/_layout.tsx
    (auth)/sign-in.tsx         # Google OAuth via useSSO
    (home)/_layout.tsx         # Tabs (auth gate via Redirect)
    (home)/index.tsx           # Today's empty slots
    (home)/history.tsx         # Grouped archive
    (home)/settings.tsx        # Notion token + database picker + sign out
  contexts/
    SettingsContext.tsx        # Token (SecureStore) + Notion schema (AsyncStorage)
    LecturesContext.tsx        # Queue, persist, sync, auto-sync trigger
  hooks/useNetwork.ts          # NetInfo wrapper
  lib/notion.ts                # listDatabases, fetchDatabaseSchema, createLecturePage
  constants/colors.ts          # Cream / emerald scholarly palette
```
