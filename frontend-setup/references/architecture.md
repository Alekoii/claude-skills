# Architecture Patterns

## Table of Contents
- [Architecture Options by Framework](#architecture-options-by-framework)
- [Directory Structures](#directory-structures)
- [Base Files](#base-files)

---

## Architecture Options by Framework

### React / React Native
| Pattern | Description |
|---------|-------------|
| Bulletproof React | Feature-based, scalable, strict boundaries |
| Clean Architecture | Domain-driven, layer separation |
| Atomic Design | Component hierarchy (atoms → molecules → organisms) |
| Module-based (Nx) | Monorepo-style modules |
| Simple | Flat structure for small projects |

### Vue / Nuxt
| Pattern | Description |
|---------|-------------|
| Feature-based | Self-contained feature modules |
| Domain-Driven | Business domain organization |
| Atomic Design | Component hierarchy |
| Layer-based | Traditional MVC-style |
| Simple | Flat structure |

### Flutter
| Pattern | Description |
|---------|-------------|
| Clean Architecture + BLoC | Domain/data/presentation layers with BLoC |
| MVVM + Riverpod | Model-View-ViewModel with Riverpod |
| MVC + GetX | Traditional MVC with GetX |
| Feature-first | Feature modules |
| Simple | Layer-based |

### Angular
| Pattern | Description |
|---------|-------------|
| Feature modules | NgModules per feature |
| Standalone components | Modern Angular without modules |
| Nx Monorepo | Enterprise monorepo |
| Domain-Driven | Business domain modules |

### Svelte / SvelteKit
| Pattern | Description |
|---------|-------------|
| Feature-based | Self-contained features |
| Route-based | SvelteKit default |
| Atomic Design | Component hierarchy |
| Simple | Flat structure |

---

## Directory Structures

### Bulletproof React / Feature-based

```
src/
├── components/
│   ├── ui/                 # Primitive UI (Button, Input, Card)
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   └── index.ts
│   └── layouts/            # Layout components
│       ├── main-layout.tsx
│       └── auth-layout.tsx
├── features/               # Feature modules (self-contained)
│   └── {feature}/
│       ├── components/     # Feature-specific components
│       ├── hooks/          # Feature-specific hooks
│       ├── stores/         # Feature-specific stores
│       ├── types/          # Feature-specific types
│       ├── api/            # Feature API calls
│       └── index.ts        # Public API exports only
├── hooks/                  # Shared custom hooks
├── lib/                    # Utilities, helpers
│   └── utils.ts
├── stores/                 # Global stores (theme, auth)
├── types/                  # Shared TypeScript types
├── styles/                 # Global styles
└── routes/                 # Route definitions (or pages/)
```

**mkdir command:**
```bash
mkdir -p src/components/ui src/components/layouts src/features src/hooks src/lib src/stores src/types src/styles src/routes
```

### Clean Architecture (React/Vue)

```
src/
├── domain/                 # Business logic (framework-agnostic)
│   ├── entities/           # Business entities
│   │   └── user.ts
│   ├── usecases/           # Application use cases
│   │   └── create-user.ts
│   └── repositories/       # Repository interfaces
│       └── user-repository.ts
├── data/                   # Data layer
│   ├── repositories/       # Repository implementations
│   │   └── user-repository-impl.ts
│   └── datasources/        # API/DB clients
│       ├── api-client.ts
│       └── local-storage.ts
├── presentation/           # UI layer
│   ├── pages/
│   ├── components/
│   ├── hooks/
│   └── stores/
└── shared/                 # Shared utilities
    ├── types/
    └── utils/
```

**mkdir command:**
```bash
mkdir -p src/domain/{entities,usecases,repositories} src/data/{repositories,datasources} src/presentation/{pages,components,hooks,stores} src/shared/{types,utils}
```

### Flutter Clean Architecture

```
lib/
├── core/                   # Core utilities
│   ├── error/
│   │   ├── exceptions.dart
│   │   └── failures.dart
│   ├── usecases/
│   │   └── usecase.dart
│   └── utils/
├── features/
│   └── {feature}/
│       ├── data/
│       │   ├── datasources/
│       │   │   ├── {feature}_local_datasource.dart
│       │   │   └── {feature}_remote_datasource.dart
│       │   ├── models/
│       │   │   └── {feature}_model.dart
│       │   └── repositories/
│       │       └── {feature}_repository_impl.dart
│       ├── domain/
│       │   ├── entities/
│       │   │   └── {feature}.dart
│       │   ├── repositories/
│       │   │   └── {feature}_repository.dart
│       │   └── usecases/
│       │       └── get_{feature}.dart
│       └── presentation/
│           ├── bloc/
│           │   ├── {feature}_bloc.dart
│           │   ├── {feature}_event.dart
│           │   └── {feature}_state.dart
│           ├── pages/
│           │   └── {feature}_page.dart
│           └── widgets/
│               └── {feature}_widget.dart
└── injection_container.dart
```

**mkdir command:**
```bash
mkdir -p lib/core/{error,usecases,utils}
# For each feature:
mkdir -p lib/features/{feature}/data/{datasources,models,repositories}
mkdir -p lib/features/{feature}/domain/{entities,repositories,usecases}
mkdir -p lib/features/{feature}/presentation/{bloc,pages,widgets}
```

### Atomic Design

```
src/
├── components/
│   ├── atoms/              # Basic elements (Button, Input, Label)
│   ├── molecules/          # Simple combinations (FormField, SearchBar)
│   ├── organisms/          # Complex sections (Header, Form, Card)
│   ├── templates/          # Page layouts
│   └── pages/              # Full pages
├── hooks/
├── lib/
├── stores/
└── types/
```

**mkdir command:**
```bash
mkdir -p src/components/{atoms,molecules,organisms,templates,pages} src/hooks src/lib src/stores src/types
```

### Simple / Flat

```
src/
├── components/             # All components
├── pages/                  # Page components
├── hooks/                  # Custom hooks
├── utils/                  # Utility functions
├── types/                  # TypeScript types
└── styles/                 # Global styles
```

**mkdir command:**
```bash
mkdir -p src/{components,pages,hooks,utils,types,styles}
```

### Angular Feature Modules

```
src/app/
├── core/                   # Singleton services, guards
│   ├── services/
│   ├── guards/
│   └── interceptors/
├── shared/                 # Shared components, pipes, directives
│   ├── components/
│   ├── pipes/
│   └── directives/
├── features/               # Feature modules
│   └── {feature}/
│       ├── components/
│       ├── services/
│       ├── models/
│       ├── {feature}.module.ts
│       └── {feature}-routing.module.ts
└── app.module.ts
```

---

## Base Files

### lib/utils.ts (Tailwind projects)

```typescript
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

**Install:** `{pm} install clsx tailwind-merge`

### types/index.ts

```typescript
export type Theme = 'light' | 'dark' | 'system'
```

### Feature barrel export (features/{feature}/index.ts)

```typescript
// Public API - only export what other features need
export { FeatureComponent } from './components/feature-component'
export { useFeature } from './hooks/use-feature'
export type { FeatureEntity, FeatureState } from './types'

// Internal components stay private - don't export
```

### Store template (Zustand)

```typescript
// stores/theme-store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface ThemeState {
  theme: 'light' | 'dark' | 'system'
  setTheme: (theme: 'light' | 'dark' | 'system') => void
}

export const useThemeStore = create<ThemeState>()(
  persist(
    (set) => ({
      theme: 'system',
      setTheme: (theme) => set({ theme }),
    }),
    { name: 'theme-storage' }
  )
)
```

### Config files

#### tsconfig.json paths (for @ alias)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### vite.config.ts paths

```typescript
import { defineConfig } from 'vite'
import path from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```
