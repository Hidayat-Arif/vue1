<template>
  <div>
    <h1>Daftar Posts</h1>

    <div v-for="post in posts" :key="post.id">
      <router-link :to="`/posts/${post.id}`">
        <h3>{{ post.title }}</h3>
      </router-link>
      <hr>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const posts = ref([])

const fetchPosts = async () => {
  const response = await axios.get(
    'https://jsonplaceholder.typicode.com/posts'
  )
  posts.value = response.data
}

onMounted(fetchPosts)
</script>
