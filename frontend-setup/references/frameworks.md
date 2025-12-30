# Framework Reference

Cascading question groupings for the 4-option limit. First ask category, then specific choice.

## Table of Contents
- [Framework Selection](#framework-selection)
- [Design Systems](#design-systems)
- [State Management](#state-management)
- [Data Fetching](#data-fetching)
- [Forms & Validation](#forms--validation)
- [Testing](#testing)
- [Authentication](#authentication)
- [Backend/BaaS](#backendbass)
- [Deployment](#deployment)
- [Additional Features](#additional-features)

---

## Framework Selection

### Web (11 options → cascading)

**Q1 - Family:**
| Option | Leads to |
|--------|----------|
| React-based | Q2: TanStack Start (Recommended), Vite, Next.js |
| Vue-based | Q2: Vite, Nuxt |
| Svelte-based | Q2: Vite, SvelteKit |
| Other | Q2: Angular, Solid/Qwik, Astro, Vanilla |

**Commands:**
| Framework | Command |
|-----------|---------|
| TanStack Start | `{pmx} create-start@latest {name}` |
| React (Vite) | `{pm} create vite@latest {name} -- --template react-ts` |
| Next.js | `{pmx} create-next-app@latest {name}` |
| Vue (Vite) | `{pm} create vite@latest {name} -- --template vue-ts` |
| Nuxt | `{pmx} nuxi@latest init {name}` |
| Svelte (Vite) | `{pm} create vite@latest {name} -- --template svelte-ts` |
| SvelteKit | `{pmx} sv create {name}` |
| Angular | `{pmx} @angular/cli@latest new {name}` |
| Solid | `{pm} create vite@latest {name} -- --template solid-ts` |
| Qwik | `{pm} create qwik@latest` |
| Astro | `{pm} create astro@latest` |
| Vanilla | `{pm} create vite@latest {name} -- --template vanilla-ts` |

### Mobile (5 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| React Native | Q2: Expo, Bare CLI |
| Flutter | Direct (no Q2) |
| Native | Q2: iOS, Android |

**Commands:**
| Framework | Command |
|-----------|---------|
| Expo | `{pmx} create-expo-app@latest {name}` |
| RN Bare | `{pmx} @react-native-community/cli@latest init {name}` |
| Flutter | `flutter create {name}` |
| iOS | Xcode → New Project |
| Android | Android Studio → New Project |

### Desktop (6 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Web-based | Q2: Tauri, Electron |
| Cross-platform native | Q2: Flutter Desktop, .NET MAUI |
| Platform-specific | Q2: Qt, SwiftUI |

**Commands:**
| Framework | Command |
|-----------|---------|
| Tauri | `{pm} create tauri-app@latest` |
| Electron | `{pm} create electron-vite@latest` |
| Flutter | `flutter create {name}` |

### Cross-Platform (4 options - fits limit)

| Option | Command |
|--------|---------|
| Flutter (all) | `flutter create {name}` |
| Expo (mobile + web) | `{pmx} create-expo-app@latest {name}` |
| Tauri v2 | `{pm} create tauri-app@latest` |
| RN + RN Web | `{pmx} create-expo-app@latest {name}` |

---

## Design Systems

### React / React Native Web (9 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Tailwind-based | Q2: shadcn/ui, Tailwind only, Headless UI |
| Component library | Q2: MUI, Chakra, Mantine, Ant Design |
| Unstyled / None | Q2: Radix Primitives, None |

**Install commands:**
| System | Install |
|--------|---------|
| shadcn/ui | See shadcn.md |
| Tailwind | `{pm} install -D tailwindcss postcss autoprefixer && {pmx} tailwindcss init -p` |
| Headless UI | `{pm} install @headlessui/react tailwindcss` |
| MUI | `{pm} install @mui/material @emotion/react @emotion/styled` |
| Chakra UI | `{pm} install @chakra-ui/react @emotion/react @emotion/styled framer-motion` |
| Mantine | `{pm} install @mantine/core @mantine/hooks` |
| Ant Design | `{pm} install antd` |
| Radix | `{pm} install @radix-ui/react-*` |

### React Native Mobile (7 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Tailwind-based | Direct: NativeWind |
| Component library | Q2: Paper, Tamagui, Gluestack, RN Elements |
| Minimal / None | Q2: Dripsy, None |

**Install:**
| System | Install |
|--------|---------|
| NativeWind | `{pm} install nativewind tailwindcss` |
| Paper | `{pm} install react-native-paper` |
| Tamagui | `{pm} install tamagui` |
| Gluestack | `{pm} install @gluestack-ui/themed` |
| RN Elements | `{pm} install @rneui/themed @rneui/base` |
| Dripsy | `{pm} install dripsy` |

### Vue (8 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Full component library | Q2: Vuetify, Quasar, Element Plus |
| Lightweight library | Q2: PrimeVue, Naive UI |
| Utility / None | Q2: Headless UI, Tailwind only, None |

**Install:**
| System | Install |
|--------|---------|
| Vuetify | `{pm} install vuetify` |
| Quasar | `{pm} install quasar @quasar/extras` |
| PrimeVue | `{pm} install primevue` |
| Naive UI | `{pm} install naive-ui` |
| Element Plus | `{pm} install element-plus` |
| Headless UI | `{pm} install @headlessui/vue` |

### Svelte (6 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Tailwind-based | Q2: Skeleton, shadcn-svelte, DaisyUI |
| Other / None | Q2: Carbon, Tailwind only, None |

### Angular (5 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Material-based | Q2: Angular Material, NG-ZORRO |
| Other library | Direct: PrimeNG |
| Utility / None | Q2: Tailwind, None |

### Flutter (4 options - fits limit)

| Option |
|--------|
| Material 3 (default) |
| Cupertino (iOS) |
| FluentUI |
| Custom |

---

## State Management

### React / React Native (8 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Minimal | Q2: Zustand, Jotai, Context only |
| Full-featured | Q2: Redux Toolkit, MobX, Recoil |
| Server + Client | Direct: TanStack Query + Zustand |
| None | Direct |

**Install:**
| Library | Install |
|---------|---------|
| Zustand | `{pm} install zustand` |
| Jotai | `{pm} install jotai` |
| TanStack Query | `{pm} install @tanstack/react-query` |
| Redux Toolkit | `{pm} install @reduxjs/toolkit react-redux` |
| Recoil | `{pm} install recoil` |
| MobX | `{pm} install mobx mobx-react-lite` |

### Vue (4 options - fits limit)

| Option | Install |
|--------|---------|
| Pinia (Recommended) | `{pm} install pinia` |
| Vuex | `{pm} install vuex` |
| Composables only | - |
| None | - |

### Flutter (6 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Reactive | Q2: Riverpod, Provider |
| Event-driven | Q2: BLoC, Redux |
| Simple | Q2: GetX, MobX |

### Angular (5 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Redux-style | Direct: NgRx |
| Built-in | Q2: Signals, Services + RxJS |
| External | Direct: Akita |
| None | Direct |

### Svelte (3 options - fits limit)

| Option |
|--------|
| Svelte Stores (built-in) |
| Nanostores |
| None |

---

## Data Fetching

### JS Frameworks (9 options → cascading)

**Q1 - Type:**
| Option | Leads to |
|--------|----------|
| Query libraries | Q2: TanStack Query, SWR, RTK Query |
| GraphQL | Q2: Apollo Client, urql |
| Type-safe/RPC | Direct: tRPC |
| Simple HTTP | Q2: Axios, Fetch API |
| None | Direct |

**Install:**
| Library | Install |
|---------|---------|
| TanStack Query | `{pm} install @tanstack/react-query` |
| SWR | `{pm} install swr` |
| RTK Query | Included with Redux Toolkit |
| Apollo | `{pm} install @apollo/client graphql` |
| urql | `{pm} install urql graphql` |
| tRPC | `{pm} install @trpc/client @trpc/server @trpc/react-query` |
| Axios | `{pm} install axios` |

### Flutter (5 options → cascading)

**Q1 - Type:**
| Option | Leads to |
|--------|----------|
| HTTP clients | Q2: Dio, http package |
| Code generation | Q2: Retrofit, Chopper |
| GraphQL | Direct: graphql_flutter |

---

## Forms & Validation

### Forms - React (4 options - fits limit)

| Option | Install |
|--------|---------|
| React Hook Form | `{pm} install react-hook-form` |
| Formik | `{pm} install formik` |
| TanStack Form | `{pm} install @tanstack/react-form` |
| None | - |

### Forms - Vue (3 options - fits limit)

| Option | Install |
|--------|---------|
| VeeValidate | `{pm} install vee-validate` |
| FormKit | `{pm} install @formkit/vue` |
| None (v-model) | - |

### Forms - Svelte (3 options - fits limit)

| Option | Install |
|--------|---------|
| Superforms | `{pm} install sveltekit-superforms` |
| Felte | `{pm} install felte` |
| None | - |

### Validation (6 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| TypeScript-first | Q2: Zod, Valibot |
| Schema-based | Q2: Yup, Joi |
| Decorator-based | Direct: class-validator |
| None | Direct |

**Install:**
| Library | Install |
|---------|---------|
| Zod | `{pm} install zod` |
| Yup | `{pm} install yup` |
| Valibot | `{pm} install valibot` |
| Joi | `{pm} install joi` |
| class-validator | `{pm} install class-validator class-transformer` |

---

## Testing

### Web (6 options → cascading)

**Q1 - Scope:**
| Option | Leads to |
|--------|----------|
| Unit + Integration | Q2: Vitest + TL, Jest + TL |
| E2E | Q2: Playwright, Cypress |
| Full coverage | Direct: Vitest + Playwright |
| None | Direct |

**Install:**
| Setup | Install |
|-------|---------|
| Vitest + TL | `{pm} install -D vitest @testing-library/react @testing-library/jest-dom` |
| Jest + TL | `{pm} install -D jest @types/jest @testing-library/react` |
| Playwright | `{pm} init playwright@latest` |
| Cypress | `{pm} install -D cypress` |

### React Native (5 options → cascading)

**Q1 - Scope:**
| Option | Leads to |
|--------|----------|
| Unit | Direct: Jest + RNTL |
| E2E | Q2: Detox, Maestro |
| Full coverage | Direct: Jest + Detox |
| None | Direct |

### Flutter (5 options → cascading)

**Q1 - Scope:**
| Option | Leads to |
|--------|----------|
| Unit + Widget | Direct: flutter_test |
| Integration | Direct: integration_test |
| E2E | Direct: Patrol |
| Full coverage | Direct: All above |
| None | Direct |

---

## Authentication

### All Platforms (8 options → cascading)

**Q1 - Approach:**
| Option | Leads to |
|--------|----------|
| Managed service | Q2: Clerk, Auth.js |
| BaaS auth | Q2: Supabase, Firebase, Amplify |
| Self-hosted | Q2: Lucia, Custom JWT |
| None / Later | Direct |

**Install:**
| Provider | Install |
|----------|---------|
| Auth.js | `{pm} install next-auth` or `{pm} install @auth/core` |
| Clerk | `{pm} install @clerk/nextjs` |
| Supabase | `{pm} install @supabase/supabase-js` |
| Firebase | `{pm} install firebase` |
| Amplify | `{pm} install aws-amplify` |
| Lucia | `{pm} install lucia` |

---

## Backend/BaaS

### All Platforms (7 options → cascading)

**Q1 - Type:**
| Option | Leads to |
|--------|----------|
| Full BaaS | Q2: Supabase, Firebase, Appwrite |
| Real-time focused | Direct: Convex |
| AWS ecosystem | Direct: Amplify |
| Self-hosted | Direct: PocketBase |
| None | Direct |

**Install:**
| Service | Install |
|---------|---------|
| Supabase | `{pm} install @supabase/supabase-js` |
| Firebase | `{pm} install firebase` |
| Convex | `{pm} install convex` |
| Appwrite | `{pm} install appwrite` |
| Amplify | `{pm} install aws-amplify` |
| PocketBase | `{pm} install pocketbase` |

---

## Deployment

### Web (8 options → cascading)

**Q1 - Type:**
| Option | Leads to |
|--------|----------|
| Serverless platform | Q2: Vercel, Netlify, Cloudflare |
| Full platform | Q2: Railway, Fly.io, Amplify |
| Self-hosted | Direct: Docker |
| None / Later | Direct |

### Mobile (4 options - fits limit)

| Option |
|--------|
| Expo EAS |
| App Store + Play Store |
| Fastlane |
| None / Later |

### Desktop (4 options - fits limit)

| Option |
|--------|
| Auto-updater |
| Manual builds |
| App stores |
| None / Later |

---

## Additional Features

### Multi-select bundles (13 options → bundles)

**Q1 - Bundle:**
| Option | Includes |
|--------|----------|
| Common | i18n, Dark mode, Path aliases, Absolute imports |
| DevOps | CI/CD templates, Docker, Error tracking (Sentry) |
| Full bundle | All features |
| Custom | Select by category |

**Q2 (if Custom) - Categories:**
| Category | Options |
|----------|---------|
| Internationalization | i18n |
| Theming | Dark mode |
| Developer experience | Path aliases, Absolute imports, Storybook |
| Production | Analytics, Error tracking, Feature flags |
| Web-specific | PWA, SEO |
| DevOps | CI/CD, Docker, Env config |

**Feature install commands:**
| Feature | Install/Setup |
|---------|---------------|
| i18n (React) | `{pm} install react-i18next i18next` |
| Sentry | `{pm} install @sentry/react` |
| Storybook | `{pmx} storybook@latest init` |
