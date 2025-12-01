# 📘 19-Kun: Transitions va Animations

> **Maqsad:** Vue.js da animatsiyalar va transition larni o'rganish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Mundarija

1. [Transition Component](#-1-transition-component)
2. [CSS Transitions](#-2-css-transitions)
3. [JavaScript Hooks](#-3-javascript-hooks)
4. [TransitionGroup](#-4-transitiongroup)
5. [Amaliy Misollar](#-5-amaliy-misollar)

---

## 🎬 1. Transition Component

```vue
<script setup>
import { ref } from 'vue'

const show = ref(true)
</script>

<template>
  <button @click="show = !show">Toggle</button>
  
  <Transition name="fade">
    <p v-if="show">Salom Dunyo!</p>
  </Transition>
</template>

<style>
/* Transition classes */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

### Transition Classes

```
┌─────────────────────────────────────────────────────────────┐
│                    ENTER TRANSITION                         │
│                                                             │
│   v-enter-from  →  v-enter-active  →  v-enter-to            │
│   (boshlang'ich)   (animatsiya)       (yakuniy)             │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                    LEAVE TRANSITION                         │
│                                                             │
│   v-leave-from  →  v-leave-active  →  v-leave-to            │
│   (boshlang'ich)   (animatsiya)       (yakuniy)             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎨 2. CSS Transitions

### Slide Transition

```vue
<template>
  <Transition name="slide">
    <div v-if="show" class="box">Content</div>
  </Transition>
</template>

<style>
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from {
  transform: translateX(-100%);
  opacity: 0;
}

.slide-leave-to {
  transform: translateX(100%);
  opacity: 0;
}
</style>
```

### Scale Transition

```vue
<style>
.scale-enter-active,
.scale-leave-active {
  transition: all 0.3s ease;
}

.scale-enter-from,
.scale-leave-to {
  transform: scale(0);
  opacity: 0;
}
</style>
```

### Bounce Transition

```vue
<style>
.bounce-enter-active {
  animation: bounce-in 0.5s;
}

.bounce-leave-active {
  animation: bounce-in 0.5s reverse;
}

@keyframes bounce-in {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.25);
  }
  100% {
    transform: scale(1);
  }
}
</style>
```

---

## 🪝 3. JavaScript Hooks

```vue
<script setup>
import { ref } from 'vue'

const show = ref(true)

function onBeforeEnter(el) {
  el.style.opacity = 0
  el.style.transform = 'translateY(-20px)'
}

function onEnter(el, done) {
  // GSAP yoki boshqa kutubxona ishlatish mumkin
  el.offsetHeight // Force reflow
  el.style.transition = 'all 0.5s ease'
  el.style.opacity = 1
  el.style.transform = 'translateY(0)'
  
  el.addEventListener('transitionend', done)
}

function onLeave(el, done) {
  el.style.transition = 'all 0.5s ease'
  el.style.opacity = 0
  el.style.transform = 'translateY(20px)'
  
  el.addEventListener('transitionend', done)
}
</script>

<template>
  <Transition
    @before-enter="onBeforeEnter"
    @enter="onEnter"
    @leave="onLeave"
    :css="false"
  >
    <div v-if="show">Content</div>
  </Transition>
</template>
```

---

## 📋 4. TransitionGroup

List animatsiyalari uchun:

```vue
<script setup>
import { ref } from 'vue'

const items = ref([1, 2, 3, 4, 5])

function addItem() {
  items.value.push(items.value.length + 1)
}

function removeItem(index) {
  items.value.splice(index, 1)
}

function shuffle() {
  items.value = items.value.sort(() => Math.random() - 0.5)
}
</script>

<template>
  <button @click="addItem">Qo'shish</button>
  <button @click="shuffle">Aralashtirish</button>
  
  <TransitionGroup name="list" tag="ul">
    <li v-for="(item, index) in items" :key="item">
      {{ item }}
      <button @click="removeItem(index)">✕</button>
    </li>
  </TransitionGroup>
</template>

<style>
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

/* MOVE transition - elementlar joyi o'zgarganda */
.list-move {
  transition: transform 0.5s ease;
}

/* Leave bo'layotgan element absolute bo'lishi kerak */
.list-leave-active {
  position: absolute;
}
</style>
```

---

## 💡 5. Amaliy Misollar

### Modal Transition

```vue
<template>
  <Transition name="modal">
    <div v-if="show" class="modal-overlay">
      <div class="modal">
        <slot></slot>
      </div>
    </div>
  </Transition>
</template>

<style>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-active .modal,
.modal-leave-active .modal {
  transition: transform 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal,
.modal-leave-to .modal {
  transform: scale(0.9) translateY(-20px);
}
</style>
```

### Page Transition

```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition name="page" mode="out-in">
      <component :is="Component" />
    </Transition>
  </RouterView>
</template>

<style>
.page-enter-active,
.page-leave-active {
  transition: all 0.3s ease;
}

.page-enter-from {
  opacity: 0;
  transform: translateX(20px);
}

.page-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}
</style>
```

---

## 📝 Xulosa

| Component | Maqsad |
|-----------|--------|
| `<Transition>` | Bitta element |
| `<TransitionGroup>` | Ro'yxat |
| CSS classes | Oddiy animatsiyalar |
| JS hooks | Murakkab animatsiyalar |

---

## 🔗 Keyingi Mavzu

[20-Kun: Built-in Components →](./20-builtin-components.md)
