# shadcn/ui Configuration

Cascading question groupings for the 4-option limit.

## Table of Contents
- [Installation](#installation)
- [Style Selection](#style-selection)
- [Base Color](#base-color)
- [Theme Color](#theme-color)
- [Icon Library](#icon-library)
- [Font Selection](#font-selection)
- [Border Radius](#border-radius)
- [Menu Options](#menu-options)
- [Component Selection](#component-selection)
- [Preset URL Builder](#preset-url-builder)

---

## Installation

```bash
# Create new project with preset (recommended)
{pmx} shadcn@latest create --preset "{preset_url}&template={template}" --template {template}

# Available templates: next, vite, remix, gatsby, laravel, astro, tanstack-start, react-router

# Init in existing project
{pmx} shadcn@latest init --preset "{preset_url}"

# Interactive
{pmx} shadcn@latest init
```

---

## Style Selection

### 5 options → cascading

**Q1 - Style preference:**
| Option | Value | Leads to |
|--------|-------|----------|
| Classic | `vega` | Direct |
| Compact | - | Q2: Nova, Mira |
| Soft | `maia` | Direct |
| Sharp | `lyra` | Direct |

**Q2 (if Compact):**
| Option | Value | Description |
|--------|-------|-------------|
| Nova | `nova` | Reduced padding/margins |
| Mira | `mira` | Dense interfaces |

**All styles:**
| Value | Description |
|-------|-------------|
| `vega` | Default - Classic shadcn/ui look |
| `nova` | Reduced padding for compact layouts |
| `maia` | Soft and rounded, generous spacing |
| `lyra` | Boxy and sharp, pairs with mono fonts |
| `mira` | Compact for dense interfaces |

---

## Base Color

### 4 options - fits limit

| Option | Value |
|--------|-------|
| Neutral | `neutral` |
| Stone | `stone` |
| Zinc | `zinc` |
| Gray | `gray` |

---

## Theme Color

### 18 options → cascading

**Q1 - Color family:**
| Option | Leads to |
|--------|----------|
| Neutral tones | Q2: neutral, stone, zinc, gray |
| Cool colors | Q2: blue, cyan, indigo, violet |
| Warm colors | Q2: red, orange, amber, rose |
| Greens | Q2: green, emerald, lime, teal |

**Q2 - Neutral tones:**
| Option | Value |
|--------|-------|
| Neutral | `neutral` |
| Stone | `stone` |
| Zinc | `zinc` |
| Gray | `gray` |

**Q2 - Cool colors (primary):**
| Option | Value |
|--------|-------|
| Blue | `blue` |
| Cyan | `cyan` |
| Indigo | `indigo` |
| Violet | `violet` |

**Q2 - Cool colors (secondary) - if user wants more:**
| Option | Value |
|--------|-------|
| Sky | `sky` |
| Purple | `purple` |
| Teal | `teal` |

**Q2 - Warm colors (primary):**
| Option | Value |
|--------|-------|
| Red | `red` |
| Orange | `orange` |
| Amber | `amber` |
| Rose | `rose` |

**Q2 - Warm colors (secondary) - if user wants more:**
| Option | Value |
|--------|-------|
| Pink | `pink` |
| Fuchsia | `fuchsia` |
| Yellow | `yellow` |

**Q2 - Greens:**
| Option | Value |
|--------|-------|
| Green | `green` |
| Emerald | `emerald` |
| Lime | `lime` |
| Teal | `teal` |

---

## Icon Library

### 4 options - fits limit

| Option | Value | Package |
|--------|-------|---------|
| Lucide (Default) | `lucide` | `lucide-react` |
| Tabler Icons | `tabler` | `@tabler/icons-react` |
| HugeIcons | `hugeicons` | `hugeicons-react` |
| Phosphor Icons | `phosphor` | `@phosphor-icons/react` |

---

## Font Selection

### 10 options → cascading

**Q1 - Font style:**
| Option | Leads to |
|--------|----------|
| Modern sans-serif | Q2: Inter, DM Sans, Public Sans, Outfit |
| Classic sans-serif | Q2: Roboto, Noto Sans, Raleway |
| Friendly/Rounded | Q2: Nunito Sans, Figtree |
| Monospace | Direct: JetBrains Mono |

**Q2 - Modern sans-serif:**
| Option | Value |
|--------|-------|
| Inter (Default) | `inter` |
| DM Sans | `dm-sans` |
| Public Sans | `public-sans` |
| Outfit | `outfit` |

**Q2 - Classic sans-serif:**
| Option | Value |
|--------|-------|
| Roboto | `roboto` |
| Noto Sans | `noto-sans` |
| Raleway | `raleway` |

**Q2 - Friendly/Rounded:**
| Option | Value |
|--------|-------|
| Nunito Sans | `nunito-sans` |
| Figtree | `figtree` |

**Monospace (single option):**
| Option | Value |
|--------|-------|
| JetBrains Mono | `jetbrains-mono` |

---

## Border Radius

### 5 options → cascading

**Q1 - Radius preference:**
| Option | Value | Leads to |
|--------|-------|----------|
| Default (from style) | `default` | Direct |
| None | `none` | Direct |
| Custom size | - | Q2: Small, Medium, Large |

**Q2 (if Custom):**
| Option | Value |
|--------|-------|
| Small (0.25rem) | `small` |
| Medium (0.5rem) | `medium` |
| Large (0.75rem) | `large` |

---

## Menu Options

### Menu Color - 2 options - fits limit

| Option | Value |
|--------|-------|
| Default | `default` |
| Inverted | `inverted` |

### Menu Accent - 2 options - fits limit

| Option | Value |
|--------|-------|
| Subtle | `subtle` |
| Bold | `bold` |

---

## Component Selection

### 50+ options → bundle approach

**Q1 - Component bundle:**
| Option | Description |
|--------|-------------|
| All components | Install everything |
| Essentials | Core form and feedback components |
| Dashboard kit | Data display and navigation |
| Custom selection | Choose by category |

### Bundles

**Essentials bundle:**
```bash
{pmx} shadcn@latest add button input form card dialog toast alert label
```

**Dashboard kit:**
```bash
{pmx} shadcn@latest add table data-table chart sidebar tabs command breadcrumb dropdown-menu
```

**All components:**
```bash
{pmx} shadcn@latest add --all
```

### Custom Selection - by category

**Q2 (if Custom) - Select categories (multi-select):**
| Category | Components |
|----------|------------|
| Forms | button, checkbox, form, input, label, radio-group, select, slider, switch, textarea |
| Data Display | avatar, badge, card, carousel, chart, data-table, table |
| Feedback | alert, progress, skeleton, sonner, spinner, toast |
| Overlay | alert-dialog, dialog, drawer, hover-card, popover, sheet, tooltip |
| Navigation | breadcrumb, command, context-menu, dropdown-menu, menubar, navigation-menu, pagination, sidebar, tabs |

**Q3 (for each selected category) - Select components:**

**Forms (10 → split):**
```
Q3a: > Button, Input, Form, Label
Q3b: > Checkbox, Radio, Select, Switch
Q3c: > Slider, Textarea
```

**Data Display (7 → split):**
```
Q3a: > Card, Table, Data Table, Chart
Q3b: > Avatar, Badge, Carousel
```

**Feedback (6 → split):**
```
Q3a: > Alert, Toast/Sonner, Progress
Q3b: > Skeleton, Spinner, Empty
```

**Overlay (7 → split):**
```
Q3a: > Dialog, Alert Dialog, Sheet, Drawer
Q3b: > Popover, Tooltip, Hover Card
```

**Navigation (9 → split):**
```
Q3a: > Sidebar, Tabs, Dropdown Menu, Command
Q3b: > Breadcrumb, Pagination, Navigation Menu
Q3c: > Menubar, Context Menu
```

### Component Install Commands

```bash
# Single
{pmx} shadcn@latest add button

# Multiple
{pmx} shadcn@latest add button card dialog form input

# All
{pmx} shadcn@latest add --all

# With flags
{pmx} shadcn@latest add button -y -o  # Yes, overwrite
```

---

## Preset URL Builder

### URL Structure

```
https://ui.shadcn.com/init?
  base={base}
  &style={style}
  &baseColor={baseColor}
  &theme={theme}
  &iconLibrary={iconLibrary}
  &font={font}
  &radius={radius}
  &menuColor={menuColor}
  &menuAccent={menuAccent}
  &template={template}
```

### Parameters

| Parameter | Values |
|-----------|--------|
| `base` | `radix`, `base-ui` |
| `style` | `vega`, `nova`, `maia`, `lyra`, `mira` |
| `baseColor` | `neutral`, `stone`, `zinc`, `gray` |
| `theme` | `neutral`, `amber`, `blue`, `cyan`, `emerald`, `fuchsia`, `green`, `indigo`, `lime`, `orange`, `pink`, `purple`, `red`, `rose`, `sky`, `teal`, `violet`, `yellow` |
| `iconLibrary` | `lucide`, `tabler`, `hugeicons`, `phosphor` |
| `font` | `inter`, `noto-sans`, `nunito-sans`, `figtree`, `roboto`, `raleway`, `dm-sans`, `public-sans`, `outfit`, `jetbrains-mono` |
| `radius` | `default`, `none`, `small`, `medium`, `large` |
| `menuColor` | `default`, `inverted` |
| `menuAccent` | `subtle`, `bold` |
| `template` | `next`, `vite`, `remix`, `gatsby`, `laravel`, `astro`, `tanstack-start`, `react-router` |

### Example Presets

**Modern Compact (Nova + Blue + Next.js):**
```bash
{pmx} shadcn@latest create --preset "https://ui.shadcn.com/init?base=radix&style=nova&baseColor=stone&theme=blue&iconLibrary=lucide&font=inter&radius=default&menuColor=default&menuAccent=subtle&template=next" --template next
```

**Developer (Lyra + Mono + TanStack Start):**
```bash
{pmx} shadcn@latest create --preset "https://ui.shadcn.com/init?base=radix&style=lyra&baseColor=zinc&theme=cyan&iconLibrary=lucide&font=jetbrains-mono&radius=default&menuColor=default&menuAccent=subtle&template=tanstack-start" --template tanstack-start
```

**Soft (Maia + Rose + Vite):**
```bash
{pmx} shadcn@latest create --preset "https://ui.shadcn.com/init?base=radix&style=maia&baseColor=neutral&theme=rose&iconLibrary=phosphor&font=dm-sans&radius=large&menuColor=default&menuAccent=subtle&template=vite" --template vite
```

---

## Post-Init

### components.json

Created after init:
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "nova",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "app/globals.css",
    "baseColor": "stone",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

### Required Utility

shadcn requires `cn()` in `lib/utils.ts`:

```typescript
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

Install: `{pm} install clsx tailwind-merge`

---

## CLI Flags

| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip prompts |
| `-o, --overwrite` | Overwrite files |
| `-a, --all` | All components |
| `-c, --cwd <path>` | Working directory |
| `--no-css-variables` | Inline Tailwind |
