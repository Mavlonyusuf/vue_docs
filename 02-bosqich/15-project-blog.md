# 📘 15-Kun: Loyiha - Professional Blog Application

> **Maqsad:** Component architecture, composables va shadcn-vue ni amalda qo'llash - to'liq Blog ilovasi
> **Vaqt:** 5-6 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Loyiha Haqida](#-1-loyiha-haqida)
2. [Loyiha Strukturasi](#-2-loyiha-strukturasi)
3. [Ma'lumotlar Modeli](#-3-malumotlar-modeli)
4. [Composables Yaratish](#-4-composables-yaratish)
5. [Layout Componentlar](#-5-layout-componentlar)
6. [Blog Componentlar](#-6-blog-componentlar)
7. [Comment System](#-7-comment-system)
8. [Search va Filter](#-8-search-va-filter)
9. [Pagination](#-9-pagination)
10. [Dark Mode](#-10-dark-mode)
11. [To'liq Kod](#-11-toliq-kod)

---

## 🎯 1. Loyiha Haqida

### Nima Yaratamiz?

Professional darajadagi **Blog Application** yaratamiz:

```
┌─────────────────────────────────────────────────────────────┐
│  🌙  Vue Blog                    [Search...]    [Dark Mode] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Post 1    │  │   Post 2    │  │   Post 3    │         │
│  │   ------    │  │   ------    │  │   ------    │         │
│  │   excerpt   │  │   excerpt   │  │   excerpt   │         │
│  │   👤 📅 ⏱️  │  │   👤 📅 ⏱️  │  │   👤 📅 ⏱️  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Post 4    │  │   Post 5    │  │   Post 6    │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                             │
│              [1] [2] [3] ... [10]  [Next →]                 │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  © 2025 Vue Blog. Barcha huquqlar himoyalangan.            │
└─────────────────────────────────────────────────────────────┘
```

### Xususiyatlar

- ✅ Post ro'yxati (grid layout)
- ✅ Post detail sahifasi
- ✅ Comment system (nested replies)
- ✅ Search va filter
- ✅ Pagination
- ✅ Dark/Light mode
- ✅ Responsive design
- ✅ Loading states (skeleton)
- ✅ Error handling
- ✅ Composables pattern

### Texnologiyalar

- Vue 3.4+ (Composition API)
- TypeScript
- Tailwind CSS
- shadcn-vue
- Lucide Icons
- VueUse (utilities)

---

## 📁 2. Loyiha Strukturasi

```
src/
├── assets/
│   └── index.css              # Global styles
├── components/
│   ├── ui/                    # shadcn-vue components
│   │   ├── button/
│   │   ├── card/
│   │   ├── input/
│   │   ├── badge/
│   │   ├── skeleton/
│   │   ├── avatar/
│   │   └── ...
│   ├── layout/                # Layout components
│   │   ├── AppHeader.vue
│   │   ├── AppFooter.vue
│   │   └── AppSidebar.vue
│   ├── blog/                  # Blog-specific components
│   │   ├── PostList.vue
│   │   ├── PostCard.vue
│   │   ├── PostDetail.vue
│   │   ├── PostSkeleton.vue
│   │   ├── CommentSection.vue
│   │   ├── CommentItem.vue
│   │   └── CommentForm.vue
│   └── common/                # Shared components
│       ├── SearchBar.vue
│       ├── Pagination.vue
│       ├── CategoryFilter.vue
│       └── EmptyState.vue
├── composables/               # Reusable logic
│   ├── usePosts.ts
│   ├── useComments.ts
│   ├── usePagination.ts
│   ├── useSearch.ts
│   └── useTheme.ts
├── types/                     # TypeScript types
│   └── index.ts
├── lib/
│   └── utils.ts
├── App.vue
└── main.ts
```

---

## 📊 3. Ma'lumotlar Modeli

### TypeScript Types

```typescript
// src/types/index.ts

// Author (Muallif)
export interface Author {
  id: string
  name: string
  avatar: string
  bio?: string
  social?: {
    twitter?: string
    github?: string
    linkedin?: string
  }
}

// Category (Kategoriya)
export interface Category {
  id: string
  name: string
  slug: string
  color: string
  postCount: number
}

// Post (Maqola)
export interface Post {
  id: string
  title: string
  slug: string
  excerpt: string
  content: string
  coverImage: string
  author: Author
  category: Category
  tags: string[]
  publishedAt: string
  updatedAt?: string
  readingTime: number // minutes
  views: number
  likes: number
  commentsCount: number
  featured?: boolean
}

// Comment (Izoh)
export interface Comment {
  id: string
  postId: string
  author: {
    name: string
    avatar: string
  }
  content: string
  createdAt: string
  likes: number
  replies: Comment[]
  parentId?: string
}

// Pagination
export interface PaginationMeta {
  currentPage: number
  totalPages: number
  totalItems: number
  itemsPerPage: number
  hasNextPage: boolean
  hasPrevPage: boolean
}

// API Response
export interface ApiResponse<T> {
  data: T
  meta?: PaginationMeta
  error?: string
}

// Filter Options
export interface PostFilters {
  search?: string
  category?: string
  tag?: string
  author?: string
  sortBy?: 'latest' | 'popular' | 'oldest'
}
```

### Mock Data

```typescript
// src/data/mockData.ts
import type { Post, Category, Author, Comment } from '@/types'

export const authors: Author[] = [
  {
    id: '1',
    name: 'Ali Valiyev',
    avatar: 'https://i.pravatar.cc/150?img=1',
    bio: 'Senior Frontend Developer',
    social: {
      twitter: '@alivaliyev',
      github: 'alivaliyev',
    },
  },
  {
    id: '2',
    name: 'Malika Karimova',
    avatar: 'https://i.pravatar.cc/150?img=5',
    bio: 'Full Stack Developer',
    social: {
      github: 'malikakarimova',
    },
  },
  {
    id: '3',
    name: 'Jasur Toshmatov',
    avatar: 'https://i.pravatar.cc/150?img=3',
    bio: 'Vue.js Expert',
  },
]

export const categories: Category[] = [
  { id: '1', name: 'Vue.js', slug: 'vuejs', color: '#42b883', postCount: 15 },
  { id: '2', name: 'TypeScript', slug: 'typescript', color: '#3178c6', postCount: 12 },
  { id: '3', name: 'JavaScript', slug: 'javascript', color: '#f7df1e', postCount: 20 },
  { id: '4', name: 'CSS', slug: 'css', color: '#264de4', postCount: 8 },
  { id: '5', name: 'Node.js', slug: 'nodejs', color: '#339933', postCount: 10 },
]

export const posts: Post[] = [
  {
    id: '1',
    title: 'Vue 3 Composition API: To\'liq Qo\'llanma',
    slug: 'vue-3-composition-api-guide',
    excerpt: 'Vue 3 ning Composition API haqida batafsil o\'rganamiz. ref, reactive, computed, watch va boshqa xususiyatlar...',
    content: `
# Vue 3 Composition API

Vue 3 ning eng muhim yangiligi - Composition API. Bu API sizga kodni mantiqiy bloklarga ajratish imkonini beradi.

## ref() va reactive()

\`\`\`javascript
import { ref, reactive } from 'vue'

const count = ref(0)
const state = reactive({ name: 'Ali', age: 25 })
\`\`\`

## computed()

Computed properties avtomatik cache qilinadi va faqat dependency o'zgarganda qayta hisoblanadi.

## watch() va watchEffect()

Ma'lumotlar o'zgarishini kuzatish uchun ishlatiladi.
    `,
    coverImage: 'https://picsum.photos/800/400?random=1',
    author: authors[0],
    category: categories[0],
    tags: ['vue', 'composition-api', 'frontend'],
    publishedAt: '2025-11-28T10:00:00Z',
    readingTime: 8,
    views: 1250,
    likes: 89,
    commentsCount: 12,
    featured: true,
  },
  {
    id: '2',
    title: 'TypeScript bilan Vue 3: Best Practices',
    slug: 'typescript-vue-3-best-practices',
    excerpt: 'Vue 3 loyihalarida TypeScript ni to\'g\'ri ishlatish usullari va best practices...',
    content: '...',
    coverImage: 'https://picsum.photos/800/400?random=2',
    author: authors[1],
    category: categories[1],
    tags: ['typescript', 'vue', 'best-practices'],
    publishedAt: '2025-11-25T14:30:00Z',
    readingTime: 12,
    views: 980,
    likes: 67,
    commentsCount: 8,
  },
  // ... more posts
]

export const comments: Comment[] = [
  {
    id: '1',
    postId: '1',
    author: { name: 'Sardor', avatar: 'https://i.pravatar.cc/50?img=10' },
    content: 'Juda foydali maqola! Composition API haqida ko\'p narsa o\'rgandim. Rahmat!',
    createdAt: '2025-11-28T12:00:00Z',
    likes: 5,
    replies: [
      {
        id: '1-1',
        postId: '1',
        parentId: '1',
        author: { name: 'Ali Valiyev', avatar: 'https://i.pravatar.cc/150?img=1' },
        content: 'Rahmat! Yana foydali maqolalar yozaman.',
        createdAt: '2025-11-28T13:00:00Z',
        likes: 2,
        replies: [],
      },
    ],
  },
  {
    id: '2',
    postId: '1',
    author: { name: 'Nilufar', avatar: 'https://i.pravatar.cc/50?img=20' },
    content: 'Pinia haqida ham yozsangiz. State management mavzusi qiziq.',
    createdAt: '2025-11-27T18:00:00Z',
    likes: 3,
    replies: [],
  },
]
```

---

## 🔧 4. Composables Yaratish

### usePosts Composable

```typescript
// src/composables/usePosts.ts
import { ref, computed, watch } from 'vue'
import type { Post, PostFilters, PaginationMeta } from '@/types'
import { posts as mockPosts } from '@/data/mockData'

export function usePosts(initialFilters?: PostFilters) {
  // State
  const posts = ref<Post[]>([])
  const isLoading = ref(false)
  const error = ref<string | null>(null)
  const filters = ref<PostFilters>(initialFilters || {})
  
  // Pagination
  const currentPage = ref(1)
  const itemsPerPage = ref(6)
  const totalItems = ref(0)
  
  // Computed
  const filteredPosts = computed(() => {
    let result = [...mockPosts]
    
    // Search filter
    if (filters.value.search) {
      const query = filters.value.search.toLowerCase()
      result = result.filter(post =>
        post.title.toLowerCase().includes(query) ||
        post.excerpt.toLowerCase().includes(query) ||
        post.tags.some(tag => tag.toLowerCase().includes(query))
      )
    }
    
    // Category filter
    if (filters.value.category) {
      result = result.filter(post => 
        post.category.slug === filters.value.category
      )
    }
    
    // Tag filter
    if (filters.value.tag) {
      result = result.filter(post => 
        post.tags.includes(filters.value.tag!)
      )
    }
    
    // Sorting
    switch (filters.value.sortBy) {
      case 'popular':
        result.sort((a, b) => b.views - a.views)
        break
      case 'oldest':
        result.sort((a, b) => 
          new Date(a.publishedAt).getTime() - new Date(b.publishedAt).getTime()
        )
        break
      case 'latest':
      default:
        result.sort((a, b) => 
          new Date(b.publishedAt).getTime() - new Date(a.publishedAt).getTime()
        )
    }
    
    return result
  })
  
  const paginatedPosts = computed(() => {
    const start = (currentPage.value - 1) * itemsPerPage.value
    const end = start + itemsPerPage.value
    return filteredPosts.value.slice(start, end)
  })
  
  const pagination = computed<PaginationMeta>(() => {
    const total = filteredPosts.value.length
    const totalPages = Math.ceil(total / itemsPerPage.value)
    
    return {
      currentPage: currentPage.value,
      totalPages,
      totalItems: total,
      itemsPerPage: itemsPerPage.value,
      hasNextPage: currentPage.value < totalPages,
      hasPrevPage: currentPage.value > 1,
    }
  })
  
  const featuredPosts = computed(() => 
    mockPosts.filter(post => post.featured).slice(0, 3)
  )
  
  // Methods
  async function fetchPosts() {
    isLoading.value = true
    error.value = null
    
    try {
      // Simulate API call
      await new Promise(resolve => setTimeout(resolve, 800))
      posts.value = mockPosts
      totalItems.value = mockPosts.length
    } catch (e) {
      error.value = 'Postlarni yuklashda xatolik yuz berdi'
      console.error(e)
    } finally {
      isLoading.value = false
    }
  }
  
  function getPostBySlug(slug: string): Post | undefined {
    return mockPosts.find(post => post.slug === slug)
  }
  
  function getPostById(id: string): Post | undefined {
    return mockPosts.find(post => post.id === id)
  }
  
  function setFilters(newFilters: Partial<PostFilters>) {
    filters.value = { ...filters.value, ...newFilters }
    currentPage.value = 1 // Reset to first page
  }
  
  function clearFilters() {
    filters.value = {}
    currentPage.value = 1
  }
  
  function goToPage(page: number) {
    if (page >= 1 && page <= pagination.value.totalPages) {
      currentPage.value = page
    }
  }
  
  function nextPage() {
    if (pagination.value.hasNextPage) {
      currentPage.value++
    }
  }
  
  function prevPage() {
    if (pagination.value.hasPrevPage) {
      currentPage.value--
    }
  }
  
  // Watch for filter changes
  watch(filters, () => {
    currentPage.value = 1
  }, { deep: true })
  
  return {
    // State
    posts,
    isLoading,
    error,
    filters,
    
    // Computed
    filteredPosts,
    paginatedPosts,
    pagination,
    featuredPosts,
    
    // Methods
    fetchPosts,
    getPostBySlug,
    getPostById,
    setFilters,
    clearFilters,
    goToPage,
    nextPage,
    prevPage,
  }
}
```

### useComments Composable

```typescript
// src/composables/useComments.ts
import { ref, computed } from 'vue'
import type { Comment } from '@/types'
import { comments as mockComments } from '@/data/mockData'

export function useComments(postId: string) {
  // State
  const comments = ref<Comment[]>([])
  const isLoading = ref(false)
  const isSubmitting = ref(false)
  const error = ref<string | null>(null)
  
  // Computed
  const totalComments = computed(() => {
    function countReplies(comments: Comment[]): number {
      return comments.reduce((total, comment) => {
        return total + 1 + countReplies(comment.replies)
      }, 0)
    }
    return countReplies(comments.value)
  })
  
  // Methods
  async function fetchComments() {
    isLoading.value = true
    error.value = null
    
    try {
      await new Promise(resolve => setTimeout(resolve, 500))
      comments.value = mockComments.filter(c => c.postId === postId)
    } catch (e) {
      error.value = 'Izohlarni yuklashda xatolik'
    } finally {
      isLoading.value = false
    }
  }
  
  async function addComment(content: string, parentId?: string) {
    isSubmitting.value = true
    
    try {
      await new Promise(resolve => setTimeout(resolve, 300))
      
      const newComment: Comment = {
        id: Date.now().toString(),
        postId,
        author: {
          name: 'Mehmon',
          avatar: 'https://i.pravatar.cc/50?img=' + Math.floor(Math.random() * 70),
        },
        content,
        createdAt: new Date().toISOString(),
        likes: 0,
        replies: [],
        parentId,
      }
      
      if (parentId) {
        // Add as reply
        const addReply = (comments: Comment[]): boolean => {
          for (const comment of comments) {
            if (comment.id === parentId) {
              comment.replies.push(newComment)
              return true
            }
            if (addReply(comment.replies)) return true
          }
          return false
        }
        addReply(comments.value)
      } else {
        // Add as top-level comment
        comments.value.unshift(newComment)
      }
      
      return newComment
    } catch (e) {
      error.value = 'Izoh qo\'shishda xatolik'
      throw e
    } finally {
      isSubmitting.value = false
    }
  }
  
  async function likeComment(commentId: string) {
    const findAndLike = (comments: Comment[]): boolean => {
      for (const comment of comments) {
        if (comment.id === commentId) {
          comment.likes++
          return true
        }
        if (findAndLike(comment.replies)) return true
      }
      return false
    }
    findAndLike(comments.value)
  }
  
  async function deleteComment(commentId: string) {
    const removeComment = (comments: Comment[]): Comment[] => {
      return comments.filter(comment => {
        if (comment.id === commentId) return false
        comment.replies = removeComment(comment.replies)
        return true
      })
    }
    comments.value = removeComment(comments.value)
  }
  
  return {
    comments,
    isLoading,
    isSubmitting,
    error,
    totalComments,
    fetchComments,
    addComment,
    likeComment,
    deleteComment,
  }
}
```

### useTheme Composable

```typescript
// src/composables/useTheme.ts
import { ref, watch, onMounted } from 'vue'

type Theme = 'light' | 'dark' | 'system'

export function useTheme() {
  const theme = ref<Theme>('system')
  const isDark = ref(false)
  
  // Get system preference
  function getSystemTheme(): boolean {
    return window.matchMedia('(prefers-color-scheme: dark)').matches
  }
  
  // Apply theme to document
  function applyTheme(dark: boolean) {
    isDark.value = dark
    
    if (dark) {
      document.documentElement.classList.add('dark')
    } else {
      document.documentElement.classList.remove('dark')
    }
  }
  
  // Set theme
  function setTheme(newTheme: Theme) {
    theme.value = newTheme
    localStorage.setItem('theme', newTheme)
    
    if (newTheme === 'system') {
      applyTheme(getSystemTheme())
    } else {
      applyTheme(newTheme === 'dark')
    }
  }
  
  // Toggle between light and dark
  function toggleTheme() {
    if (theme.value === 'system') {
      setTheme(isDark.value ? 'light' : 'dark')
    } else {
      setTheme(theme.value === 'dark' ? 'light' : 'dark')
    }
  }
  
  // Initialize
  onMounted(() => {
    // Load saved theme
    const savedTheme = localStorage.getItem('theme') as Theme | null
    
    if (savedTheme) {
      setTheme(savedTheme)
    } else {
      setTheme('system')
    }
    
    // Listen for system theme changes
    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)')
    mediaQuery.addEventListener('change', (e) => {
      if (theme.value === 'system') {
        applyTheme(e.matches)
      }
    })
  })
  
  return {
    theme,
    isDark,
    setTheme,
    toggleTheme,
  }
}
```

### useSearch Composable

```typescript
// src/composables/useSearch.ts
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'

export function useSearch(onSearch: (query: string) => void, delay = 300) {
  const query = ref('')
  const isSearching = ref(false)
  
  // Debounced search
  const debouncedSearch = useDebounceFn((value: string) => {
    onSearch(value)
    isSearching.value = false
  }, delay)
  
  // Watch query changes
  watch(query, (newValue) => {
    isSearching.value = true
    debouncedSearch(newValue)
  })
  
  function clear() {
    query.value = ''
    onSearch('')
  }
  
  return {
    query,
    isSearching,
    clear,
  }
}
```

---

## 🏗️ 5. Layout Componentlar

### AppHeader.vue

```vue
<!-- src/components/layout/AppHeader.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { 
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
import { useTheme } from '@/composables/useTheme'
import { useSearch } from '@/composables/useSearch'
import { 
  Search, 
  Sun, 
  Moon, 
  Monitor,
  Menu,
  X,
  PenSquare
} from 'lucide-vue-next'

const emit = defineEmits<{
  search: [query: string]
}>()

const { theme, isDark, setTheme, toggleTheme } = useTheme()
const { query, isSearching, clear } = useSearch((q) => emit('search', q))

const isMobileMenuOpen = ref(false)

const navLinks = [
  { label: 'Bosh sahifa', href: '/' },
  { label: 'Kategoriyalar', href: '/categories' },
  { label: 'Mualliflar', href: '/authors' },
  { label: 'Haqida', href: '/about' },
]
</script>

<template>
  <header class="sticky top-0 z-50 w-full border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60">
    <div class="container flex h-16 items-center justify-between">
      <!-- Logo -->
      <div class="flex items-center gap-6">
        <a href="/" class="flex items-center gap-2">
          <PenSquare class="h-6 w-6 text-primary" />
          <span class="text-xl font-bold">Vue Blog</span>
        </a>
        
        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-6">
          <a 
            v-for="link in navLinks" 
            :key="link.href"
            :href="link.href"
            class="text-sm font-medium text-muted-foreground hover:text-foreground transition-colors"
          >
            {{ link.label }}
          </a>
        </nav>
      </div>
      
      <!-- Right Side -->
      <div class="flex items-center gap-4">
        <!-- Search -->
        <div class="relative hidden sm:block">
          <Search class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
          <Input
            v-model="query"
            type="search"
            placeholder="Qidirish..."
            class="w-[200px] lg:w-[300px] pl-9 pr-9"
          />
          <button
            v-if="query"
            @click="clear"
            class="absolute right-3 top-1/2 -translate-y-1/2 text-muted-foreground hover:text-foreground"
          >
            <X class="h-4 w-4" />
          </button>
        </div>
        
        <!-- Theme Toggle -->
        <DropdownMenu>
          <DropdownMenuTrigger as-child>
            <Button variant="ghost" size="icon">
              <Sun v-if="!isDark" class="h-5 w-5" />
              <Moon v-else class="h-5 w-5" />
              <span class="sr-only">Tema o'zgartirish</span>
            </Button>
          </DropdownMenuTrigger>
          <DropdownMenuContent align="end">
            <DropdownMenuItem @click="setTheme('light')">
              <Sun class="mr-2 h-4 w-4" />
              Yorug'
            </DropdownMenuItem>
            <DropdownMenuItem @click="setTheme('dark')">
              <Moon class="mr-2 h-4 w-4" />
              Qorong'u
            </DropdownMenuItem>
            <DropdownMenuItem @click="setTheme('system')">
              <Monitor class="mr-2 h-4 w-4" />
              Tizim
            </DropdownMenuItem>
          </DropdownMenuContent>
        </DropdownMenu>
        
        <!-- Mobile Menu Button -->
        <Button 
          variant="ghost" 
          size="icon" 
          class="md:hidden"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <Menu v-if="!isMobileMenuOpen" class="h-5 w-5" />
          <X v-else class="h-5 w-5" />
        </Button>
      </div>
    </div>
    
    <!-- Mobile Menu -->
    <div 
      v-if="isMobileMenuOpen" 
      class="md:hidden border-t bg-background"
    >
      <nav class="container py-4 flex flex-col gap-2">
        <a 
          v-for="link in navLinks" 
          :key="link.href"
          :href="link.href"
          class="px-4 py-2 text-sm font-medium rounded-md hover:bg-muted"
          @click="isMobileMenuOpen = false"
        >
          {{ link.label }}
        </a>
        
        <!-- Mobile Search -->
        <div class="relative mt-2 px-4">
          <Search class="absolute left-7 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
          <Input
            v-model="query"
            type="search"
            placeholder="Qidirish..."
            class="w-full pl-9"
          />
        </div>
      </nav>
    </div>
  </header>
</template>
```

### AppFooter.vue

```vue
<!-- src/components/layout/AppFooter.vue -->
<script setup lang="ts">
import { Github, Twitter, Linkedin, Mail } from 'lucide-vue-next'

const currentYear = new Date().getFullYear()

const footerLinks = {
  product: [
    { label: 'Xususiyatlar', href: '/features' },
    { label: 'Narxlar', href: '/pricing' },
    { label: 'FAQ', href: '/faq' },
  ],
  company: [
    { label: 'Haqida', href: '/about' },
    { label: 'Blog', href: '/blog' },
    { label: 'Aloqa', href: '/contact' },
  ],
  legal: [
    { label: 'Maxfiylik', href: '/privacy' },
    { label: 'Shartlar', href: '/terms' },
  ],
}

const socialLinks = [
  { icon: Github, href: 'https://github.com', label: 'GitHub' },
  { icon: Twitter, href: 'https://twitter.com', label: 'Twitter' },
  { icon: Linkedin, href: 'https://linkedin.com', label: 'LinkedIn' },
  { icon: Mail, href: 'mailto:hello@vueblog.com', label: 'Email' },
]
</script>

<template>
  <footer class="border-t bg-muted/40">
    <div class="container py-12">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
        <!-- Brand -->
        <div class="col-span-2 md:col-span-1">
          <h3 class="text-lg font-bold mb-4">Vue Blog</h3>
          <p class="text-sm text-muted-foreground mb-4">
            Vue.js va zamonaviy web texnologiyalar haqida eng yaxshi maqolalar.
          </p>
          <div class="flex gap-4">
            <a
              v-for="social in socialLinks"
              :key="social.label"
              :href="social.href"
              target="_blank"
              rel="noopener noreferrer"
              class="text-muted-foreground hover:text-foreground transition-colors"
            >
              <component :is="social.icon" class="h-5 w-5" />
              <span class="sr-only">{{ social.label }}</span>
            </a>
          </div>
        </div>
        
        <!-- Links -->
        <div>
          <h4 class="font-semibold mb-4">Mahsulot</h4>
          <ul class="space-y-2">
            <li v-for="link in footerLinks.product" :key="link.href">
              <a 
                :href="link.href"
                class="text-sm text-muted-foreground hover:text-foreground transition-colors"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </div>
        
        <div>
          <h4 class="font-semibold mb-4">Kompaniya</h4>
          <ul class="space-y-2">
            <li v-for="link in footerLinks.company" :key="link.href">
              <a 
                :href="link.href"
                class="text-sm text-muted-foreground hover:text-foreground transition-colors"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </div>
        
        <div>
          <h4 class="font-semibold mb-4">Huquqiy</h4>
          <ul class="space-y-2">
            <li v-for="link in footerLinks.legal" :key="link.href">
              <a 
                :href="link.href"
                class="text-sm text-muted-foreground hover:text-foreground transition-colors"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </div>
      </div>
      
      <!-- Copyright -->
      <div class="mt-12 pt-8 border-t text-center text-sm text-muted-foreground">
        <p>© {{ currentYear }} Vue Blog. Barcha huquqlar himoyalangan.</p>
      </div>
    </div>
  </footer>
</template>
```

---

## 📝 6. Blog Componentlar

### PostCard.vue

```vue
<!-- src/components/blog/PostCard.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import type { Post } from '@/types'
import { Card, CardContent, CardFooter, CardHeader } from '@/components/ui/card'
import { Badge } from '@/components/ui/badge'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Calendar, Clock, Eye, Heart, MessageCircle } from 'lucide-vue-next'

const props = defineProps<{
  post: Post
}>()

const emit = defineEmits<{
  click: [post: Post]
}>()

// Format date
const formattedDate = computed(() => {
  return new Date(props.post.publishedAt).toLocaleDateString('uz-UZ', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })
})

// Get initials for avatar fallback
const authorInitials = computed(() => {
  return props.post.author.name
    .split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
})
</script>

<template>
  <Card 
    class="group cursor-pointer overflow-hidden transition-all duration-300 hover:shadow-lg hover:-translate-y-1"
    @click="emit('click', post)"
  >
    <!-- Cover Image -->
    <div class="relative aspect-video overflow-hidden">
      <img
        :src="post.coverImage"
        :alt="post.title"
        class="h-full w-full object-cover transition-transform duration-300 group-hover:scale-105"
      />
      
      <!-- Featured Badge -->
      <Badge 
        v-if="post.featured" 
        class="absolute top-3 left-3"
        variant="default"
      >
        ⭐ Featured
      </Badge>
      
      <!-- Category Badge -->
      <Badge 
        class="absolute top-3 right-3"
        :style="{ backgroundColor: post.category.color }"
      >
        {{ post.category.name }}
      </Badge>
    </div>
    
    <CardHeader class="pb-2">
      <h3 class="text-xl font-semibold line-clamp-2 group-hover:text-primary transition-colors">
        {{ post.title }}
      </h3>
    </CardHeader>
    
    <CardContent class="pb-2">
      <p class="text-muted-foreground text-sm line-clamp-2">
        {{ post.excerpt }}
      </p>
    </CardContent>
    
    <CardFooter class="flex flex-col gap-4">
      <!-- Author & Date -->
      <div class="flex items-center justify-between w-full">
        <div class="flex items-center gap-2">
          <Avatar class="h-8 w-8">
            <AvatarImage :src="post.author.avatar" :alt="post.author.name" />
            <AvatarFallback>{{ authorInitials }}</AvatarFallback>
          </Avatar>
          <span class="text-sm font-medium">{{ post.author.name }}</span>
        </div>
        
        <div class="flex items-center gap-1 text-sm text-muted-foreground">
          <Calendar class="h-4 w-4" />
          {{ formattedDate }}
        </div>
      </div>
      
      <!-- Stats -->
      <div class="flex items-center justify-between w-full text-sm text-muted-foreground">
        <div class="flex items-center gap-4">
          <span class="flex items-center gap-1">
            <Clock class="h-4 w-4" />
            {{ post.readingTime }} min
          </span>
          <span class="flex items-center gap-1">
            <Eye class="h-4 w-4" />
            {{ post.views.toLocaleString() }}
          </span>
        </div>
        
        <div class="flex items-center gap-4">
          <span class="flex items-center gap-1">
            <Heart class="h-4 w-4" />
            {{ post.likes }}
          </span>
          <span class="flex items-center gap-1">
            <MessageCircle class="h-4 w-4" />
            {{ post.commentsCount }}
          </span>
        </div>
      </div>
    </CardFooter>
  </Card>
</template>
```

### PostSkeleton.vue

```vue
<!-- src/components/blog/PostSkeleton.vue -->
<script setup lang="ts">
import { Card, CardContent, CardFooter, CardHeader } from '@/components/ui/card'
import { Skeleton } from '@/components/ui/skeleton'
</script>

<template>
  <Card class="overflow-hidden">
    <!-- Cover Image Skeleton -->
    <Skeleton class="aspect-video w-full" />
    
    <CardHeader class="pb-2">
      <Skeleton class="h-6 w-3/4" />
      <Skeleton class="h-6 w-1/2 mt-2" />
    </CardHeader>
    
    <CardContent class="pb-2">
      <Skeleton class="h-4 w-full" />
      <Skeleton class="h-4 w-5/6 mt-2" />
    </CardContent>
    
    <CardFooter class="flex flex-col gap-4">
      <div class="flex items-center justify-between w-full">
        <div class="flex items-center gap-2">
          <Skeleton class="h-8 w-8 rounded-full" />
          <Skeleton class="h-4 w-24" />
        </div>
        <Skeleton class="h-4 w-20" />
      </div>
      
      <div class="flex items-center justify-between w-full">
        <Skeleton class="h-4 w-32" />
        <Skeleton class="h-4 w-24" />
      </div>
    </CardFooter>
  </Card>
</template>
```

### PostList.vue

```vue
<!-- src/components/blog/PostList.vue -->
<script setup lang="ts">
import { onMounted, watch } from 'vue'
import type { Post, PostFilters } from '@/types'
import { usePosts } from '@/composables/usePosts'
import PostCard from './PostCard.vue'
import PostSkeleton from './PostSkeleton.vue'
import Pagination from '@/components/common/Pagination.vue'
import CategoryFilter from '@/components/common/CategoryFilter.vue'
import EmptyState from '@/components/common/EmptyState.vue'
import { categories } from '@/data/mockData'

const props = defineProps<{
  searchQuery?: string
}>()

const emit = defineEmits<{
  selectPost: [post: Post]
}>()

const {
  paginatedPosts,
  pagination,
  isLoading,
  error,
  filters,
  fetchPosts,
  setFilters,
  clearFilters,
  goToPage,
} = usePosts()

// Watch for search query changes
watch(() => props.searchQuery, (newQuery) => {
  setFilters({ search: newQuery })
})

// Fetch posts on mount
onMounted(() => {
  fetchPosts()
})

function handleCategoryChange(category: string | null) {
  setFilters({ category: category || undefined })
}

function handleSortChange(sortBy: PostFilters['sortBy']) {
  setFilters({ sortBy })
}
</script>

<template>
  <div class="space-y-8">
    <!-- Filters -->
    <div class="flex flex-col sm:flex-row gap-4 justify-between">
      <CategoryFilter
        :categories="categories"
        :selected="filters.category"
        @change="handleCategoryChange"
      />
      
      <div class="flex items-center gap-2">
        <span class="text-sm text-muted-foreground">Saralash:</span>
        <select
          :value="filters.sortBy || 'latest'"
          @change="handleSortChange(($event.target as HTMLSelectElement).value as any)"
          class="h-9 rounded-md border bg-background px-3 text-sm"
        >
          <option value="latest">Eng yangi</option>
          <option value="popular">Mashhur</option>
          <option value="oldest">Eng eski</option>
        </select>
      </div>
    </div>
    
    <!-- Error State -->
    <div v-if="error" class="text-center py-12">
      <p class="text-destructive">{{ error }}</p>
      <button @click="fetchPosts" class="mt-4 text-primary hover:underline">
        Qayta urinish
      </button>
    </div>
    
    <!-- Loading State -->
    <div v-else-if="isLoading" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <PostSkeleton v-for="i in 6" :key="i" />
    </div>
    
    <!-- Empty State -->
    <EmptyState
      v-else-if="paginatedPosts.length === 0"
      title="Post topilmadi"
      description="Qidiruv so'rovingizga mos post topilmadi. Boshqa kalit so'zlar bilan urinib ko'ring."
      @action="clearFilters"
      action-label="Filtrlarni tozalash"
    />
    
    <!-- Posts Grid -->
    <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <PostCard
        v-for="post in paginatedPosts"
        :key="post.id"
        :post="post"
        @click="emit('selectPost', post)"
      />
    </div>
    
    <!-- Pagination -->
    <Pagination
      v-if="pagination.totalPages > 1"
      :current-page="pagination.currentPage"
      :total-pages="pagination.totalPages"
      :has-next="pagination.hasNextPage"
      :has-prev="pagination.hasPrevPage"
      @change="goToPage"
    />
  </div>
</template>
```

---

## 💬 7. Comment System

### CommentForm.vue

```vue
<!-- src/components/blog/CommentForm.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Send, Loader2 } from 'lucide-vue-next'

const props = defineProps<{
  isSubmitting?: boolean
  placeholder?: string
  parentId?: string
}>()

const emit = defineEmits<{
  submit: [content: string]
  cancel: []
}>()

const content = ref('')

function handleSubmit() {
  if (!content.value.trim()) return
  emit('submit', content.value.trim())
  content.value = ''
}
</script>

<template>
  <div class="flex gap-4">
    <Avatar class="h-10 w-10 shrink-0">
      <AvatarImage src="https://i.pravatar.cc/50?img=99" alt="Siz" />
      <AvatarFallback>ME</AvatarFallback>
    </Avatar>
    
    <div class="flex-1 space-y-3">
      <textarea
        v-model="content"
        :placeholder="placeholder || 'Izoh yozing...'"
        rows="3"
        class="w-full rounded-lg border bg-background px-4 py-3 text-sm resize-none focus:outline-none focus:ring-2 focus:ring-ring"
        :disabled="isSubmitting"
        @keydown.meta.enter="handleSubmit"
        @keydown.ctrl.enter="handleSubmit"
      />
      
      <div class="flex items-center justify-between">
        <p class="text-xs text-muted-foreground">
          Ctrl + Enter yuborish uchun
        </p>
        
        <div class="flex gap-2">
          <Button
            v-if="parentId"
            variant="ghost"
            size="sm"
            @click="emit('cancel')"
          >
            Bekor qilish
          </Button>
          
          <Button
            size="sm"
            :disabled="!content.trim() || isSubmitting"
            @click="handleSubmit"
          >
            <Loader2 v-if="isSubmitting" class="mr-2 h-4 w-4 animate-spin" />
            <Send v-else class="mr-2 h-4 w-4" />
            Yuborish
          </Button>
        </div>
      </div>
    </div>
  </div>
</template>
```

### CommentItem.vue

```vue
<!-- src/components/blog/CommentItem.vue -->
<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Comment } from '@/types'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Button } from '@/components/ui/button'
import CommentForm from './CommentForm.vue'
import { Heart, MessageCircle, MoreHorizontal, Trash2 } from 'lucide-vue-next'
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'

const props = defineProps<{
  comment: Comment
  depth?: number
}>()

const emit = defineEmits<{
  reply: [parentId: string, content: string]
  like: [commentId: string]
  delete: [commentId: string]
}>()

const isReplying = ref(false)
const maxDepth = 3

// Format date
const formattedDate = computed(() => {
  const date = new Date(props.comment.createdAt)
  const now = new Date()
  const diff = now.getTime() - date.getTime()
  
  const minutes = Math.floor(diff / 60000)
  const hours = Math.floor(diff / 3600000)
  const days = Math.floor(diff / 86400000)
  
  if (minutes < 1) return 'Hozirgina'
  if (minutes < 60) return `${minutes} daqiqa oldin`
  if (hours < 24) return `${hours} soat oldin`
  if (days < 7) return `${days} kun oldin`
  
  return date.toLocaleDateString('uz-UZ', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })
})

// Get initials
const initials = computed(() => {
  return props.comment.author.name
    .split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
})

function handleReply(content: string) {
  emit('reply', props.comment.id, content)
  isReplying.value = false
}

function handleLike() {
  emit('like', props.comment.id)
}

function handleDelete() {
  if (confirm('Bu izohni o\'chirishni xohlaysizmi?')) {
    emit('delete', props.comment.id)
  }
}
</script>

<template>
  <div class="group">
    <div class="flex gap-4">
      <Avatar class="h-10 w-10 shrink-0">
        <AvatarImage :src="comment.author.avatar" :alt="comment.author.name" />
        <AvatarFallback>{{ initials }}</AvatarFallback>
      </Avatar>
      
      <div class="flex-1 space-y-2">
        <!-- Header -->
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2">
            <span class="font-medium text-sm">{{ comment.author.name }}</span>
            <span class="text-xs text-muted-foreground">{{ formattedDate }}</span>
          </div>
          
          <!-- Actions Menu -->
          <DropdownMenu>
            <DropdownMenuTrigger as-child>
              <Button 
                variant="ghost" 
                size="icon" 
                class="h-8 w-8 opacity-0 group-hover:opacity-100 transition-opacity"
              >
                <MoreHorizontal class="h-4 w-4" />
              </Button>
            </DropdownMenuTrigger>
            <DropdownMenuContent align="end">
              <DropdownMenuItem @click="handleDelete" class="text-destructive">
                <Trash2 class="mr-2 h-4 w-4" />
                O'chirish
              </DropdownMenuItem>
            </DropdownMenuContent>
          </DropdownMenu>
        </div>
        
        <!-- Content -->
        <p class="text-sm">{{ comment.content }}</p>
        
        <!-- Actions -->
        <div class="flex items-center gap-4">
          <Button
            variant="ghost"
            size="sm"
            class="h-8 px-2 text-muted-foreground hover:text-foreground"
            @click="handleLike"
          >
            <Heart class="mr-1 h-4 w-4" :class="{ 'fill-red-500 text-red-500': comment.likes > 0 }" />
            {{ comment.likes || '' }}
          </Button>
          
          <Button
            v-if="(depth || 0) < maxDepth"
            variant="ghost"
            size="sm"
            class="h-8 px-2 text-muted-foreground hover:text-foreground"
            @click="isReplying = !isReplying"
          >
            <MessageCircle class="mr-1 h-4 w-4" />
            Javob berish
          </Button>
        </div>
        
        <!-- Reply Form -->
        <div v-if="isReplying" class="mt-4">
          <CommentForm
            :parent-id="comment.id"
            placeholder="Javob yozing..."
            @submit="handleReply"
            @cancel="isReplying = false"
          />
        </div>
        
        <!-- Nested Replies -->
        <div v-if="comment.replies.length > 0" class="mt-4 space-y-4 pl-4 border-l-2 border-muted">
          <CommentItem
            v-for="reply in comment.replies"
            :key="reply.id"
            :comment="reply"
            :depth="(depth || 0) + 1"
            @reply="(parentId, content) => emit('reply', parentId, content)"
            @like="(id) => emit('like', id)"
            @delete="(id) => emit('delete', id)"
          />
        </div>
      </div>
    </div>
  </div>
</template>
```

### CommentSection.vue

```vue
<!-- src/components/blog/CommentSection.vue -->
<script setup lang="ts">
import { onMounted } from 'vue'
import { useComments } from '@/composables/useComments'
import CommentForm from './CommentForm.vue'
import CommentItem from './CommentItem.vue'
import { Skeleton } from '@/components/ui/skeleton'
import { MessageCircle } from 'lucide-vue-next'

const props = defineProps<{
  postId: string
}>()

const {
  comments,
  isLoading,
  isSubmitting,
  totalComments,
  fetchComments,
  addComment,
  likeComment,
  deleteComment,
} = useComments(props.postId)

onMounted(() => {
  fetchComments()
})

async function handleAddComment(content: string) {
  await addComment(content)
}

async function handleReply(parentId: string, content: string) {
  await addComment(content, parentId)
}
</script>

<template>
  <section class="space-y-6">
    <!-- Header -->
    <div class="flex items-center gap-2">
      <MessageCircle class="h-5 w-5" />
      <h3 class="text-lg font-semibold">
        Izohlar
        <span v-if="!isLoading" class="text-muted-foreground font-normal">
          ({{ totalComments }})
        </span>
      </h3>
    </div>
    
    <!-- Comment Form -->
    <CommentForm
      :is-submitting="isSubmitting"
      @submit="handleAddComment"
    />
    
    <!-- Loading State -->
    <div v-if="isLoading" class="space-y-6">
      <div v-for="i in 3" :key="i" class="flex gap-4">
        <Skeleton class="h-10 w-10 rounded-full shrink-0" />
        <div class="flex-1 space-y-2">
          <Skeleton class="h-4 w-32" />
          <Skeleton class="h-4 w-full" />
          <Skeleton class="h-4 w-3/4" />
        </div>
      </div>
    </div>
    
    <!-- Comments List -->
    <div v-else-if="comments.length > 0" class="space-y-6">
      <CommentItem
        v-for="comment in comments"
        :key="comment.id"
        :comment="comment"
        @reply="handleReply"
        @like="likeComment"
        @delete="deleteComment"
      />
    </div>
    
    <!-- Empty State -->
    <div v-else class="text-center py-8">
      <MessageCircle class="h-12 w-12 mx-auto text-muted-foreground mb-4" />
      <p class="text-muted-foreground">
        Hali izoh yo'q. Birinchi bo'lib izoh qoldiring!
      </p>
    </div>
  </section>
</template>
```

---

## 🔍 8. Search va Filter

### SearchBar.vue

```vue
<!-- src/components/common/SearchBar.vue -->
<script setup lang="ts">
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { useSearch } from '@/composables/useSearch'
import { Search, X, Loader2 } from 'lucide-vue-next'

const emit = defineEmits<{
  search: [query: string]
}>()

const { query, isSearching, clear } = useSearch((q) => emit('search', q))
</script>

<template>
  <div class="relative w-full max-w-md">
    <Search class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
    
    <Input
      v-model="query"
      type="search"
      placeholder="Maqola, muallif yoki tag qidirish..."
      class="pl-10 pr-10"
    />
    
    <div class="absolute right-3 top-1/2 -translate-y-1/2">
      <Loader2 v-if="isSearching" class="h-4 w-4 animate-spin text-muted-foreground" />
      <button
        v-else-if="query"
        @click="clear"
        class="text-muted-foreground hover:text-foreground"
      >
        <X class="h-4 w-4" />
      </button>
    </div>
  </div>
</template>
```

### CategoryFilter.vue

```vue
<!-- src/components/common/CategoryFilter.vue -->
<script setup lang="ts">
import type { Category } from '@/types'
import { Badge } from '@/components/ui/badge'
import { cn } from '@/lib/utils'

const props = defineProps<{
  categories: Category[]
  selected?: string
}>()

const emit = defineEmits<{
  change: [category: string | null]
}>()

function handleClick(slug: string) {
  if (props.selected === slug) {
    emit('change', null)
  } else {
    emit('change', slug)
  }
}
</script>

<template>
  <div class="flex flex-wrap gap-2">
    <Badge
      variant="outline"
      :class="cn(
        'cursor-pointer transition-colors',
        !selected && 'bg-primary text-primary-foreground'
      )"
      @click="emit('change', null)"
    >
      Barchasi
    </Badge>
    
    <Badge
      v-for="category in categories"
      :key="category.id"
      variant="outline"
      :class="cn(
        'cursor-pointer transition-colors',
        selected === category.slug && 'bg-primary text-primary-foreground'
      )"
      :style="selected === category.slug ? { backgroundColor: category.color } : {}"
      @click="handleClick(category.slug)"
    >
      {{ category.name }}
      <span class="ml-1 text-xs opacity-70">({{ category.postCount }})</span>
    </Badge>
  </div>
</template>
```

---

## 📄 9. Pagination

### Pagination.vue

```vue
<!-- src/components/common/Pagination.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import { Button } from '@/components/ui/button'
import { ChevronLeft, ChevronRight, MoreHorizontal } from 'lucide-vue-next'

const props = defineProps<{
  currentPage: number
  totalPages: number
  hasNext: boolean
  hasPrev: boolean
  siblingCount?: number
}>()

const emit = defineEmits<{
  change: [page: number]
}>()

const siblingCount = props.siblingCount ?? 1

// Generate page numbers to display
const pages = computed(() => {
  const totalPageNumbers = siblingCount * 2 + 5 // siblings + first + last + current + 2 dots
  
  if (totalPageNumbers >= props.totalPages) {
    return Array.from({ length: props.totalPages }, (_, i) => i + 1)
  }
  
  const leftSiblingIndex = Math.max(props.currentPage - siblingCount, 1)
  const rightSiblingIndex = Math.min(props.currentPage + siblingCount, props.totalPages)
  
  const shouldShowLeftDots = leftSiblingIndex > 2
  const shouldShowRightDots = rightSiblingIndex < props.totalPages - 1
  
  const result: (number | 'dots')[] = []
  
  // Always show first page
  result.push(1)
  
  // Left dots
  if (shouldShowLeftDots) {
    result.push('dots')
  } else if (leftSiblingIndex > 1) {
    result.push(2)
  }
  
  // Siblings and current
  for (let i = leftSiblingIndex; i <= rightSiblingIndex; i++) {
    if (i !== 1 && i !== props.totalPages) {
      result.push(i)
    }
  }
  
  // Right dots
  if (shouldShowRightDots) {
    result.push('dots')
  } else if (rightSiblingIndex < props.totalPages) {
    result.push(props.totalPages - 1)
  }
  
  // Always show last page
  if (props.totalPages > 1) {
    result.push(props.totalPages)
  }
  
  return result
})
</script>

<template>
  <nav class="flex items-center justify-center gap-1" aria-label="Pagination">
    <!-- Previous Button -->
    <Button
      variant="outline"
      size="icon"
      :disabled="!hasPrev"
      @click="emit('change', currentPage - 1)"
    >
      <ChevronLeft class="h-4 w-4" />
      <span class="sr-only">Oldingi</span>
    </Button>
    
    <!-- Page Numbers -->
    <template v-for="(page, index) in pages" :key="index">
      <Button
        v-if="page === 'dots'"
        variant="ghost"
        size="icon"
        disabled
      >
        <MoreHorizontal class="h-4 w-4" />
      </Button>
      
      <Button
        v-else
        :variant="page === currentPage ? 'default' : 'outline'"
        size="icon"
        @click="emit('change', page)"
      >
        {{ page }}
      </Button>
    </template>
    
    <!-- Next Button -->
    <Button
      variant="outline"
      size="icon"
      :disabled="!hasNext"
      @click="emit('change', currentPage + 1)"
    >
      <ChevronRight class="h-4 w-4" />
      <span class="sr-only">Keyingi</span>
    </Button>
  </nav>
</template>
```

### EmptyState.vue

```vue
<!-- src/components/common/EmptyState.vue -->
<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { SearchX } from 'lucide-vue-next'

defineProps<{
  title: string
  description?: string
  actionLabel?: string
}>()

const emit = defineEmits<{
  action: []
}>()
</script>

<template>
  <div class="flex flex-col items-center justify-center py-12 text-center">
    <SearchX class="h-16 w-16 text-muted-foreground mb-4" />
    
    <h3 class="text-lg font-semibold mb-2">{{ title }}</h3>
    
    <p v-if="description" class="text-muted-foreground max-w-md mb-6">
      {{ description }}
    </p>
    
    <Button v-if="actionLabel" @click="emit('action')">
      {{ actionLabel }}
    </Button>
  </div>
</template>
```

---

## 🌙 10. Dark Mode

### Dark Mode Implementatsiya

Dark mode uchun Tailwind CSS va CSS variables ishlatamiz:

```css
/* src/assets/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* Light mode colors */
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
    /* Dark mode colors */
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
    font-feature-settings: "rlig" 1, "calt" 1;
  }
}

/* Smooth transitions for theme change */
html {
  transition: background-color 0.3s ease, color 0.3s ease;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  @apply bg-muted;
}

::-webkit-scrollbar-thumb {
  @apply bg-muted-foreground/30 rounded-full;
}

::-webkit-scrollbar-thumb:hover {
  @apply bg-muted-foreground/50;
}
```

---

## 🎯 11. To'liq Kod

### App.vue

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { ref, provide } from 'vue'
import type { Post } from '@/types'
import AppHeader from '@/components/layout/AppHeader.vue'
import AppFooter from '@/components/layout/AppFooter.vue'
import PostList from '@/components/blog/PostList.vue'
import PostDetail from '@/components/blog/PostDetail.vue'
import { Toaster } from '@/components/ui/toast'

// Current view state
const selectedPost = ref<Post | null>(null)
const searchQuery = ref('')

// Provide theme context
provide('app', {
  selectedPost,
  searchQuery,
})

function handleSelectPost(post: Post) {
  selectedPost.value = post
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function handleBack() {
  selectedPost.value = null
}

function handleSearch(query: string) {
  searchQuery.value = query
  selectedPost.value = null // Go back to list when searching
}
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <AppHeader @search="handleSearch" />
    
    <main class="flex-1 container py-8">
      <!-- Post Detail View -->
      <PostDetail
        v-if="selectedPost"
        :post="selectedPost"
        @back="handleBack"
      />
      
      <!-- Post List View -->
      <PostList
        v-else
        :search-query="searchQuery"
        @select-post="handleSelectPost"
      />
    </main>
    
    <AppFooter />
    
    <!-- Toast notifications -->
    <Toaster />
  </div>
</template>
```

### PostDetail.vue

```vue
<!-- src/components/blog/PostDetail.vue -->
<script setup lang="ts">
import { computed } from 'vue'
import type { Post } from '@/types'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Separator } from '@/components/ui/separator'
import CommentSection from './CommentSection.vue'
import { 
  ArrowLeft, 
  Calendar, 
  Clock, 
  Eye, 
  Heart, 
  Share2, 
  Bookmark,
  Twitter,
  Facebook,
  Linkedin,
  Link2
} from 'lucide-vue-next'
import { toast } from '@/components/ui/toast'

const props = defineProps<{
  post: Post
}>()

const emit = defineEmits<{
  back: []
}>()

// Format date
const formattedDate = computed(() => {
  return new Date(props.post.publishedAt).toLocaleDateString('uz-UZ', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  })
})

// Author initials
const authorInitials = computed(() => {
  return props.post.author.name
    .split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
})

// Share functions
function shareOnTwitter() {
  const url = encodeURIComponent(window.location.href)
  const text = encodeURIComponent(props.post.title)
  window.open(`https://twitter.com/intent/tweet?url=${url}&text=${text}`, '_blank')
}

function shareOnFacebook() {
  const url = encodeURIComponent(window.location.href)
  window.open(`https://www.facebook.com/sharer/sharer.php?u=${url}`, '_blank')
}

function shareOnLinkedIn() {
  const url = encodeURIComponent(window.location.href)
  window.open(`https://www.linkedin.com/sharing/share-offsite/?url=${url}`, '_blank')
}

async function copyLink() {
  try {
    await navigator.clipboard.writeText(window.location.href)
    toast.success('Nusxalandi!', 'Havola clipboard ga nusxalandi')
  } catch {
    toast.error('Xato', 'Havolani nusxalab bo\'lmadi')
  }
}
</script>

<template>
  <article class="max-w-4xl mx-auto">
    <!-- Back Button -->
    <Button variant="ghost" class="mb-6" @click="emit('back')">
      <ArrowLeft class="mr-2 h-4 w-4" />
      Orqaga
    </Button>
    
    <!-- Header -->
    <header class="space-y-6 mb-8">
      <!-- Category -->
      <Badge :style="{ backgroundColor: post.category.color }">
        {{ post.category.name }}
      </Badge>
      
      <!-- Title -->
      <h1 class="text-4xl md:text-5xl font-bold leading-tight">
        {{ post.title }}
      </h1>
      
      <!-- Excerpt -->
      <p class="text-xl text-muted-foreground">
        {{ post.excerpt }}
      </p>
      
      <!-- Meta -->
      <div class="flex flex-wrap items-center gap-6 text-sm text-muted-foreground">
        <!-- Author -->
        <div class="flex items-center gap-3">
          <Avatar>
            <AvatarImage :src="post.author.avatar" :alt="post.author.name" />
            <AvatarFallback>{{ authorInitials }}</AvatarFallback>
          </Avatar>
          <div>
            <p class="font-medium text-foreground">{{ post.author.name }}</p>
            <p class="text-xs">{{ post.author.bio }}</p>
          </div>
        </div>
        
        <Separator orientation="vertical" class="h-8" />
        
        <!-- Date -->
        <div class="flex items-center gap-2">
          <Calendar class="h-4 w-4" />
          {{ formattedDate }}
        </div>
        
        <!-- Reading Time -->
        <div class="flex items-center gap-2">
          <Clock class="h-4 w-4" />
          {{ post.readingTime }} min o'qish
        </div>
        
        <!-- Views -->
        <div class="flex items-center gap-2">
          <Eye class="h-4 w-4" />
          {{ post.views.toLocaleString() }} ko'rish
        </div>
      </div>
    </header>
    
    <!-- Cover Image -->
    <div class="relative aspect-video rounded-xl overflow-hidden mb-8">
      <img
        :src="post.coverImage"
        :alt="post.title"
        class="w-full h-full object-cover"
      />
    </div>
    
    <!-- Content -->
    <div class="prose prose-lg dark:prose-invert max-w-none mb-8">
      <div v-html="post.content" />
    </div>
    
    <!-- Tags -->
    <div class="flex flex-wrap gap-2 mb-8">
      <Badge v-for="tag in post.tags" :key="tag" variant="secondary">
        #{{ tag }}
      </Badge>
    </div>
    
    <Separator class="my-8" />
    
    <!-- Actions -->
    <div class="flex flex-wrap items-center justify-between gap-4 mb-8">
      <div class="flex items-center gap-2">
        <Button variant="outline" size="sm">
          <Heart class="mr-2 h-4 w-4" />
          {{ post.likes }} Yoqdi
        </Button>
        <Button variant="outline" size="sm">
          <Bookmark class="mr-2 h-4 w-4" />
          Saqlash
        </Button>
      </div>
      
      <div class="flex items-center gap-2">
        <span class="text-sm text-muted-foreground mr-2">Ulashish:</span>
        <Button variant="ghost" size="icon" @click="shareOnTwitter">
          <Twitter class="h-4 w-4" />
        </Button>
        <Button variant="ghost" size="icon" @click="shareOnFacebook">
          <Facebook class="h-4 w-4" />
        </Button>
        <Button variant="ghost" size="icon" @click="shareOnLinkedIn">
          <Linkedin class="h-4 w-4" />
        </Button>
        <Button variant="ghost" size="icon" @click="copyLink">
          <Link2 class="h-4 w-4" />
        </Button>
      </div>
    </div>
    
    <Separator class="my-8" />
    
    <!-- Comments -->
    <CommentSection :post-id="post.id" />
  </article>
</template>
```

---

## 📝 O'rganilgan Tushunchalar

Bu loyihada quyidagilarni amalda qo'lladik:

### 1. Component Architecture
- Layout components (Header, Footer)
- Feature components (PostCard, PostList, PostDetail)
- Common components (Pagination, SearchBar, EmptyState)
- Nested components (CommentSection → CommentItem)

### 2. Composables Pattern
- `usePosts` - postlar bilan ishlash
- `useComments` - izohlar bilan ishlash
- `useTheme` - dark/light mode
- `useSearch` - debounced search

### 3. TypeScript
- Interface definitions
- Type-safe props va emits
- Generic types

### 4. State Management
- Local state (ref, reactive)
- Computed properties
- Watchers

### 5. UI/UX
- Loading states (Skeleton)
- Error handling
- Empty states
- Responsive design
- Dark mode

### 6. Performance
- Debounced search
- Pagination
- Lazy loading images

---

## 🔗 Keyingi Dars

[16-Kun: Loyiha - Custom Composables Library →](./16-project-composables.md)
