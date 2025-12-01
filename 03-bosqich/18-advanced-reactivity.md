# 📘 18-Kun: Advanced Reactivity

> **Maqsad:** Vue.js ning ilg'or reactivity xususiyatlarini o'rganish
> **Vaqt:** 2-3 soat
> **Darajasi:** Yuqori

---

## 📋 Mundarija

1. [shallowRef va shallowReactive](#-1-shallowref-va-shallowreactive)
2. [toRef va toRefs](#-2-toref-va-torefs)
3. [readonly va markRaw](#-3-readonly-va-markraw)
4. [effectScope](#-4-effectscope)
5. [Reactivity Internals](#-5-reactivity-internals)

---

## 🎯 1. shallowRef va shallowReactive

### shallowRef

`shallowRef` - faqat `.value` o'zgarishini kuzatadi, ichki property larni emas.

```javascript
import { shallowRef, ref } from 'vue'

// Oddiy ref - DEEP reactivity
const deepUser = ref({
  name: 'Ali',
  address: { city: 'Toshkent' }
})
deepUser.value.address.city = 'Samarqand'  // ✅ Trigger qiladi

// shallowRef - SHALLOW reactivity
const shallowUser = shallowRef({
  name: 'Ali',
  address: { city: 'Toshkent' }
})
shallowUser.value.address.city = 'Samarqand'  // ❌ Trigger QILMAYDI!
shallowUser.value = { ...shallowUser.value }  // ✅ Trigger qiladi
```

### Qachon Ishlatish?

```javascript
// ✅ Katta obyektlar uchun (performance)
const bigData = shallowRef(hugeDataset)

// ✅ Tashqi kutubxona obyektlari
const chart = shallowRef(null)
onMounted(() => {
  chart.value = new Chart(canvas, config)
})

// ✅ Butun obyekt almashtirilganda
const currentItem = shallowRef(items[0])
function selectItem(item) {
  currentItem.value = item  // Butun obyekt almashadi
}
```

### shallowReactive

```javascript
import { shallowReactive, reactive } from 'vue'

// Oddiy reactive - DEEP
const deepState = reactive({
  user: { name: 'Ali' }
})
deepState.user.name = 'Vali'  // ✅ Trigger qiladi

// shallowReactive - SHALLOW
const shallowState = shallowReactive({
  user: { name: 'Ali' }
})
shallowState.user.name = 'Vali'  // ❌ Trigger QILMAYDI!
shallowState.user = { name: 'Vali' }  // ✅ Trigger qiladi
```

---

## 🔄 2. toRef va toRefs

### toRef - Bitta property ni ref ga aylantirish

```javascript
import { reactive, toRef } from 'vue'

const state = reactive({
  name: 'Ali',
  age: 25
})

// toRef - reactive property dan ref yaratish
const nameRef = toRef(state, 'name')

// Ikkalasi ham bog'langan!
nameRef.value = 'Vali'
console.log(state.name)  // 'Vali'

state.name = 'Karim'
console.log(nameRef.value)  // 'Karim'
```

### toRefs - Barcha property larni ref ga aylantirish

```javascript
import { reactive, toRefs } from 'vue'

const state = reactive({
  name: 'Ali',
  age: 25,
  email: 'ali@test.com'
})

// toRefs - barcha property lar ref bo'ladi
const { name, age, email } = toRefs(state)

// Endi destructuring bilan ham reactivity saqlanadi!
name.value = 'Vali'
console.log(state.name)  // 'Vali'
```

### Composable da Ishlatish

```javascript
// composables/useUser.js
import { reactive, toRefs } from 'vue'

export function useUser() {
  const state = reactive({
    name: '',
    email: '',
    isLoading: false
  })
  
  async function fetchUser(id) {
    state.isLoading = true
    const response = await fetch(`/api/users/${id}`)
    const data = await response.json()
    state.name = data.name
    state.email = data.email
    state.isLoading = false
  }
  
  // toRefs bilan qaytarish - destructuring ishlaydi!
  return {
    ...toRefs(state),
    fetchUser
  }
}

// Ishlatish
const { name, email, isLoading, fetchUser } = useUser()
```

---

## 🔒 3. readonly va markRaw

### readonly - O'zgartirib bo'lmaydigan qilish

```javascript
import { reactive, readonly } from 'vue'

const original = reactive({ count: 0 })
const copy = readonly(original)

// ❌ XATO - o'zgartirib bo'lmaydi
copy.count++  // Warning: target is readonly

// ✅ Original orqali o'zgartirish mumkin
original.count++
console.log(copy.count)  // 1 (yangilangan)
```

### markRaw - Reactivity dan chiqarish

```javascript
import { reactive, markRaw } from 'vue'

const state = reactive({
  // Bu reactive bo'ladi
  user: { name: 'Ali' },
  
  // Bu reactive BO'LMAYDI
  chart: markRaw(new Chart(canvas, config))
})

// Chart obyekti reactive emas - performance yaxshi
state.chart.update()  // Trigger qilmaydi
```

### Qachon markRaw Ishlatish?

```javascript
// ✅ Tashqi kutubxona obyektlari
const map = markRaw(new google.maps.Map(element))

// ✅ Katta, o'zgarmaydigan ma'lumotlar
const countries = markRaw(countriesData)  // 200+ davlat

// ✅ Class instance lar
class MyClass {
  constructor() {
    return markRaw(this)
  }
}
```

---

## 🎯 4. effectScope

`effectScope` - bir nechta effect larni guruhlash va birga tozalash.

```javascript
import { effectScope, ref, watch, watchEffect, computed } from 'vue'

const scope = effectScope()

scope.run(() => {
  const count = ref(0)
  
  // Bu effect lar scope ichida
  const doubled = computed(() => count.value * 2)
  
  watch(count, () => {
    console.log('count changed')
  })
  
  watchEffect(() => {
    console.log('count:', count.value)
  })
})

// Barcha effect larni bir vaqtda to'xtatish
scope.stop()
```

### Composable da effectScope

```javascript
// composables/useMouse.js
import { ref, onMounted, onUnmounted, effectScope, onScopeDispose } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  
  function update(e) {
    x.value = e.clientX
    y.value = e.clientY
  }
  
  // onScopeDispose - scope to'xtaganda chaqiriladi
  onScopeDispose(() => {
    window.removeEventListener('mousemove', update)
  })
  
  window.addEventListener('mousemove', update)
  
  return { x, y }
}
```

---

## 🔬 5. Reactivity Internals

### Proxy Tushunish

```javascript
// Vue reactivity soddalashtirilgan versiyasi
function reactive(obj) {
  return new Proxy(obj, {
    get(target, key, receiver) {
      track(target, key)  // Dependency qayd qilish
      return Reflect.get(target, key, receiver)
    },
    set(target, key, value, receiver) {
      const result = Reflect.set(target, key, value, receiver)
      trigger(target, key)  // Yangilashni boshlash
      return result
    }
  })
}
```

### Debugging

```javascript
import { ref, watch, onRenderTracked, onRenderTriggered } from 'vue'

const count = ref(0)

// Qaysi dependency lar track qilinganini ko'rish
onRenderTracked((e) => {
  console.log('Tracked:', e.key, e.type)
})

// Qaysi dependency trigger qilganini ko'rish
onRenderTriggered((e) => {
  console.log('Triggered:', e.key, e.newValue)
})
```

---

## 📝 Xulosa

| Funksiya | Maqsad |
|----------|--------|
| `shallowRef` | Shallow reactivity (performance) |
| `shallowReactive` | Shallow reactive object |
| `toRef` | Property dan ref yaratish |
| `toRefs` | Barcha property lardan ref |
| `readonly` | O'zgartirib bo'lmaydigan qilish |
| `markRaw` | Reactivity dan chiqarish |
| `effectScope` | Effect larni guruhlash |

---

## 🔗 Keyingi Mavzu

[19-Kun: Transitions va Animations →](./19-transitions.md)
