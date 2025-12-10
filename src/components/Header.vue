<template>
  <header class="header">
    <h1>My List</h1>
    <RouterLink to="/">
      Todo ({{ pendingTodos.length }})
    </RouterLink>
    &nbsp;&nbsp;&nbsp;
    <RouterLink to="/completed">
      Completed ({{ completedTodos.length }})
    </RouterLink>
  </header>
</template>

<script>
import { useTodos } from '@/stores/todos'
import { mapState } from 'pinia'

export default {
  computed: {
    ...mapState(useTodos, [
      'pendingTodos',
      'completedTodos',
    ])
  }
}
</script>
