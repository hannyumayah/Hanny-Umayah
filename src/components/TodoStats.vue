<template>
  <p class="stats">
    Total: {{ total }} •
    Completed: {{ completed }} •
    Pending: {{ pending }}
  </p>
</template>

<script setup>
import { computed } from 'vue'
import { useTodos } from '@/stores/todos'

const store = useTodos()

const total = computed(() => store.todos.length)
const completed = computed(() => store.completedTodos.length)
const pending = computed(() => store.pendingTodos.length)
</script>

<style scoped>
.stats {
  margin-top: 8px;
  margin-bottom: 16px;
  font-size: 14px;
  color: #555;
}
</style>
