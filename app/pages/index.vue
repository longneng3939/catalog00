
<template>
  <main class="page">
    <header>
      <h1>Beverage Inventory</h1>
      <p>Listing all rows from your `beverage` table.</p>
      <button type="button" @click="handleRefresh">Refresh</button>
    </header>

    <section v-if="pending">Loading beverages…</section>

    <section v-else-if="error" class="error">
      <p>Failed to load beverages:</p>
      <pre>{{ error.message }}</pre>
    </section>

    <section v-else>
      <p v-if="!beveragesList.length">No beverages found. Add rows in Supabase.</p>
      <ul v-else class="list">
        <li v-for="bev in beveragesList" :key="bev.id">
          <strong>{{ bev.name ?? '(no name)' }}</strong>
          <span v-if="bev.description">— {{ bev.description }}</span>
          <small v-if="bev.created_at">
            (created {{ new Date(bev.created_at).toLocaleString() }})
          </small>
        </li>
      </ul>
    </section>
  </main>
</template>

<script setup lang="ts">
type Beverage = {
  id: number | string
  name?: string | null
  description?: string | null
  created_at?: string | null
}

const client = useSupabaseClient()

const {
  data: beverages,
  pending,
  error,
  refresh
} = await useAsyncData<Beverage[]>('beverages', async () => {
  const { data, error } = await client
    .from('beverage')
    .select('*')
    .order('created_at', { ascending: false })

  if (error) {
    throw error
  }

  return data ?? []
})

const beveragesList = computed(() => beverages.value ?? [])

const handleRefresh = () => {
  refresh()
}
</script>

<style scoped>
.page {
  max-width: 720px;
  margin: 0 auto;
  padding: 2rem;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

header {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

button {
  width: fit-content;
  padding: 0.4rem 0.9rem;
  border: 1px solid #0070f3;
  border-radius: 0.4rem;
  background: #eef4ff;
  cursor: pointer;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0;
  list-style: none;
}

.error {
  color: #b60000;
}
</style>

