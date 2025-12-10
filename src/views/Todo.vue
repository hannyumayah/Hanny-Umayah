<template>
  <h3>To-Do</h3>

  <!-- ✅ FITUR BARU: Statistik Todo -->
  <TodoStats />

  <form @submit.prevent="storeTodo(todo)">
    <input v-model="todo.text" type="text" name="text" />
    <button :disabled="!todo.text" type="submit">Add</button>
  </form>

  <div>
    <ul>
      <li v-for="pendingTodo in pendingTodos" :key="pendingTodo.id">
        <!-- ✅ tombol untuk memindahkan dari Pending ke Completed -->
        <button @click="markCompleted(pendingTodo)">Done</button>
        <span>{{ pendingTodo.text }}</span>
      </li>
    </ul>
  </div>
</template>

<script>
import { useTodos } from '@/stores/todos'
import { mapActions, mapState } from 'pinia'
import TodoStats from '@/components/TodoStats.vue'   // ✅ IMPORT FITUR BARU

export default {
  components: {
    TodoStats,   // ✅ DAFTARKAN KOMPONEN
  },
  computed: {
    ...mapState(useTodos, [
      'pendingTodos',
    ])
  },
  data: () => ({
    todo: {
      text: null,
      isCompleted: false,
    }
  }),
  methods: {
    ...mapActions(useTodos, [
      'storeTodo',
      'updateTodo',
      'destroyTodo',
    ]),

    // 🔁 ubah todo dari pending → completed
    markCompleted(todo) {
      this.updateTodo({
        id: todo.id,
        text: todo.text,
        isCompleted: true,   // ⬅ kunci: bikin dia masuk completedTodos
      })
    }
  }
}
</script>
