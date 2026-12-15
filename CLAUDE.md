# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Expo/React Native mobile application. Prioritize mobile-first patterns, performance, and cross-platform compatibility.

It runs in a **development build** (`expo-dev-client`) — Expo Go is NOT supported and must never be suggested: the app pre-installs native modules, and the Expo Go app in the stores lags behind the SDK.

## The product documents (`docs/`)

When this folder has a `docs/PRD.md`, it is the app's product requirements: **what** the app is, who it's for and what version one does. `docs/BUILD_PLAN.md` is the build broken into milestones (`- [ ]` / `- [x]`, in order; a milestone tagged "(needs development build)" uses something the web preview can't show). Read both before building a feature, and stay consistent with them: the PRD says WHAT, this file says HOW, and where they disagree about what to build, the PRD wins. Don't edit the PRD unless asked. When you finish a milestone, tick it (`- [ ]` → `- [x]`) and change nothing else in the plan: the ticks are how progress is tracked. `docs/BUILD_STEPS/` holds the instructions for each build step, when there are any; `docs/design/` (gitignored) holds a downloaded design, if there is one.

## Production is not a place you run things

The app has a development backend (the Supabase running in Docker from the API repo next door) and a production one (the hosted Supabase project). You may READ production in a limited sense — check whether an environment variable or secret exists, look at a build's status — and SET a secret when the user explicitly asks. You must NEVER run scripts, one-off commands or SQL against the production database, and never point a local run at it with production keys in `.env`. Schema changes reach production only as migration files in the API repo, shipped by a release. If a task seems to need production data, stop and ask.

## The app's identity — set once

`app.json` ships with placeholders: `name`, `slug`, `scheme` (`yourappname`) and `ios.bundleIdentifier` / `android.package` (`com.yourcompany.yourappname`). Naming the app is the first task on a new project, and then those values are left alone — the bundle id is **permanent** once anything has been built or submitted, and the `scheme` is what the links site's `site.config.json` (`appScheme`) and every deep link rely on. `extra.eas.projectId` is written by `eas init` — never by hand. The `version` fields stay at `0.0.1` until you ship: bump them for a release, never for a build.

**Never write `CFBundleURLTypes` under `ios.infoPlist`.** Anything set there replaces the URL types Expo generates at prebuild, and that generated list is where the app's own `scheme` (and the bundle id) are registered — so a hand-written block silently drops the `scheme`, and every `yourappname://` link, including the links site's "Open app" buttons, stops working on iOS while Google sign-in carries on as if nothing happened. Register extra schemes with the top-level `scheme` (it takes an array) or, for Google sign-in, the `@react-native-google-signin/google-signin` plugin's `iosUrlScheme`, which already adds the reversed client ID. Check with `npx expo config --type introspect` that `ios.infoPlist.CFBundleURLTypes` lists the `scheme`.

## Documentation Resources

When working on this project, **always consult the official Expo documentation** available at:

- **https://docs.expo.dev/llms.txt** - Index of all available documentation files
- **https://docs.expo.dev/llms-full.txt** - Complete Expo documentation including Expo Router, Expo Modules API, development process
- **https://docs.expo.dev/llms-eas.txt** - Complete EAS (Expo Application Services) documentation
- **https://docs.expo.dev/llms-sdk.txt** - Complete Expo SDK documentation
- **https://reactnative.dev/docs/getting-started** - Complete React Native documentation

These documentation files are specifically formatted for AI agents and should be your **primary reference** for:

- Expo APIs and best practices
- Expo Router navigation patterns
- EAS Build, Submit, and Update workflows
- Expo SDK modules and their usage
- Development and deployment processes

### Expo's own skills

`.claude/skills/` holds Expo's official skills, copied from [expo/skills](https://github.com/expo/skills) (MIT, plugin 1.17.11, commit 6ec5639): `expo-overview` routes to the rest — `expo-router`, `expo-ui`, `expo-native-ui`, `expo-animation`, `expo-data-fetching`, `expo-dev-client`, `expo-upgrade`, `eas-app-stores`, `eas-update`, `eas-workflows` and more. They load on their own; nothing to install. They are copied rather than installed as Expo's Claude Code plugin on purpose: the plugin also registers the Expo MCP server and usage telemetry, and this project uses neither (nor Expo's experimental `@expo/agent-cli`, which the copies have stripped) — so don't install the plugin or add an Expo MCP server, and don't send feedback to Expo (`submit-expo-feedback`). When a task matches a skill, use it; where a skill and this file disagree, this file wins (no Expo Go, ever; the bundle id is permanent; production is not a place you run things).

## SDK version

Expo SDK 57 — React Native 0.86, React 19.2.3. To move to a newer SDK, use the `expo-upgrade` skill (or `npx expo install expo@^<sdk>.0.0 --fix`, then `npx expo-doctor`), then make a new development build. An SDK upgrade is native code, so it is never done mid-feature.

iOS: EAS builds SDK 57 on its `sdk-57` image (Xcode 26.6) by default. Leave `eas.json` without an `ios.image`, and don't set `enableSceneSupport` in `expo-build-properties`: an app built with Xcode 27 needs the scene life cycle to launch on iOS 27, and on SDK 57 that switch still loses cold-start deep links (the email-confirmation and password-reset links). SDK 58 is where scene support is the default and that bug is fixed — moving to Xcode 27 means moving to SDK 58.

## Project Structure

```
/
├── app/                       # Expo Router file-based routing
│   ├── (auth)/                # Sign-in flow, pushed from Profile → "Sign in"
│   │   ├── sign-in.tsx        # Sign-in method selection (Google/Apple/email)
│   │   ├── email-auth.tsx     # Email sign in/sign up screen
│   │   ├── verify-email.tsx   # Waiting for the confirmation link (only when email confirmation is on)
│   │   └── _layout.tsx        # Auth stack layout (returns to Profile once signed in)
│   ├── (tabs)/                # Tab-based navigation — open to everyone
│   │   ├── index.tsx          # Home screen (public; a generic placeholder: a mosaic that builds itself, over a centred intro)
│   │   ├── profile.tsx        # Profile screen (signed-out state holds the "Sign in" button)
│   │   ├── edit-profile.tsx   # Edit profile screen (signed-in only)
│   │   └── _layout.tsx        # Tabs layout
│   ├── email-confirmed.tsx    # Where the confirmation link opens on Android (the links host is the app's); finishes sign-in, goes to Profile
│   └── _layout.tsx            # Root layout with providers; no auth guard — screens check `user` themselves
├── src/
│   ├── components/            # Shared React components
│   │   ├── ui/                # UI primitives (Button, Input, Text, Avatar, Card, ListGroup/ListRow, Segmented, NavBar)
│   │   ├── navigation/        # TabBar — the floating glass pill passed to <Tabs tabBar={…}>
│   │   ├── forms/             # Form components (FormInput with react-hook-form)
│   │   └── error/             # Error boundaries (ErrorBoundary, ScreenErrorBoundary)
│   ├── features/              # Feature-based modules
│   │   ├── auth/              # Authentication: the auth store + providers/
│   │   │   ├── providers/     # Sign-in adapters (google, apple, password) → one credential → Supabase; signIn({ provider }) resolves 'signed-in' | 'cancelled'; google.web.ts makes the Google button explain itself in the web preview (the library has no free web build)
│   │   │   └── pendingConfirmation.ts # An email sign-up awaiting its link (confirmation on): in-memory password, tryComplete → 'signed-in' | 'not-yet' | 'lost', resend, abandon
│   │   ├── notifications/     # Push registration: startPushSync() (root layout) keeps this device's token in step with the session; signOut awaits unregisterPushBeforeSignOut()
│   │   └── profile/           # Owns the public.users row: useProfile(user) (profile, displayName, rename), seedProfileFromProvider (UPDATE-only)
│   ├── hooks/                 # Global custom hooks (useColors, useIsDark, useShadows, useTabBarPadding — the tab bar floats, screens pad under it)
│   ├── lib/                   # Libraries and utilities
│   │   ├── env.ts             # Env reading + `backendConfigured` (the app runs without a backend)
│   │   ├── embed.ts           # Web build inside a phone-shaped iframe: `?insets=top,bottom` → safe-area insets; posts the colour scheme to the parent
│   │   ├── api.ts             # deleteAuthUser — TWO ways, `ACCOUNT_DELETION` picks: the delete_own_account RPC (default; store-ready with no server) or DELETE /auth/users/me on the Python API (the lesson's endpoint); + apiFetch for the Python API
│   │   ├── notifications.ts   # expo-notifications + the `devices` table (permission, token, save/remove); used by features/notifications
│   │   ├── notifications.web.ts # Its web twin: no-ops, so expo-notifications never loads in a browser — keep the exports in step
│   │   ├── feedback.ts        # Action feedback: errorMessage(error), notify(title, message), confirm({…}) → Promise<boolean>. Screens import this, never Alert
│   │   ├── dialog.ts          # Its phone adapter (Alert) — import feedback.ts, not this
│   │   ├── dialog.web.ts      # Its web twin: window.alert / window.confirm, since Alert does nothing in a browser — keep the exports in step
│   │   ├── supabase.ts        # Supabase client configuration
│   │   ├── supabaseFetch.ts   # The client's fetch: auth calls get a 15 s limit and a plain message instead of hanging (a Claude Code hint on web — the preview — and "check your internet connection" on phones); queries and uploads untouched
│   │   ├── queryClient.ts     # TanStack Query configuration
│   │   ├── theme.ts           # Theme colors, spacing, typography, radii, shadows
│   │   └── validations/       # Zod validation schemas
│   ├── stores/                # Global Zustand stores (themeStore)
│   └── types/                 # TypeScript type definitions
├── assets/                    # Static assets (images, fonts)
├── app.json                   # Expo configuration
├── eas.json                   # EAS Build/Submit configuration
└── package.json               # Dependencies and scripts
```

## Auth Model

The home tab is public; sign-in lives in the Profile tab. There is no route
guard — a screen that needs a user checks `useAuthStore().user` itself (see
`edit-profile.tsx`). Every sign-in method goes through `signIn({ provider })`
(`'google'`, `'apple'`, or `'password'` with email and password): it resolves
`'signed-in'` or `'cancelled'` and throws only for real failures. A new
provider is an adapter in `src/features/auth/providers/`, not a new store
action. The store keeps no loading flag: each screen tracks its own pending
state (local state, or `useMutation`), so one button's spinner never shows on
another. The app also boots with no backend configured (`.env`
still holding its `<…>` placeholders, or no `.env`): `backendConfigured` in
`src/lib/env.ts` is false, the Supabase client throws a clear error only when
first used, and Profile explains that Supabase needs connecting before sign-in.

**Email confirmation ships OFF** (the API repo's `supabase/config.toml`
`enable_confirmations = false`, and the hosted project's "Confirm email"
toggle): sign up, and you're in. The app is nevertheless complete for the day
it is switched on — nothing here needs changing: `signUp` then resolves
`'awaiting-confirmation'` instead of `'signed-in'`, and
`src/features/auth/pendingConfirmation.ts` holds the sign-up (the password in
memory only, the email readable via `usePendingConfirmationEmail()`).
`app/(auth)/verify-email.tsx` waits for the link: `tryCompleteConfirmation()`
resolves `'signed-in'`, `'not-yet'` or `'lost'` (a cold start forgot the
password: sign in by hand), plus `resendConfirmation()` and
`abandonConfirmation()` ("sign in another way"). The link lands
on the links site's `/email-confirmed` page (`EXPO_PUBLIC_LINKS_URL`, see
`src/lib/links.ts`) — or opens `app/email-confirmed.tsx` on Android, which
claims the whole links host. Password-reset links go to the same site's
`/reset-password`. With no links URL set, both redirects are omitted and
Supabase falls back to its Site URL, which is right while everything is
local.

## Native code means a rebuild

A development build is compiled once per device and then only `npm start` is needed — until a package with **native code** is added, which means a new build (`eas build --profile development`, or `npm run ios` / `npm run android` locally). So:

- Prefer what's already installed (see Installed Libraries — `expo-image-picker`, `expo-blur`, `expo-notifications`, `@expo/ui` and the rest are pre-built into every development build so a feature never forces a rebuild). Pure-JS libraries can be added freely.
- Install with `npx expo install <package>`, never plain `npm install` for runtime packages — it picks versions compatible with this SDK.
- Don't add a native package on someone's behalf mid-feature: build the feature with what's installed, and say which package it would need.
- Ship with `eas build --profile production` (bump `version` in `app.json` first), then submit. `eas.json` holds the profiles.

## Before you call a change done

`npm run typecheck` (`tsc --noEmit`) passes, `npm run lint` is clean and `npm test` is green. A screen that doesn't compile is not a feature.

### Tests

Jest with the `jest-expo` preset (config in `package.json`, native-module mocks in `jest.setup.js`). Tests sit next to the module they cover, in `__tests__/` (`src/features/auth/__tests__/pendingConfirmation.test.ts`), and test it through its interface: mock what sits behind the seam (`@/src/lib/supabase`, `@/src/lib/notifications`), never the module's own internals. A module that keeps state at module level (push registration) is loaded fresh per test with `jest.resetModules()`. Test the rules that would break quietly — outcomes, ordering, what is never written — not the screens' layout. Never put tests under `app/`: Expo Router treats every file there as a route.

## Supabase Backend & Migrations

This mobile app relies on a **separate Supabase repository** containing database migrations and backend configuration.

### Locating the Supabase Repository

The Supabase folder is NOT in this repository. Look for it in an adjacent repository in the parent folder:

1. If this repo is named `myproject-mobile`, check for `myproject-api` one level up
2. The naming convention is typically the same project name with `-api` suffix
3. Look for a `supabase/` folder containing `migrations/` directory

Example structure:
```
parent-folder/
├── myproject-mobile/     ← This repository
└── myproject-api/        ← Supabase repository
    └── supabase/
        ├── migrations/   ← Database migrations
        ├── config.toml
        └── seed.sql
```

### Before Making Database Changes

**Always confirm with the user** that you have identified the correct Supabase repository before:
- Reading or modifying migrations
- Generating TypeScript types from the schema
- Making any database-related changes

The `src/types/database.ts` file in this repo is generated from the Supabase schema and should stay in sync with the migrations. Never edit it by hand — after a migration is applied locally, regenerate it from the API folder: `npx supabase gen types typescript --local > ../<this repo>/src/types/database.ts`.

### Files and uploads (Supabase Storage)

Files live in Storage, not in the database. The bucket and its rules are a migration in the API repo (see its `CLAUDE.md`); on this side:

- Every file goes at a path inside the user's own folder: `${user.id}/avatar.jpg` — the policies depend on it.
- Upload with `supabase.storage.from(bucket).upload(path, body, { upsert: true, contentType })` where `body` is an **ArrayBuffer** (`await fetch(uri).then((r) => r.arrayBuffer())`). Never a Blob or FormData from React Native — that uploads empty files on some devices.
- Keep uploads small (`expo-image-picker`'s `quality` ≈ 0.7, `allowsEditing` for a square crop), overwrite with `upsert` so versions don't pile up, and append `?v=${Date.now()}` to a replaced image's URL so it isn't served from cache.
- Public buckets (avatars) are read by public URL; private ones through signed URLs.

## Component Architecture

### UI Primitives (`src/components/ui/`)

Reusable, theme-aware building blocks used across the entire application:

- `Button` - Pressable button with variants (primary, secondary, outline, ghost, danger)
- `Input` - Text input with label, error, and hint support
- `Text` - Typography component with variants (h1 = the large title, h2, h3, body, bodySmall, caption, label, mono)
- `Avatar` - User avatar: photo, or initials / a person glyph on an accent wash
- `Card` - Surface container with the card radius, a hairline edge and one soft shadow; give it `onPress` and it becomes a tile that dips when pressed
- `ListGroup` / `ListRow` - The iOS inset grouped list (Settings-style): an uppercase header, rows on one rounded surface separated by hairlines; rows take a `subtitle`, a `detail`, a `leading` icon chip (`LEADING_SIZE` wide), a chevron, a `tone` (accent / danger) and `onPress`
- `Segmented` - The iOS segmented control: a pill track with a thumb that slides to the selected option
- `NavBar` - The glass navigation bar that fades in once a screen's top scrolls away (title optional); screens pass it the `scrollY` shared value from `useAnimatedScrollHandler`

**Usage**: Import from `@/src/components/ui`:
```tsx
import { Button, Text, Input, Avatar, Card, ListGroup, ListRow, Segmented, NavBar } from '@/src/components/ui'
```

### Native controls (`@expo/ui`)

`@expo/ui` renders real SwiftUI views on iOS and Jetpack Compose views on Android. The template's own primitives above stay the default for the app's look; reach for `@expo/ui` when a feature needs a **native control** they don't cover — a switch, slider, picker, date/time picker, bottom sheet, context menu, checkbox, collapsible section.

- Import from the universal entry, `@expo/ui` — it picks SwiftUI or Compose per platform and has a web fallback, so the web build (the phone-shaped preview) keeps working.
- Native views live inside a `Host`: `<Host matchContents><Switch … /></Host>`. Pass `colorScheme` and `seedColor={colors.accent}` from `useColors()` so the control follows the app's theme instead of the platform default.
- The drop-in community replacements (`@expo/ui/community/datetime-picker`, `/bottom-sheet`, `/picker`, `/slider`, `/segmented-control`, `/menu`, …) are the pick over installing `@react-native-community/*` packages — they're already in the build.
- `@expo/ui/swift-ui` and `@expo/ui/jetpack-compose` are the full platform toolkits (with `/modifiers`). They don't render on web, so use them only in `.ios.tsx` / `.android.tsx` files with a fallback beside them.
- Docs: https://docs.expo.dev/versions/latest/sdk/ui/

### Form Components (`src/components/forms/`)

Form-specific components integrated with react-hook-form:

- `FormInput` - Input wrapper with react-hook-form Controller integration

### Error Boundaries (`src/components/error/`)

Error handling components:

- `ErrorBoundary` - Generic error boundary
- `ScreenErrorBoundary` - Screen-level error boundary wrapper

**Always wrap screen components with ScreenErrorBoundary**:
```tsx
export default function MyScreen() {
  return (
    <ScreenErrorBoundary screenName="My Screen">
      <MyScreenContent />
    </ScreenErrorBoundary>
  )
}
```

### Screen-Specific Components

For components that are only used within a single screen, define them within the screen file itself rather than creating separate files. Only extract to `src/components/` when a component is reused across multiple screens.

## Theme System & Style Guidelines

### CRITICAL: Centralized Theme Enforcement

**All colors, spacing, typography, and border radius values MUST come from `src/lib/theme.ts`**. This ensures visual consistency and makes theme changes propagate throughout the app.

**NEVER use inline colors or hardcoded style values without explicit user approval.**

### Theme Structure (`src/lib/theme.ts`)

```tsx
// Colors (light and dark mode) — the iOS system palette: a white background
// with warm-grey #F5F4F1 surfaces (light), black with #1C1C1E surfaces (dark);
// secondary / tertiary / border are translucent so they sit on any surface.
export const lightColors = {
  background, surface, text, secondary, tertiary,
  border,        // hairline separators
  edge,          // the barely-there outline around a card
  primary, onPrimary,
  accent, accentSoft,   // accent ships monochrome (the text colour) — put the brand colour here; accentSoft = a soft wash of it: avatar washes, chips
  danger, warning, success, onDanger, overlay,
  glassNav, glassTab,   // translucent fills over the blur (NavBar, tab bar)
  segmentTrack, segmentThumb,
  mosaic, onMosaic, mosaicSheen,   // decoration only: four hues + glyph + sheen for the home mosaic and Profile's icon chips
}
export const darkColors = { ... }

// Spacing scale
export const spacing = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 }

// Typography scale
export const fontSize = { xs: 12, sm: 14, base: 17, lg: 18, xl: 24, '2xl': 28, '3xl': 32, '4xl': 40 }   // 4xl: display moments only
export const fontWeight = { normal: '400', medium: '500', semibold: '600', bold: '700' }
// The typefaces: Plus Jakarta Sans for text and controls, Bricolage Grotesque (`display`)
// for titles — Text h1 / h2. One font file per weight, loaded in app/_layout.tsx.
// Set a weight with `...typeface.semibold` (a fontFamily), never fontWeight — Android
// ignores fontWeight on a custom font.
export const typeface = { normal, medium, semibold, bold, display }

// A mono face for version numbers / code
export const fontFamily = { mono }

// Border radius scale — `card` for every grouping surface, `control` for
// buttons and inputs, `sm` / `md` for small things, `full` for pills and circles
export const borderRadius = { sm: 8, md: 12, control: 14, card: 26, full: 9999 }

// Shadows — a soft card elevation and a tighter one for small raised tiles,
// deeper in dark mode; read via useShadows()
export const shadows = { light: { card, tile }, dark: { card, tile } }
```

### Accessing Theme Colors

Use the `useColors()` hook to get theme-aware colors:

```tsx
import { useColors } from '@/src/hooks/useColors'

function MyComponent() {
  const colors = useColors()
  // colors.background, colors.text, colors.accent, etc.
}
```

### Style Pattern: `createStyles` Function

Follow this pattern for all component and screen styles:

```tsx
import { useMemo } from 'react'
import { StyleSheet } from 'react-native'
import { useColors } from '@/src/hooks/useColors'
import { spacing, fontSize, borderRadius, type Colors } from '@/src/lib/theme'

const createStyles = (colors: Colors) =>
  StyleSheet.create({
    container: {
      flex: 1,
      backgroundColor: colors.background,
      padding: spacing.lg,
    },
    title: {
      fontSize: fontSize.xl,
      color: colors.text,
    },
    card: {
      backgroundColor: colors.surface,
      borderRadius: borderRadius.card,
      borderColor: colors.edge,
    },
  })

function MyComponent() {
  const colors = useColors()
  const styles = useMemo(() => createStyles(colors), [colors])

  return <View style={styles.container}>...</View>
}
```

### Forbidden Practices

The following are **NOT ALLOWED** without explicit user approval:

1. **Inline color values**: `backgroundColor: '#fff'` or `color: 'red'`
2. **Hardcoded spacing**: `padding: 16` instead of `padding: spacing.md`
3. **Hardcoded font sizes**: `fontSize: 14` instead of `fontSize: fontSize.sm`
4. **Hardcoded border radius**: `borderRadius: 8` instead of `borderRadius: borderRadius.sm`
5. **Direct StyleSheet.create without theme colors**: Always use the `createStyles(colors)` pattern

### Acceptable Exceptions (with justification)

- `flex: 1`, `flexDirection`, `alignItems`, `justifyContent` - layout properties
- `width: '100%'`, `height: '100%'` - relative sizing
- `position`, `top`, `left`, `right`, `bottom` - positioning
- Shadows as one `boxShadow` string (`'0 8px 48px rgba(0, 0, 0, 0.1)'`), which draws the same on iOS, Android and web — never the deprecated `shadowColor` / `shadowOpacity` / `shadowRadius` / `shadowOffset` / `elevation` props. Likewise `pointerEvents` goes in the style, not as a prop.
- `opacity` values for disabled states

## Development Guidelines

### Code Style & Standards

- **TypeScript First**: Use TypeScript for all new code with strict type checking
- **Naming Conventions**: Use meaningful, descriptive names for variables, functions, and components
- **Self-Documenting Code**: Write clear, readable code that explains itself; only add comments for complex business logic or design decisions
- **React 19 Patterns**: Follow modern React patterns including:
  - Function components with hooks
  - Enable React Compiler
  - Proper dependency arrays in useEffect
  - Memoization when appropriate (useMemo, useCallback)
  - Error boundaries for better error handling

### Adding a screen

1. A tab goes in `app/(tabs)/` and is listed in `app/(tabs)/_layout.tsx` (Profile stays last); anything else goes where it belongs in `app/`.
2. Wrap the screen in `ScreenErrorBoundary`, draw its own `NavBar` (the stock header is off), and add `useTabBarPadding()` to a scrolling screen's bottom padding: the tab bar floats over the content.
3. Build it from `src/components/ui` and the theme's tokens (`createStyles(colors)` + `useMemo`). Screen-only pieces stay in the screen file.
4. Give it its loading, empty and error states, and keep it working on the web build (see "Native code means a rebuild" and `.web.ts` twins like `src/lib/notifications.web.ts`).
5. Report failures, confirm that an action worked, and ask before a destructive one through `src/lib/feedback.ts` (`notify`, `await confirm({ title, message, confirmText, destructive })`, `errorMessage(error)` for whatever a `catch` caught) — never `Alert.alert` directly: it is a no-op on the web build, so the message is lost and a confirmation never resolves. A screen with its own inline notice (sign-in, email-auth) puts `errorMessage(error)` there instead.

### Applying a design

A design (a Claude Design hand-off, a mock-up, a screenshot) is translated into this template, never pasted in: every value it uses goes into `src/lib/theme.ts`, keeping that file's exported names and shape, and `src/components/ui` is restyled to match while keeping its props. CSS px / rem become plain numbers, CSS shadows become the theme's `boxShadow` strings, and web fonts become `@expo-google-fonts` packages mapped in `typeface`. The brand colour goes in `accent` / `accentSoft`. A design that only shows light mode still gets a dark palette in the same character.

### Navigation & Routing

- Use **Expo Router** for all navigation
- Import `Link`, `router`, and `useLocalSearchParams` from `expo-router`
- Docs: https://docs.expo.dev/router/introduction/

### Import Aliases

Use the `@/` alias for imports from the project root:

```tsx
import { Button } from '@/src/components/ui'
import { useColors } from '@/src/hooks'
import { spacing } from '@/src/lib/theme'
```

### Installed Libraries

Use these libraries for their respective purposes. Do not introduce alternative libraries without explicit user approval. Libraries can be removed if their functionality is not needed.

| Purpose | Library | Notes |
|---------|---------|-------|
| Navigation | `expo-router` | File-based routing, import from `expo-router` |
| Images | `expo-image` | Always use instead of React Native's Image |
| Animations | `react-native-reanimated` | Native thread animations |
| Gestures | `react-native-gesture-handler` | Native gesture recognition |
| Storage | `@react-native-async-storage/async-storage` | Key-value persistence |
| Data Fetching | `@tanstack/react-query` | Server state, caching, configured in `lib/queryClient.ts` |
| State Management | `zustand` | Client state, stores in `src/stores/` |
| Forms | `react-hook-form` + `zod` | Form state + validation schemas in `lib/validations/` |
| Backend | `@supabase/supabase-js` | Auth, database, configured in `lib/supabase.ts` |
| Push Notifications | `expo-notifications` | Configured in `lib/notifications.ts`; the token's lifecycle is `src/features/notifications` |
| Icons | `@expo/vector-icons` | Use Ionicons or other included icon sets |
| Vector Graphics | `react-native-svg` | Gradients and custom shapes |
| Native controls | `@expo/ui` | SwiftUI / Jetpack Compose controls (switch, slider, pickers, bottom sheet, menus) inside a `Host` — see Native controls above |
| Glass surfaces | `expo-blur` | The blur under the floating tab bar and the `NavBar` (fills are the `glassTab` / `glassNav` theme tokens). Cards are opaque `surface`. |
| Social Auth | `@react-native-google-signin/google-signin`, `expo-apple-authentication` | Google and Apple sign-in |


## AI Agent Instructions

When working on this project:

1. **Always start by consulting the appropriate documentation**:

   - For general Expo questions: https://docs.expo.dev/llms-full.txt
   - For EAS/deployment questions: https://docs.expo.dev/llms-eas.txt
   - For SDK/API questions: https://docs.expo.dev/llms-sdk.txt

2. **Understand before implementing**: Read the relevant docs section before writing code

3. **Follow existing patterns**: Look at existing components and screens for patterns to follow

4. **Enforce theme consistency**: Never introduce inline colors or hardcoded style values without asking the user first
