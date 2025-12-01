# 📘 22-Kun: Render Functions va JSX

> **Maqsad:** Vue ning eng kuchli xususiyati - Render Functions va JSX ni chuqur o'rganish
> **Vaqt:** 4-5 soat
> **Darajasi:** Yuqori

---

## 📋 Mundarija

1. [Render Function Nima?](#-1-render-function-nima)
2. [Virtual DOM Tushunchasi](#-2-virtual-dom-tushunchasi)
3. [h() Funksiyasi](#-3-h-funksiyasi)
4. [JSX Vue da](#-4-jsx-vue-da)
5. [Amaliy Misollar](#-5-amaliy-misollar)
6. [Qachon Ishlatish Kerak?](#-6-qachon-ishlatish-kerak)

---

## 🎯 1. Render Function Nima?

### Hayotiy Misol

Tasavvur qiling, siz uy quryapsiz:

**Template** - bu tayyor loyiha (blueprint):
```
┌─────────────────┐
│     Uy loyihasi │
│  ┌───┐  ┌───┐   │
│  │   │  │   │   │ ← Tayyor shakl
│  └───┘  └───┘   │
└─────────────────┘
```

**Render Function** - bu g'ishtlarni qo'lda terish:
```
🧱 + 🧱 + 🧱 = Devor
Devor + Devor + Tom = Uy
```

### Template vs Render Function

```vue
<!-- Template usuli (deklarativ) -->
<template>
  <div class="container">
    <h1>{{ title }}</h1>
    <p>{{ description }}</p>
  </div>
</template>

<script setup>
const title = 'Salom'
const description = 'Bu template'
</script>
```

```typescript
// Render function usuli (imperativ)
import { h, defineComponent } from 'vue'

export default defineComponent({
  setup() {
    const title = 'Salom'
    const description = 'Bu render function'
    
    return () => h('div', { class: 'container' }, [
      h('h1', title),
      h('p', description)
    ])
  }
})
```

### Nega Render Function Kerak?

```
Template yetarli bo'lmagan holatlar:

1. 🔄 Dinamik component yaratish
2. 🎯 Murakkab shartli rendering
3. 📦 Higher-Order Components (HOC)
4. 🛠️ UI Library yaratish
5. ⚡ Performance optimization
```

---

## 🌳 2. Virtual DOM Tushunchasi

### Virtual DOM Nima?

**Real DOM** - bu brauzerda ko'rinadigan haqiqiy elementlar.
**Virtual DOM** - bu JavaScript obyektlari sifatida DOM ning "nusxasi".

```
Real DOM (sekin):
┌─────────────────────────────────┐
│ <div>                           │
│   <h1>Salom</h1>                │ ← Brauzer bilan ishlash
│   <p>Dunyo</p>                  │    sekin
│ </div>                          │
└─────────────────────────────────┘

Virtual DOM (tez):
┌─────────────────────────────────┐
│ {                               │
│   tag: 'div',                   │
│   children: [                   │ ← JavaScript obyekti
│     { tag: 'h1', text: 'Salom'},│    tez
│     { tag: 'p', text: 'Dunyo' } │
│   ]                             │
│ }                               │
└─────────────────────────────────┘
```

### Virtual DOM Qanday Ishlaydi?

```
1. State o'zgaradi
        ↓
2. Yangi Virtual DOM yaratiladi
        ↓
3. Eski va yangi Virtual DOM taqqoslanadi (diffing)
        ↓
4. Faqat o'zgargan qismlar Real DOM ga qo'llanadi (patching)
```

### VNode (Virtual Node)

```typescript
// VNode strukturasi
interface VNode {
  type: string | Component    // 'div', 'span', yoki Component
  props: object | null        // { class: 'btn', onClick: fn }
  children: VNode[] | string  // Ichki elementlar yoki matn
  key: string | number | null // Unikal identifikator
  // ... boshqa ichki xususiyatlar
}
```

---

## 🔧 3. h() Funksiyasi

### h() Nima?

`h()` - bu **hyperscript** funksiyasi. VNode yaratish uchun ishlatiladi.

```typescript
import { h } from 'vue'

// Sintaksis
h(type, props?, children?)

// type - element turi ('div', 'span', Component)
// props - attributlar va eventlar
// children - ichki content
```

### Oddiy Misollar

```typescript
import { h } from 'vue'

// 1. Oddiy element
h('div')
// <div></div>

// 2. Matn bilan
h('p', 'Salom Dunyo')
// <p>Salom Dunyo</p>

// 3. Class bilan
h('div', { class: 'container' }, 'Content')
// <div class="container">Content</div>

// 4. Bir nechta class
h('div', { class: ['btn', 'btn-primary'] })
// <div class="btn btn-primary"></div>

// 5. Dinamik class
h('div', { class: { active: isActive, disabled: isDisabled } })

// 6. Style
h('div', { style: { color: 'red', fontSize: '16px' } })
// <div style="color: red; font-size: 16px;"></div>

// 7. Attributlar
h('input', { 
  type: 'text', 
  placeholder: 'Yozing...',
  disabled: true 
})

// 8. Event handlers
h('button', { 
  onClick: () => console.log('Bosildi!'),
  onMouseenter: () => console.log('Hover!')
}, 'Bos')

// 9. Ichki elementlar (children)
h('div', [
  h('h1', 'Sarlavha'),
  h('p', 'Paragraf'),
  h('button', 'Tugma')
])

// 10. Fragment (bir nechta root element)
h('div', [
  h('span', 'Birinchi'),
  h('span', 'Ikkinchi')
])
```

### Props Batafsil

```typescript
import { h } from 'vue'

h('div', {
  // Class
  class: 'container',
  class: ['btn', 'primary'],
  class: { active: true, disabled: false },
  
  // Style
  style: 'color: red',
  style: { color: 'red', fontSize: '16px' },
  
  // HTML Attributes
  id: 'my-id',
  'data-id': '123',
  
  // DOM Properties
  innerHTML: '<b>Bold</b>',
  textContent: 'Text',
  
  // Event Listeners (on prefix)
  onClick: handler,
  onClickCapture: handler,  // Capture phase
  'onClick.once': handler,  // Once modifier
  
  // v-model uchun
  modelValue: value,
  'onUpdate:modelValue': (val) => { value = val },
  
  // Custom events
  onMyEvent: handler,
  
  // Key (v-for uchun)
  key: 'unique-key',
  
  // Ref
  ref: myRef,
})
```

### Component bilan h()

```typescript
import { h, defineComponent, ref } from 'vue'
import MyButton from './MyButton.vue'

// Component render qilish
h(MyButton, {
  variant: 'primary',
  size: 'lg',
  onClick: () => console.log('Clicked!')
}, 'Click me')

// Slots bilan
h(MyButton, null, {
  default: () => 'Default slot',
  icon: () => h('span', '🔔'),
})

// Scoped slots
h(MyList, null, {
  default: ({ item }) => h('li', item.name)
})
```

### Render Function Component

```typescript
// components/RenderButton.ts
import { h, defineComponent, type PropType } from 'vue'

export default defineComponent({
  name: 'RenderButton',
  
  props: {
    variant: {
      type: String as PropType<'primary' | 'secondary' | 'danger'>,
      default: 'primary'
    },
    size: {
      type: String as PropType<'sm' | 'md' | 'lg'>,
      default: 'md'
    },
    disabled: Boolean,
    loading: Boolean,
  },
  
  emits: ['click'],
  
  setup(props, { slots, emit }) {
    const handleClick = (event: MouseEvent) => {
      if (!props.disabled && !props.loading) {
        emit('click', event)
      }
    }
    
    return () => {
      const classes = [
        'btn',
        `btn-${props.variant}`,
        `btn-${props.size}`,
        {
          'btn-disabled': props.disabled,
          'btn-loading': props.loading,
        }
      ]
      
      return h(
        'button',
        {
          class: classes,
          disabled: props.disabled || props.loading,
          onClick: handleClick,
        },
        [
          props.loading && h('span', { class: 'spinner' }, '⏳'),
          slots.default?.()
        ]
      )
    }
  }
})
```

---

## ⚛️ 4. JSX Vue da

### JSX Nima?

JSX - bu JavaScript ichida HTML yozish imkonini beruvchi sintaksis kengaytmasi.

```tsx
// JSX
const element = <div class="container">Hello</div>

// h() ga kompilyatsiya qilinadi
const element = h('div', { class: 'container' }, 'Hello')
```

### JSX O'rnatish

```bash
# Vite loyihada
npm install -D @vitejs/plugin-vue-jsx
```

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueJsx from '@vitejs/plugin-vue-jsx'

export default defineConfig({
  plugins: [vue(), vueJsx()],
})
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "jsx": "preserve",
    "jsxImportSource": "vue"
  }
}
```

### JSX Sintaksisi

```tsx
// components/JsxButton.tsx
import { defineComponent, ref, type PropType } from 'vue'

export default defineComponent({
  name: 'JsxButton',
  
  props: {
    variant: {
      type: String as PropType<'primary' | 'secondary'>,
      default: 'primary'
    }
  },
  
  emits: ['click'],
  
  setup(props, { slots, emit }) {
    const count = ref(0)
    
    const handleClick = () => {
      count.value++
      emit('click', count.value)
    }
    
    return () => (
      <button 
        class={['btn', `btn-${props.variant}`]}
        onClick={handleClick}
      >
        {slots.default?.()}
        <span class="count">({count.value})</span>
      </button>
    )
  }
})
```

### JSX vs Template Farqlari

```tsx
// 1. Class binding
// Template: :class="{ active: isActive }"
// JSX:
<div class={{ active: isActive, disabled: isDisabled }} />

// 2. Style binding
// Template: :style="{ color: textColor }"
// JSX:
<div style={{ color: textColor, fontSize: '16px' }} />

// 3. Event handling
// Template: @click="handleClick"
// JSX:
<button onClick={handleClick} />

// 4. v-model
// Template: v-model="value"
// JSX:
<input 
  value={value.value} 
  onInput={(e) => value.value = e.target.value} 
/>

// 5. v-if
// Template: v-if="show"
// JSX:
{show && <div>Visible</div>}
{show ? <div>Yes</div> : <div>No</div>}

// 6. v-for
// Template: v-for="item in items" :key="item.id"
// JSX:
{items.map(item => (
  <div key={item.id}>{item.name}</div>
))}

// 7. v-show
// Template: v-show="visible"
// JSX:
<div style={{ display: visible ? 'block' : 'none' }} />

// 8. Slots
// Template: <slot name="header" />
// JSX:
{slots.header?.()}

// 9. Scoped slots
// Template: <slot :item="item" />
// JSX:
{slots.default?.({ item })}
```

### Functional Component (JSX)

```tsx
// components/FunctionalCard.tsx
import type { FunctionalComponent } from 'vue'

interface CardProps {
  title: string
  description?: string
}

const FunctionalCard: FunctionalComponent<CardProps> = (props, { slots }) => {
  return (
    <div class="card">
      <div class="card-header">
        <h3>{props.title}</h3>
      </div>
      <div class="card-body">
        {props.description && <p>{props.description}</p>}
        {slots.default?.()}
      </div>
      {slots.footer && (
        <div class="card-footer">
          {slots.footer()}
        </div>
      )}
    </div>
  )
}

FunctionalCard.props = ['title', 'description']

export default FunctionalCard
```

---

## 🛠️ 5. Amaliy Misollar

### Misol 1: Dinamik Heading Component

```tsx
// components/DynamicHeading.tsx
import { defineComponent, type PropType } from 'vue'

export default defineComponent({
  name: 'DynamicHeading',
  
  props: {
    level: {
      type: Number as PropType<1 | 2 | 3 | 4 | 5 | 6>,
      default: 1,
      validator: (v: number) => v >= 1 && v <= 6
    }
  },
  
  setup(props, { slots }) {
    return () => {
      const Tag = `h${props.level}` as keyof JSX.IntrinsicElements
      return <Tag class="heading">{slots.default?.()}</Tag>
    }
  }
})
```

```vue
<!-- Ishlatish -->
<template>
  <DynamicHeading :level="1">H1 Sarlavha</DynamicHeading>
  <DynamicHeading :level="2">H2 Sarlavha</DynamicHeading>
  <DynamicHeading :level="3">H3 Sarlavha</DynamicHeading>
</template>
```

### Misol 2: Recursive Tree Component

```tsx
// components/TreeView.tsx
import { defineComponent, type PropType } from 'vue'

interface TreeNode {
  id: string
  label: string
  children?: TreeNode[]
}

export default defineComponent({
  name: 'TreeView',
  
  props: {
    nodes: {
      type: Array as PropType<TreeNode[]>,
      required: true
    },
    depth: {
      type: Number,
      default: 0
    }
  },
  
  emits: ['select'],
  
  setup(props, { emit }) {
    const handleSelect = (node: TreeNode) => {
      emit('select', node)
    }
    
    const renderNode = (node: TreeNode, depth: number) => {
      const hasChildren = node.children && node.children.length > 0
      
      return (
        <div class="tree-node" style={{ paddingLeft: `${depth * 20}px` }}>
          <div 
            class="tree-node-label"
            onClick={() => handleSelect(node)}
          >
            {hasChildren && <span class="tree-icon">📁</span>}
            {!hasChildren && <span class="tree-icon">📄</span>}
            <span>{node.label}</span>
          </div>
          
          {hasChildren && (
            <div class="tree-children">
              {node.children!.map(child => renderNode(child, depth + 1))}
            </div>
          )}
        </div>
      )
    }
    
    return () => (
      <div class="tree-view">
        {props.nodes.map(node => renderNode(node, props.depth))}
      </div>
    )
  }
})
```

### Misol 3: Higher-Order Component (HOC)

```tsx
// composables/withLoading.tsx
import { defineComponent, type Component, h } from 'vue'

export function withLoading<T extends Component>(
  WrappedComponent: T,
  loadingComponent?: Component
) {
  return defineComponent({
    name: 'WithLoading',
    
    props: {
      loading: {
        type: Boolean,
        default: false
      }
    },
    
    setup(props, { attrs, slots }) {
      return () => {
        if (props.loading) {
          return loadingComponent 
            ? h(loadingComponent)
            : <div class="loading-spinner">Yuklanmoqda...</div>
        }
        
        return h(WrappedComponent, attrs, slots)
      }
    }
  })
}

// Ishlatish
import UserList from './UserList.vue'
const UserListWithLoading = withLoading(UserList)

// Template da
// <UserListWithLoading :loading="isLoading" :users="users" />
```

### Misol 4: Render Props Pattern

```tsx
// components/MouseTracker.tsx
import { defineComponent, ref, onMounted, onUnmounted } from 'vue'

export default defineComponent({
  name: 'MouseTracker',
  
  setup(props, { slots }) {
    const x = ref(0)
    const y = ref(0)
    
    const handleMouseMove = (event: MouseEvent) => {
      x.value = event.clientX
      y.value = event.clientY
    }
    
    onMounted(() => {
      window.addEventListener('mousemove', handleMouseMove)
    })
    
    onUnmounted(() => {
      window.removeEventListener('mousemove', handleMouseMove)
    })
    
    // Render prop pattern - slot orqali ma'lumot uzatish
    return () => slots.default?.({ x: x.value, y: y.value })
  }
})
```

```vue
<!-- Ishlatish -->
<template>
  <MouseTracker v-slot="{ x, y }">
    <div class="cursor-tracker">
      Mouse pozitsiyasi: {{ x }}, {{ y }}
    </div>
  </MouseTracker>
</template>
```

---

## ❓ 6. Qachon Ishlatish Kerak?

### Template Ishlatish ✅

```
- Oddiy UI componentlar
- Statik layout
- Ko'p ishlatilmaydigan componentlar
- Jamoa bilan ishlash (o'qish oson)
```

### Render Function / JSX Ishlatish ✅

```
- Dinamik component yaratish (h1-h6, dinamik tag)
- Murakkab shartli rendering
- Higher-Order Components
- UI Library yaratish
- Recursive componentlar (Tree, Menu)
- Performance critical componentlar
```

### Taqqoslash

| Xususiyat | Template | Render Function |
|-----------|----------|-----------------|
| O'qish | ✅ Oson | ⚠️ Murakkab |
| Yozish | ✅ Tez | ⚠️ Ko'p kod |
| Moslashuvchanlik | ⚠️ Cheklangan | ✅ To'liq |
| Performance | ✅ Optimized | ✅ Optimized |
| TypeScript | ⚠️ Cheklangan | ✅ To'liq |
| IDE Support | ✅ Yaxshi | ✅ Yaxshi (JSX) |

---

## 📝 Xulosa

Bu darsda o'rgandik:

1. **Render Function** - VNode yaratish uchun h() funksiyasi
2. **Virtual DOM** - DOM ning JavaScript representatsiyasi
3. **h() sintaksisi** - props, events, children
4. **JSX** - JavaScript ichida HTML yozish
5. **Amaliy misollar** - Dynamic components, HOC, Render props

### Eslab Qoling

- Template - ko'p hollarda yetarli va tavsiya etiladi
- Render Function - maxsus holatlar uchun
- JSX - React dan kelganlar uchun qulay

---

## 🔗 Keyingi Dars

[23-Kun: Plugins va Mixins →](./23-plugins-mixins.md)
