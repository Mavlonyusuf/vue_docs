# 📘 21-Kun: Custom Directives (Maxsus Direktivalar)

> **Maqsad:** Vue.js da o'z direktivalaringizni yaratishni noldan to professional darajagacha o'rganish
> **Vaqt:** 3-4 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Directive Nima va Nega Kerak?](#-1-directive-nima-va-nega-kerak)
2. [Vue ning O'rnatilgan Direktivlari](#-2-vue-ning-ornatilgan-direktivlari)
3. [Birinchi Custom Directive](#-3-birinchi-custom-directive)
4. [Directive Lifecycle Hooks](#-4-directive-lifecycle-hooks)
5. [Binding Object - Ma'lumot Olish](#-5-binding-object---malumot-olish)
6. [Argumentlar va Modifikatorlar](#-6-argumentlar-va-modifikatorlar)
7. [Amaliy Misollar](#-7-amaliy-misollar)
8. [Local vs Global Directives](#-8-local-vs-global-directives)
9. [Directives Plugin](#-9-directives-plugin)
10. [Xatolar va Yechimlar](#-10-xatolar-va-yechimlar)
11. [Amaliy Mashqlar](#-11-amaliy-mashqlar)

---

## 🎯 1. Directive Nima va Nega Kerak?

### Hayotiy Misol Bilan Tushuntirish

Tasavvur qiling, siz uy quryapsiz. Sizda tayyor asboblar bor:
- 🔨 Bolg'a - mix qoqish uchun
- 🪚 Arra - kesish uchun
- 🪛 Tornavida - vint burash uchun

Bu asboblar - Vue ning **o'rnatilgan direktivlari**: `v-if`, `v-for`, `v-model`, `v-show`.

Lekin ba'zan sizga **maxsus asbob** kerak bo'ladi:
- Maxsus shakldagi mix qoqish uchun
- Maxsus materialga ishlov berish uchun
- Maxsus vazifa bajarish uchun

**Custom Directive** - bu sizning o'zingiz yasagan maxsus asbob!

### Directive Nima Qiladi?

Directive - bu **DOM elementiga maxsus xatti-harakatlar qo'shish** usuli.

```
Oddiy element:
<input type="text" />

Directive bilan:
<input type="text" v-focus />
                   ^^^^^^^^
                   Bu directive!
                   Sahifa ochilganda input avtomatik focus bo'ladi
```

### Nega Custom Directive Kerak?

**Muammo:** Ba'zi vazifalar har doim takrorlanadi:

```javascript
// Har safar input ochilganda focus qilish kerak
document.getElementById('search').focus()
document.getElementById('username').focus()
document.getElementById('email').focus()
// ... 100 ta joyda xuddi shu kod!
```

**Yechim:** Bir marta directive yozib, qayta ishlatamiz:

```vue
<input v-focus />  <!-- Avtomatik focus! -->
<input v-focus />  <!-- Bu ham! -->
<input v-focus />  <!-- Bu ham! -->
```

### Directive vs Component - Qachon Qaysi Birini Ishlatish?

| Vazifa | Directive | Component |
|--------|-----------|-----------|
| DOM manipulyatsiya (focus, scroll) | ✅ Yaxshi | ❌ Ortiqcha |
| UI element yaratish (button, card) | ❌ Noto'g'ri | ✅ Yaxshi |
| Event handling (click outside) | ✅ Yaxshi | ⚠️ Mumkin |
| Ma'lumot ko'rsatish | ❌ Noto'g'ri | ✅ Yaxshi |
| Third-party library integratsiya | ✅ Yaxshi | ⚠️ Mumkin |
| Animatsiya qo'shish | ✅ Yaxshi | ⚠️ Mumkin |

**Qoida:** Agar yangi UI element kerak bo'lsa - **Component**. Agar mavjud elementga xatti-harakat qo'shish kerak bo'lsa - **Directive**.

---

## 🔧 2. Vue ning O'rnatilgan Direktivlari

Custom directive yaratishdan oldin, Vue ning tayyor direktivlarini eslaylik:

### v-if / v-else-if / v-else

```vue
<template>
  <!-- Shartli render -->
  <div v-if="score >= 90">A'lo! 🏆</div>
  <div v-else-if="score >= 70">Yaxshi 👍</div>
  <div v-else-if="score >= 50">O'rtacha 📚</div>
  <div v-else>Qayta o'qing 📖</div>
</template>
```

### v-show

```vue
<template>
  <!-- CSS display bilan yashirish -->
  <div v-show="isVisible">Ko'rinadi yoki yo'q</div>
</template>
```

### v-for

```vue
<template>
  <!-- Ro'yxat bo'yicha takrorlash -->
  <li v-for="item in items" :key="item.id">
    {{ item.name }}
  </li>
</template>
```

### v-model

```vue
<template>
  <!-- Ikki tomonlama bog'lash -->
  <input v-model="username" />
</template>
```

### v-on (@)

```vue
<template>
  <!-- Event tinglovchi -->
  <button v-on:click="handleClick">Bos</button>
  <button @click="handleClick">Qisqa yozuv</button>
</template>
```

### v-bind (:)

```vue
<template>
  <!-- Attribute bog'lash -->
  <img v-bind:src="imageUrl" />
  <img :src="imageUrl" />  <!-- Qisqa yozuv -->
</template>
```

Bu direktivlar yetarli emas bo'lganda, **Custom Directive** yaratamiz!

---

## 🚀 3. Birinchi Custom Directive

### Eng Sodda Directive: v-focus

**Vazifa:** Input element sahifa ochilganda avtomatik focus bo'lsin.

#### Global Directive (butun app da ishlaydi)

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)

// Custom directive ro'yxatdan o'tkazish
app.directive('focus', {
  // Element DOM ga qo'shilganda
  mounted(el) {
    el.focus()
  }
})

app.mount('#app')
```

#### Ishlatish

```vue
<template>
  <div class="login-form">
    <h1>Kirish</h1>
    
    <!-- v-focus directive qo'yilgan input avtomatik focus bo'ladi -->
    <input 
      v-focus 
      type="text" 
      placeholder="Username" 
    />
    
    <input 
      type="password" 
      placeholder="Password" 
    />
    
    <button>Kirish</button>
  </div>
</template>
```

### Qanday Ishlaydi?

```
1. Vue template ni render qiladi
2. <input v-focus> elementini ko'radi
3. "focus" nomli directive bormi? Ha!
4. Element DOM ga qo'shilganda (mounted) directive ishga tushadi
5. el.focus() chaqiriladi
6. Input avtomatik focus bo'ladi! ✨
```

### Directive Nomi Qoidalari

```javascript
// Directive nomi
app.directive('focus', {...})
//             ^^^^^
//             Bu nom

// Template da ishlatish
<input v-focus />
//     ^^^^^^^
//     v- prefiksi avtomatik qo'shiladi!

// Boshqa misollar:
app.directive('highlight', {...})  // v-highlight
app.directive('click-outside', {...})  // v-click-outside
app.directive('lazy-load', {...})  // v-lazy-load
```

---

## 🔄 4. Directive Lifecycle Hooks

Component kabi, directive ham **lifecycle** ga ega. Bu hooklar directive qachon va qanday ishlashini boshqaradi.

### Barcha Lifecycle Hooks

```javascript
app.directive('demo', {
  // 1️⃣ CREATED - Directive biriktirilgandan oldin
  // Element hali DOM da emas
  created(el, binding, vnode, prevVnode) {
    console.log('1. created - Element yaratildi, DOM da emas')
  },
  
  // 2️⃣ BEFORE MOUNT - Element DOM ga qo'shilishidan oldin
  beforeMount(el, binding, vnode, prevVnode) {
    console.log('2. beforeMount - DOM ga qo\'shilmoqda...')
  },
  
  // 3️⃣ MOUNTED - Element DOM ga qo'shildi ✅ ENG KO'P ISHLATILADI
  // Bu yerda DOM manipulyatsiya qilish xavfsiz
  mounted(el, binding, vnode, prevVnode) {
    console.log('3. mounted - DOM da! Endi ishlash mumkin')
  },
  
  // 4️⃣ BEFORE UPDATE - Parent component yangilanishidan oldin
  beforeUpdate(el, binding, vnode, prevVnode) {
    console.log('4. beforeUpdate - Yangilanish boshlanmoqda...')
  },
  
  // 5️⃣ UPDATED - Parent component yangilandi ✅ KO'P ISHLATILADI
  updated(el, binding, vnode, prevVnode) {
    console.log('5. updated - Yangilandi!')
  },
  
  // 6️⃣ BEFORE UNMOUNT - Element o'chirilishidan oldin
  beforeUnmount(el, binding, vnode, prevVnode) {
    console.log('6. beforeUnmount - O\'chirilmoqda...')
  },
  
  // 7️⃣ UNMOUNTED - Element o'chirildi
  // Bu yerda tozalash (cleanup) qilish kerak
  unmounted(el, binding, vnode, prevVnode) {
    console.log('7. unmounted - O\'chirildi! Tozalash vaqti')
  }
})
```

### Hook Parametrlari

Har bir hook 4 ta parametr oladi:

```javascript
app.directive('example', {
  mounted(el, binding, vnode, prevVnode) {
    // el - directive qo'yilgan DOM element
    console.log('Element:', el)
    // <input v-example> => HTMLInputElement
    
    // binding - directive ma'lumotlari (keyinroq batafsil)
    console.log('Binding:', binding)
    
    // vnode - Vue ning virtual DOM node
    console.log('VNode:', vnode)
    
    // prevVnode - oldingi vnode (faqat update hooklarda)
    console.log('Prev VNode:', prevVnode)
  }
})
```

### Eng Muhim Hooklar

Amalda ko'pincha faqat 3 ta hook ishlatiladi:

```javascript
app.directive('practical', {
  // 1. Setup - element DOM ga qo'shilganda
  mounted(el, binding) {
    // Event listener qo'shish
    // Third-party library init qilish
    // DOM manipulyatsiya
  },
  
  // 2. Update - ma'lumot o'zgarganda
  updated(el, binding) {
    // Yangi qiymat bilan qayta hisoblash
    // DOM ni yangilash
  },
  
  // 3. Cleanup - element o'chirilganda
  unmounted(el) {
    // Event listener o'chirish
    // Memory leak oldini olish
    // Third-party library destroy qilish
  }
})
```

### Qisqa Yozuv (Shorthand)

Agar faqat `mounted` va `updated` bir xil kod bo'lsa:

```javascript
// To'liq yozuv
app.directive('color', {
  mounted(el, binding) {
    el.style.color = binding.value
  },
  updated(el, binding) {
    el.style.color = binding.value
  }
})

// Qisqa yozuv - funksiya sifatida
app.directive('color', (el, binding) => {
  el.style.color = binding.value
})
// Bu funksiya mounted VA updated da chaqiriladi
```

### Lifecycle Vizualizatsiya

```
Component yaratildi
        │
        ▼
   ┌─────────┐
   │ created │ ← Directive biriktirildi
   └────┬────┘
        │
        ▼
┌─────────────┐
│ beforeMount │ ← DOM ga qo'shilmoqda
└──────┬──────┘
       │
       ▼
  ┌─────────┐
  │ mounted │ ← DOM da! ✅ Asosiy setup
  └────┬────┘
       │
       ▼ (ma'lumot o'zgarganda)
┌──────────────┐
│ beforeUpdate │ ← Yangilanish boshlanmoqda
└──────┬───────┘
       │
       ▼
  ┌─────────┐
  │ updated │ ← Yangilandi! ✅ Qayta hisoblash
  └────┬────┘
       │
       ▼ (component o'chirilganda)
┌───────────────┐
│ beforeUnmount │ ← O'chirilmoqda
└───────┬───────┘
        │
        ▼
  ┌───────────┐
  │ unmounted │ ← O'chirildi! ✅ Tozalash
  └───────────┘
```

---

## 📦 5. Binding Object - Ma'lumot Olish

`binding` - directive ga yuborilgan barcha ma'lumotlarni o'z ichiga oladi.

### Binding Tarkibi

```vue
<template>
  <!-- Turli xil ma'lumot yuborish -->
  <div v-demo="message">1</div>
  <div v-demo:foo="message">2</div>
  <div v-demo:foo.bar="message">3</div>
  <div v-demo:foo.bar.baz="{ color: 'red', size: 20 }">4</div>
</template>

<script setup>
import { ref } from 'vue'
const message = ref('Salom Dunyo!')
</script>
```

```javascript
app.directive('demo', {
  mounted(el, binding) {
    console.log('=== BINDING OBJECT ===')
    
    // 1. value - yuborilgan qiymat
    console.log('value:', binding.value)
    // "Salom Dunyo!" yoki { color: 'red', size: 20 }
    
    // 2. oldValue - oldingi qiymat (faqat updated hook da)
    console.log('oldValue:', binding.oldValue)
    // undefined (mounted da) yoki oldingi qiymat (updated da)
    
    // 3. arg - argument (: dan keyin)
    console.log('arg:', binding.arg)
    // "foo" yoki undefined
    
    // 4. modifiers - modifikatorlar (. dan keyin)
    console.log('modifiers:', binding.modifiers)
    // { bar: true, baz: true } yoki {}
    
    // 5. instance - component instance
    console.log('instance:', binding.instance)
    // Component proxy
    
    // 6. dir - directive object o'zi
    console.log('dir:', binding.dir)
  }
})
```

### Vizual Tushuntirish

```
v-demo:foo.bar.baz="qiymat"
│      │   │   │     │
│      │   │   │     └── binding.value = qiymat
│      │   │   └── binding.modifiers.baz = true
│      │   └── binding.modifiers.bar = true
│      └── binding.arg = 'foo'
└── directive nomi = 'demo'
```

### Amaliy Misol: v-color

```javascript
// directives/color.js
export const vColor = {
  mounted(el, binding) {
    // binding.value - rang qiymati
    el.style.color = binding.value || 'black'
    
    console.log('Rang o\'rnatildi:', binding.value)
  },
  
  updated(el, binding) {
    // Qiymat o'zgarganda
    if (binding.value !== binding.oldValue) {
      el.style.color = binding.value || 'black'
      console.log('Rang yangilandi:', binding.oldValue, '->', binding.value)
    }
  }
}
```

```vue
<template>
  <p v-color="'red'">Qizil matn</p>
  <p v-color="'blue'">Ko'k matn</p>
  <p v-color="dynamicColor">Dinamik rang: {{ dynamicColor }}</p>
  
  <div class="buttons">
    <button @click="dynamicColor = 'green'">Yashil</button>
    <button @click="dynamicColor = 'purple'">Binafsha</button>
    <button @click="dynamicColor = 'orange'">Apelsin</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Local directive
const vColor = {
  mounted(el, binding) {
    el.style.color = binding.value || 'black'
  },
  updated(el, binding) {
    el.style.color = binding.value || 'black'
  }
}

const dynamicColor = ref('purple')
</script>
```

### Obyekt Qiymat Yuborish

```vue
<template>
  <p v-style="{ color: 'red', fontSize: '20px', fontWeight: 'bold' }">
    Styled text
  </p>
  
  <p v-style="textStyles">
    Dinamik styled text
  </p>
</template>

<script setup>
import { reactive } from 'vue'

const vStyle = {
  mounted(el, binding) {
    // binding.value - obyekt
    Object.assign(el.style, binding.value)
  },
  updated(el, binding) {
    Object.assign(el.style, binding.value)
  }
}

const textStyles = reactive({
  color: 'blue',
  fontSize: '18px',
  textDecoration: 'underline'
})
</script>
```

---

## 🎛️ 6. Argumentlar va Modifikatorlar

### Argumentlar (Arguments)

Argument - directive ga qo'shimcha ma'lumot berish usuli.

```vue
<template>
  <!-- Argument: position (top, left, right, bottom) -->
  <div v-pin:top="20">Yuqoridan 20px</div>
  <div v-pin:left="50">Chapdan 50px</div>
  <div v-pin:bottom="30">Pastdan 30px</div>
  <div v-pin:right="40">O'ngdan 40px</div>
</template>
```

```javascript
const vPin = {
  mounted(el, binding) {
    // binding.arg - argument qiymati
    const position = binding.arg || 'top'  // default: top
    const value = binding.value || 0
    
    el.style.position = 'fixed'
    el.style[position] = value + 'px'
    
    console.log(`Element ${position} dan ${value}px ga pin qilindi`)
  },
  
  updated(el, binding) {
    const position = binding.arg || 'top'
    const value = binding.value || 0
    
    // Oldingi pozitsiyani tozalash
    el.style.top = ''
    el.style.left = ''
    el.style.right = ''
    el.style.bottom = ''
    
    // Yangi pozitsiya
    el.style[position] = value + 'px'
  }
}
```

### Dinamik Argument

```vue
<template>
  <div v-pin:[direction]="distance">
    Dinamik pozitsiya
  </div>
  
  <select v-model="direction">
    <option value="top">Yuqori</option>
    <option value="left">Chap</option>
    <option value="right">O'ng</option>
    <option value="bottom">Past</option>
  </select>
  
  <input v-model.number="distance" type="range" min="0" max="100" />
</template>

<script setup>
import { ref } from 'vue'

const direction = ref('top')
const distance = ref(20)

// v-pin directive (yuqoridagi kabi)
</script>
```

### Modifikatorlar (Modifiers)

Modifikator - directive xatti-harakatini o'zgartirish.

```vue
<template>
  <!-- Modifikatorlar: uppercase, lowercase, capitalize, trim -->
  <p v-format.uppercase>salom dunyo</p>
  <!-- Natija: SALOM DUNYO -->
  
  <p v-format.lowercase>SALOM DUNYO</p>
  <!-- Natija: salom dunyo -->
  
  <p v-format.capitalize>salom dunyo</p>
  <!-- Natija: Salom dunyo -->
  
  <p v-format.uppercase.trim>  salom dunyo  </p>
  <!-- Natija: SALOM DUNYO (bo'sh joylar olib tashlangan) -->
</template>
```

```javascript
const vFormat = {
  mounted(el, binding) {
    let text = el.textContent
    
    // Modifikatorlarni tekshirish
    if (binding.modifiers.trim) {
      text = text.trim()
    }
    
    if (binding.modifiers.uppercase) {
      text = text.toUpperCase()
    } else if (binding.modifiers.lowercase) {
      text = text.toLowerCase()
    } else if (binding.modifiers.capitalize) {
      text = text.charAt(0).toUpperCase() + text.slice(1).toLowerCase()
    }
    
    el.textContent = text
  }
}
```

### Argument + Modifikator Birgalikda

```vue
<template>
  <!-- Argument: event turi, Modifikator: once, prevent -->
  <button v-track:click.once="handleClick">
    Faqat bir marta track
  </button>
  
  <a v-track:click.prevent="handleLink" href="/page">
    Link (default oldini olish)
  </a>
</template>
```

```javascript
const vTrack = {
  mounted(el, binding) {
    const eventType = binding.arg || 'click'
    const handler = (event) => {
      // prevent modifikatori
      if (binding.modifiers.prevent) {
        event.preventDefault()
      }
      
      // Callback chaqirish
      if (typeof binding.value === 'function') {
        binding.value(event)
      }
      
      // Analytics ga yuborish
      console.log(`Event tracked: ${eventType}`, {
        element: el.tagName,
        modifiers: binding.modifiers
      })
      
      // once modifikatori
      if (binding.modifiers.once) {
        el.removeEventListener(eventType, handler)
      }
    }
    
    el.addEventListener(eventType, handler)
    el._trackHandler = handler
    el._trackEvent = eventType
  },
  
  unmounted(el) {
    if (el._trackHandler) {
      el.removeEventListener(el._trackEvent, el._trackHandler)
    }
  }
}
```

---

## 🛠️ 7. Amaliy Misollar

### Misol 1: v-click-outside - Tashqariga Bosilganda

Bu directive juda ko'p ishlatiladi: dropdown, modal, popup yopish uchun.

```javascript
// directives/click-outside.js
export const vClickOutside = {
  mounted(el, binding) {
    // Handler funksiyasini yaratish
    el._clickOutsideHandler = (event) => {
      // Tekshirish: bosilgan joy element ichidami?
      const isClickInside = el.contains(event.target)
      
      if (!isClickInside) {
        // Tashqariga bosildi - callback chaqirish
        if (typeof binding.value === 'function') {
          binding.value(event)
        }
      }
    }
    
    // Document ga event listener qo'shish
    // setTimeout - element o'zi bosilganda ishlamasligi uchun
    setTimeout(() => {
      document.addEventListener('click', el._clickOutsideHandler)
    }, 0)
  },
  
  unmounted(el) {
    // MUHIM: Memory leak oldini olish!
    if (el._clickOutsideHandler) {
      document.removeEventListener('click', el._clickOutsideHandler)
      delete el._clickOutsideHandler
    }
  }
}
```

```vue
<!-- DropdownMenu.vue -->
<template>
  <div class="dropdown-wrapper">
    <button @click="isOpen = true" class="dropdown-trigger">
      {{ selectedLabel }}
      <span class="arrow">▼</span>
    </button>
    
    <!-- v-click-outside ishlatish -->
    <div 
      v-if="isOpen" 
      v-click-outside="closeDropdown"
      class="dropdown-menu"
    >
      <div 
        v-for="option in options" 
        :key="option.value"
        @click="selectOption(option)"
        class="dropdown-item"
        :class="{ active: option.value === modelValue }"
      >
        {{ option.label }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { vClickOutside } from '@/directives/click-outside'

const props = defineProps({
  options: Array,
  modelValue: [String, Number],
  placeholder: {
    type: String,
    default: 'Tanlang...'
  }
})

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)

const selectedLabel = computed(() => {
  const selected = props.options.find(opt => opt.value === props.modelValue)
  return selected ? selected.label : props.placeholder
})

const closeDropdown = () => {
  isOpen.value = false
}

const selectOption = (option) => {
  emit('update:modelValue', option.value)
  closeDropdown()
}
</script>

<style scoped>
.dropdown-wrapper {
  position: relative;
  display: inline-block;
}

.dropdown-trigger {
  padding: 10px 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 150px;
  justify-content: space-between;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  margin-top: 4px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  z-index: 1000;
}

.dropdown-item {
  padding: 10px 15px;
  cursor: pointer;
  transition: background 0.2s;
}

.dropdown-item:hover {
  background: #f5f5f5;
}

.dropdown-item.active {
  background: #007bff;
  color: white;
}
</style>
```

### Misol 2: v-tooltip - Tooltip Ko'rsatish

```javascript
// directives/tooltip.js
export const vTooltip = {
  mounted(el, binding) {
    // Tooltip elementi yaratish
    const tooltip = document.createElement('div')
    tooltip.className = 'v-tooltip'
    tooltip.textContent = binding.value
    
    // Pozitsiya (argument orqali)
    const position = binding.arg || 'top'
    
    // Stillar
    tooltip.style.cssText = `
      position: absolute;
      background: #333;
      color: white;
      padding: 6px 12px;
      border-radius: 4px;
      font-size: 13px;
      white-space: nowrap;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.2s, visibility 0.2s;
      z-index: 10000;
      pointer-events: none;
    `
    
    // Arrow (o'q) qo'shish
    const arrow = document.createElement('div')
    arrow.style.cssText = `
      position: absolute;
      width: 0;
      height: 0;
      border: 5px solid transparent;
    `
    
    // Pozitsiyaga qarab arrow stilini o'zgartirish
    switch (position) {
      case 'top':
        arrow.style.borderTopColor = '#333'
        arrow.style.bottom = '-10px'
        arrow.style.left = '50%'
        arrow.style.transform = 'translateX(-50%)'
        break
      case 'bottom':
        arrow.style.borderBottomColor = '#333'
        arrow.style.top = '-10px'
        arrow.style.left = '50%'
        arrow.style.transform = 'translateX(-50%)'
        break
      case 'left':
        arrow.style.borderLeftColor = '#333'
        arrow.style.right = '-10px'
        arrow.style.top = '50%'
        arrow.style.transform = 'translateY(-50%)'
        break
      case 'right':
        arrow.style.borderRightColor = '#333'
        arrow.style.left = '-10px'
        arrow.style.top = '50%'
        arrow.style.transform = 'translateY(-50%)'
        break
    }
    
    tooltip.appendChild(arrow)
    
    // Element ga qo'shish
    el.style.position = 'relative'
    el.appendChild(tooltip)
    
    // Pozitsiyani hisoblash funksiyasi
    const updatePosition = () => {
      const elRect = el.getBoundingClientRect()
      
      switch (position) {
        case 'top':
          tooltip.style.bottom = '100%'
          tooltip.style.left = '50%'
          tooltip.style.transform = 'translateX(-50%)'
          tooltip.style.marginBottom = '8px'
          break
        case 'bottom':
          tooltip.style.top = '100%'
          tooltip.style.left = '50%'
          tooltip.style.transform = 'translateX(-50%)'
          tooltip.style.marginTop = '8px'
          break
        case 'left':
          tooltip.style.right = '100%'
          tooltip.style.top = '50%'
          tooltip.style.transform = 'translateY(-50%)'
          tooltip.style.marginRight = '8px'
          break
        case 'right':
          tooltip.style.left = '100%'
          tooltip.style.top = '50%'
          tooltip.style.transform = 'translateY(-50%)'
          tooltip.style.marginLeft = '8px'
          break
      }
    }
    
    // Mouse events
    el._showTooltip = () => {
      updatePosition()
      tooltip.style.opacity = '1'
      tooltip.style.visibility = 'visible'
    }
    
    el._hideTooltip = () => {
      tooltip.style.opacity = '0'
      tooltip.style.visibility = 'hidden'
    }
    
    el.addEventListener('mouseenter', el._showTooltip)
    el.addEventListener('mouseleave', el._hideTooltip)
    
    // Saqlash
    el._tooltip = tooltip
    el._tooltipPosition = position
  },
  
  updated(el, binding) {
    // Matn o'zgarganda yangilash
    if (el._tooltip && binding.value !== binding.oldValue) {
      el._tooltip.childNodes[0].textContent = binding.value
    }
  },
  
  unmounted(el) {
    // Tozalash
    if (el._tooltip) {
      el._tooltip.remove()
    }
    if (el._showTooltip) {
      el.removeEventListener('mouseenter', el._showTooltip)
    }
    if (el._hideTooltip) {
      el.removeEventListener('mouseleave', el._hideTooltip)
    }
  }
}
```

```vue
<template>
  <div class="tooltip-demo">
    <button v-tooltip:top="'Yuqorida tooltip'">
      Yuqori ⬆️
    </button>
    
    <button v-tooltip:bottom="'Pastda tooltip'">
      Past ⬇️
    </button>
    
    <button v-tooltip:left="'Chapda tooltip'">
      Chap ⬅️
    </button>
    
    <button v-tooltip:right="'O\'ngda tooltip'">
      O'ng ➡️
    </button>
    
    <button v-tooltip="dynamicText">
      Dinamik: {{ dynamicText }}
    </button>
    
    <input v-model="dynamicText" placeholder="Tooltip matnini yozing" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { vTooltip } from '@/directives/tooltip'

const dynamicText = ref('Dinamik tooltip!')
</script>
```

### Misol 3: v-lazy - Lazy Loading Rasmlar

```javascript
// directives/lazy.js
export const vLazy = {
  mounted(el, binding) {
    // Placeholder rasm (1x1 shaffof GIF)
    const placeholder = 'data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7'
    
    // Haqiqiy rasm URL ni saqlash
    el._lazySrc = binding.value
    
    // Placeholder qo'yish
    el.src = placeholder
    el.style.opacity = '0.5'
    el.style.transition = 'opacity 0.3s ease'
    
    // Loading class qo'shish
    el.classList.add('lazy-loading')
    
    // Intersection Observer yaratish
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            // Element ko'rinish zonasiga kirdi
            const img = entry.target
            
            // Haqiqiy rasmni yuklash
            img.src = img._lazySrc
            
            // Rasm yuklanganda
            img.onload = () => {
              img.style.opacity = '1'
              img.classList.remove('lazy-loading')
              img.classList.add('lazy-loaded')
            }
            
            // Xato bo'lsa
            img.onerror = () => {
              img.style.opacity = '1'
              img.classList.remove('lazy-loading')
              img.classList.add('lazy-error')
              console.error('Rasm yuklanmadi:', img._lazySrc)
            }
            
            // Kuzatishni to'xtatish
            observer.unobserve(img)
          }
        })
      },
      {
        rootMargin: '50px', // 50px oldin yuklashni boshlash
        threshold: 0.1      // 10% ko'rinsa yetarli
      }
    )
    
    // Kuzatishni boshlash
    observer.observe(el)
    el._lazyObserver = observer
  },
  
  updated(el, binding) {
    // URL o'zgarganda
    if (binding.value !== binding.oldValue) {
      el._lazySrc = binding.value
      
      // Agar allaqachon yuklangan bo'lsa, yangilash
      if (el.classList.contains('lazy-loaded')) {
        el.src = binding.value
      }
    }
  },
  
  unmounted(el) {
    // Observer ni tozalash
    if (el._lazyObserver) {
      el._lazyObserver.disconnect()
      delete el._lazyObserver
    }
  }
}
```

```vue
<template>
  <div class="image-gallery">
    <h2>Rasm Galereyasi (Lazy Loading)</h2>
    
    <div class="gallery-grid">
      <div v-for="image in images" :key="image.id" class="gallery-item">
        <img 
          v-lazy="image.url"
          :alt="image.title"
          class="gallery-image"
        />
        <p class="image-title">{{ image.title }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { vLazy } from '@/directives/lazy'

// 20 ta rasm (scroll qilganda lazy load bo'ladi)
const images = Array.from({ length: 20 }, (_, i) => ({
  id: i + 1,
  url: `https://picsum.photos/400/300?random=${i + 1}`,
  title: `Rasm ${i + 1}`
}))
</script>

<style scoped>
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  padding: 20px;
}

.gallery-item {
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.gallery-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.gallery-image.lazy-loading {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.image-title {
  padding: 10px;
  margin: 0;
  text-align: center;
}
</style>
```

### Misol 4: v-permission - Ruxsat Tekshirish

```javascript
// directives/permission.js
export const vPermission = {
  mounted(el, binding) {
    // Foydalanuvchi ruxsatlari (odatda store dan olinadi)
    const userPermissions = getUserPermissions()
    
    // Kerakli ruxsat
    const requiredPermission = binding.value
    
    // Modifikatorlar
    const { hide, disable } = binding.modifiers
    
    // Ruxsat bormi tekshirish
    const hasPermission = Array.isArray(requiredPermission)
      ? requiredPermission.some(p => userPermissions.includes(p))
      : userPermissions.includes(requiredPermission)
    
    if (!hasPermission) {
      if (hide) {
        // Elementni yashirish
        el.style.display = 'none'
      } else if (disable) {
        // Elementni disable qilish
        el.disabled = true
        el.style.opacity = '0.5'
        el.style.cursor = 'not-allowed'
        el.title = 'Sizda bu amal uchun ruxsat yo\'q'
      } else {
        // Default: elementni o'chirish
        el.parentNode?.removeChild(el)
      }
    }
  }
}

// Helper funksiya (odatda store dan olinadi)
function getUserPermissions() {
  // Bu yerda haqiqiy loyihada Pinia store dan olinadi
  return ['read', 'write', 'edit']
  // Admin uchun: ['read', 'write', 'edit', 'delete', 'admin']
}
```

```vue
<template>
  <div class="admin-panel">
    <h1>Admin Panel</h1>
    
    <!-- Faqat 'read' ruxsati bo'lganlar ko'radi -->
    <div v-permission="'read'" class="section">
      <h2>Ma'lumotlar</h2>
      <p>Bu bo'limni barcha foydalanuvchilar ko'radi</p>
    </div>
    
    <!-- Faqat 'write' ruxsati bo'lganlar ko'radi -->
    <div v-permission="'write'" class="section">
      <h2>Yangi qo'shish</h2>
      <button>+ Yangi element</button>
    </div>
    
    <!-- 'delete' ruxsati yo'q bo'lsa disable bo'ladi -->
    <button v-permission.disable="'delete'" class="danger-btn">
      🗑️ O'chirish
    </button>
    
    <!-- 'admin' ruxsati yo'q bo'lsa yashiriladi -->
    <div v-permission.hide="'admin'" class="admin-only">
      <h2>Admin sozlamalari</h2>
    </div>
    
    <!-- Bir nechta ruxsatdan biri bo'lsa ko'rinadi -->
    <div v-permission="['admin', 'moderator']" class="section">
      <h2>Moderatsiya</h2>
    </div>
  </div>
</template>

<script setup>
import { vPermission } from '@/directives/permission'
</script>
```

### Misol 5: v-copy - Clipboard ga Nusxalash

```javascript
// directives/copy.js
export const vCopy = {
  mounted(el, binding) {
    el._copyHandler = async () => {
      try {
        // Nusxalanadigan matn
        const text = binding.value || el.textContent
        
        // Clipboard ga yozish
        await navigator.clipboard.writeText(text)
        
        // Success callback
        if (binding.modifiers.notify) {
          showNotification('Nusxalandi! ✓', 'success')
        }
        
        // Visual feedback
        el.classList.add('copied')
        setTimeout(() => el.classList.remove('copied'), 1000)
        
      } catch (err) {
        console.error('Nusxalash xatosi:', err)
        
        if (binding.modifiers.notify) {
          showNotification('Nusxalash xatosi!', 'error')
        }
      }
    }
    
    el.addEventListener('click', el._copyHandler)
    el.style.cursor = 'pointer'
    el.title = 'Nusxalash uchun bosing'
  },
  
  updated(el, binding) {
    // Qiymat o'zgarganda handler ni yangilash
    el._copyValue = binding.value
  },
  
  unmounted(el) {
    if (el._copyHandler) {
      el.removeEventListener('click', el._copyHandler)
    }
  }
}

function showNotification(message, type) {
  const notification = document.createElement('div')
  notification.className = `copy-notification ${type}`
  notification.textContent = message
  notification.style.cssText = `
    position: fixed;
    top: 20px;
    right: 20px;
    padding: 12px 24px;
    background: ${type === 'success' ? '#4caf50' : '#f44336'};
    color: white;
    border-radius: 4px;
    z-index: 10000;
    animation: slideIn 0.3s ease;
  `
  
  document.body.appendChild(notification)
  
  setTimeout(() => {
    notification.style.animation = 'slideOut 0.3s ease'
    setTimeout(() => notification.remove(), 300)
  }, 2000)
}
```

```vue
<template>
  <div class="copy-demo">
    <h2>Clipboard Nusxalash</h2>
    
    <!-- Matnni nusxalash -->
    <code v-copy.notify class="code-block">
      npm install vue@latest
    </code>
    
    <!-- Dinamik qiymat nusxalash -->
    <div class="api-key">
      <span>API Key:</span>
      <code v-copy.notify="apiKey">{{ maskedApiKey }}</code>
    </div>
    
    <!-- Har xil ma'lumotlar -->
    <div class="copy-items">
      <div v-copy.notify="'user@example.com'" class="copy-item">
        📧 Email nusxalash
      </div>
      
      <div v-copy.notify="'+998901234567'" class="copy-item">
        📱 Telefon nusxalash
      </div>
      
      <div v-copy.notify="shareUrl" class="copy-item">
        🔗 Link nusxalash
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { vCopy } from '@/directives/copy'

const apiKey = ref('sk-1234567890abcdef')
const shareUrl = ref('https://example.com/share/abc123')

const maskedApiKey = computed(() => {
  return apiKey.value.slice(0, 7) + '...' + apiKey.value.slice(-4)
})
</script>

<style scoped>
.code-block {
  display: block;
  padding: 15px;
  background: #1e1e1e;
  color: #d4d4d4;
  border-radius: 4px;
  font-family: monospace;
}

.copy-item {
  padding: 10px 15px;
  background: #f5f5f5;
  border-radius: 4px;
  margin: 5px 0;
  transition: background 0.2s;
}

.copy-item:hover {
  background: #e0e0e0;
}

.copied {
  background: #4caf50 !important;
  color: white !important;
}
</style>
```

---

## 🏠 8. Local vs Global Directives

### Global Directive

Butun application da ishlaydi:

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'

// Directives import
import { vFocus } from './directives/focus'
import { vClickOutside } from './directives/click-outside'
import { vTooltip } from './directives/tooltip'

const app = createApp(App)

// Global ro'yxatdan o'tkazish
app.directive('focus', vFocus)
app.directive('click-outside', vClickOutside)
app.directive('tooltip', vTooltip)

app.mount('#app')
```

```vue
<!-- Istalgan componentda ishlatish mumkin -->
<template>
  <input v-focus />
  <div v-click-outside="close">...</div>
  <button v-tooltip="'Ma\'lumot'">Hover</button>
</template>

<!-- Import kerak emas! -->
<script setup>
// Directives avtomatik mavjud
</script>
```

### Local Directive

Faqat bitta componentda ishlaydi:

```vue
<template>
  <input v-focus />
  <p v-highlight="'yellow'">Highlighted text</p>
</template>

<script setup>
// Local directives - faqat shu componentda ishlaydi
// Nom "v" bilan boshlanishi SHART!

const vFocus = {
  mounted(el) {
    el.focus()
  }
}

const vHighlight = {
  mounted(el, binding) {
    el.style.backgroundColor = binding.value
  },
  updated(el, binding) {
    el.style.backgroundColor = binding.value
  }
}
</script>
```

### Qachon Qaysi Birini Ishlatish?

| Holat | Global | Local |
|-------|--------|-------|
| Ko'p componentlarda ishlatiladi | ✅ | ❌ |
| Faqat 1-2 joyda kerak | ❌ | ✅ |
| Butun jamoa ishlatadi | ✅ | ❌ |
| Tez sinab ko'rish | ❌ | ✅ |
| Library sifatida tarqatish | ✅ | ❌ |

---

## 🔌 9. Directives Plugin

Ko'p direktivlarni bir joyda boshqarish uchun plugin yaratamiz:

```javascript
// plugins/directives.js
import { vFocus } from '@/directives/focus'
import { vClickOutside } from '@/directives/click-outside'
import { vTooltip } from '@/directives/tooltip'
import { vLazy } from '@/directives/lazy'
import { vPermission } from '@/directives/permission'
import { vCopy } from '@/directives/copy'

export default {
  install(app) {
    // Barcha direktivlarni ro'yxatdan o'tkazish
    app.directive('focus', vFocus)
    app.directive('click-outside', vClickOutside)
    app.directive('tooltip', vTooltip)
    app.directive('lazy', vLazy)
    app.directive('permission', vPermission)
    app.directive('copy', vCopy)
    
    console.log('✅ Directives plugin o\'rnatildi')
  }
}
```

```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'
import DirectivesPlugin from './plugins/directives'

const app = createApp(App)

// Plugin o'rnatish - barcha direktivlar avtomatik qo'shiladi
app.use(DirectivesPlugin)

app.mount('#app')
```

### Directives Papka Strukturasi

```
src/
├── directives/
│   ├── index.js          # Barcha direktivlarni export
│   ├── focus.js
│   ├── click-outside.js
│   ├── tooltip.js
│   ├── lazy.js
│   ├── permission.js
│   └── copy.js
├── plugins/
│   └── directives.js     # Plugin
└── main.js
```

```javascript
// directives/index.js
export { vFocus } from './focus'
export { vClickOutside } from './click-outside'
export { vTooltip } from './tooltip'
export { vLazy } from './lazy'
export { vPermission } from './permission'
export { vCopy } from './copy'
```

---

## ❌ 10. Xatolar va Yechimlar

### Xato 1: Memory Leak - Event Listener O'chirilmagan

```javascript
// ❌ XATO - memory leak!
const vBadDirective = {
  mounted(el, binding) {
    document.addEventListener('scroll', () => {
      console.log('Scrolling...')
    })
    // Event listener hech qachon o'chirilmaydi!
  }
}

// ✅ TO'G'RI - unmounted da tozalash
const vGoodDirective = {
  mounted(el, binding) {
    el._scrollHandler = () => {
      console.log('Scrolling...')
    }
    document.addEventListener('scroll', el._scrollHandler)
  },
  
  unmounted(el) {
    // MUHIM: Event listener ni o'chirish!
    document.removeEventListener('scroll', el._scrollHandler)
    delete el._scrollHandler
  }
}
```

### Xato 2: Reactive Qiymat O'zgarishini Kuzatmaslik

```javascript
// ❌ XATO - faqat mounted da ishlaydi
const vBadColor = {
  mounted(el, binding) {
    el.style.color = binding.value
  }
  // updated hook yo'q - qiymat o'zgarganda yangilanmaydi!
}

// ✅ TO'G'RI - updated hook qo'shish
const vGoodColor = {
  mounted(el, binding) {
    el.style.color = binding.value
  },
  updated(el, binding) {
    // Qiymat o'zgarganda yangilash
    if (binding.value !== binding.oldValue) {
      el.style.color = binding.value
    }
  }
}

// ✅ YAXSHIROQ - qisqa yozuv
const vBestColor = (el, binding) => {
  el.style.color = binding.value
}
// Bu funksiya mounted VA updated da chaqiriladi
```

### Xato 3: Element Topilmadi

```javascript
// ❌ XATO - element hali DOM da yo'q
const vBadDirective = {
  created(el, binding) {
    // created da DOM manipulyatsiya qilish XATO!
    el.querySelector('.child').textContent = 'Hello'
    // Error: Cannot read property 'textContent' of null
  }
}

// ✅ TO'G'RI - mounted da ishlash
const vGoodDirective = {
  mounted(el, binding) {
    // mounted da element DOM da
    const child = el.querySelector('.child')
    if (child) {
      child.textContent = 'Hello'
    }
  }
}
```

### Xato 4: Async Operatsiyalar

```javascript
// ❌ XATO - component unmount bo'lganda xato
const vBadAsync = {
  mounted(el, binding) {
    setTimeout(() => {
      // 5 soniyadan keyin element yo'q bo'lishi mumkin!
      el.style.color = 'red'  // Error!
    }, 5000)
  }
}

// ✅ TO'G'RI - flag bilan tekshirish
const vGoodAsync = {
  mounted(el, binding) {
    el._isMounted = true
    
    setTimeout(() => {
      // Tekshirish
      if (el._isMounted) {
        el.style.color = 'red'
      }
    }, 5000)
  },
  
  unmounted(el) {
    el._isMounted = false
  }
}
```

### Xato 5: Noto'g'ri Binding Value Ishlatish

```javascript
// ❌ XATO - binding.value funksiya ekanligini tekshirmaslik
const vBadClick = {
  mounted(el, binding) {
    el.addEventListener('click', () => {
      binding.value()  // Agar value funksiya bo'lmasa - Error!
    })
  }
}

// ✅ TO'G'RI - tekshirish qo'shish
const vGoodClick = {
  mounted(el, binding) {
    el.addEventListener('click', (event) => {
      if (typeof binding.value === 'function') {
        binding.value(event)
      } else {
        console.warn('v-click directive funksiya kutadi')
      }
    })
  }
}
```

---

## 📝 11. Amaliy Mashqlar

### Mashq 1: v-debounce (Oson)

**Vazifa:** Input uchun debounce directive yarating. Foydalanuvchi yozishni to'xtatgandan 500ms keyin callback chaqirilsin.

```vue
<template>
  <input v-debounce="handleSearch" placeholder="Qidirish..." />
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```javascript
const vDebounce = {
  mounted(el, binding) {
    let timeout = null
    const delay = binding.arg ? parseInt(binding.arg) : 500
    
    el._debounceHandler = (event) => {
      clearTimeout(timeout)
      
      timeout = setTimeout(() => {
        if (typeof binding.value === 'function') {
          binding.value(event.target.value)
        }
      }, delay)
    }
    
    el.addEventListener('input', el._debounceHandler)
  },
  
  unmounted(el) {
    el.removeEventListener('input', el._debounceHandler)
  }
}
```

```vue
<template>
  <div>
    <!-- Default 500ms -->
    <input v-debounce="handleSearch" placeholder="Qidirish..." />
    
    <!-- Custom delay: 1000ms -->
    <input v-debounce:1000="handleSearch" placeholder="1 soniya delay..." />
    
    <p>Qidiruv: {{ searchQuery }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

const handleSearch = (value) => {
  searchQuery.value = value
  console.log('Qidirilmoqda:', value)
}
</script>
```

</details>

### Mashq 2: v-scroll-reveal (O'rta)

**Vazifa:** Element ekranga kirganda animatsiya bilan ko'rinsin.

```vue
<template>
  <div v-scroll-reveal class="card">Content</div>
  <div v-scroll-reveal.fade class="card">Fade in</div>
  <div v-scroll-reveal.slide class="card">Slide up</div>
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```javascript
const vScrollReveal = {
  mounted(el, binding) {
    // Boshlang'ich holat
    el.style.opacity = '0'
    el.style.transition = 'all 0.6s ease'
    
    if (binding.modifiers.slide) {
      el.style.transform = 'translateY(50px)'
    } else if (binding.modifiers.scale) {
      el.style.transform = 'scale(0.8)'
    }
    
    // Observer
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            // Ko'rinish zonasiga kirdi
            el.style.opacity = '1'
            el.style.transform = 'none'
            
            // Bir marta ishlash
            if (!binding.modifiers.repeat) {
              observer.unobserve(el)
            }
          } else if (binding.modifiers.repeat) {
            // Qayta yashirish
            el.style.opacity = '0'
            if (binding.modifiers.slide) {
              el.style.transform = 'translateY(50px)'
            } else if (binding.modifiers.scale) {
              el.style.transform = 'scale(0.8)'
            }
          }
        })
      },
      { threshold: 0.1 }
    )
    
    observer.observe(el)
    el._scrollObserver = observer
  },
  
  unmounted(el) {
    if (el._scrollObserver) {
      el._scrollObserver.disconnect()
    }
  }
}
```

</details>

### Mashq 3: v-longpress (Qiyin)

**Vazifa:** Uzoq bosish (500ms+) ni aniqlash directive yarating.

```vue
<template>
  <button v-longpress="handleLongPress">
    Uzoq bosing
  </button>
  
  <button v-longpress:1000="handleLongPress">
    1 soniya bosing
  </button>
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```javascript
const vLongpress = {
  mounted(el, binding) {
    let pressTimer = null
    let isLongPress = false
    const duration = binding.arg ? parseInt(binding.arg) : 500
    
    const start = (event) => {
      if (event.type === 'click' && event.button !== 0) return
      
      isLongPress = false
      
      pressTimer = setTimeout(() => {
        isLongPress = true
        
        if (typeof binding.value === 'function') {
          binding.value(event)
        }
        
        // Visual feedback
        el.classList.add('longpress-active')
      }, duration)
    }
    
    const cancel = () => {
      clearTimeout(pressTimer)
      el.classList.remove('longpress-active')
    }
    
    const click = (event) => {
      if (isLongPress) {
        event.preventDefault()
        event.stopPropagation()
      }
    }
    
    // Mouse events
    el.addEventListener('mousedown', start)
    el.addEventListener('mouseup', cancel)
    el.addEventListener('mouseleave', cancel)
    el.addEventListener('click', click)
    
    // Touch events
    el.addEventListener('touchstart', start, { passive: true })
    el.addEventListener('touchend', cancel)
    el.addEventListener('touchcancel', cancel)
    
    // Cleanup uchun saqlash
    el._longpressHandlers = { start, cancel, click }
  },
  
  unmounted(el) {
    const { start, cancel, click } = el._longpressHandlers || {}
    
    el.removeEventListener('mousedown', start)
    el.removeEventListener('mouseup', cancel)
    el.removeEventListener('mouseleave', cancel)
    el.removeEventListener('click', click)
    el.removeEventListener('touchstart', start)
    el.removeEventListener('touchend', cancel)
    el.removeEventListener('touchcancel', cancel)
  }
}
```

</details>

---

## 🎯 Xulosa

### Custom Directive Qachon Ishlatish Kerak?

✅ **Ishlatish kerak:**
- DOM manipulyatsiya (focus, scroll, resize)
- Third-party library integratsiya (charts, maps)
- Low-level event handling (click outside, longpress)
- Takrorlanadigan DOM operatsiyalar (tooltip, lazy load)
- Permission/access control

❌ **Ishlatmaslik kerak:**
- Ma'lumot bilan ishlash → Composables
- Murakkab UI logic → Components
- State management → Pinia
- Computed values → computed()

### Eslab Qoling

1. **Lifecycle** - mounted, updated, unmounted eng muhim
2. **Cleanup** - unmounted da DOIMO tozalash
3. **Binding** - value, arg, modifiers ni to'g'ri ishlatish
4. **Memory** - event listener larni o'chirish

Keyingi darsda: **Render Functions va JSX** - Vue ning eng kuchli, lekin murakkab xususiyati!
