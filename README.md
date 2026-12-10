# Eatzy

Campus food ordering and recommendation app for KMUTT. Built with React Native (Expo SDK 57) and Supabase.

## Requirements

- macOS with Xcode and an iOS Simulator (or Android Studio with an emulator)
- Node.js 20 or later, plus npm
- Git

## Installation

1. Clone the repository

   ```bash
   git clone https://github.com/LilEurey/Eatzy.git
   cd Eatzy
   ```

2. Install dependencies

   ```bash
   npm install
   ```

3. Configure environment variables: create a file named `.env.local` in the project root with the values from the project team:

   ```
   EXPO_PUBLIC_SUPABASE_URL=
   EXPO_PUBLIC_SUPABASE_ANON_KEY=
   EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY=
   GOOGLE_MAPS_API_KEY=
   ```

   The backend (Supabase database, auth, edge functions) is already hosted, so you don't need to set up a server.

4. Build and run the app (a development build, which this app needs instead of Expo Go)

   ```bash
   EXPO_NO_PUSH=1 npx expo run:ios
   ```

   For Android, run `npx expo run:android`. The first build takes several minutes. After that, start the dev server with `npx expo start`.

## Using the app

| Role    | How to sign in |
|---------|----------------|
| Student | Google sign-in |
| Vendor  | "Vendor login" on the login screen (account created by an admin) |
| Admin   | "Admin login" on the login screen |

Student flow: set dietary preferences, browse recommendations, add a dish to the cart, choose a pickup time, pay with Campus Wallet, and track the order.

## Tests and lint

```bash
npm test
npm run lint
```
