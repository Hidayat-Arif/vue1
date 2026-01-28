<template>
  <div class="container">
    <router-link to="/" class="back">⬅ Kembali</router-link>

    <!-- POST CONTENT -->
    <div class="post-content">
      <h2>{{ post.title }}</h2>
      <p>{{ post.body }}</p>
    </div>

    <!-- COMMENTS -->
    <div class="comments">
      <h3>Komentar</h3>

      <p v-if="loadingComments">Loading komentar...</p>

      <div
        v-for="comment in comments"
        :key="comment.id"
        class="comment-item"
      >
        <h4>{{ comment.name }}</h4>
        <small>{{ comment.email }}</small>
        <p>{{ comment.body }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'

const route = useRoute()

const post = ref({})
const comments = ref([])
const loadingComments = ref(true)

const fetchPost = async () => {
  const response = await axios.get(
    `https://jsonplaceholder.typicode.com/posts/${route.params.id}`
  )
  post.value = response.data
}

const fetchComments = async () => {
  try {
    const response = await axios.get(
      `https://jsonplaceholder.typicode.com/posts/${route.params.id}/comments`
    )
    comments.value = response.data
  } finally {
    loadingComments.value = false
  }
}

onMounted(() => {
  fetchPost()
  fetchComments()
})

watch(
  () => route.params.id,
  () => {
    loadingComments.value = true
    fetchPost()
    fetchComments()
  }
)
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.back {
  display: inline-block;
  margin-bottom: 20px;
  text-decoration: none;
}

.post-content {
  margin-bottom: 40px;
}

.comments {
  margin-top: 40px;
}

.comment-item {
  margin-bottom: 24px;
}

.comment-item h4 {
  margin: 0;
}

.comment-item small {
  color: gray;
}
</style>
