# 📘 32-Kun: WebSocket va Real-time - Jonli Ma'lumotlar

## 🎯 Bugungi Maqsad

Bugun real-time ilovalar yaratishni o'rganamiz:
- WebSocket asoslari
- Socket.io bilan ishlash
- Real-time chat
- Live notifications
- Presence (online/offline)

---

## 🤔 WebSocket Nima?

### HTTP vs WebSocket

```
HTTP (Oddiy so'rov):
┌─────────┐                    ┌─────────┐
│ Client  │ ──── Request ────► │ Server  │
│         │ ◄─── Response ──── │         │
└─────────┘                    └─────────┘
   ↑
   │ Har safar yangi ulanish
   │ Server o'zi xabar yubora olmaydi
   ↓

WebSocket (Doimiy ulanish):
┌─────────┐ ◄═══════════════► ┌─────────┐
│ Client  │   Ikki tomonlama  │ Server  │
│         │   doimiy ulanish  │         │
└─────────┘ ◄═══════════════► └─────────┘
   ↑
   │ Bir marta ulanish
   │ Server ham xabar yuborishi mumkin
   │ Real-time!
   ↓
```

### Qachon WebSocket Kerak?

- 💬 Chat ilovalar
- 🔔 Live notifications
- 📊 Real-time dashboards
- 🎮 Online o'yinlar
- 📈 Stock/Crypto narxlari
- 👥 Collaborative editing (Google Docs kabi)
- 🟢 Online/Offline status

---

## 🛠️ Native WebSocket

### Asosiy Ulanish

```javascript
// Oddiy WebSocket
const socket = new WebSocket('ws://localhost:3000')

// Ulanish ochilganda
socket.onopen = () => {
  console.log('✅ Ulandi!')
  socket.send(JSON.stringify({ type: 'hello', message: 'Salom!' }))
}

// Xabar kelganda
socket.onmessage = (event) => {
  const data = JSON.parse(event.data)
  console.log('📩 Xabar:', data)
}

// Xatolik
socket.onerror = (error) => {
  console.error('❌ Xatolik:', error)
}

// Ulanish yopilganda
socket.onclose = () => {
  console.log('🔌 Ulanish yopildi')
}

// Xabar yuborish
socket.send(JSON.stringify({ type: 'message', text: 'Hello!' }))

// Ulanishni yopish
socket.close()
```

### Vue Composable

```javascript
// src/composables/useWebSocket.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useWebSocket(url) {
  const socket = ref(null)
  const isConnected = ref(false)
  const messages = ref([])
  const error = ref(null)
  
  function connect() {
    socket.value = new WebSocket(url)
    
    socket.value.onopen = () => {
      isConnected.value = true
      error.value = null
      console.log('WebSocket connected')
    }
    
    socket.value.onmessage = (event) => {
      try {
        const data = JSON.parse(event.data)
        messages.value.push(data)
      } catch (e) {
        messages.value.push({ raw: event.data })
      }
    }
    
    socket.value.onerror = (e) => {
      error.value = 'WebSocket error'
      console.error('WebSocket error:', e)
    }
    
    socket.value.onclose = () => {
      isConnected.value = false
      console.log('WebSocket disconnected')
      
      // Auto reconnect after 3 seconds
      setTimeout(() => {
        if (!isConnected.value) {
          connect()
        }
      }, 3000)
    }
  }
  
  function send(data) {
    if (socket.value && isConnected.value) {
      socket.value.send(JSON.stringify(data))
    }
  }
  
  function disconnect() {
    if (socket.value) {
      socket.value.close()
    }
  }
  
  onMounted(() => {
    connect()
  })
  
  onUnmounted(() => {
    disconnect()
  })
  
  return {
    isConnected,
    messages,
    error,
    send,
    disconnect
  }
}
```

---

## 🔌 Socket.io - Professional WebSocket

Socket.io WebSocket ustiga qurilgan kutubxona bo'lib, qo'shimcha xususiyatlar beradi:
- Auto reconnection
- Room/Namespace support
- Fallback (polling)
- Event-based API

### O'rnatish

```bash
npm install socket.io-client
```

### Socket.io Composable

```javascript
// src/composables/useSocket.js
import { ref, onMounted, onUnmounted } from 'vue'
import { io } from 'socket.io-client'

const socket = ref(null)
const isConnected = ref(false)

export function useSocket() {
  // Singleton pattern - bitta socket instance
  if (!socket.value) {
    socket.value = io(import.meta.env.VITE_SOCKET_URL || 'http://localhost:3000', {
      autoConnect: false,
      auth: {
        token: localStorage.getItem('token')
      }
    })
    
    socket.value.on('connect', () => {
      isConnected.value = true
      console.log('🟢 Socket connected:', socket.value.id)
    })
    
    socket.value.on('disconnect', (reason) => {
      isConnected.value = false
      console.log('🔴 Socket disconnected:', reason)
    })
    
    socket.value.on('connect_error', (error) => {
      console.error('❌ Connection error:', error.message)
    })
  }
  
  function connect() {
    if (!socket.value.connected) {
      socket.value.connect()
    }
  }
  
  function disconnect() {
    if (socket.value.connected) {
      socket.value.disconnect()
    }
  }
  
  function emit(event, data) {
    socket.value.emit(event, data)
  }
  
  function on(event, callback) {
    socket.value.on(event, callback)
  }
  
  function off(event, callback) {
    socket.value.off(event, callback)
  }
  
  return {
    socket,
    isConnected,
    connect,
    disconnect,
    emit,
    on,
    off
  }
}
```


---

## 💬 Real-time Chat Ilovasi

### Chat Store

```javascript
// src/stores/chat.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useSocket } from '@/composables/useSocket'
import { useAuthStore } from './auth'

export const useChatStore = defineStore('chat', () => {
  const { socket, emit, on, off, isConnected } = useSocket()
  const authStore = useAuthStore()
  
  // State
  const rooms = ref([])
  const currentRoom = ref(null)
  const messages = ref([])
  const typingUsers = ref([])
  const onlineUsers = ref([])
  
  // Getters
  const currentMessages = computed(() => 
    messages.value.filter(m => m.roomId === currentRoom.value?.id)
  )
  
  const unreadCount = computed(() => 
    messages.value.filter(m => !m.read && m.userId !== authStore.user?.id).length
  )
  
  // Socket event listeners
  function setupListeners() {
    // Yangi xabar
    on('message:new', (message) => {
      messages.value.push(message)
      
      // Notification
      if (message.userId !== authStore.user?.id) {
        showNotification(message)
      }
    })
    
    // Typing indicator
    on('user:typing', ({ userId, userName, roomId }) => {
      if (roomId === currentRoom.value?.id && userId !== authStore.user?.id) {
        if (!typingUsers.value.find(u => u.id === userId)) {
          typingUsers.value.push({ id: userId, name: userName })
        }
      }
    })
    
    on('user:stop-typing', ({ userId, roomId }) => {
      if (roomId === currentRoom.value?.id) {
        typingUsers.value = typingUsers.value.filter(u => u.id !== userId)
      }
    })
    
    // Online status
    on('user:online', (user) => {
      if (!onlineUsers.value.find(u => u.id === user.id)) {
        onlineUsers.value.push(user)
      }
    })
    
    on('user:offline', (userId) => {
      onlineUsers.value = onlineUsers.value.filter(u => u.id !== userId)
    })
    
    // Room updates
    on('room:joined', (room) => {
      if (!rooms.value.find(r => r.id === room.id)) {
        rooms.value.push(room)
      }
    })
  }
  
  function removeListeners() {
    off('message:new')
    off('user:typing')
    off('user:stop-typing')
    off('user:online')
    off('user:offline')
    off('room:joined')
  }
  
  // Actions
  function joinRoom(roomId) {
    emit('room:join', { roomId })
    currentRoom.value = rooms.value.find(r => r.id === roomId)
    
    // Xabarlarni yuklash
    emit('messages:get', { roomId }, (response) => {
      messages.value = [...messages.value, ...response.messages]
    })
  }
  
  function leaveRoom(roomId) {
    emit('room:leave', { roomId })
    if (currentRoom.value?.id === roomId) {
      currentRoom.value = null
    }
  }
  
  function sendMessage(text) {
    if (!currentRoom.value || !text.trim()) return
    
    const message = {
      roomId: currentRoom.value.id,
      text: text.trim(),
      userId: authStore.user.id,
      userName: authStore.user.name,
      timestamp: new Date().toISOString()
    }
    
    emit('message:send', message)
    
    // Optimistic update
    messages.value.push({
      ...message,
      id: Date.now(), // Temporary ID
      pending: true
    })
  }
  
  let typingTimeout = null
  
  function startTyping() {
    emit('user:typing', { 
      roomId: currentRoom.value?.id,
      userId: authStore.user.id,
      userName: authStore.user.name
    })
    
    // Auto stop after 3 seconds
    clearTimeout(typingTimeout)
    typingTimeout = setTimeout(stopTyping, 3000)
  }
  
  function stopTyping() {
    emit('user:stop-typing', { 
      roomId: currentRoom.value?.id,
      userId: authStore.user.id
    })
  }
  
  function showNotification(message) {
    if (Notification.permission === 'granted') {
      new Notification(`${message.userName}`, {
        body: message.text,
        icon: '/chat-icon.png'
      })
    }
  }
  
  return {
    rooms,
    currentRoom,
    messages,
    typingUsers,
    onlineUsers,
    isConnected,
    currentMessages,
    unreadCount,
    setupListeners,
    removeListeners,
    joinRoom,
    leaveRoom,
    sendMessage,
    startTyping,
    stopTyping
  }
})
```

### Chat Component

```vue
<!-- src/components/chat/ChatRoom.vue -->
<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import { storeToRefs } from 'pinia'
import { useChatStore } from '@/stores/chat'
import { useAuthStore } from '@/stores/auth'

const chatStore = useChatStore()
const authStore = useAuthStore()

const { currentMessages, typingUsers, isConnected } = storeToRefs(chatStore)
const { user } = storeToRefs(authStore)

const messageInput = ref('')
const messagesContainer = ref(null)

// Auto scroll to bottom
watch(currentMessages, async () => {
  await nextTick()
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}, { deep: true })

// Typing indicator
let typingDebounce = null
function handleInput() {
  clearTimeout(typingDebounce)
  chatStore.startTyping()
  
  typingDebounce = setTimeout(() => {
    chatStore.stopTyping()
  }, 1000)
}

function sendMessage() {
  if (!messageInput.value.trim()) return
  
  chatStore.sendMessage(messageInput.value)
  messageInput.value = ''
  chatStore.stopTyping()
}

// Format time
function formatTime(timestamp) {
  return new Date(timestamp).toLocaleTimeString('uz-UZ', {
    hour: '2-digit',
    minute: '2-digit'
  })
}

// Check if message is from current user
function isOwnMessage(message) {
  return message.userId === user.value?.id
}

onMounted(() => {
  chatStore.setupListeners()
})

onUnmounted(() => {
  chatStore.removeListeners()
})
</script>

<template>
  <div class="chat-room">
    <!-- Connection status -->
    <div class="connection-status" :class="{ connected: isConnected }">
      {{ isConnected ? '🟢 Ulangan' : '🔴 Ulanmagan' }}
    </div>
    
    <!-- Messages -->
    <div ref="messagesContainer" class="messages">
      <div 
        v-for="message in currentMessages" 
        :key="message.id"
        class="message"
        :class="{ 
          own: isOwnMessage(message),
          pending: message.pending 
        }"
      >
        <div class="message-header">
          <span class="sender">{{ message.userName }}</span>
          <span class="time">{{ formatTime(message.timestamp) }}</span>
        </div>
        <div class="message-body">
          {{ message.text }}
        </div>
      </div>
      
      <!-- Empty state -->
      <div v-if="currentMessages.length === 0" class="empty">
        💬 Hali xabarlar yo'q. Birinchi bo'ling!
      </div>
    </div>
    
    <!-- Typing indicator -->
    <div v-if="typingUsers.length > 0" class="typing-indicator">
      <span class="typing-dots">
        <span></span><span></span><span></span>
      </span>
      {{ typingUsers.map(u => u.name).join(', ') }} yozmoqda...
    </div>
    
    <!-- Input -->
    <form @submit.prevent="sendMessage" class="message-input">
      <input 
        v-model="messageInput"
        @input="handleInput"
        placeholder="Xabar yozing..."
        :disabled="!isConnected"
      />
      <button type="submit" :disabled="!isConnected || !messageInput.trim()">
        📤 Yuborish
      </button>
    </form>
  </div>
</template>

<style scoped>
.chat-room {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: white;
  border-radius: 12px;
  overflow: hidden;
}

.connection-status {
  padding: 0.5rem 1rem;
  background: #fee;
  color: #c00;
  font-size: 0.8rem;
  text-align: center;
}

.connection-status.connected {
  background: #efe;
  color: #0a0;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.message {
  max-width: 70%;
  padding: 0.75rem 1rem;
  background: #f0f0f0;
  border-radius: 12px;
  border-bottom-left-radius: 4px;
}

.message.own {
  align-self: flex-end;
  background: #42b883;
  color: white;
  border-bottom-left-radius: 12px;
  border-bottom-right-radius: 4px;
}

.message.pending {
  opacity: 0.7;
}

.message-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  margin-bottom: 0.25rem;
  opacity: 0.7;
}

.typing-indicator {
  padding: 0.5rem 1rem;
  font-size: 0.85rem;
  color: #666;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.typing-dots {
  display: flex;
  gap: 2px;
}

.typing-dots span {
  width: 6px;
  height: 6px;
  background: #666;
  border-radius: 50%;
  animation: typing 1.4s infinite;
}

.typing-dots span:nth-child(2) { animation-delay: 0.2s; }
.typing-dots span:nth-child(3) { animation-delay: 0.4s; }

@keyframes typing {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-4px); }
}

.message-input {
  display: flex;
  gap: 0.5rem;
  padding: 1rem;
  border-top: 1px solid #eee;
}

.message-input input {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 24px;
  font-size: 1rem;
}

.message-input input:focus {
  outline: none;
  border-color: #42b883;
}

.message-input button {
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 24px;
  cursor: pointer;
}

.message-input button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.empty {
  text-align: center;
  color: #999;
  padding: 2rem;
}
</style>
```


---

## 🔔 Real-time Notifications

```javascript
// src/composables/useNotifications.js
import { ref, onMounted, onUnmounted } from 'vue'
import { useSocket } from './useSocket'

export function useNotifications() {
  const { on, off, emit } = useSocket()
  
  const notifications = ref([])
  const unreadCount = ref(0)
  
  function setupListeners() {
    on('notification:new', (notification) => {
      notifications.value.unshift(notification)
      unreadCount.value++
      
      // Browser notification
      showBrowserNotification(notification)
      
      // Sound
      playNotificationSound()
    })
    
    on('notification:read', (notificationId) => {
      const notification = notifications.value.find(n => n.id === notificationId)
      if (notification && !notification.read) {
        notification.read = true
        unreadCount.value--
      }
    })
  }
  
  function removeListeners() {
    off('notification:new')
    off('notification:read')
  }
  
  function markAsRead(notificationId) {
    emit('notification:read', { notificationId })
  }
  
  function markAllAsRead() {
    emit('notification:read-all')
    notifications.value.forEach(n => n.read = true)
    unreadCount.value = 0
  }
  
  function showBrowserNotification(notification) {
    if (Notification.permission === 'granted') {
      new Notification(notification.title, {
        body: notification.message,
        icon: notification.icon || '/notification-icon.png',
        tag: notification.id
      })
    }
  }
  
  function playNotificationSound() {
    const audio = new Audio('/notification.mp3')
    audio.volume = 0.5
    audio.play().catch(() => {})
  }
  
  async function requestPermission() {
    if ('Notification' in window) {
      const permission = await Notification.requestPermission()
      return permission === 'granted'
    }
    return false
  }
  
  onMounted(() => {
    setupListeners()
    requestPermission()
  })
  
  onUnmounted(() => {
    removeListeners()
  })
  
  return {
    notifications,
    unreadCount,
    markAsRead,
    markAllAsRead,
    requestPermission
  }
}
```

### Notification Bell Component

```vue
<!-- src/components/NotificationBell.vue -->
<script setup>
import { ref } from 'vue'
import { useNotifications } from '@/composables/useNotifications'

const { notifications, unreadCount, markAsRead, markAllAsRead } = useNotifications()

const isOpen = ref(false)

function toggleDropdown() {
  isOpen.value = !isOpen.value
}

function handleNotificationClick(notification) {
  if (!notification.read) {
    markAsRead(notification.id)
  }
  
  // Navigate if has link
  if (notification.link) {
    window.location.href = notification.link
  }
}

function formatTime(timestamp) {
  const date = new Date(timestamp)
  const now = new Date()
  const diff = now - date
  
  if (diff < 60000) return 'Hozirgina'
  if (diff < 3600000) return `${Math.floor(diff / 60000)} daqiqa oldin`
  if (diff < 86400000) return `${Math.floor(diff / 3600000)} soat oldin`
  return date.toLocaleDateString('uz-UZ')
}
</script>

<template>
  <div class="notification-bell">
    <button @click="toggleDropdown" class="bell-button">
      🔔
      <span v-if="unreadCount > 0" class="badge">
        {{ unreadCount > 99 ? '99+' : unreadCount }}
      </span>
    </button>
    
    <Transition name="dropdown">
      <div v-if="isOpen" class="dropdown">
        <div class="dropdown-header">
          <h3>Bildirishnomalar</h3>
          <button 
            v-if="unreadCount > 0" 
            @click="markAllAsRead"
            class="mark-all"
          >
            Barchasini o'qilgan deb belgilash
          </button>
        </div>
        
        <div class="notifications-list">
          <div 
            v-for="notification in notifications.slice(0, 10)" 
            :key="notification.id"
            class="notification-item"
            :class="{ unread: !notification.read }"
            @click="handleNotificationClick(notification)"
          >
            <div class="notification-icon">
              {{ notification.icon || '📢' }}
            </div>
            <div class="notification-content">
              <p class="notification-title">{{ notification.title }}</p>
              <p class="notification-message">{{ notification.message }}</p>
              <span class="notification-time">{{ formatTime(notification.timestamp) }}</span>
            </div>
          </div>
          
          <div v-if="notifications.length === 0" class="empty">
            Bildirishnomalar yo'q
          </div>
        </div>
        
        <RouterLink to="/notifications" class="view-all" @click="isOpen = false">
          Barchasini ko'rish →
        </RouterLink>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.notification-bell {
  position: relative;
}

.bell-button {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  position: relative;
  padding: 0.5rem;
}

.badge {
  position: absolute;
  top: 0;
  right: 0;
  background: #e74c3c;
  color: white;
  font-size: 0.7rem;
  padding: 0.15rem 0.4rem;
  border-radius: 10px;
  min-width: 18px;
  text-align: center;
}

.dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  width: 350px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.2);
  z-index: 1000;
  overflow: hidden;
}

.dropdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid #eee;
}

.dropdown-header h3 {
  margin: 0;
  font-size: 1rem;
}

.mark-all {
  background: none;
  border: none;
  color: #42b883;
  cursor: pointer;
  font-size: 0.8rem;
}

.notifications-list {
  max-height: 400px;
  overflow-y: auto;
}

.notification-item {
  display: flex;
  gap: 0.75rem;
  padding: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}

.notification-item:hover {
  background: #f5f5f5;
}

.notification-item.unread {
  background: #f0f9ff;
}

.notification-icon {
  font-size: 1.5rem;
}

.notification-content {
  flex: 1;
}

.notification-title {
  font-weight: 600;
  margin: 0 0 0.25rem;
}

.notification-message {
  color: #666;
  font-size: 0.9rem;
  margin: 0 0 0.25rem;
}

.notification-time {
  font-size: 0.75rem;
  color: #999;
}

.empty {
  padding: 2rem;
  text-align: center;
  color: #999;
}

.view-all {
  display: block;
  padding: 1rem;
  text-align: center;
  color: #42b883;
  text-decoration: none;
  border-top: 1px solid #eee;
}

/* Transition */
.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.2s ease;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| WebSocket | Ikki tomonlama doimiy ulanish |
| Socket.io | WebSocket ustiga qurilgan kutubxona |
| `emit` | Server ga xabar yuborish |
| `on` | Server dan xabar qabul qilish |
| Rooms | Guruhli chat uchun |
| Typing indicator | Kim yozayotganini ko'rsatish |
| Presence | Online/Offline status |
| Optimistic updates | Server javobini kutmasdan UI yangilash |

---

## 🔗 Keyingi Mavzu

[33-Kun: Error Handling →](./33-error-handling.md)
