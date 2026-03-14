# 17 — Mobile Development

> **Mobile is where users spend 90% of their screen time.** Even if you're a full-stack web developer, you'll encounter mobile — whether building a companion app, a mobile-first product, or designing APIs that mobile clients consume. In 2026, AI accelerates mobile development dramatically, but you still need to understand the platform constraints, architecture patterns, and deployment realities.

---

## 1️⃣ Concept Explanation

### 1.1 Mobile Development Approaches

| Approach | Technology | How It Works | Pros | Cons |
|----------|-----------|-------------|------|------|
| **Native iOS** | Swift, SwiftUI | Compiles to iOS machine code | Best performance, full API access | iOS only, need Mac |
| **Native Android** | Kotlin, Jetpack Compose | Compiles to Android bytecode | Best performance, full API access | Android only |
| **Cross-Platform (Compiled)** | React Native, Flutter | Single codebase → native components | 90% code sharing, near-native perf | Platform quirks, larger bundle |
| **Cross-Platform (WebView)** | Ionic, Capacitor | Web app wrapped in a native shell | Web skills transfer directly | Web-like performance, limited native feel |
| **Progressive Web App (PWA)** | Standard web tech | Web app with offline + install capability | No app store, instant updates | Limited device API access, no app store distribution |

### 1.2 React Native (The Full-Stack Developer's Choice)

React Native is the most practical choice for full-stack developers in 2026 because:
- You already know React
- Share business logic and types with your Next.js web app
- Expo framework handles 90% of native complexity
- Large ecosystem and community

**Expo Architecture:**
```
┌─────────────────────────────────────────────┐
│              Your React Native App           │
│                                              │
│  TypeScript + React Components               │
│  Same React mental model as web              │
│                                              │
│  ┌────────────────────────────────────┐      │
│  │         Expo SDK                   │      │
│  │                                    │      │
│  │  Camera │ Location │ Notifications │      │
│  │  Auth   │ Storage  │ File System   │      │
│  │  Maps   │ Sensors  │ Payments      │      │
│  └────────────────────────────────────┘      │
│                                              │
│  ┌────────────────────────────────────┐      │
│  │       Expo Router                  │      │
│  │  File-based routing (like Next.js) │      │
│  └────────────────────────────────────┘      │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│           Native Bridge                       │
│                                              │
│  JavaScript ←→ Native iOS / Android APIs     │
│  (New Architecture: JSI, Fabric, TurboModules)│
└──────────────────────────────────────────────┘
```

### 1.3 Flutter (The Alternative)

Flutter uses Dart and renders everything with its own engine (Skia/Impeller), not native components:
- **Pros:** Beautiful UI, consistent across platforms, fast development, compiles to iOS/Android/Web/Desktop.
- **Cons:** Dart is a niche language, separate ecosystem from web, larger app size.
- **Best for:** Design-heavy apps where pixel-perfect consistency matters across platforms.

### 1.4 Mobile-Specific Concepts

**App Lifecycle:**
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Not      │────▶│ Active   │────▶│ Background│
│ Running  │     │(on screen)│    │ (suspended)│
└──────────┘     └────┬─────┘     └─────┬─────┘
      ▲               │                  │
      │               ▼                  │
      │         ┌──────────┐             │
      └─────────│ Terminated│◀────────────┘
                └──────────┘

Key implications:
- Save state before backgrounding (user might not return)
- Resume gracefully (restore scroll position, form data)
- Background tasks have limited time (iOS: ~30 seconds)
- Deep links must restore the correct screen
```

**Navigation Patterns:**
- **Stack Navigation:** Push/pop screens (like browser history). Most common.
- **Tab Navigation:** Bottom tabs for top-level sections (Home, Search, Profile).
- **Drawer Navigation:** Side menu, less common in 2026.
- **Modal Navigation:** Overlay screens for actions (compose, settings).

**Offline-First Architecture:**
```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│ User     │────▶│ Local DB     │────▶│ UI       │
│ Action   │     │ (SQLite/     │     │ Updates  │
└──────────┘     │  WatermelonDB│     │ Instantly│
                 │  AsyncStorage)│     └──────────┘
                 └──────┬───────┘
                        │ Sync when online
                        ▼
                 ┌──────────────┐
                 │ Remote API   │
                 │ (conflict    │
                 │  resolution) │
                 └──────────────┘
```

**Push Notifications:**
```
Your Server → Push Service (APNs/FCM) → Device → OS → Notification

Key concepts:
- Device tokens: Unique per device, can change (must update)
- APNs (Apple Push Notification service): iOS notifications
- FCM (Firebase Cloud Messaging): Android (and cross-platform)
- Silent notifications: Wake the app to sync data without alerting user
- Notification channels (Android): User controls notification categories
- Permission: iOS requires explicit permission. Ask at the right time!
```

**App Store Deployment:**
```
Development → TestFlight/Internal Testing → App Review → Production

Apple App Store:
- Review takes 1-3 days (or 24 hours for expedited)
- Strict guidelines: no web app wrappers (must use native features)
- 30% commission on in-app purchases (15% for small businesses)
- OTA updates for JS bundle (Expo Updates, CodePush)

Google Play Store:
- Review takes hours to 1 day
- Less strict guidelines
- 15% commission (first $1M), then 30%
- More flexibility with sideloading and alternative stores

Key insight: You can update JavaScript code over-the-air (OTA)
without going through app review. Only native code changes
require a new store submission.
```

### 1.5 Mobile Performance

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| **App Launch (Cold Start)** | < 2 seconds | Users abandon slow apps |
| **Frame Rate** | 60 FPS (16ms/frame) | Janky scrolling = uninstall |
| **App Size** | < 50 MB | Reduces download abandonment |
| **Memory Usage** | < 200 MB | OS kills background apps exceeding limits |
| **Battery Impact** | Minimal background activity | Users check battery usage |
| **Network Efficiency** | Minimize requests, cache aggressively | Mobile networks are unreliable |

### 1.6 Mobile Security

- **Certificate Pinning:** Verify the server certificate matches expected values. Prevents MITM attacks.
- **Keychain/Keystore:** Secure storage for tokens and sensitive data. Never store in AsyncStorage/SharedPreferences.
- **Biometric Auth:** Face ID, Touch ID, fingerprint — for sensitive operations.
- **Jailbreak/Root Detection:** Detect compromised devices for high-security apps.
- **Code Obfuscation:** Make reverse engineering harder (ProGuard for Android, Swift compiler for iOS).
- **App Transport Security (iOS):** Enforces HTTPS. No exceptions in production.

---

## 2️⃣ Why This Matters in Real Companies

### Product Reality
- 70%+ of internet traffic is mobile. "Desktop-first" is a shrinking strategy.
- App Store presence builds credibility and enables push notifications (highest engagement channel).
- Mobile users have higher engagement but shorter attention spans — UX matters more.

### Startup Strategy
- **Start web, add mobile:** Most SaaS starts as a web app. Mobile comes when you need engagement/notifications.
- **Expo + React Native:** Fastest path for a web team to ship mobile. Share types, API client, business logic with Next.js.
- **PWA first:** For some products (content sites, dashboards), a PWA avoids app store friction entirely.

### Enterprise
- Internal tools going mobile (field workers, warehouse, sales teams).
- MDM (Mobile Device Management) integration for corporate devices.
- Offline capability is critical — factory floors, remote sites, airplane mode.

---

## 3️⃣ Architecture Mental Model

### Full-Stack Web + Mobile Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Shared Layer (Monorepo)                 │
│                                                          │
│  packages/                                               │
│  ├── shared/          # Types, validation, constants     │
│  ├── api-client/      # Generated from OpenAPI spec      │
│  └── ui-primitives/   # Design tokens, base components   │
│                                                          │
│  apps/                                                   │
│  ├── web/            # Next.js web application           │
│  ├── mobile/         # Expo React Native app             │
│  └── api/            # Shared backend (NestJS/Express)   │
└─────────────────────────────────────────────────────────┘

Sharing Percentage:
- Types & validation: 100% shared
- API client logic: 100% shared
- Business logic: 80-90% shared
- UI components: 30-50% shared (React Native ≠ HTML)
- Navigation: 0% shared (different paradigms)
```

### State Management Architecture for Mobile

```
┌─────────────────────────────────────────────┐
│            UI Layer (React Components)       │
│                                              │
│  ┌──────────────┐  ┌────────────────────┐   │
│  │ Server State │  │ Client State       │   │
│  │ (TanStack    │  │ (Zustand/Jotai)    │   │
│  │  Query)      │  │                    │   │
│  │              │  │ - UI state         │   │
│  │ - API data   │  │ - Form state       │   │
│  │ - Caching    │  │ - Navigation state │   │
│  │ - Sync       │  │ - Local preferences│   │
│  └──────┬───────┘  └────────────────────┘   │
│         │                                    │
│         ▼                                    │
│  ┌──────────────────────────────────────┐   │
│  │ Persistence Layer                    │   │
│  │                                      │   │
│  │ AsyncStorage: Simple key-value       │   │
│  │ MMKV: Fast encrypted key-value       │   │
│  │ SQLite: Complex queries, offline DB  │   │
│  │ WatermelonDB: Reactive offline-first │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## 4️⃣ How AI Will Be Used Here

### AI-Accelerated Mobile Development

**Component Generation:**
```
"Build a React Native screen with Expo Router that shows a list of 
transactions, pull-to-refresh, infinite scroll, and a floating 
action button. Use NativeWind for styling."
```

**Navigation Setup:**
```
"Set up Expo Router with tab navigation: Home, Search, Profile. 
Each tab has its own stack navigator. Include a modal route for 
creating new items."
```

**Native Feature Integration:**
```
"Implement push notifications with Expo Notifications. Handle 
foreground, background, and killed-state notification taps. 
Navigate to the relevant screen based on notification data."
```

### What AI Struggles With in Mobile
- **Platform-specific bugs:** iOS keyboard avoidance, Android back button behavior.
- **Performance optimization:** AI may generate code that causes re-renders/jank. You must profile.
- **App Store compliance:** AI doesn't know current App Store guidelines. Review yourself.
- **Native module bridging:** When you need a native feature Expo doesn't support.

---

## 5️⃣ Common Engineering Mistakes

### Mistake 1: Ignoring Platform Conventions
```
WRONG: Same UI for iOS and Android
RIGHT: 
  - iOS: Large titles, swipe-back navigation, bottom sheets
  - Android: Material Design, back button, navigation drawer
  - Use Platform.select() for platform-specific behavior
  - React Native Paper (Material) or React Native Elements adapts per platform
```

### Mistake 2: Blocking the JS Thread
```
WRONG: Heavy computation on the JS thread → UI freezes
RIGHT:
  - Offload to native thread (Worklets with Reanimated)
  - Use InteractionManager.runAfterInteractions()
  - Batch operations, paginate lists
  - Use FlatList (not ScrollView) for long lists
  - Profile with Flipper/React DevTools
```

### Mistake 3: Not Testing on Real Devices
```
WRONG: "It works on the simulator"
RIGHT:
  - Test on low-end Android (memory, CPU constraints)
  - Test on different screen sizes
  - Test on slow networks (3G simulation)
  - Test battery impact
  - Test after backgrounding for hours
```

### Mistake 4: Requesting All Permissions at Launch
```
WRONG: App starts → asks for camera, location, notifications, contacts
RIGHT:
  - Ask permissions in context (camera when user taps camera button)
  - Explain why before asking ("We need your location to show nearby stores")
  - Handle denial gracefully — app must work without optional permissions
  - Never ask again immediately after denial
```

### Mistake 5: Not Planning for Offline
```
WRONG: App shows blank screen when no network
RIGHT:
  - Cache API responses (TanStack Query persister)
  - Show cached/stale data with "last updated" indicator
  - Queue mutations for when network returns
  - Detect connectivity state and inform user
  - Optimistic updates for better UX
```

---

## 6️⃣ Practical Exercises

### Exercise 1: Design a Mobile Architecture for a SaaS App
Your project management SaaS (web app exists) needs a mobile companion app:
- Must work offline (view and create tasks)
- Push notifications for task assignments and deadlines
- Real-time sync between web and mobile
- Share authentication with web app

Design the architecture including: data sync strategy, notification system, authentication flow, monorepo structure.

### Exercise 2: Design an Offline-First Mobile App
You're building a field inspection app for construction workers:
- Workers go to sites with poor/no connectivity
- Must capture photos, GPS coordinates, and inspection notes
- Sync to cloud when connectivity returns
- Must handle conflicts (supervisor edits on web while worker edits on mobile)

Design the offline architecture, sync protocol, and conflict resolution strategy.

### Exercise 3: Design a Mobile Notification System
Your e-commerce app needs notifications:
- Order confirmations, shipping updates, delivery alerts
- Personalized product recommendations (don't annoy users)
- Re-engagement notifications (haven't opened app in 7 days)

Design the notification architecture including: triggering logic, user preference management, delivery optimization, analytics.

---

## 7️⃣ Real Production Examples

### Instagram (React Native Migration)
- Migrated parts of the app to React Native while keeping core feed native.
- **Key Learning:** Hybrid approach works. Use React Native for features that iterate quickly (settings, profiles), keep performance-critical parts native (camera, feed).

### Discord (React Native)
- Built mobile app with React Native, sharing significant code with their web (React) app.
- **Architecture:** Custom native modules for voice chat (performance-critical), React Native for everything else.
- **Key Learning:** Audio/video is always native. UI can be cross-platform.

### Shopify (React Native)
- Rebuilt their flagship mobile app in React Native.
- **Key Reason:** Faster iteration speed. One team ships iOS + Android simultaneously.
- **Scale:** Used by millions of merchants worldwide.

### Uber (Native → Cross-Platform)
- Started native, moved some features to cross-platform for speed.
- **Key Architecture:** Shared business logic layer, platform-specific UI where needed.
- **Key Learning:** At Uber's scale, performance wins over developer velocity for core experiences.

---

## 8️⃣ Resources

### Documentation
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Expo Documentation | Expo | Docs | docs.expo.dev |
| React Native Documentation | Meta | Docs | reactnative.dev |
| Flutter Documentation | Google | Docs | flutter.dev/docs |
| Apple Human Interface Guidelines | Apple | Docs | developer.apple.com/design/human-interface-guidelines |
| Material Design Guidelines | Google | Docs | m3.material.io |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| React Native in 2026 | Theo - t3.gg | Video | youtube.com/@t3dotgg |
| Expo Tutorials | Expo | Video Series | youtube.com/@expo_dev |
| Flutter Course | Maximilian Schwarzmüller | Course | youtube.com/@academind |
| Mobile System Design | ByteByteGo | Video | youtube.com/@ByteByteGo |

### Engineering Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| React Native at Instagram | Instagram Engineering | Blog | engineering.fb.com |
| Shopify's React Native Journey | Shopify Engineering | Blog | shopify.engineering |
| How Discord Uses React Native | Discord Engineering | Blog | discord.com/blog |
| Flutter at Google Scale | Google Engineering | Blog | medium.com/flutter |

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| *React Native in Action* | Nader Dabit | Book | manning.com |
| *Flutter in Action* | Eric Windmill | Book | manning.com |

---

## Summary

```
Mobile Development Knowledge Hierarchy:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Level 1: Platform Fundamentals
  └── App lifecycle, navigation patterns, platform conventions

Level 2: Cross-Platform Development
  └── React Native + Expo, code sharing with web, monorepo setup

Level 3: Mobile-Specific Challenges
  └── Offline, push notifications, performance, deep linking

Level 4: Production Mobile
  └── App Store deployment, OTA updates, crash reporting, analytics

Level 5: Advanced Patterns
  └── Offline-first, real-time sync, native modules, white-labeling
```

**The key insight:** Mobile development in 2026 is about choosing the right level of abstraction. Expo + React Native gives a full-stack web developer 80% of native capability with 20% of the complexity. Know when that's enough and when you need to drop to native.
