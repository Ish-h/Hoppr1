# Hoppr — Campus Ride-Sharing App

## Overview
Hoppr is a mobile app (React Native + Expo) connecting college students with auto-rickshaw drivers. Students create ride rooms with a date/time scheduler to split fares; drivers toggle online/offline, accept rooms, and their live location is tracked. Includes full dark/light mode support and profile screens for both roles.

## Tech Stack
- **Frontend**: React Native + Expo Router (file-based routing)
- **Backend**: Express.js (TypeScript), port 5000
- **State**: AsyncStorage (local persistence) + React Context with 3s polling
- **Fonts**: Poppins (Google Fonts via @expo-google-fonts/poppins)
- **Icons**: @expo/vector-icons (Ionicons)
- **Maps**: react-native-maps@1.18.0 (pinned, native only — platform-specific components)
- **Theme**: ThemeContext (dark/light, AsyncStorage-persisted under `hoppr_theme`)

## Color Palette (Light / Dark)
- Primary: Sage Green `#6B8F71` / `#7CA882`
- Background: `#F5F7F2` / `#1C1C1E`
- Cards: `#FFFFFF` / `#2C2C2E`
- Driver Accent: Amber `#E8A838`
- Text: Deep Charcoal `#2C2C2E` / `#F2F2F7`

## App Structure
```
app/
  _layout.tsx              # Root layout with providers (ThemeProvider added)
  index.tsx                # Auth gate — redirects by role
  (auth)/
    _layout.tsx
    login.tsx
    role-select.tsx
    register-student.tsx
    register-driver.tsx
  (student)/
    _layout.tsx
    index.tsx              # Dashboard: avatar → profile, My Rooms, Available Rooms, Nearby Autos
    create-ride.tsx        # New ride room form with AM/PM date/time picker
    notifications.tsx      # In-app notification inbox (theme-aware)
    profile.tsx            # User profile + dark/light toggle + logout
    room/[id].tsx          # Room detail: manage, close, track, fare split (theme-aware)
    tracking/[id].tsx      # Live driver tracking (TrackingMapView)
  (driver)/
    _layout.tsx
    index.tsx              # Online toggle (persisted), ride requests, earnings
    profile.tsx            # Driver profile + dark/light toggle + logout

context/
  AuthContext.tsx          # Auth: login, register (student/driver), logout
  RideRoomsContext.tsx     # Rooms: CRUD, auto-close by scheduledDateTime, driver status
  ThemeContext.tsx         # Dark/light mode, persisted to AsyncStorage

components/
  TrackingMapView.native.tsx  # react-native-maps (iOS/Android)
  TrackingMapView.web.tsx     # Fallback for web

constants/
  colors.ts                # LightColors + DarkColors + Colors (alias for light)

services/
  mockData.ts              # Mock nearby autos
```

## Data Storage (AsyncStorage)
- `hoppr_users` — all user accounts
- `hoppr_session` — current session user ID
- `hoppr_rooms` — ride rooms (includes `scheduledDateTime` for auto-close)
- `hoppr_notifications` — per-user notifications
- `hoppr_driver_statuses` — driver online/offline status per driverId `{ [id]: boolean }`
- `hoppr_theme` — `"light"` | `"dark"`

## Ride Room Lifecycle
`open` → `closed` (owner closes manually OR auto-closes at `scheduledDateTime`) → `driver_coming` (driver accepts) → `active` (journey starts) → `completed` (fare entered)

## Key Features
- **Auto-close**: Rooms auto-close at `scheduledDateTime` via 3s polling in RideRoomsContext
- **Date/time picker**: Custom AM/PM hour/minute picker in create-ride (Today/Tomorrow/+N days + HH:MM AM/PM)
- **Profile screens**: Student and driver both have profile screens (via avatar tap) with dark/light mode and logout
- **Dark/light mode**: Full theme support via `useThemeColors()` across all main screens
- **Driver availability**: Online/offline toggle persisted to AsyncStorage; offline drivers don't see requests
- **Live tracking**: "Track Live" banner appears prominently when driver is coming or journey is active
- **Fare splitting**: Owner enters total, auto-split, notifies all riders

## Workflows
- `Start Backend`: `npm run server:dev` — port 5000
- `Start Frontend`: `npm run expo:dev` — port 8081
