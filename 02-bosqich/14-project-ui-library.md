# 📘 14-Kun: Loyiha - Professional UI Component Library

> **Maqsad:** Zamonaviy, qayta ishlatilishi mumkin UI componentlar kutubxonasi yaratish - shadcn-vue asosida
> **Vaqt:** 5-6 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [UI Library Nima va Nega Kerak?](#-1-ui-library-nima-va-nega-kerak)
2. [Shadcn-Vue O'rnatish](#-2-shadcn-vue-ornatish)
3. [Design System Asoslari](#-3-design-system-asoslari)
4. [Button Component - Chuqur O'rganish](#-4-button-component---chuqur-organish)
5. [Input Component - Form Elements](#-5-input-component---form-elements)
6. [Modal/Dialog Component](#-6-modaldialog-component)
7. [Dropdown/Select Component](#-7-dropdownselect-component)
8. [Card Component](#-8-card-component)
9. [Alert/Toast Component](#-9-alerttoast-component)
10. [Tabs Component](#-10-tabs-component)
11. [Custom Component Yaratish](#-11-custom-component-yaratish)
12. [Amaliy Loyiha](#-12-amaliy-loyiha)

---

## 🎯 1. UI Library Nima va Nega Kerak?

### Hayotiy Misol

Tasavvur qiling, siz uy quryapsiz. Har safar yangi uy qurganda:
- ❌ G'ishtni o'zingiz yasaysizmi?
- ❌ Derazani o'zingiz yasaysizmi?
- ❌ Eshikni o'zingiz yasaysizmi?

Yo'q! Siz **tayyor materiallar** sotib olasiz va ularni **yig'asiz**.

**UI Library** - bu web dastur uchun tayyor "materiallar":
- Button (tugma)
- Input (kiritish maydoni)
- Modal (oyna)
- Dropdown (tanlash)
- va boshqalar...

### Nega O'zimiz Yozmaymiz?

```
❌ O'zingiz yozsangiz:
- 100+ soat vaqt ketadi
- Accessibility (nogironlar uchun) qiyin
- Browser compatibility muammolari
- Responsive design murakkab
- Testing ko'p vaqt oladi

✅ UI Library ishlatsa:
- 10 daqiqada o'rnatish
- Accessibility tayyor
- Barcha browserlarda ishlaydi
- Responsive tayyor
- Tested va ishonchli
```

### Mashhur UI Librarylar (2024-2025)

| Library | Xususiyati | Qachon ishlatish |
|---------|------------|------------------|
| **shadcn-vue** | Unstyled, copy-paste | Professional loyihalar |
| **Vuetify** | Material Design | Google uslubidagi UI |
| **PrimeVue** | Enterprise | Katta loyihalar |
| **Naive UI** | TypeScript first | TS loyihalar |
| **Element Plus** | Chinese origin | Admin panellar |
| **Radix Vue** | Headless | Custom design |

### Nega shadcn-vue?

```
2024-2025 da eng mashhur sabablari:

1. ✅ Copy-paste - kod sizniki, library emas
2. ✅ Tailwind CSS - zamonaviy styling
3. ✅ Fully customizable - har narsani o'zgartirish mumkin
4. ✅ Accessible - WCAG standartlariga mos
5. ✅ TypeScript - to'liq type support
6. ✅ Radix Vue asosida - ishonchli primitives
7. ✅ No vendor lock-in - istalgan vaqtda o'zgartirish mumkin
```

---

## 🚀 2. Shadcn-Vue O'rnatish

### 1-Qadam: Yangi Vue Loyiha Yaratish

```bash
# Vite bilan yangi loyiha
npm create vite@latest my-ui-project -- --template vue-ts

# Papkaga kirish
cd my-ui-project

# Dependencies o'rnatish
npm install
```

### 2-Qadam: Tailwind CSS O'rnatish

```bash
# Tailwind va kerakli paketlar
npm install -D tailwindcss postcss autoprefixer

# Tailwind config yaratish
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{vue,js,ts,jsx,tsx}",
  ],
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: 0 },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: 0 },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
}
```

### 3-Qadam: CSS Variables

```css
/* src/assets/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

### 4-Qadam: Shadcn-Vue O'rnatish

```bash
# shadcn-vue CLI
npx shadcn-vue@latest init

# Savollar:
# ✔ TypeScript? Yes
# ✔ Framework? Vite
# ✔ Style? Default
# ✔ Base color? Slate
# ✔ CSS file? src/assets/index.css
# ✔ CSS variables? Yes
# ✔ Tailwind config? tailwind.config.js
# ✔ Components path? @/components
# ✔ Utils path? @/lib/utils
```

### 5-Qadam: Kerakli Utilities

```typescript
// src/lib/utils.ts
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

```bash
# Kerakli paketlar
npm install clsx tailwind-merge class-variance-authority
npm install -D tailwindcss-animate
npm install radix-vue
```

### 6-Qadam: Componentlarni Qo'shish

```bash
# Button component qo'shish
npx shadcn-vue@latest add button

# Input component
npx shadcn-vue@latest add input

# Dialog (Modal)
npx shadcn-vue@latest add dialog

# Select (Dropdown)
npx shadcn-vue@latest add select

# Card
npx shadcn-vue@latest add card

# Alert
npx shadcn-vue@latest add alert

# Tabs
npx shadcn-vue@latest add tabs

# Toast
npx shadcn-vue@latest add toast
```

### Loyiha Strukturasi

```
my-ui-project/
├── src/
│   ├── assets/
│   │   └── index.css          # Global styles
│   ├── components/
│   │   └── ui/                # shadcn-vue components
│   │       ├── button/
│   │       │   ├── Button.vue
│   │       │   └── index.ts
│   │       ├── input/
│   │       ├── dialog/
│   │       ├── select/
│   │       ├── card/
│   │       ├── alert/
│   │       ├── tabs/
│   │       └── toast/
│   ├── lib/
│   │   └── utils.ts           # Utility functions
│   ├── App.vue
│   └── main.ts
├── tailwind.config.js
├── components.json            # shadcn-vue config
└── package.json
```

---

## 🎨 3. Design System Asoslari

### Design System Nima?

**Design System** - bu loyihangiz uchun vizual qoidalar to'plami:
- Ranglar
- Shriftlar
- Bo'shliqlar (spacing)
- Burchaklar (border-radius)
- Soyalar (shadows)

### Nega Design System Kerak?

```
Tasavvur qiling, 3 ta dasturchi bir loyihada ishlayapti:

❌ Design System yo'q:
- Ali: Button rangi #3b82f6
- Vali: Button rangi #2563eb
- Soli: Button rangi #1d4ed8
Natija: Har xil ko'rinishdagi buttonlar! 😱

✅ Design System bor:
- Hammasi: Button rangi var(--primary)
Natija: Bir xil, professional ko'rinish! ✨
```

### CSS Variables Tushuntirish

```css
/* CSS Variables - o'zgaruvchilar */
:root {
  /* Asosiy ranglar */
  --primary: 222.2 47.4% 11.2%;
  /*          ↑      ↑      ↑
              |      |      └── Lightness (yorug'lik)
              |      └── Saturation (to'yinganlik)
              └── Hue (rang) */
  
  /* HSL format ishlatiladi */
  /* HSL = Hue, Saturation, Lightness */
}

/* Ishlatish */
.button {
  background-color: hsl(var(--primary));
  /* hsl(222.2, 47.4%, 11.2%) ga aylanadi */
}
```

### Nega HSL Format?

```css
/* RGB bilan dark mode qiyin */
:root {
  --primary-rgb: 59, 130, 246;  /* Ko'k */
}
.dark {
  --primary-rgb: ???;  /* Qanday qilib ochroq qilish? */
}

/* HSL bilan oson! */
:root {
  --primary-hsl: 217 91% 60%;  /* Ko'k */
}
.dark {
  --primary-hsl: 217 91% 75%;  /* Faqat lightness o'zgardi! */
}
```

### Design Tokens

```typescript
// src/lib/design-tokens.ts

// Spacing (bo'shliqlar)
export const spacing = {
  xs: '0.25rem',   // 4px
  sm: '0.5rem',    // 8px
  md: '1rem',      // 16px
  lg: '1.5rem',    // 24px
  xl: '2rem',      // 32px
  '2xl': '3rem',   // 48px
}

// Border Radius (burchaklar)
export const radius = {
  none: '0',
  sm: '0.125rem',  // 2px
  md: '0.375rem',  // 6px
  lg: '0.5rem',    // 8px
  xl: '0.75rem',   // 12px
  full: '9999px',  // To'liq yumaloq
}

// Font Sizes (shrift o'lchamlari)
export const fontSize = {
  xs: '0.75rem',   // 12px
  sm: '0.875rem',  // 14px
  base: '1rem',    // 16px
  lg: '1.125rem',  // 18px
  xl: '1.25rem',   // 20px
  '2xl': '1.5rem', // 24px
}

// Shadows (soyalar)
export const shadows = {
  sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
  md: '0 4px 6px -1px rgb(0 0 0 / 0.1)',
  lg: '0 10px 15px -3px rgb(0 0 0 / 0.1)',
  xl: '0 20px 25px -5px rgb(0 0 0 / 0.1)',
}
```

---

## 🔘 4. Button Component - Chuqur O'rganish

### Button Anatomiyasi

```
┌─────────────────────────────────────┐
│  [Icon]  Button Text  [Icon]        │
│    ↑         ↑           ↑          │
│  prefix   content     suffix        │
└─────────────────────────────────────┘
     ↑                            ↑
   padding                    padding
```

### Shadcn-Vue Button

```vue
<!-- src/components/ui/button/Button.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { Primitive, type PrimitiveProps } from 'radix-vue'
import { type ButtonVariants, buttonVariants } from '.'
import { cn } from '@/lib/utils'

interface Props extends PrimitiveProps {
  variant?: ButtonVariants['variant']
  size?: ButtonVariants['size']
  class?: string
  asChild?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  as: 'button',
  variant: 'default',
  size: 'default',
})

const delegatedProps = computed(() => {
  const { class: _, ...delegated } = props
  return delegated
})
</script>

<template>
  <Primitive
    v-bind="delegatedProps"
    :class="cn(buttonVariants({ variant, size }), props.class)"
  >
    <slot />
  </Primitive>
</template>
```

### Button Variants (CVA bilan)

```typescript
// src/components/ui/button/index.ts
import { cva, type VariantProps } from 'class-variance-authority'

export { default as Button } from './Button.vue'

// CVA = Class Variance Authority
// Variant asosida class yaratish uchun
export const buttonVariants = cva(
  // Base classes - barcha buttonlarda bo'ladi
  `inline-flex items-center justify-center gap-2 whitespace-nowrap 
   rounded-md text-sm font-medium 
   ring-offset-background transition-colors 
   focus-visible:outline-none focus-visible:ring-2 
   focus-visible:ring-ring focus-visible:ring-offset-2 
   disabled:pointer-events-none disabled:opacity-50
   [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0`,
  {
    variants: {
      // Variant - ko'rinish turi
      variant: {
        default: 
          'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive:
          'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline:
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground',
        secondary:
          'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 
          'hover:bg-accent hover:text-accent-foreground',
        link: 
          'text-primary underline-offset-4 hover:underline',
      },
      // Size - o'lcham
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    // Default qiymatlar
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
)

export type ButtonVariants = VariantProps<typeof buttonVariants>
```

### CVA Qanday Ishlaydi?

```typescript
// CVA - Class Variance Authority
// Variant asosida dinamik class yaratadi

import { cva } from 'class-variance-authority'

const buttonVariants = cva(
  // 1. Base classes - DOIMO qo'shiladi
  'rounded-md font-medium transition-colors',
  {
    variants: {
      // 2. Variant options
      variant: {
        primary: 'bg-blue-500 text-white',
        secondary: 'bg-gray-500 text-white',
        danger: 'bg-red-500 text-white',
      },
      size: {
        sm: 'px-2 py-1 text-sm',
        md: 'px-4 py-2 text-base',
        lg: 'px-6 py-3 text-lg',
      },
    },
    // 3. Default values
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
)

// Ishlatish:
buttonVariants({ variant: 'primary', size: 'md' })
// Natija: 'rounded-md font-medium transition-colors bg-blue-500 text-white px-4 py-2 text-base'

buttonVariants({ variant: 'danger', size: 'lg' })
// Natija: 'rounded-md font-medium transition-colors bg-red-500 text-white px-6 py-3 text-lg'
```

### Button Ishlatish

```vue
<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { Loader2, Mail, Plus } from 'lucide-vue-next'
import { ref } from 'vue'

const isLoading = ref(false)

async function handleClick() {
  isLoading.value = true
  await new Promise(resolve => setTimeout(resolve, 2000))
  isLoading.value = false
}
</script>

<template>
  <div class="flex flex-wrap gap-4 p-8">
    <!-- Variants -->
    <h3 class="w-full text-lg font-semibold">Variants</h3>
    <Button variant="default">Default</Button>
    <Button variant="secondary">Secondary</Button>
    <Button variant="destructive">Destructive</Button>
    <Button variant="outline">Outline</Button>
    <Button variant="ghost">Ghost</Button>
    <Button variant="link">Link</Button>
    
    <!-- Sizes -->
    <h3 class="w-full text-lg font-semibold mt-4">Sizes</h3>
    <Button size="sm">Small</Button>
    <Button size="default">Default</Button>
    <Button size="lg">Large</Button>
    <Button size="icon"><Plus /></Button>
    
    <!-- With Icons -->
    <h3 class="w-full text-lg font-semibold mt-4">With Icons</h3>
    <Button>
      <Mail class="mr-2 h-4 w-4" />
      Login with Email
    </Button>
    
    <!-- Loading State -->
    <h3 class="w-full text-lg font-semibold mt-4">Loading</h3>
    <Button :disabled="isLoading" @click="handleClick">
      <Loader2 v-if="isLoading" class="mr-2 h-4 w-4 animate-spin" />
      {{ isLoading ? 'Yuklanmoqda...' : 'Yuborish' }}
    </Button>
    
    <!-- Disabled -->
    <h3 class="w-full text-lg font-semibold mt-4">Disabled</h3>
    <Button disabled>Disabled</Button>
    
    <!-- As Link -->
    <h3 class="w-full text-lg font-semibold mt-4">As Link</h3>
    <Button as="a" href="https://google.com" target="_blank">
      External Link
    </Button>
  </div>
</template>
```

### Custom Button Variant Qo'shish

```typescript
// src/components/ui/button/index.ts
export const buttonVariants = cva(
  // ... base classes
  {
    variants: {
      variant: {
        // ... mavjud variantlar
        
        // Yangi variant qo'shish
        success: 
          'bg-green-500 text-white hover:bg-green-600',
        warning: 
          'bg-yellow-500 text-white hover:bg-yellow-600',
        gradient: 
          'bg-gradient-to-r from-purple-500 to-pink-500 text-white hover:from-purple-600 hover:to-pink-600',
      },
      size: {
        // ... mavjud sizes
        
        // Yangi size qo'shish
        xs: 'h-7 px-2 text-xs',
        xl: 'h-14 px-10 text-xl',
      },
    },
  }
)
```

---

## 📝 5. Input Component - Form Elements

### Input Anatomiyasi

```
┌─────────────────────────────────────────────┐
│ Label *                                     │  ← Label (ixtiyoriy)
├─────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────┐ │
│ │ 🔍 │ Placeholder text...        │ ✕ │ 👁 │ │  ← Input container
│ │ ↑  │           ↑                │ ↑ │ ↑  │ │
│ │icon│        input               │clr│eye │ │
│ └─────────────────────────────────────────┘ │
├─────────────────────────────────────────────┤
│ Helper text yoki Error message              │  ← Description/Error
└─────────────────────────────────────────────┘
```

### Shadcn-Vue Input

```vue
<!-- src/components/ui/input/Input.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { cn } from '@/lib/utils'

const props = defineProps<{
  defaultValue?: string | number
  modelValue?: string | number
  class?: string
}>()

const emits = defineEmits<{
  'update:modelValue': [value: string]
}>()

const modelValue = computed({
  get() {
    return props.modelValue
  },
  set(value) {
    emits('update:modelValue', value)
  },
})
</script>

<template>
  <input
    v-model="modelValue"
    :class="cn(
      'flex h-10 w-full rounded-md border border-input bg-background px-3 py-2',
      'text-sm ring-offset-background',
      'file:border-0 file:bg-transparent file:text-sm file:font-medium',
      'placeholder:text-muted-foreground',
      'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2',
      'disabled:cursor-not-allowed disabled:opacity-50',
      props.class
    )"
  >
</template>
```

### Kengaytirilgan Input Component

```vue
<!-- src/components/ui/input/InputField.vue -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { cn } from '@/lib/utils'
import { Eye, EyeOff, X, AlertCircle, CheckCircle } from 'lucide-vue-next'

interface Props {
  modelValue?: string | number
  type?: 'text' | 'password' | 'email' | 'number' | 'tel' | 'url' | 'search'
  placeholder?: string
  label?: string
  description?: string
  error?: string
  success?: string
  disabled?: boolean
  readonly?: boolean
  required?: boolean
  clearable?: boolean
  icon?: any
  class?: string
}

const props = withDefaults(defineProps<Props>(), {
  type: 'text',
})

const emit = defineEmits<{
  'update:modelValue': [value: string | number]
  'focus': [event: FocusEvent]
  'blur': [event: FocusEvent]
  'clear': []
}>()

// State
const isFocused = ref(false)
const showPassword = ref(false)

// Computed
const inputType = computed(() => {
  if (props.type === 'password') {
    return showPassword.value ? 'text' : 'password'
  }
  return props.type
})

const hasValue = computed(() => {
  return props.modelValue !== undefined && props.modelValue !== ''
})

const inputClasses = computed(() => cn(
  // Base
  'flex h-10 w-full rounded-md border bg-background px-3 py-2',
  'text-sm transition-colors duration-200',
  'placeholder:text-muted-foreground',
  'focus-visible:outline-none',
  'disabled:cursor-not-allowed disabled:opacity-50',
  
  // Icon padding
  props.icon && 'pl-10',
  
  // Clearable/Password padding
  (props.clearable || props.type === 'password') && 'pr-10',
  
  // States
  props.error 
    ? 'border-destructive focus-visible:ring-destructive/20' 
    : props.success
      ? 'border-green-500 focus-visible:ring-green-500/20'
      : 'border-input focus-visible:ring-ring/20',
  
  // Focus ring
  'focus-visible:ring-2 focus-visible:ring-offset-2',
  
  props.class
))

// Methods
function handleInput(event: Event) {
  const target = event.target as HTMLInputElement
  emit('update:modelValue', target.value)
}

function handleClear() {
  emit('update:modelValue', '')
  emit('clear')
}

function togglePassword() {
  showPassword.value = !showPassword.value
}
</script>

<template>
  <div class="space-y-2">
    <!-- Label -->
    <label v-if="label" class="text-sm font-medium leading-none">
      {{ label }}
      <span v-if="required" class="text-destructive ml-1">*</span>
    </label>
    
    <!-- Input Container -->
    <div class="relative">
      <!-- Left Icon -->
      <div 
        v-if="icon" 
        class="absolute left-3 top-1/2 -translate-y-1/2 text-muted-foreground"
      >
        <component :is="icon" class="h-4 w-4" />
      </div>
      
      <!-- Input -->
      <input
        :type="inputType"
        :value="modelValue"
        :placeholder="placeholder"
        :disabled="disabled"
        :readonly="readonly"
        :required="required"
        :class="inputClasses"
        @input="handleInput"
        @focus="isFocused = true; emit('focus', $event)"
        @blur="isFocused = false; emit('blur', $event)"
      />
      
      <!-- Right Actions -->
      <div class="absolute right-3 top-1/2 -translate-y-1/2 flex items-center gap-1">
        <!-- Clear Button -->
        <button
          v-if="clearable && hasValue && !disabled"
          type="button"
          class="text-muted-foreground hover:text-foreground transition-colors"
          @click="handleClear"
        >
          <X class="h-4 w-4" />
        </button>
        
        <!-- Password Toggle -->
        <button
          v-if="type === 'password'"
          type="button"
          class="text-muted-foreground hover:text-foreground transition-colors"
          @click="togglePassword"
        >
          <EyeOff v-if="showPassword" class="h-4 w-4" />
          <Eye v-else class="h-4 w-4" />
        </button>
        
        <!-- Status Icons -->
        <AlertCircle v-if="error" class="h-4 w-4 text-destructive" />
        <CheckCircle v-else-if="success" class="h-4 w-4 text-green-500" />
      </div>
    </div>
    
    <!-- Description / Error / Success -->
    <p v-if="error" class="text-sm text-destructive flex items-center gap-1">
      {{ error }}
    </p>
    <p v-else-if="success" class="text-sm text-green-600 flex items-center gap-1">
      {{ success }}
    </p>
    <p v-else-if="description" class="text-sm text-muted-foreground">
      {{ description }}
    </p>
  </div>
</template>
```

### Input Ishlatish

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import { InputField } from '@/components/ui/input'
import { Mail, Lock, User, Search, Phone } from 'lucide-vue-next'

// Form state
const form = ref({
  name: '',
  email: '',
  password: '',
  phone: '',
  search: '',
})

// Validation
const errors = ref({
  name: '',
  email: '',
  password: '',
})

// Email validation
const emailError = computed(() => {
  if (!form.value.email) return ''
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(form.value.email) ? '' : 'Email formati noto\'g\'ri'
})

// Password validation
const passwordStrength = computed(() => {
  const password = form.value.password
  if (!password) return { message: '', type: '' }
  
  if (password.length < 6) {
    return { message: 'Parol juda qisqa', type: 'error' }
  }
  if (password.length < 8) {
    return { message: 'Parol o\'rtacha', type: 'warning' }
  }
  if (/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(password)) {
    return { message: 'Parol kuchli!', type: 'success' }
  }
  return { message: 'Parol yaxshi', type: 'warning' }
})
</script>

<template>
  <form class="space-y-6 max-w-md mx-auto p-8">
    <h2 class="text-2xl font-bold">Ro'yxatdan o'tish</h2>
    
    <!-- Name -->
    <InputField
      v-model="form.name"
      label="Ism"
      placeholder="Ismingizni kiriting"
      :icon="User"
      required
      clearable
    />
    
    <!-- Email -->
    <InputField
      v-model="form.email"
      type="email"
      label="Email"
      placeholder="email@example.com"
      :icon="Mail"
      :error="emailError"
      :success="form.email && !emailError ? 'Email to\'g\'ri' : ''"
      required
      clearable
    />
    
    <!-- Password -->
    <InputField
      v-model="form.password"
      type="password"
      label="Parol"
      placeholder="Parolingizni kiriting"
      :icon="Lock"
      :error="passwordStrength.type === 'error' ? passwordStrength.message : ''"
      :success="passwordStrength.type === 'success' ? passwordStrength.message : ''"
      :description="!form.password ? 'Kamida 8 ta belgi, katta va kichik harf, raqam' : ''"
      required
    />
    
    <!-- Phone -->
    <InputField
      v-model="form.phone"
      type="tel"
      label="Telefon"
      placeholder="+998 90 123 45 67"
      :icon="Phone"
      description="Ixtiyoriy"
      clearable
    />
    
    <!-- Search -->
    <InputField
      v-model="form.search"
      type="search"
      placeholder="Qidirish..."
      :icon="Search"
      clearable
    />
    
    <!-- Debug -->
    <pre class="text-xs bg-muted p-4 rounded-md overflow-auto">
{{ JSON.stringify(form, null, 2) }}
    </pre>
  </form>
</template>
```

---

## 🪟 6. Modal/Dialog Component

### Modal Anatomiyasi

```
┌─────────────────────────────────────────────────────┐
│                    OVERLAY                          │
│  ┌───────────────────────────────────────────────┐  │
│  │ ┌─────────────────────────────────────────┐   │  │
│  │ │  Title                              ✕   │   │  │ ← Header
│  │ ├─────────────────────────────────────────┤   │  │
│  │ │                                         │   │  │
│  │ │           Content Area                  │   │  │ ← Body
│  │ │                                         │   │  │
│  │ ├─────────────────────────────────────────┤   │  │
│  │ │              [Cancel]  [Confirm]        │   │  │ ← Footer
│  │ └─────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Shadcn-Vue Dialog

```vue
<!-- Dialog componentlari -->
<script setup lang="ts">
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
  DialogClose,
} from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
import { ref } from 'vue'

const isOpen = ref(false)
</script>

<template>
  <!-- Usul 1: DialogTrigger bilan -->
  <Dialog>
    <DialogTrigger as-child>
      <Button>Modal Ochish</Button>
    </DialogTrigger>
    
    <DialogContent class="sm:max-w-[425px]">
      <DialogHeader>
        <DialogTitle>Profil tahrirlash</DialogTitle>
        <DialogDescription>
          Profilingizga o'zgartirish kiriting. Tugagach "Saqlash" tugmasini bosing.
        </DialogDescription>
      </DialogHeader>
      
      <div class="grid gap-4 py-4">
        <!-- Content -->
        <div class="grid grid-cols-4 items-center gap-4">
          <label class="text-right text-sm">Ism</label>
          <input class="col-span-3 h-10 rounded-md border px-3" />
        </div>
        <div class="grid grid-cols-4 items-center gap-4">
          <label class="text-right text-sm">Username</label>
          <input class="col-span-3 h-10 rounded-md border px-3" />
        </div>
      </div>
      
      <DialogFooter>
        <DialogClose as-child>
          <Button variant="outline">Bekor qilish</Button>
        </DialogClose>
        <Button>Saqlash</Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
  
  <!-- Usul 2: v-model bilan -->
  <Dialog v-model:open="isOpen">
    <DialogContent>
      <DialogHeader>
        <DialogTitle>Controlled Modal</DialogTitle>
      </DialogHeader>
      <p>Bu modal v-model bilan boshqariladi</p>
      <DialogFooter>
        <Button @click="isOpen = false">Yopish</Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
  
  <Button @click="isOpen = true">Controlled Modal</Button>
</template>
```

### Dialog Ichki Tuzilishi

```vue
<!-- src/components/ui/dialog/Dialog.vue -->
<script setup lang="ts">
import { DialogRoot, type DialogRootEmits, type DialogRootProps, useForwardPropsEmits } from 'radix-vue'

const props = defineProps<DialogRootProps>()
const emits = defineEmits<DialogRootEmits>()

const forwarded = useForwardPropsEmits(props, emits)
</script>

<template>
  <DialogRoot v-bind="forwarded">
    <slot />
  </DialogRoot>
</template>
```

```vue
<!-- src/components/ui/dialog/DialogContent.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import {
  DialogClose,
  DialogContent,
  DialogOverlay,
  DialogPortal,
  type DialogContentEmits,
  type DialogContentProps,
  useForwardPropsEmits,
} from 'radix-vue'
import { X } from 'lucide-vue-next'
import { cn } from '@/lib/utils'

const props = defineProps<DialogContentProps & { class?: string }>()
const emits = defineEmits<DialogContentEmits>()

const delegatedProps = computed(() => {
  const { class: _, ...delegated } = props
  return delegated
})

const forwarded = useForwardPropsEmits(delegatedProps, emits)
</script>

<template>
  <DialogPortal>
    <!-- Overlay (qora fon) -->
    <DialogOverlay
      class="fixed inset-0 z-50 bg-black/80 
             data-[state=open]:animate-in data-[state=closed]:animate-out 
             data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0"
    />
    
    <!-- Content -->
    <DialogContent
      v-bind="forwarded"
      :class="cn(
        'fixed left-1/2 top-1/2 z-50 grid w-full max-w-lg -translate-x-1/2 -translate-y-1/2',
        'gap-4 border bg-background p-6 shadow-lg duration-200',
        'data-[state=open]:animate-in data-[state=closed]:animate-out',
        'data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0',
        'data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95',
        'data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%]',
        'data-[state=open]:slide-in-from-left-1/2 data-[state=open]:slide-in-from-top-[48%]',
        'sm:rounded-lg',
        props.class
      )"
    >
      <slot />
      
      <!-- Close button -->
      <DialogClose
        class="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background 
               transition-opacity hover:opacity-100 
               focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 
               disabled:pointer-events-none 
               data-[state=open]:bg-accent data-[state=open]:text-muted-foreground"
      >
        <X class="h-4 w-4" />
        <span class="sr-only">Yopish</span>
      </DialogClose>
    </DialogContent>
  </DialogPortal>
</template>
```

### Confirmation Dialog

```vue
<!-- src/components/ui/dialog/ConfirmDialog.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
import { AlertTriangle, Trash2, Info } from 'lucide-vue-next'

interface Props {
  open: boolean
  title?: string
  description?: string
  confirmText?: string
  cancelText?: string
  variant?: 'default' | 'destructive' | 'warning'
  loading?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  title: 'Tasdiqlash',
  description: 'Bu amalni bajarishni xohlaysizmi?',
  confirmText: 'Tasdiqlash',
  cancelText: 'Bekor qilish',
  variant: 'default',
})

const emit = defineEmits<{
  'update:open': [value: boolean]
  'confirm': []
  'cancel': []
}>()

const icons = {
  default: Info,
  destructive: Trash2,
  warning: AlertTriangle,
}

const iconColors = {
  default: 'text-primary',
  destructive: 'text-destructive',
  warning: 'text-yellow-500',
}

function handleConfirm() {
  emit('confirm')
}

function handleCancel() {
  emit('cancel')
  emit('update:open', false)
}
</script>

<template>
  <Dialog :open="open" @update:open="emit('update:open', $event)">
    <DialogContent class="sm:max-w-[400px]">
      <DialogHeader>
        <div class="flex items-center gap-4">
          <div 
            :class="[
              'flex h-12 w-12 items-center justify-center rounded-full',
              variant === 'destructive' ? 'bg-destructive/10' : 
              variant === 'warning' ? 'bg-yellow-500/10' : 'bg-primary/10'
            ]"
          >
            <component 
              :is="icons[variant]" 
              :class="['h-6 w-6', iconColors[variant]]" 
            />
          </div>
          <div>
            <DialogTitle>{{ title }}</DialogTitle>
            <DialogDescription>{{ description }}</DialogDescription>
          </div>
        </div>
      </DialogHeader>
      
      <DialogFooter class="gap-2 sm:gap-0">
        <Button variant="outline" @click="handleCancel" :disabled="loading">
          {{ cancelText }}
        </Button>
        <Button 
          :variant="variant === 'destructive' ? 'destructive' : 'default'"
          @click="handleConfirm"
          :disabled="loading"
        >
          <span v-if="loading" class="mr-2 h-4 w-4 animate-spin">⏳</span>
          {{ confirmText }}
        </Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
</template>
```

### Confirmation Dialog Ishlatish

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import ConfirmDialog from '@/components/ui/dialog/ConfirmDialog.vue'

const showDeleteDialog = ref(false)
const isDeleting = ref(false)

async function handleDelete() {
  isDeleting.value = true
  
  // API call simulatsiyasi
  await new Promise(resolve => setTimeout(resolve, 2000))
  
  isDeleting.value = false
  showDeleteDialog.value = false
  
  console.log('O\'chirildi!')
}
</script>

<template>
  <div class="space-y-4">
    <Button variant="destructive" @click="showDeleteDialog = true">
      O'chirish
    </Button>
    
    <ConfirmDialog
      v-model:open="showDeleteDialog"
      variant="destructive"
      title="O'chirishni tasdiqlang"
      description="Bu element butunlay o'chiriladi. Bu amalni qaytarib bo'lmaydi."
      confirm-text="Ha, o'chirish"
      cancel-text="Yo'q, bekor qilish"
      :loading="isDeleting"
      @confirm="handleDelete"
    />
  </div>
</template>
```

---

## 🔽 7. Dropdown/Select Component

### Select Anatomiyasi

```
Yopiq holat:
┌─────────────────────────────────────┐
│  Tanlang...                      ▼  │
└─────────────────────────────────────┘

Ochiq holat:
┌─────────────────────────────────────┐
│  Tanlang...                      ▲  │
├─────────────────────────────────────┤
│  ┌───────────────────────────────┐  │
│  │ ✓ Option 1                    │  │ ← Selected
│  │   Option 2                    │  │
│  │   Option 3                    │  │
│  │   ─────────────────────────   │  │ ← Separator
│  │   Option 4                    │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### Shadcn-Vue Select

```vue
<script setup lang="ts">
import { ref } from 'vue'
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectSeparator,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'

const selectedFruit = ref('')
const selectedCountry = ref('')
</script>

<template>
  <div class="space-y-8 max-w-sm">
    <!-- Oddiy Select -->
    <div class="space-y-2">
      <label class="text-sm font-medium">Meva tanlang</label>
      <Select v-model="selectedFruit">
        <SelectTrigger>
          <SelectValue placeholder="Meva tanlang..." />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="apple">🍎 Olma</SelectItem>
          <SelectItem value="banana">🍌 Banan</SelectItem>
          <SelectItem value="orange">🍊 Apelsin</SelectItem>
          <SelectItem value="grape">🍇 Uzum</SelectItem>
          <SelectItem value="watermelon">🍉 Tarvuz</SelectItem>
        </SelectContent>
      </Select>
      <p class="text-sm text-muted-foreground">Tanlangan: {{ selectedFruit || 'Hech narsa' }}</p>
    </div>
    
    <!-- Grouped Select -->
    <div class="space-y-2">
      <label class="text-sm font-medium">Mamlakat tanlang</label>
      <Select v-model="selectedCountry">
        <SelectTrigger>
          <SelectValue placeholder="Mamlakat tanlang..." />
        </SelectTrigger>
        <SelectContent>
          <SelectGroup>
            <SelectLabel>Markaziy Osiyo</SelectLabel>
            <SelectItem value="uz">🇺🇿 O'zbekiston</SelectItem>
            <SelectItem value="kz">🇰🇿 Qozog'iston</SelectItem>
            <SelectItem value="kg">🇰🇬 Qirg'iziston</SelectItem>
            <SelectItem value="tj">🇹🇯 Tojikiston</SelectItem>
            <SelectItem value="tm">🇹🇲 Turkmaniston</SelectItem>
          </SelectGroup>
          
          <SelectSeparator />
          
          <SelectGroup>
            <SelectLabel>Yevropa</SelectLabel>
            <SelectItem value="de">🇩🇪 Germaniya</SelectItem>
            <SelectItem value="fr">🇫🇷 Fransiya</SelectItem>
            <SelectItem value="uk">🇬🇧 Buyuk Britaniya</SelectItem>
          </SelectGroup>
          
          <SelectSeparator />
          
          <SelectGroup>
            <SelectLabel>Osiyo</SelectLabel>
            <SelectItem value="jp">🇯🇵 Yaponiya</SelectItem>
            <SelectItem value="kr">🇰🇷 Janubiy Koreya</SelectItem>
            <SelectItem value="cn">🇨🇳 Xitoy</SelectItem>
          </SelectGroup>
        </SelectContent>
      </Select>
    </div>
    
    <!-- Disabled Items -->
    <div class="space-y-2">
      <label class="text-sm font-medium">Tarif tanlang</label>
      <Select>
        <SelectTrigger>
          <SelectValue placeholder="Tarif tanlang..." />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="free">Bepul - $0/oy</SelectItem>
          <SelectItem value="pro">Pro - $10/oy</SelectItem>
          <SelectItem value="enterprise" disabled>
            Enterprise - Tez kunda
          </SelectItem>
        </SelectContent>
      </Select>
    </div>
  </div>
</template>
```

### Custom Select Component

```vue
<!-- src/components/ui/select/SelectField.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'
import { AlertCircle } from 'lucide-vue-next'

interface Option {
  value: string
  label: string
  disabled?: boolean
  icon?: string
}

interface Props {
  modelValue?: string
  options: Option[]
  placeholder?: string
  label?: string
  description?: string
  error?: string
  disabled?: boolean
  required?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  placeholder: 'Tanlang...',
})

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

const selectedLabel = computed(() => {
  const option = props.options.find(opt => opt.value === props.modelValue)
  return option?.label
})
</script>

<template>
  <div class="space-y-2">
    <!-- Label -->
    <label v-if="label" class="text-sm font-medium">
      {{ label }}
      <span v-if="required" class="text-destructive ml-1">*</span>
    </label>
    
    <!-- Select -->
    <Select 
      :model-value="modelValue"
      :disabled="disabled"
      @update:model-value="emit('update:modelValue', $event)"
    >
      <SelectTrigger :class="{ 'border-destructive': error }">
        <SelectValue :placeholder="placeholder" />
      </SelectTrigger>
      <SelectContent>
        <SelectItem 
          v-for="option in options" 
          :key="option.value"
          :value="option.value"
          :disabled="option.disabled"
        >
          <span class="flex items-center gap-2">
            <span v-if="option.icon">{{ option.icon }}</span>
            {{ option.label }}
          </span>
        </SelectItem>
      </SelectContent>
    </Select>
    
    <!-- Error / Description -->
    <p v-if="error" class="text-sm text-destructive flex items-center gap-1">
      <AlertCircle class="h-4 w-4" />
      {{ error }}
    </p>
    <p v-else-if="description" class="text-sm text-muted-foreground">
      {{ description }}
    </p>
  </div>
</template>
```

### Select Field Ishlatish

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import SelectField from '@/components/ui/select/SelectField.vue'
import { Button } from '@/components/ui/button'

const form = ref({
  category: '',
  priority: '',
  assignee: '',
})

const categories = [
  { value: 'bug', label: 'Bug', icon: '🐛' },
  { value: 'feature', label: 'Feature', icon: '✨' },
  { value: 'improvement', label: 'Improvement', icon: '📈' },
  { value: 'docs', label: 'Documentation', icon: '📚' },
]

const priorities = [
  { value: 'low', label: 'Past', icon: '🟢' },
  { value: 'medium', label: 'O\'rta', icon: '🟡' },
  { value: 'high', label: 'Yuqori', icon: '🟠' },
  { value: 'critical', label: 'Kritik', icon: '🔴' },
]

const assignees = [
  { value: 'ali', label: 'Ali Valiyev' },
  { value: 'vali', label: 'Vali Aliyev' },
  { value: 'soli', label: 'Soli Karimov', disabled: true },
]

const errors = computed(() => ({
  category: !form.value.category ? 'Kategoriya tanlash shart' : '',
  priority: !form.value.priority ? 'Prioritet tanlash shart' : '',
}))

function handleSubmit() {
  if (errors.value.category || errors.value.priority) {
    return
  }
  console.log('Form:', form.value)
}
</script>

<template>
  <form @submit.prevent="handleSubmit" class="space-y-6 max-w-md p-8">
    <h2 class="text-2xl font-bold">Yangi Task</h2>
    
    <SelectField
      v-model="form.category"
      :options="categories"
      label="Kategoriya"
      placeholder="Kategoriya tanlang..."
      :error="errors.category"
      required
    />
    
    <SelectField
      v-model="form.priority"
      :options="priorities"
      label="Prioritet"
      placeholder="Prioritet tanlang..."
      :error="errors.priority"
      required
    />
    
    <SelectField
      v-model="form.assignee"
      :options="assignees"
      label="Mas'ul"
      placeholder="Mas'ul tanlang..."
      description="Ixtiyoriy"
    />
    
    <Button type="submit" class="w-full">
      Task yaratish
    </Button>
  </form>
</template>
```

---

## 🃏 8. Card Component

### Card Anatomiyasi

```
┌─────────────────────────────────────────────┐
│ ┌─────────────────────────────────────────┐ │
│ │ [Image]                                 │ │ ← CardImage (ixtiyoriy)
│ └─────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────┐ │
│ │ Title                                   │ │ ← CardHeader
│ │ Description                             │ │
│ └─────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────┐ │
│ │                                         │ │
│ │ Content area                            │ │ ← CardContent
│ │                                         │ │
│ └─────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────┐ │
│ │ [Action buttons]                        │ │ ← CardFooter
│ └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

### Shadcn-Vue Card

```vue
<script setup lang="ts">
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Heart, MessageCircle, Share2, Bookmark } from 'lucide-vue-next'
</script>

<template>
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-8">
    <!-- Basic Card -->
    <Card>
      <CardHeader>
        <CardTitle>Card Title</CardTitle>
        <CardDescription>Card description goes here</CardDescription>
      </CardHeader>
      <CardContent>
        <p>Card content with some text explaining the card purpose.</p>
      </CardContent>
      <CardFooter>
        <Button>Action</Button>
      </CardFooter>
    </Card>
    
    <!-- Product Card -->
    <Card class="overflow-hidden">
      <img 
        src="https://picsum.photos/400/200" 
        alt="Product"
        class="w-full h-48 object-cover"
      />
      <CardHeader>
        <div class="flex items-center justify-between">
          <CardTitle>MacBook Pro</CardTitle>
          <Badge>Yangi</Badge>
        </div>
        <CardDescription>Apple M3 Pro chip</CardDescription>
      </CardHeader>
      <CardContent>
        <div class="flex items-center justify-between">
          <span class="text-2xl font-bold">$1,999</span>
          <span class="text-sm text-muted-foreground line-through">$2,499</span>
        </div>
      </CardContent>
      <CardFooter class="gap-2">
        <Button class="flex-1">Sotib olish</Button>
        <Button variant="outline" size="icon">
          <Heart class="h-4 w-4" />
        </Button>
      </CardFooter>
    </Card>
    
    <!-- Blog Post Card -->
    <Card>
      <CardHeader>
        <div class="flex items-center gap-2 mb-2">
          <Badge variant="secondary">Vue.js</Badge>
          <Badge variant="outline">Tutorial</Badge>
        </div>
        <CardTitle class="line-clamp-2">
          Vue 3 Composition API: To'liq Qo'llanma
        </CardTitle>
        <CardDescription>
          <div class="flex items-center gap-2 text-sm">
            <img 
              src="https://i.pravatar.cc/32" 
              alt="Author"
              class="w-6 h-6 rounded-full"
            />
            <span>Ali Valiyev</span>
            <span>•</span>
            <span>5 daqiqa o'qish</span>
          </div>
        </CardDescription>
      </CardHeader>
      <CardContent>
        <p class="text-muted-foreground line-clamp-3">
          Bu maqolada Vue 3 ning Composition API haqida batafsil 
          o'rganamiz. ref, reactive, computed va boshqa...
        </p>
      </CardContent>
      <CardFooter class="justify-between">
        <div class="flex items-center gap-4 text-muted-foreground">
          <button class="flex items-center gap-1 hover:text-foreground">
            <Heart class="h-4 w-4" />
            <span class="text-sm">124</span>
          </button>
          <button class="flex items-center gap-1 hover:text-foreground">
            <MessageCircle class="h-4 w-4" />
            <span class="text-sm">32</span>
          </button>
        </div>
        <div class="flex items-center gap-2">
          <Button variant="ghost" size="icon">
            <Share2 class="h-4 w-4" />
          </Button>
          <Button variant="ghost" size="icon">
            <Bookmark class="h-4 w-4" />
          </Button>
        </div>
      </CardFooter>
    </Card>
    
    <!-- Stats Card -->
    <Card>
      <CardHeader class="pb-2">
        <CardDescription>Jami foydalanuvchilar</CardDescription>
        <CardTitle class="text-4xl">12,345</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="text-xs text-muted-foreground">
          <span class="text-green-500 font-medium">+12.5%</span>
          o'tgan oyga nisbatan
        </div>
      </CardContent>
    </Card>
    
    <!-- User Profile Card -->
    <Card>
      <CardHeader>
        <div class="flex items-center gap-4">
          <img 
            src="https://i.pravatar.cc/64" 
            alt="User"
            class="w-16 h-16 rounded-full"
          />
          <div>
            <CardTitle>Ali Valiyev</CardTitle>
            <CardDescription>Senior Developer</CardDescription>
          </div>
        </div>
      </CardHeader>
      <CardContent>
        <div class="grid grid-cols-3 gap-4 text-center">
          <div>
            <div class="text-2xl font-bold">128</div>
            <div class="text-xs text-muted-foreground">Posts</div>
          </div>
          <div>
            <div class="text-2xl font-bold">1.2K</div>
            <div class="text-xs text-muted-foreground">Followers</div>
          </div>
          <div>
            <div class="text-2xl font-bold">256</div>
            <div class="text-xs text-muted-foreground">Following</div>
          </div>
        </div>
      </CardContent>
      <CardFooter>
        <Button class="w-full">Follow</Button>
      </CardFooter>
    </Card>
  </div>
</template>
```

---

## 🔔 9. Alert/Toast Component

### Alert vs Toast

```
ALERT - Sahifada statik ko'rinadi
┌─────────────────────────────────────────────┐
│ ⚠️ Ogohlantirish!                           │
│ Bu muhim xabar.                             │
└─────────────────────────────────────────────┘

TOAST - Vaqtinchalik, o'zi yo'qoladi
                    ┌─────────────────────────┐
                    │ ✅ Saqlandi!        ✕   │
                    └─────────────────────────┘
                              ↑
                    Ekran burchagida paydo bo'ladi
                    va 3-5 soniyadan keyin yo'qoladi
```

### Shadcn-Vue Alert

```vue
<script setup lang="ts">
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert'
import { 
  AlertCircle, 
  CheckCircle2, 
  Info, 
  AlertTriangle,
  Terminal 
} from 'lucide-vue-next'
</script>

<template>
  <div class="space-y-4 max-w-2xl p-8">
    <!-- Default Alert -->
    <Alert>
      <Terminal class="h-4 w-4" />
      <AlertTitle>Eslatma!</AlertTitle>
      <AlertDescription>
        Bu oddiy alert xabari. Foydalanuvchiga ma'lumot berish uchun ishlatiladi.
      </AlertDescription>
    </Alert>
    
    <!-- Info Alert -->
    <Alert variant="default" class="border-blue-500 bg-blue-50 dark:bg-blue-950">
      <Info class="h-4 w-4 text-blue-500" />
      <AlertTitle class="text-blue-700 dark:text-blue-300">Ma'lumot</AlertTitle>
      <AlertDescription class="text-blue-600 dark:text-blue-400">
        Yangi versiya chiqdi. Yangilash uchun bu yerga bosing.
      </AlertDescription>
    </Alert>
    
    <!-- Success Alert -->
    <Alert variant="default" class="border-green-500 bg-green-50 dark:bg-green-950">
      <CheckCircle2 class="h-4 w-4 text-green-500" />
      <AlertTitle class="text-green-700 dark:text-green-300">Muvaffaqiyat!</AlertTitle>
      <AlertDescription class="text-green-600 dark:text-green-400">
        Ma'lumotlar muvaffaqiyatli saqlandi.
      </AlertDescription>
    </Alert>
    
    <!-- Warning Alert -->
    <Alert variant="default" class="border-yellow-500 bg-yellow-50 dark:bg-yellow-950">
      <AlertTriangle class="h-4 w-4 text-yellow-500" />
      <AlertTitle class="text-yellow-700 dark:text-yellow-300">Ogohlantirish!</AlertTitle>
      <AlertDescription class="text-yellow-600 dark:text-yellow-400">
        Sessiya 5 daqiqadan keyin tugaydi. Iltimos, ishingizni saqlang.
      </AlertDescription>
    </Alert>
    
    <!-- Destructive Alert -->
    <Alert variant="destructive">
      <AlertCircle class="h-4 w-4" />
      <AlertTitle>Xato!</AlertTitle>
      <AlertDescription>
        Server bilan bog'lanishda xatolik yuz berdi. Qaytadan urinib ko'ring.
      </AlertDescription>
    </Alert>
  </div>
</template>
```

### Toast System

```vue
<!-- src/components/ui/toast/Toaster.vue -->
<script setup lang="ts">
import { useToast } from './use-toast'
import {
  Toast,
  ToastClose,
  ToastDescription,
  ToastProvider,
  ToastTitle,
  ToastViewport,
} from '.'
import { CheckCircle2, AlertCircle, Info, AlertTriangle } from 'lucide-vue-next'

const { toasts } = useToast()

const icons = {
  default: Info,
  success: CheckCircle2,
  error: AlertCircle,
  warning: AlertTriangle,
}
</script>

<template>
  <ToastProvider>
    <Toast v-for="toast in toasts" :key="toast.id" v-bind="toast">
      <div class="flex gap-3">
        <component 
          :is="icons[toast.variant || 'default']" 
          class="h-5 w-5 shrink-0"
          :class="{
            'text-green-500': toast.variant === 'success',
            'text-red-500': toast.variant === 'error',
            'text-yellow-500': toast.variant === 'warning',
          }"
        />
        <div class="grid gap-1">
          <ToastTitle v-if="toast.title">{{ toast.title }}</ToastTitle>
          <ToastDescription v-if="toast.description">
            {{ toast.description }}
          </ToastDescription>
        </div>
      </div>
      <ToastClose />
    </Toast>
    <ToastViewport />
  </ToastProvider>
</template>
```

### useToast Composable

```typescript
// src/components/ui/toast/use-toast.ts
import { ref, computed } from 'vue'

export interface Toast {
  id: string
  title?: string
  description?: string
  variant?: 'default' | 'success' | 'error' | 'warning' | 'destructive'
  duration?: number
  action?: {
    label: string
    onClick: () => void
  }
}

const toasts = ref<Toast[]>([])
const TOAST_LIMIT = 5
const TOAST_REMOVE_DELAY = 5000

function generateId() {
  return Math.random().toString(36).substring(2, 9)
}

function addToast(toast: Omit<Toast, 'id'>) {
  const id = generateId()
  const newToast: Toast = {
    ...toast,
    id,
    duration: toast.duration ?? TOAST_REMOVE_DELAY,
  }
  
  toasts.value = [newToast, ...toasts.value].slice(0, TOAST_LIMIT)
  
  // Auto remove
  if (newToast.duration > 0) {
    setTimeout(() => {
      removeToast(id)
    }, newToast.duration)
  }
  
  return id
}

function removeToast(id: string) {
  toasts.value = toasts.value.filter(t => t.id !== id)
}

function clearToasts() {
  toasts.value = []
}

export function useToast() {
  return {
    toasts: computed(() => toasts.value),
    toast: addToast,
    dismiss: removeToast,
    clear: clearToasts,
  }
}

// Shorthand functions
export const toast = {
  default: (title: string, description?: string) => 
    addToast({ title, description, variant: 'default' }),
  
  success: (title: string, description?: string) => 
    addToast({ title, description, variant: 'success' }),
  
  error: (title: string, description?: string) => 
    addToast({ title, description, variant: 'error' }),
  
  warning: (title: string, description?: string) => 
    addToast({ title, description, variant: 'warning' }),
}
```

### Toast Ishlatish

```vue
<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { useToast, toast } from '@/components/ui/toast'

const { dismiss, clear } = useToast()

function showDefaultToast() {
  toast.default('Xabar', 'Bu oddiy toast xabari')
}

function showSuccessToast() {
  toast.success('Muvaffaqiyat!', 'Ma\'lumotlar saqlandi')
}

function showErrorToast() {
  toast.error('Xato!', 'Nimadir xato ketdi')
}

function showWarningToast() {
  toast.warning('Ogohlantirish!', 'Sessiya tugamoqda')
}

async function handleSave() {
  const toastId = toast.default('Saqlanmoqda...', 'Iltimos kuting')
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 2000))
  
  dismiss(toastId)
  toast.success('Saqlandi!', 'Ma\'lumotlar muvaffaqiyatli saqlandi')
}
</script>

<template>
  <div class="space-y-4 p-8">
    <h2 class="text-2xl font-bold">Toast Demo</h2>
    
    <div class="flex flex-wrap gap-4">
      <Button @click="showDefaultToast">Default Toast</Button>
      <Button variant="secondary" @click="showSuccessToast">Success Toast</Button>
      <Button variant="destructive" @click="showErrorToast">Error Toast</Button>
      <Button variant="outline" @click="showWarningToast">Warning Toast</Button>
    </div>
    
    <div class="flex gap-4">
      <Button @click="handleSave">Saqlash (Loading)</Button>
      <Button variant="ghost" @click="clear">Barchasini tozalash</Button>
    </div>
  </div>
</template>
```

---

## 📑 10. Tabs Component

### Tabs Anatomiyasi

```
┌─────────────────────────────────────────────────────┐
│  [Tab 1]  [Tab 2]  [Tab 3]                          │ ← Tab List
│  ═══════                                            │ ← Active indicator
├─────────────────────────────────────────────────────┤
│                                                     │
│  Tab 1 content                                      │ ← Tab Panel
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Shadcn-Vue Tabs

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { User, Lock, Bell, CreditCard } from 'lucide-vue-next'

const activeTab = ref('account')
</script>

<template>
  <div class="max-w-2xl mx-auto p-8">
    <h2 class="text-2xl font-bold mb-6">Sozlamalar</h2>
    
    <Tabs v-model="activeTab" class="w-full">
      <TabsList class="grid w-full grid-cols-4">
        <TabsTrigger value="account" class="flex items-center gap-2">
          <User class="h-4 w-4" />
          <span class="hidden sm:inline">Profil</span>
        </TabsTrigger>
        <TabsTrigger value="password" class="flex items-center gap-2">
          <Lock class="h-4 w-4" />
          <span class="hidden sm:inline">Parol</span>
        </TabsTrigger>
        <TabsTrigger value="notifications" class="flex items-center gap-2">
          <Bell class="h-4 w-4" />
          <span class="hidden sm:inline">Bildirishnoma</span>
        </TabsTrigger>
        <TabsTrigger value="billing" class="flex items-center gap-2">
          <CreditCard class="h-4 w-4" />
          <span class="hidden sm:inline">To'lov</span>
        </TabsTrigger>
      </TabsList>
      
      <!-- Account Tab -->
      <TabsContent value="account">
        <Card>
          <CardHeader>
            <CardTitle>Profil</CardTitle>
            <CardDescription>
              Profil ma'lumotlaringizni tahrirlang
            </CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="space-y-2">
              <label class="text-sm font-medium">Ism</label>
              <Input placeholder="Ismingiz" />
            </div>
            <div class="space-y-2">
              <label class="text-sm font-medium">Email</label>
              <Input type="email" placeholder="email@example.com" />
            </div>
            <div class="space-y-2">
              <label class="text-sm font-medium">Bio</label>
              <textarea 
                class="w-full min-h-[100px] rounded-md border px-3 py-2 text-sm"
                placeholder="O'zingiz haqingizda..."
              />
            </div>
            <Button>Saqlash</Button>
          </CardContent>
        </Card>
      </TabsContent>
      
      <!-- Password Tab -->
      <TabsContent value="password">
        <Card>
          <CardHeader>
            <CardTitle>Parol</CardTitle>
            <CardDescription>
              Parolingizni o'zgartiring
            </CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="space-y-2">
              <label class="text-sm font-medium">Joriy parol</label>
              <Input type="password" />
            </div>
            <div class="space-y-2">
              <label class="text-sm font-medium">Yangi parol</label>
              <Input type="password" />
            </div>
            <div class="space-y-2">
              <label class="text-sm font-medium">Parolni tasdiqlang</label>
              <Input type="password" />
            </div>
            <Button>Parolni o'zgartirish</Button>
          </CardContent>
        </Card>
      </TabsContent>
      
      <!-- Notifications Tab -->
      <TabsContent value="notifications">
        <Card>
          <CardHeader>
            <CardTitle>Bildirishnomalar</CardTitle>
            <CardDescription>
              Bildirishnoma sozlamalarini boshqaring
            </CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="flex items-center justify-between">
              <div>
                <p class="font-medium">Email bildirishnomalar</p>
                <p class="text-sm text-muted-foreground">Yangiliklar haqida email oling</p>
              </div>
              <input type="checkbox" class="h-4 w-4" />
            </div>
            <div class="flex items-center justify-between">
              <div>
                <p class="font-medium">Push bildirishnomalar</p>
                <p class="text-sm text-muted-foreground">Brauzer bildirishnomalari</p>
              </div>
              <input type="checkbox" class="h-4 w-4" />
            </div>
            <div class="flex items-center justify-between">
              <div>
                <p class="font-medium">SMS bildirishnomalar</p>
                <p class="text-sm text-muted-foreground">Muhim xabarlar uchun SMS</p>
              </div>
              <input type="checkbox" class="h-4 w-4" />
            </div>
          </CardContent>
        </Card>
      </TabsContent>
      
      <!-- Billing Tab -->
      <TabsContent value="billing">
        <Card>
          <CardHeader>
            <CardTitle>To'lov</CardTitle>
            <CardDescription>
              To'lov usullarini boshqaring
            </CardDescription>
          </CardHeader>
          <CardContent class="space-y-4">
            <div class="rounded-lg border p-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-4">
                  <div class="h-10 w-16 rounded bg-gradient-to-r from-blue-600 to-blue-400" />
                  <div>
                    <p class="font-medium">•••• •••• •••• 4242</p>
                    <p class="text-sm text-muted-foreground">Expires 12/24</p>
                  </div>
                </div>
                <Button variant="outline" size="sm">Tahrirlash</Button>
              </div>
            </div>
            <Button variant="outline" class="w-full">
              + Yangi karta qo'shish
            </Button>
          </CardContent>
        </Card>
      </TabsContent>
    </Tabs>
  </div>
</template>
```

---

## 🛠️ 11. Custom Component Yaratish

Shadcn-vue componentlarini o'zgartirib, yangi componentlar yaratishni o'rganamiz.

### Avatar Component

```vue
<!-- src/components/ui/avatar/Avatar.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { cn } from '@/lib/utils'

interface Props {
  src?: string
  alt?: string
  fallback?: string
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
  shape?: 'circle' | 'square'
  status?: 'online' | 'offline' | 'away' | 'busy'
  class?: string
}

const props = withDefaults(defineProps<Props>(), {
  size: 'md',
  shape: 'circle',
})

const sizeClasses = {
  xs: 'h-6 w-6 text-xs',
  sm: 'h-8 w-8 text-sm',
  md: 'h-10 w-10 text-base',
  lg: 'h-12 w-12 text-lg',
  xl: 'h-16 w-16 text-xl',
}

const statusColors = {
  online: 'bg-green-500',
  offline: 'bg-gray-400',
  away: 'bg-yellow-500',
  busy: 'bg-red-500',
}

const initials = computed(() => {
  if (!props.fallback) return '?'
  return props.fallback
    .split(' ')
    .map(word => word[0])
    .join('')
    .toUpperCase()
    .slice(0, 2)
})

const hasError = ref(false)

function handleError() {
  hasError.value = true
}
</script>

<template>
  <div class="relative inline-block">
    <div
      :class="cn(
        'relative flex items-center justify-center overflow-hidden bg-muted',
        sizeClasses[size],
        shape === 'circle' ? 'rounded-full' : 'rounded-md',
        props.class
      )"
    >
      <img
        v-if="src && !hasError"
        :src="src"
        :alt="alt"
        class="h-full w-full object-cover"
        @error="handleError"
      />
      <span v-else class="font-medium text-muted-foreground">
        {{ initials }}
      </span>
    </div>
    
    <!-- Status indicator -->
    <span
      v-if="status"
      :class="cn(
        'absolute bottom-0 right-0 block rounded-full ring-2 ring-background',
        statusColors[status],
        size === 'xs' ? 'h-1.5 w-1.5' :
        size === 'sm' ? 'h-2 w-2' :
        size === 'md' ? 'h-2.5 w-2.5' :
        size === 'lg' ? 'h-3 w-3' : 'h-4 w-4'
      )"
    />
  </div>
</template>
```

### Avatar Group

```vue
<!-- src/components/ui/avatar/AvatarGroup.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import Avatar from './Avatar.vue'
import { cn } from '@/lib/utils'

interface User {
  id: string | number
  name: string
  avatar?: string
  status?: 'online' | 'offline' | 'away' | 'busy'
}

interface Props {
  users: User[]
  max?: number
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
}

const props = withDefaults(defineProps<Props>(), {
  max: 4,
  size: 'md',
})

const visibleUsers = computed(() => props.users.slice(0, props.max))
const remainingCount = computed(() => Math.max(0, props.users.length - props.max))

const overlapClasses = {
  xs: '-ml-2',
  sm: '-ml-2',
  md: '-ml-3',
  lg: '-ml-4',
  xl: '-ml-5',
}
</script>

<template>
  <div class="flex items-center">
    <Avatar
      v-for="(user, index) in visibleUsers"
      :key="user.id"
      :src="user.avatar"
      :fallback="user.name"
      :status="user.status"
      :size="size"
      :class="cn(
        'ring-2 ring-background',
        index > 0 && overlapClasses[size]
      )"
    />
    
    <div
      v-if="remainingCount > 0"
      :class="cn(
        'flex items-center justify-center rounded-full bg-muted ring-2 ring-background',
        overlapClasses[size],
        size === 'xs' ? 'h-6 w-6 text-xs' :
        size === 'sm' ? 'h-8 w-8 text-xs' :
        size === 'md' ? 'h-10 w-10 text-sm' :
        size === 'lg' ? 'h-12 w-12 text-base' : 'h-16 w-16 text-lg'
      )"
    >
      <span class="font-medium text-muted-foreground">
        +{{ remainingCount }}
      </span>
    </div>
  </div>
</template>
```

### Badge Component (Kengaytirilgan)

```vue
<!-- src/components/ui/badge/Badge.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@/lib/utils'

const badgeVariants = cva(
  'inline-flex items-center rounded-full border px-2.5 py-0.5 text-xs font-semibold transition-colors focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2',
  {
    variants: {
      variant: {
        default: 'border-transparent bg-primary text-primary-foreground hover:bg-primary/80',
        secondary: 'border-transparent bg-secondary text-secondary-foreground hover:bg-secondary/80',
        destructive: 'border-transparent bg-destructive text-destructive-foreground hover:bg-destructive/80',
        outline: 'text-foreground',
        success: 'border-transparent bg-green-500 text-white hover:bg-green-600',
        warning: 'border-transparent bg-yellow-500 text-white hover:bg-yellow-600',
        info: 'border-transparent bg-blue-500 text-white hover:bg-blue-600',
      },
      size: {
        default: 'px-2.5 py-0.5 text-xs',
        sm: 'px-2 py-0.5 text-[10px]',
        lg: 'px-3 py-1 text-sm',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
)

type BadgeVariants = VariantProps<typeof badgeVariants>

interface Props {
  variant?: BadgeVariants['variant']
  size?: BadgeVariants['size']
  removable?: boolean
  dot?: boolean
  class?: string
}

const props = defineProps<Props>()
const emit = defineEmits<{
  remove: []
}>()
</script>

<template>
  <div :class="cn(badgeVariants({ variant, size }), props.class)">
    <span
      v-if="dot"
      :class="cn(
        'mr-1.5 h-1.5 w-1.5 rounded-full',
        variant === 'success' ? 'bg-green-200' :
        variant === 'warning' ? 'bg-yellow-200' :
        variant === 'destructive' ? 'bg-red-200' :
        variant === 'info' ? 'bg-blue-200' : 'bg-current opacity-50'
      )"
    />
    <slot />
    <button
      v-if="removable"
      type="button"
      class="ml-1 -mr-1 h-3.5 w-3.5 rounded-full hover:bg-black/10 inline-flex items-center justify-center"
      @click="emit('remove')"
    >
      <span class="sr-only">Remove</span>
      <svg class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
      </svg>
    </button>
  </div>
</template>
```

### Skeleton Component

```vue
<!-- src/components/ui/skeleton/Skeleton.vue -->
<script setup lang="ts">
import { cn } from '@/lib/utils'

interface Props {
  class?: string
}

const props = defineProps<Props>()
</script>

<template>
  <div
    :class="cn(
      'animate-pulse rounded-md bg-muted',
      props.class
    )"
  />
</template>
```

### Skeleton Ishlatish

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { Skeleton } from '@/components/ui/skeleton'
import { Card, CardContent, CardHeader } from '@/components/ui/card'

const isLoading = ref(true)
const user = ref(null)

onMounted(async () => {
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 2000))
  user.value = {
    name: 'Ali Valiyev',
    email: 'ali@example.com',
    avatar: 'https://i.pravatar.cc/100',
  }
  isLoading.value = false
})
</script>

<template>
  <Card class="w-[350px]">
    <CardHeader class="flex flex-row items-center gap-4">
      <!-- Avatar skeleton -->
      <Skeleton v-if="isLoading" class="h-12 w-12 rounded-full" />
      <img v-else :src="user.avatar" class="h-12 w-12 rounded-full" />
      
      <div class="flex-1 space-y-2">
        <!-- Name skeleton -->
        <Skeleton v-if="isLoading" class="h-4 w-[150px]" />
        <p v-else class="font-medium">{{ user.name }}</p>
        
        <!-- Email skeleton -->
        <Skeleton v-if="isLoading" class="h-3 w-[200px]" />
        <p v-else class="text-sm text-muted-foreground">{{ user.email }}</p>
      </div>
    </CardHeader>
    
    <CardContent>
      <!-- Content skeleton -->
      <div v-if="isLoading" class="space-y-2">
        <Skeleton class="h-4 w-full" />
        <Skeleton class="h-4 w-full" />
        <Skeleton class="h-4 w-3/4" />
      </div>
      <p v-else>
        Bu foydalanuvchi haqida qo'shimcha ma'lumot...
      </p>
    </CardContent>
  </Card>
</template>
```

---

## 🎯 12. Amaliy Loyiha

Barcha componentlarni birlashtirib, **Dashboard** sahifasi yaratamiz:

```vue
<!-- src/views/Dashboard.vue -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { 
  Card, CardContent, CardDescription, CardHeader, CardTitle 
} from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
import { Badge } from '@/components/ui/badge'
import { Avatar, AvatarGroup } from '@/components/ui/avatar'
import { Skeleton } from '@/components/ui/skeleton'
import { 
  Dialog, DialogContent, DialogHeader, DialogTitle, DialogFooter 
} from '@/components/ui/dialog'
import { toast } from '@/components/ui/toast'
import { 
  Users, DollarSign, ShoppingCart, TrendingUp,
  Plus, Search, MoreHorizontal
} from 'lucide-vue-next'

// State
const isLoading = ref(true)
const showNewUserDialog = ref(false)
const searchQuery = ref('')

// Data
const stats = ref([
  { title: 'Jami foydalanuvchilar', value: '12,345', change: '+12.5%', icon: Users },
  { title: 'Daromad', value: '$45,231', change: '+8.2%', icon: DollarSign },
  { title: 'Buyurtmalar', value: '1,234', change: '+23.1%', icon: ShoppingCart },
  { title: 'O\'sish', value: '15.3%', change: '+4.5%', icon: TrendingUp },
])

const recentUsers = ref([
  { id: 1, name: 'Ali Valiyev', email: 'ali@example.com', status: 'online', role: 'Admin' },
  { id: 2, name: 'Vali Aliyev', email: 'vali@example.com', status: 'offline', role: 'User' },
  { id: 3, name: 'Soli Karimov', email: 'soli@example.com', status: 'away', role: 'Editor' },
  { id: 4, name: 'Olim Toshev', email: 'olim@example.com', status: 'online', role: 'User' },
])

const teamMembers = ref([
  { id: 1, name: 'Ali', avatar: 'https://i.pravatar.cc/100?img=1', status: 'online' },
  { id: 2, name: 'Vali', avatar: 'https://i.pravatar.cc/100?img=2', status: 'online' },
  { id: 3, name: 'Soli', avatar: 'https://i.pravatar.cc/100?img=3', status: 'away' },
  { id: 4, name: 'Olim', avatar: 'https://i.pravatar.cc/100?img=4', status: 'offline' },
  { id: 5, name: 'Karim', avatar: 'https://i.pravatar.cc/100?img=5', status: 'online' },
  { id: 6, name: 'Jasur', avatar: 'https://i.pravatar.cc/100?img=6', status: 'online' },
])

// Methods
onMounted(async () => {
  await new Promise(resolve => setTimeout(resolve, 1500))
  isLoading.value = false
})

function handleAddUser() {
  showNewUserDialog.value = false
  toast.success('Muvaffaqiyat!', 'Yangi foydalanuvchi qo\'shildi')
}
</script>

<template>
  <div class="min-h-screen bg-background">
    <!-- Header -->
    <header class="border-b">
      <div class="container flex h-16 items-center justify-between">
        <h1 class="text-xl font-bold">Dashboard</h1>
        
        <div class="flex items-center gap-4">
          <div class="relative">
            <Search class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
            <Input 
              v-model="searchQuery"
              placeholder="Qidirish..."
              class="w-[200px] pl-9"
            />
          </div>
          
          <Button @click="showNewUserDialog = true">
            <Plus class="mr-2 h-4 w-4" />
            Yangi foydalanuvchi
          </Button>
          
          <Avatar 
            src="https://i.pravatar.cc/100" 
            fallback="AV"
            status="online"
          />
        </div>
      </div>
    </header>
    
    <!-- Main Content -->
    <main class="container py-8">
      <!-- Stats Cards -->
      <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4 mb-8">
        <Card v-for="stat in stats" :key="stat.title">
          <CardHeader class="flex flex-row items-center justify-between pb-2">
            <CardTitle class="text-sm font-medium text-muted-foreground">
              {{ stat.title }}
            </CardTitle>
            <component :is="stat.icon" class="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <template v-if="isLoading">
              <Skeleton class="h-8 w-24 mb-1" />
              <Skeleton class="h-4 w-16" />
            </template>
            <template v-else>
              <div class="text-2xl font-bold">{{ stat.value }}</div>
              <p class="text-xs text-green-500">{{ stat.change }} o'tgan oyga nisbatan</p>
            </template>
          </CardContent>
        </Card>
      </div>
      
      <!-- Tabs Section -->
      <Tabs default-value="users" class="space-y-4">
        <TabsList>
          <TabsTrigger value="users">Foydalanuvchilar</TabsTrigger>
          <TabsTrigger value="analytics">Analitika</TabsTrigger>
          <TabsTrigger value="reports">Hisobotlar</TabsTrigger>
        </TabsList>
        
        <TabsContent value="users">
          <Card>
            <CardHeader>
              <div class="flex items-center justify-between">
                <div>
                  <CardTitle>So'nggi foydalanuvchilar</CardTitle>
                  <CardDescription>Oxirgi qo'shilgan foydalanuvchilar ro'yxati</CardDescription>
                </div>
                <AvatarGroup :users="teamMembers" :max="4" size="sm" />
              </div>
            </CardHeader>
            <CardContent>
              <div class="space-y-4">
                <template v-if="isLoading">
                  <div v-for="i in 4" :key="i" class="flex items-center gap-4">
                    <Skeleton class="h-10 w-10 rounded-full" />
                    <div class="flex-1 space-y-2">
                      <Skeleton class="h-4 w-[200px]" />
                      <Skeleton class="h-3 w-[150px]" />
                    </div>
                    <Skeleton class="h-6 w-16" />
                  </div>
                </template>
                
                <template v-else>
                  <div 
                    v-for="user in recentUsers" 
                    :key="user.id"
                    class="flex items-center justify-between p-2 rounded-lg hover:bg-muted/50 transition-colors"
                  >
                    <div class="flex items-center gap-4">
                      <Avatar 
                        :fallback="user.name" 
                        :status="user.status"
                      />
                      <div>
                        <p class="font-medium">{{ user.name }}</p>
                        <p class="text-sm text-muted-foreground">{{ user.email }}</p>
                      </div>
                    </div>
                    
                    <div class="flex items-center gap-2">
                      <Badge 
                        :variant="user.role === 'Admin' ? 'default' : 'secondary'"
                      >
                        {{ user.role }}
                      </Badge>
                      <Button variant="ghost" size="icon">
                        <MoreHorizontal class="h-4 w-4" />
                      </Button>
                    </div>
                  </div>
                </template>
              </div>
            </CardContent>
          </Card>
        </TabsContent>
        
        <TabsContent value="analytics">
          <Card>
            <CardHeader>
              <CardTitle>Analitika</CardTitle>
              <CardDescription>Trafik va foydalanish statistikasi</CardDescription>
            </CardHeader>
            <CardContent>
              <p class="text-muted-foreground">Analitika ma'lumotlari bu yerda ko'rsatiladi...</p>
            </CardContent>
          </Card>
        </TabsContent>
        
        <TabsContent value="reports">
          <Card>
            <CardHeader>
              <CardTitle>Hisobotlar</CardTitle>
              <CardDescription>Oylik va yillik hisobotlar</CardDescription>
            </CardHeader>
            <CardContent>
              <p class="text-muted-foreground">Hisobotlar bu yerda ko'rsatiladi...</p>
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </main>
    
    <!-- New User Dialog -->
    <Dialog v-model:open="showNewUserDialog">
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Yangi foydalanuvchi qo'shish</DialogTitle>
        </DialogHeader>
        
        <div class="space-y-4 py-4">
          <div class="space-y-2">
            <label class="text-sm font-medium">Ism</label>
            <Input placeholder="Ism kiriting" />
          </div>
          <div class="space-y-2">
            <label class="text-sm font-medium">Email</label>
            <Input type="email" placeholder="email@example.com" />
          </div>
        </div>
        
        <DialogFooter>
          <Button variant="outline" @click="showNewUserDialog = false">
            Bekor qilish
          </Button>
          <Button @click="handleAddUser">
            Qo'shish
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  </div>
</template>
```

---

## 📝 Xulosa

Bu darsda o'rgandik:

1. **Shadcn-Vue** - zamonaviy UI library o'rnatish va sozlash
2. **Design System** - CSS variables va design tokens
3. **CVA** - Class Variance Authority bilan variant management
4. **Componentlar** - Button, Input, Dialog, Select, Card, Alert, Toast, Tabs
5. **Custom Components** - Avatar, Badge, Skeleton yaratish
6. **Amaliy loyiha** - Dashboard sahifasi

### Keyingi Qadamlar

- Boshqa shadcn-vue componentlarini o'rganish (Table, Form, Calendar)
- Accessibility (a11y) ni chuqurroq o'rganish
- Dark mode implementatsiya
- Component testing

---

## 🔗 Foydali Havolalar

- [shadcn-vue](https://www.shadcn-vue.com/) - Rasmiy dokumentatsiya
- [Radix Vue](https://www.radix-vue.com/) - Headless components
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [CVA](https://cva.style/) - Class Variance Authority
- [Lucide Icons](https://lucide.dev/) - Icon library

---

## 🔗 Keyingi Dars

[15-Kun: Loyiha - Blog Application →](./15-project-blog.md)
