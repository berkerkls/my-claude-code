---
name: vue-frontend-patterns
description: Frontend development patterns for Vue 3, Nuxt 3, state management with Pinia, performance optimization, and UI best practices using Composition API. Use this skill whenever the user is building Vue/Nuxt applications, managing state with Pinia or composables, implementing data fetching with useFetch/useAsyncData, optimizing Vue performance, working with forms and validation, or building accessible responsive UI patterns in the Vue ecosystem.
origin: ECC
---

# Frontend Development Patterns (Vue / Nuxt)

Modern frontend patterns for Vue 3, Nuxt 3, and performant user interfaces.

## When to Activate

- Building Vue 3 components (composition, props, emits, slots, rendering)
- Managing state (ref, reactive, Pinia, provide/inject, composables)
- Implementing data fetching (useFetch, useAsyncData, $fetch, VueQuery)
- Optimizing performance (computed caching, v-once, v-memo, shallowRef, lazy components)
- Working with forms (vee-validate, validation, v-model, Zod schemas)
- Handling client-side routing and navigation (vue-router, Nuxt routing, middleware)
- Building accessible, responsive UI patterns

## Component Patterns

### Composition Over Inheritance

In Vue, component composition is achieved through **slots** (the equivalent of React's `children`) and **named slots** for multi-slot layouts.

```vue
<!-- ✅ GOOD: Component composition with slots -->

<!-- Card.vue -->
<script setup lang="ts">
withDefaults(defineProps<{
  variant?: 'default' | 'outlined'
}>(), {
  variant: 'default'
})
</script>

<template>
  <div :class="['card', `card-${variant}`]">
    <slot />
  </div>
</template>

<!-- CardHeader.vue -->
<template>
  <div class="card-header">
    <slot />
  </div>
</template>

<!-- CardBody.vue -->
<template>
  <div class="card-body">
    <slot />
  </div>
</template>

<!-- Usage -->
<Card>
  <CardHeader>Title</CardHeader>
  <CardBody>Content</CardBody>
</Card>
```

**Alternative: Named slots for tightly coupled layouts**

When header/body are always used together, named slots keep it as a single component:

```vue
<!-- Card.vue with named slots -->
<script setup lang="ts">
withDefaults(defineProps<{
  variant?: 'default' | 'outlined'
}>(), {
  variant: 'default'
})
</script>

<template>
  <div :class="['card', `card-${variant}`]">
    <div v-if="$slots.header" class="card-header">
      <slot name="header" />
    </div>
    <div class="card-body">
      <slot />
    </div>
  </div>
</template>

<!-- Usage -->
<Card>
  <template #header>Title</template>
  Content goes here
</Card>
```

### Compound Components

In React, compound components share state via Context. In Vue, the equivalent pattern uses **`provide` / `inject`** to share state between a parent and its nested children.

```vue
<!-- Tabs.vue -->
<script setup lang="ts">
import { ref, provide } from 'vue'
import type { InjectionKey, Ref } from 'vue'

export interface TabsContext {
  activeTab: Ref<string>
  setActiveTab: (tab: string) => void
}

export const TabsKey: InjectionKey<TabsContext> = Symbol('TabsContext')

const props = withDefaults(defineProps<{
  defaultTab: string
}>(), {
  defaultTab: ''
})

const activeTab = ref(props.defaultTab)

provide(TabsKey, {
  activeTab,
  setActiveTab: (tab: string) => {
    activeTab.value = tab
  }
})
</script>

<template>
  <div class="tabs">
    <slot />
  </div>
</template>
```

```vue
<!-- TabList.vue -->
<template>
  <div class="tab-list" role="tablist">
    <slot />
  </div>
</template>
```

```vue
<!-- Tab.vue -->
<script setup lang="ts">
import { inject } from 'vue'
import { TabsKey } from './Tabs.vue'

const props = defineProps<{
  id: string
}>()

const context = inject(TabsKey)
if (!context) {
  throw new Error('Tab must be used within Tabs')
}

const { activeTab, setActiveTab } = context
</script>

<template>
  <button
    role="tab"
    :class="{ active: activeTab === id }"
    :aria-selected="activeTab === id"
    @click="setActiveTab(id)"
  >
    <slot />
  </button>
</template>
```

```vue
<!-- Usage -->
<Tabs default-tab="overview">
  <TabList>
    <Tab id="overview">Overview</Tab>
    <Tab id="details">Details</Tab>
  </TabList>
</Tabs>
```

> **Key Vue differences:**
> - `provide` / `inject` replaces React's `createContext` / `useContext`
> - `InjectionKey<T>` with `Symbol()` gives full type safety
> - Props use kebab-case in templates (`default-tab`) but camelCase in script
> - `@click` replaces `onClick`, `:class` replaces `className`

### Renderless Components (Scoped Slots)

React's render props pattern maps to Vue's **scoped slots** — a slot that passes data back up to the parent template. The component handles logic, the parent decides how to render.

```vue
<!-- DataLoader.vue — renderless component -->
<script setup lang="ts" generic="T">
import { ref, watch, onMounted } from 'vue'

const props = defineProps<{
  url: string
}>()

const data = ref<T | null>(null) as Ref<T | null>
const loading = ref(true)
const error = ref<Error | null>(null)

async function fetchData() {
  loading.value = true
  error.value = null
  try {
    const res = await fetch(props.url)
    data.value = await res.json()
  } catch (e) {
    error.value = e instanceof Error ? e : new Error(String(e))
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
watch(() => props.url, fetchData)
</script>

<template>
  <slot
    :data="data"
    :loading="loading"
    :error="error"
  />
</template>
```

```vue
<!-- Usage with scoped slot -->
<DataLoader<Market[]> url="/api/markets" v-slot="{ data: markets, loading, error }">
  <Spinner v-if="loading" />
  <Error v-else-if="error" :error="error" />
  <MarketList v-else :markets="markets!" />
</DataLoader>
```

**Alternative: Composable approach (preferred in Vue 3)**

In most cases, a composable is more idiomatic than a renderless component:

```typescript
// composables/useDataLoader.ts
import { ref, watch, onMounted, type Ref } from 'vue'

export function useDataLoader<T>(url: Ref<string> | string) {
  const data = ref<T | null>(null) as Ref<T | null>
  const loading = ref(true)
  const error = ref<Error | null>(null)

  async function fetchData() {
    loading.value = true
    error.value = null
    try {
      const res = await fetch(typeof url === 'string' ? url : url.value)
      data.value = await res.json()
    } catch (e) {
      error.value = e instanceof Error ? e : new Error(String(e))
    } finally {
      loading.value = false
    }
  }

  onMounted(fetchData)
  if (typeof url !== 'string') {
    watch(url, fetchData)
  }

  return { data, loading, error }
}

// Usage in a component
const { data: markets, loading, error } = useDataLoader<Market[]>('/api/markets')
```

> **Key Vue differences:**
> - React render props → Vue **scoped slots** (`v-slot="{ data, loading, error }"`)
> - Vue 3.3+ supports `generic="T"` in `<script setup>` for typed generics
> - `v-if` / `v-else-if` / `v-else` replaces ternary chains in JSX
> - In Vue 3, **composables** are generally preferred over renderless components for reusable logic — they're simpler, more flexible, and easier to type

## Composable Patterns

Vue 3 composables are the equivalent of React custom hooks — reusable functions that encapsulate reactive state and logic. Convention: always prefix with `use`.

### State Management Composable

```typescript
// composables/useToggle.ts
import { ref } from 'vue'

export function useToggle(initialValue = false) {
  const value = ref(initialValue)

  function toggle() {
    value.value = !value.value
  }

  return { value, toggle }
}

// Usage
const { value: isOpen, toggle: toggleOpen } = useToggle()
```

> **Key Vue differences:**
> - No `useCallback` needed — Vue functions don't cause re-renders, so there's no stale closure or referential equality concern
> - React returns arrays `[value, setter]` by convention; Vue composables return **objects** `{ value, toggle }` — this allows named destructuring and is more extensible
> - `ref()` wraps the value in a reactive container; access via `.value` in script, automatic unwrapping in templates

### Async Data Fetching Composable

```typescript
// composables/useQuery.ts
import { ref, watch, toValue, type Ref, type MaybeRefOrGetter } from 'vue'

interface UseQueryOptions<T> {
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
  enabled?: MaybeRefOrGetter<boolean>
}

export function useQuery<T>(
  key: MaybeRefOrGetter<string>,
  fetcher: () => Promise<T>,
  options?: UseQueryOptions<T>
) {
  const data = ref<T | null>(null) as Ref<T | null>
  const error = ref<Error | null>(null)
  const loading = ref(false)

  async function refetch() {
    loading.value = true
    error.value = null

    try {
      const result = await fetcher()
      data.value = result
      options?.onSuccess?.(result)
    } catch (err) {
      const e = err instanceof Error ? err : new Error(String(err))
      error.value = e
      options?.onError?.(e)
    } finally {
      loading.value = false
    }
  }

  // Watch key and enabled — re-fetches automatically on change
  watch(
    () => [toValue(key), toValue(options?.enabled ?? true)] as const,
    ([_key, enabled]) => {
      if (enabled !== false) {
        refetch()
      }
    },
    { immediate: true }
  )

  return { data, error, loading, refetch }
}

// Usage
const { data: markets, loading, error, refetch } = useQuery(
  'markets',
  () => $fetch<Market[]>('/api/markets'),
  {
    onSuccess: (data) => console.log('Fetched', data.length, 'markets'),
    onError: (err) => console.error('Failed:', err),
  }
)
```

**In Nuxt, prefer built-in `useAsyncData` / `useFetch` for SSR-aware fetching:**

```vue
<script setup lang="ts">
// Nuxt built-in — handles SSR, deduplication, caching, and hydration
const { data: markets, pending, error, refresh } = await useFetch<Market[]>(
  '/api/markets',
  {
    onResponse({ response }) {
      console.log('Fetched', response._data.length, 'markets')
    },
    onResponseError({ error }) {
      console.error('Failed:', error)
    }
  }
)
</script>
```

> **Key Vue differences:**
> - No `useCallback` or dependency arrays — `watch` with `immediate: true` replaces `useEffect` + deps
> - `MaybeRefOrGetter<T>` + `toValue()` lets the composable accept both static strings and reactive refs/getters
> - No stale closure issues — `fetcher` and `options` are always current because Vue doesn't re-run the entire function on state changes
> - In Nuxt, **always prefer `useFetch` / `useAsyncData`** over custom fetch composables — they handle SSR payload transfer, request deduplication, and client-side caching out of the box
> - `$fetch` (from ofetch/ohmyfetch) is the Nuxt-native fetch utility — typed, auto-parsed, and works on both server and client

### Debounce Composable

```typescript
// composables/useDebounce.ts
import { ref, watch, onUnmounted, toValue, type MaybeRefOrGetter, type Ref } from 'vue'

export function useDebounce<T>(source: MaybeRefOrGetter<T>, delay: number): Ref<T> {
  const debouncedValue = ref(toValue(source)) as Ref<T>
  let timer: ReturnType<typeof setTimeout> | null = null

  watch(
    () => toValue(source),
    (newVal) => {
      if (timer) clearTimeout(timer)
      timer = setTimeout(() => {
        debouncedValue.value = newVal
      }, delay)
    }
  )

  onUnmounted(() => {
    if (timer) clearTimeout(timer)
  })

  return debouncedValue
}

// Usage
const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)

watch(debouncedQuery, (query) => {
  if (query) {
    performSearch(query)
  }
})
```

**Alternative: VueUse's `refDebounced` (recommended in practice)**

```typescript
import { refDebounced } from '@vueuse/core'

const searchQuery = ref('')
const debouncedQuery = refDebounced(searchQuery, 500)
```

> **Key Vue differences:**
> - `watch` replaces `useEffect` — no cleanup function return needed, use `onUnmounted` for timer cleanup instead
> - `MaybeRefOrGetter<T>` lets the composable accept a `ref`, a getter, or a raw value
> - Vue's `watch` only fires on change (not on mount by default), so the debounce logic is cleaner — no initial fire to worry about
> - In real projects, **VueUse** (`@vueuse/core`) provides `refDebounced`, `useDebounceFn`, and many other utilities — no need to hand-roll these

## State Management Patterns

### Pinia Store (replaces Context + Reducer)

React's Context + `useReducer` pattern is used for shared state with structured updates. In Vue, **Pinia** is the standard solution — it's the official state management library, built into Nuxt 3, and replaces Vuex entirely.

```typescript
// stores/useMarketStore.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

interface Market {
  id: string
  name: string
  price: number
}

export const useMarketStore = defineStore('market', () => {
  // State
  const markets = ref<Market[]>([])
  const selectedMarket = ref<Market | null>(null)
  const loading = ref(false)

  // Getters (equivalent to derived/computed state)
  const marketCount = computed(() => markets.value.length)
  const hasSelection = computed(() => selectedMarket.value !== null)

  // Actions (replace reducer's dispatch + action types)
  function setMarkets(payload: Market[]) {
    markets.value = payload
  }

  function selectMarket(market: Market) {
    selectedMarket.value = market
  }

  function setLoading(value: boolean) {
    loading.value = value
  }

  async function fetchMarkets() {
    setLoading(true)
    try {
      const data = await $fetch<Market[]>('/api/markets')
      setMarkets(data)
    } finally {
      setLoading(false)
    }
  }

  return {
    // State
    markets,
    selectedMarket,
    loading,
    // Getters
    marketCount,
    hasSelection,
    // Actions
    setMarkets,
    selectMarket,
    setLoading,
    fetchMarkets
  }
})
```

```vue
<!-- Usage in any component — no Provider wrapper needed -->
<script setup lang="ts">
import { useMarketStore } from '~/stores/useMarketStore'
import { storeToRefs } from 'pinia'

const marketStore = useMarketStore()

// storeToRefs preserves reactivity when destructuring state/getters
const { markets, selectedMarket, loading } = storeToRefs(marketStore)

// Actions can be destructured directly (they're plain functions)
const { selectMarket, fetchMarkets } = marketStore

onMounted(() => fetchMarkets())
</script>

<template>
  <Spinner v-if="loading" />
  <ul v-else>
    <li
      v-for="market in markets"
      :key="market.id"
      :class="{ active: selectedMarket?.id === market.id }"
      @click="selectMarket(market)"
    >
      {{ market.name }}
    </li>
  </ul>
</template>
```

**Alternative: Composable with `provide` / `inject` (for lightweight scoped state)**

When you need scoped state without a global store, use the same provide/inject pattern from the Compound Components section:

```typescript
// composables/useMarkets.ts
import { ref, provide, inject, type InjectionKey, type Ref } from 'vue'

interface MarketState {
  markets: Ref<Market[]>
  selectedMarket: Ref<Market | null>
  loading: Ref<boolean>
  selectMarket: (market: Market) => void
}

const MarketKey: InjectionKey<MarketState> = Symbol('MarketContext')

export function provideMarkets() {
  const markets = ref<Market[]>([])
  const selectedMarket = ref<Market | null>(null)
  const loading = ref(false)

  function selectMarket(market: Market) {
    selectedMarket.value = market
  }

  const state: MarketState = { markets, selectedMarket, loading, selectMarket }
  provide(MarketKey, state)
  return state
}

export function useMarkets() {
  const context = inject(MarketKey)
  if (!context) throw new Error('useMarkets must be used within a MarketProvider')
  return context
}
```

> **Key Vue differences:**
> - No reducer boilerplate — Pinia actions mutate state directly (no immutability requirement, no action types, no switch statements). Vue's reactivity system tracks changes automatically
> - No Provider wrapper component needed — Pinia stores are global singletons, usable from any component by calling `useMarketStore()`
> - `storeToRefs()` is essential when destructuring state/getters from a store — without it, destructured refs lose reactivity
> - Actions can be `async` natively — no middleware like redux-thunk needed
> - Use **Pinia** for global/shared state, **provide/inject** for scoped component-tree state, and **composables with `ref`** for local reusable logic

## Performance Optimization

### Computed & Reactivity Optimization

Vue's reactivity system automatically tracks dependencies, so many of React's memoization patterns are either unnecessary or handled differently.

```vue
<script setup lang="ts">
import { ref, computed, shallowRef } from 'vue'

// ✅ computed — replaces useMemo
// Cached automatically, only recalculates when `markets` changes
const sortedMarkets = computed(() => {
  return [...markets.value].sort((a, b) => b.volume - a.volume)
})

// ✅ Plain function — no useCallback needed
// Vue doesn't re-run <script setup>, so functions are stable by default
function handleSearch(query: string) {
  searchQuery.value = query
}

// ✅ shallowRef — for large objects/arrays where you only track replacement, not deep changes
const largeDataset = shallowRef<Market[]>([])
// Only triggers reactivity when the ref itself is reassigned, not on deep mutations
largeDataset.value = newData // ✅ triggers
largeDataset.value.push(item) // ❌ won't trigger — use triggerRef(largeDataset) if needed
</script>
```

```vue
<!-- ✅ v-once — render once, never update (static content) -->
<template>
  <h1 v-once>{{ appTitle }}</h1>

  <!-- ✅ v-memo — skip re-render unless specific deps change (like React.memo) -->
  <div v-for="market in markets" :key="market.id" v-memo="[market.id, market.price]">
    <h3>{{ market.name }}</h3>
    <p>{{ market.description }}</p>
  </div>
</template>
```

**When to use each optimization:**

| React | Vue | When to use |
|-------|-----|-------------|
| `useMemo` | `computed` | Derived/expensive calculations from reactive state |
| `useCallback` | *(not needed)* | Vue functions are stable — no re-render closure problem |
| `React.memo` | `v-memo` | Skip child re-render unless specific deps change |
| — | `v-once` | Truly static content that never updates |
| — | `shallowRef` | Large objects where deep reactivity is too expensive |
| — | `markRaw` | Objects that should never be reactive (3rd party instances, class instances) |

```typescript
import { markRaw } from 'vue'

// ✅ markRaw — exclude from reactivity entirely
// Useful for chart instances, maps, WebSocket connections, etc.
const chartInstance = markRaw(new Chart(canvas, config))
```

> **Key Vue differences:**
> - `computed` is the workhorse — it replaces `useMemo` and is auto-cached with dependency tracking. No dependency array needed.
> - `useCallback` has no equivalent because Vue doesn't need it — `<script setup>` runs once, functions are defined once, no stale closure problem
> - `v-memo` on a `v-for` is extremely powerful — it skips re-rendering list items whose tracked deps haven't changed, similar to wrapping each item in `React.memo`
> - `shallowRef` and `markRaw` give fine-grained control over what Vue's reactivity tracks — useful for performance-critical scenarios with large data or third-party objects

### Code Splitting & Lazy Loading

**Vue 3 — `defineAsyncComponent` + `Suspense`**

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

// ✅ Lazy load heavy components
const HeavyChart = defineAsyncComponent(() => import('./HeavyChart.vue'))
const ThreeJsBackground = defineAsyncComponent(() => import('./ThreeJsBackground.vue'))

// ✅ With loading/error states and timeout
const HeavyChartWithOptions = defineAsyncComponent({
  loader: () => import('./HeavyChart.vue'),
  loadingComponent: ChartSkeleton,
  errorComponent: ChartError,
  delay: 200,       // ms before showing loadingComponent (avoids flash)
  timeout: 10000    // ms before switching to errorComponent
})
</script>

<template>
  <div>
    <!-- Option 1: Suspense (like React) -->
    <Suspense>
      <HeavyChart :data="data" />
      <template #fallback>
        <ChartSkeleton />
      </template>
    </Suspense>

    <!-- Option 2: Built-in loading/error handling (no Suspense needed) -->
    <HeavyChartWithOptions :data="data" />

    <Suspense>
      <ThreeJsBackground />
    </Suspense>
  </div>
</template>
```

**Nuxt 3 — automatic lazy loading with `Lazy` prefix**

```vue
<template>
  <!-- Nuxt auto-generates lazy variants for all components -->
  <!-- Just prefix with "Lazy" — no import needed with auto-imports -->
  <div>
    <LazyHeavyChart :data="data" />
    <LazyThreeJsBackground />
  </div>
</template>
```

```typescript
// nuxt.config.ts — route-level code splitting is automatic
// Each page in pages/ is already a separate chunk
// For manual control:
export default defineNuxtConfig({
  experimental: {
    treeshakeClientOnly: true  // tree-shake server-only code from client bundle
  }
})
```

> **Key Vue differences:**
> - `defineAsyncComponent` replaces `React.lazy` — but offers more built-in options: `loadingComponent`, `errorComponent`, `delay`, and `timeout` without needing an error boundary
> - Vue's `<Suspense>` works similarly to React's, using `<template #fallback>` instead of the `fallback` prop
> - In Nuxt 3, lazy loading is a **zero-config convention** — prefix any component with `Lazy` (e.g., `<LazyHeavyChart />`) and Nuxt handles the async import automatically
> - Nuxt page routes are code-split by default — each `pages/*.vue` file is its own chunk with no extra configuration

### Virtualization for Long Lists

TanStack Virtual has a first-class Vue adapter — the API is nearly identical to the React version.

```vue
<!-- VirtualMarketList.vue -->
<script setup lang="ts">
import { ref } from 'vue'
import { useVirtualizer } from '@tanstack/vue-virtual'

const props = defineProps<{
  markets: Market[]
}>()

const parentRef = ref<HTMLDivElement | null>(null)

const virtualizer = useVirtualizer({
  count: props.markets.length,
  getScrollElement: () => parentRef.value,
  estimateSize: () => 100,  // Estimated row height
  overscan: 5               // Extra items to render
})
</script>

<template>
  <div ref="parentRef" style="height: 600px; overflow: auto;">
    <div
      :style="{
        height: `${virtualizer.getTotalSize()}px`,
        position: 'relative'
      }"
    >
      <div
        v-for="virtualRow in virtualizer.getVirtualItems()"
        :key="virtualRow.index"
        :style="{
          position: 'absolute',
          top: 0,
          left: 0,
          width: '100%',
          height: `${virtualRow.size}px`,
          transform: `translateY(${virtualRow.start}px)`
        }"
      >
        <MarketCard :market="markets[virtualRow.index]" />
      </div>
    </div>
  </div>
</template>
```

**Reactive count — watch for list changes:**

```typescript
// If the list is reactive and can change, use a getter for count
const virtualizer = useVirtualizer(
  computed(() => ({
    count: props.markets.length,
    getScrollElement: () => parentRef.value,
    estimateSize: () => 100,
    overscan: 5
  }))
)
```

> **Key Vue differences:**
> - Import from `@tanstack/vue-virtual` instead of `@tanstack/react-virtual`
> - Template ref (`ref="parentRef"`) replaces `useRef` — same concept, Vue just binds it via the template attribute
> - `v-for` replaces `.map()` for rendering virtual items
> - When the list length is reactive, wrap the options in `computed()` so the virtualizer reconfigures automatically on changes

## Form Handling Patterns

### Controlled Form with Validation

Vue's `v-model` provides native two-way binding — no manual `onChange` handlers needed.

```vue
<!-- CreateMarketForm.vue — manual validation -->
<script setup lang="ts">
import { reactive, ref } from 'vue'

interface FormData {
  name: string
  description: string
  endDate: string
}

interface FormErrors {
  name?: string
  description?: string
  endDate?: string
}

const formData = reactive<FormData>({
  name: '',
  description: '',
  endDate: ''
})

const errors = ref<FormErrors>({})

function validate(): boolean {
  const newErrors: FormErrors = {}

  if (!formData.name.trim()) {
    newErrors.name = 'Name is required'
  } else if (formData.name.length > 200) {
    newErrors.name = 'Name must be under 200 characters'
  }

  if (!formData.description.trim()) {
    newErrors.description = 'Description is required'
  }

  if (!formData.endDate) {
    newErrors.endDate = 'End date is required'
  }

  errors.value = newErrors
  return Object.keys(newErrors).length === 0
}

async function handleSubmit() {
  if (!validate()) return

  try {
    await createMarket(formData)
    // Success handling
  } catch (error) {
    // Error handling
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input
      v-model="formData.name"
      placeholder="Market name"
    />
    <span v-if="errors.name" class="error">{{ errors.name }}</span>

    <textarea
      v-model="formData.description"
      placeholder="Description"
    />
    <span v-if="errors.description" class="error">{{ errors.description }}</span>

    <input
      v-model="formData.endDate"
      type="date"
    />
    <span v-if="errors.endDate" class="error">{{ errors.endDate }}</span>

    <button type="submit">Create Market</button>
  </form>
</template>
```

**Recommended: vee-validate + Zod for production forms**

```vue
<!-- CreateMarketForm.vue — vee-validate + Zod -->
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { z } from 'zod'

const schema = toTypedSchema(
  z.object({
    name: z
      .string()
      .min(1, 'Name is required')
      .max(200, 'Name must be under 200 characters'),
    description: z
      .string()
      .min(1, 'Description is required'),
    endDate: z
      .string()
      .min(1, 'End date is required')
  })
)

const { defineField, handleSubmit, errors } = useForm({
  validationSchema: schema
})

// defineField returns [model, attrs] for each field
const [name, nameAttrs] = defineField('name')
const [description, descriptionAttrs] = defineField('description')
const [endDate, endDateAttrs] = defineField('endDate')

const onSubmit = handleSubmit(async (values) => {
  // `values` is fully typed from the Zod schema
  try {
    await createMarket(values)
  } catch (error) {
    // Error handling
  }
})
</script>

<template>
  <form @submit.prevent="onSubmit">
    <input v-model="name" v-bind="nameAttrs" placeholder="Market name" />
    <span v-if="errors.name" class="error">{{ errors.name }}</span>

    <textarea v-model="description" v-bind="descriptionAttrs" placeholder="Description" />
    <span v-if="errors.description" class="error">{{ errors.description }}</span>

    <input v-model="endDate" v-bind="endDateAttrs" type="date" />
    <span v-if="errors.endDate" class="error">{{ errors.endDate }}</span>

    <button type="submit">Create Market</button>
  </form>
</template>
```

> **Key Vue differences:**
> - `v-model` replaces manual `value` + `onChange` — two-way binding is built into Vue, no spread operator or event handler boilerplate
> - `@submit.prevent` replaces `e.preventDefault()` — Vue event modifiers handle this declaratively
> - `reactive()` is used for the form object instead of `ref()` — it allows direct property access (`formData.name`) without `.value`
> - **vee-validate** is the Vue ecosystem's form library (like React Hook Form). Combined with `@vee-validate/zod`, it provides schema-based validation with full TypeScript inference
> - `defineField()` returns a reactive model + attributes pair — bind with `v-model` and `v-bind` for clean integration

## Error Handling Patterns

### `onErrorCaptured` + Error Component

Vue doesn't have class-based error boundaries. Instead, it uses the `onErrorCaptured` lifecycle hook to catch errors from descendant components.

```vue
<!-- ErrorBoundary.vue -->
<script setup lang="ts">
import { ref, onErrorCaptured } from 'vue'

const hasError = ref(false)
const error = ref<Error | null>(null)

onErrorCaptured((err: Error) => {
  hasError.value = true
  error.value = err
  console.error('Error boundary caught:', err)
  return false  // Returning false stops the error from propagating further
})

function reset() {
  hasError.value = false
  error.value = null
}
</script>

<template>
  <div v-if="hasError" class="error-fallback">
    <h2>Something went wrong</h2>
    <p>{{ error?.message }}</p>
    <button @click="reset">Try again</button>
  </div>
  <slot v-else />
</template>
```

```vue
<!-- Usage -->
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

**Nuxt — built-in `<NuxtErrorBoundary>` and error handling**

```vue
<!-- Nuxt provides a built-in error boundary component -->
<template>
  <NuxtErrorBoundary>
    <SomeComponent />

    <template #error="{ error, clearError }">
      <div class="error-fallback">
        <h2>Something went wrong</h2>
        <p>{{ error.message }}</p>
        <button @click="clearError">Try again</button>
      </div>
    </template>
  </NuxtErrorBoundary>
</template>
```

```vue
<!-- Global error page — error.vue at project root -->
<!-- error.vue -->
<script setup lang="ts">
import type { NuxtError } from '#app'

const props = defineProps<{
  error: NuxtError
}>()

function handleClear() {
  clearError({ redirect: '/' })
}
</script>

<template>
  <div class="error-page">
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <button @click="handleClear">Go Home</button>
  </div>
</template>
```

> **Key Vue differences:**
> - No class components needed — `onErrorCaptured` is a Composition API lifecycle hook that catches errors from all descendant components
> - Return `false` from `onErrorCaptured` to stop error propagation (similar to `componentDidCatch` preventing bubbling)
> - Reset is simpler — just toggle the reactive state, Vue re-renders the slot automatically
> - Nuxt provides **`<NuxtErrorBoundary>`** out of the box with a scoped `#error` slot exposing `{ error, clearError }` — no custom component needed
> - Nuxt's **`error.vue`** at project root acts as a global error page for fatal/unrecoverable errors (404s, server errors, etc.) with `clearError()` for navigation recovery

## Animation Patterns

### Built-in `<Transition>` & `<TransitionGroup>`

Vue has first-class animation primitives built into the framework — no third-party library needed for most use cases.

**✅ List animations with `<TransitionGroup>`**

```vue
<!-- AnimatedMarketList.vue -->
<script setup lang="ts">
defineProps<{
  markets: Market[]
}>()
</script>

<template>
  <TransitionGroup
    name="list"
    tag="div"
    appear
  >
    <div v-for="market in markets" :key="market.id" class="market-item">
      <MarketCard :market="market" />
    </div>
  </TransitionGroup>
</template>

<style scoped>
.list-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
.list-enter-active {
  transition: all 0.3s ease;
}
.list-leave-active {
  transition: all 0.3s ease;
}
.list-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
/* FLIP animation for reordering */
.list-move {
  transition: transform 0.3s ease;
}
</style>
```

**✅ Modal animations with `<Transition>`**

```vue
<!-- Modal.vue -->
<script setup lang="ts">
defineProps<{
  isOpen: boolean
}>()

const emit = defineEmits<{
  close: []
}>()
</script>

<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="modal-wrapper">
        <div class="modal-overlay" @click="emit('close')" />
        <div class="modal-content">
          <slot />
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  opacity: 0;
  transform: scale(0.9) translateY(20px);
}
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}
.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: all 0.3s ease;
}
</style>
```

```vue
<!-- Usage -->
<Modal :is-open="showModal" @close="showModal = false">
  <h2>Modal Title</h2>
  <p>Modal content here</p>
</Modal>
```

**Alternative: @vueuse/motion for Framer Motion-like API**

```vue
<script setup lang="ts">
import { useMotion } from '@vueuse/motion'

const target = ref<HTMLElement>()

useMotion(target, {
  initial: { opacity: 0, scale: 0.9, y: 20 },
  enter: { opacity: 1, scale: 1, y: 0 },
  leave: { opacity: 0, scale: 0.9, y: 20 }
})
</script>

<template>
  <div ref="target">Animated content</div>
</template>
```

> **Key Vue differences:**
> - Vue's `<Transition>` and `<TransitionGroup>` are built-in — no library install needed for enter/leave/list animations
> - CSS class-based approach (`name-enter-from`, `name-enter-active`, `name-leave-to`) replaces Framer Motion's prop-based `initial`/`animate`/`exit`
> - `<TransitionGroup>` includes **FLIP-based move animations** for free via the `.list-move` class — items smoothly reposition when the list reorders
> - `<Teleport to="body">` is Vue's built-in portal (like React's `createPortal`) — used here to render the modal at the document root
> - `appear` prop on `<TransitionGroup>` triggers enter animation on initial render
> - For a more declarative JS-driven API similar to Framer Motion, **`@vueuse/motion`** provides `useMotion` with `initial`/`enter`/`leave` objects

## Accessibility Patterns

### Keyboard Navigation

```vue
<!-- Dropdown.vue -->
<script setup lang="ts">
import { ref } from 'vue'

interface Option {
  id: string
  label: string
}

const props = defineProps<{
  options: Option[]
}>()

const emit = defineEmits<{
  select: [option: Option]
}>()

const isOpen = ref(false)
const activeIndex = ref(0)

function handleKeyDown(e: KeyboardEvent) {
  switch (e.key) {
    case 'ArrowDown':
      e.preventDefault()
      activeIndex.value = Math.min(activeIndex.value + 1, props.options.length - 1)
      break
    case 'ArrowUp':
      e.preventDefault()
      activeIndex.value = Math.max(activeIndex.value - 1, 0)
      break
    case 'Enter':
      e.preventDefault()
      emit('select', props.options[activeIndex.value])
      isOpen.value = false
      break
    case 'Escape':
      isOpen.value = false
      break
  }
}
</script>

<template>
  <div
    role="combobox"
    :aria-expanded="isOpen"
    aria-haspopup="listbox"
    @keydown="handleKeyDown"
  >
    <button @click="isOpen = !isOpen">
      {{ options[activeIndex]?.label ?? 'Select...' }}
    </button>

    <ul v-if="isOpen" role="listbox">
      <li
        v-for="(option, index) in options"
        :key="option.id"
        role="option"
        :aria-selected="index === activeIndex"
        :class="{ active: index === activeIndex }"
        @click="emit('select', option); isOpen = false"
        @mouseenter="activeIndex = index"
      >
        {{ option.label }}
      </li>
    </ul>
  </div>
</template>
```

**Extracting as a reusable composable:**

```typescript
// composables/useKeyboardNavigation.ts
import { ref, type Ref } from 'vue'

export function useKeyboardNavigation(listLength: Ref<number> | (() => number)) {
  const activeIndex = ref(0)

  function getLength() {
    return typeof listLength === 'function' ? listLength() : listLength.value
  }

  function handleKeyDown(e: KeyboardEvent) {
    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault()
        activeIndex.value = Math.min(activeIndex.value + 1, getLength() - 1)
        break
      case 'ArrowUp':
        e.preventDefault()
        activeIndex.value = Math.max(activeIndex.value - 1, 0)
        break
    }
  }

  function reset() {
    activeIndex.value = 0
  }

  return { activeIndex, handleKeyDown, reset }
}

// Usage
const { activeIndex, handleKeyDown } = useKeyboardNavigation(
  () => props.options.length
)
```

> **Key Vue differences:**
> - `@keydown` replaces `onKeyDown` — Vue uses lowercase event names with `@` shorthand
> - `defineEmits` with typed events replaces callback props — Vue convention is to `emit` events rather than call prop functions (`emit('select', option)` vs `onSelect(option)`)
> - `:aria-expanded="isOpen"` automatically converts boolean to string attribute — no manual conversion needed
> - The composable pattern (`useKeyboardNavigation`) is the same concept as a custom React hook — extract reusable logic with reactive state

### Focus Management

```vue
<!-- FocusModal.vue -->
<script setup lang="ts">
import { ref, watch, nextTick } from 'vue'

const props = defineProps<{
  isOpen: boolean
}>()

const emit = defineEmits<{
  close: []
}>()

const modalRef = ref<HTMLDivElement | null>(null)
let previousFocus: HTMLElement | null = null

watch(() => props.isOpen, async (open) => {
  if (open) {
    // Save currently focused element
    previousFocus = document.activeElement as HTMLElement
    // Wait for DOM update, then focus modal
    await nextTick()
    modalRef.value?.focus()
  } else {
    // Restore focus when closing
    previousFocus?.focus()
    previousFocus = null
  }
})
</script>

<template>
  <Teleport to="body">
    <div
      v-if="isOpen"
      ref="modalRef"
      role="dialog"
      aria-modal="true"
      tabindex="-1"
      @keydown.escape="emit('close')"
    >
      <slot />
    </div>
  </Teleport>
</template>
```

**Extracted as a reusable composable:**

```typescript
// composables/useFocusTrap.ts
import { watch, nextTick, onUnmounted, type Ref } from 'vue'

export function useFocusTrap(
  targetRef: Ref<HTMLElement | null>,
  isActive: Ref<boolean> | (() => boolean)
) {
  let previousFocus: HTMLElement | null = null

  function trapFocus(e: KeyboardEvent) {
    const el = targetRef.value
    if (!el || e.key !== 'Tab') return

    const focusable = el.querySelectorAll<HTMLElement>(
      'a[href], button:not(:disabled), textarea, input, select, [tabindex]:not([tabindex="-1"])'
    )
    const first = focusable[0]
    const last = focusable[focusable.length - 1]

    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault()
      last?.focus()
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault()
      first?.focus()
    }
  }

  watch(
    typeof isActive === 'function' ? isActive : () => isActive.value,
    async (active) => {
      if (active) {
        previousFocus = document.activeElement as HTMLElement
        await nextTick()
        targetRef.value?.focus()
        document.addEventListener('keydown', trapFocus)
      } else {
        document.removeEventListener('keydown', trapFocus)
        previousFocus?.focus()
        previousFocus = null
      }
    }
  )

  onUnmounted(() => {
    document.removeEventListener('keydown', trapFocus)
    previousFocus?.focus()
  })
}

// Usage in a modal component
const modalRef = ref<HTMLDivElement | null>(null)
const props = defineProps<{ isOpen: boolean }>()

useFocusTrap(modalRef, () => props.isOpen)
```

> **Key Vue differences:**
> - `watch` + `nextTick()` replaces `useEffect` — `nextTick` ensures the DOM has updated before focusing (like waiting for React's commit phase)
> - `@keydown.escape` — Vue's key modifiers replace manual `e.key === 'Escape'` checks. Other modifiers: `.enter`, `.tab`, `.delete`, `.space`, `.up`, `.down`
> - `previousFocus` is a plain `let` variable, not a `ref` — it doesn't need reactivity since it's never rendered. Avoids unnecessary overhead (equivalent to `useRef` for non-rendered values)
> - The `useFocusTrap` composable adds full focus trapping (Tab/Shift+Tab cycling) — a production-ready pattern beyond the basic focus save/restore
