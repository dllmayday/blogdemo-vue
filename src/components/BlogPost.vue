<script setup lang="ts">
defineProps<{
  post: {
    id: number
    title: string
    content: string
    date: string
    author: string
  }
}>()
</script>

<template>
  <router-link :to="{ name: 'post-detail', params: { id: post.id } }" class="post-link">
    <article class="post-card bg-white rounded-lg shadow-md overflow-hidden">
      <div class="p-6">
        <h2 class="text-2xl font-bold mb-2">{{ post.title }}</h2>
        <div class="text-sm text-gray-500 mb-4">
          <span>{{ post.date }}</span>
          <span class="mx-2">•</span>
          <span>{{ post.author }}</span>
        </div>
        <p class="text-gray-700">{{ post.content }}</p>
      </div>
    </article>
  </router-link>
</template>

<style scoped>
.post-link {
  text-decoration: none;
  color: inherit;
  display: block;
}
</style>
<style scoped>
.post-card {
  transition: transform 0.2s ease;
}

.post-card:hover {
  transform: translateY(-4px);
}
</style>