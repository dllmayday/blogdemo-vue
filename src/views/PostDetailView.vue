<script setup lang="ts">
import { useRoute } from 'vue-router'
import { computed } from 'vue'

const route = useRoute()

const post = computed(() => {
  // 这里可以根据实际需求从后端或全局状态获取数据
  // 这里只做静态演示
  const posts = [
    {
      id: 1,
      title: '我的第一篇博客',
      content: '这是我在这个博客上发布的第一篇文章，主要介绍这个博客的创建过程和技术栈。',
      date: '2023-10-15',
      author: '作者'
    },
    {
      id: 2,
      title: 'Vue 3 新特性',
      content: 'Vue 3 带来了许多令人兴奋的新特性，如组合式API、性能提升等。',
      date: '2023-10-16',
      author: '作者'
    }
  ]
  return posts.find(p => p.id === Number(route.params.id))
})
</script>

<template>
  <div v-if="post">
    <h1>{{ post.title }}</h1>
    <div>{{ post.date }} - {{ post.author }}</div>
    <div style="margin-top: 2rem;">{{ post.content }}</div>
  </div>
  <div v-else>
    <p>未找到该文章</p>
  </div>
</template>
