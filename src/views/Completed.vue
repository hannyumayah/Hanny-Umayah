<template>
  <h3>Completed ✅</h3>

  <div>
    <ul v-if="completedTodos.length">
      <li v-for="completedTodo in completedTodos" :key="completedTodo.id">
        {{ completedTodo.text }}

        <!-- Tombol Undo -->
        <button @click="undo(completedTodo)">Undo</button>

        <!-- Tombol Delete -->
        <button @click="destroyTodo(completedTodo.id)">Delete</button>
      </li>
    </ul>

    <p v-else>
      Belum ada tugas yang selesai 😊
    </p>
  </div>
</template>

<script>
import { useTodos } from '@/stores/todos';
import { mapState, mapActions } from 'pinia';

export default {
  computed: {
    ...mapState(useTodos, [
      'completedTodos',
    ])
  },
  methods: {
    ...mapActions(useTodos, [
      'updateTodo',
      'destroyTodo',
    ]),

    // ⬅ mengembalikan todo dari Completed → Pending
    undo(todo) {
      this.updateTodo({
        id: todo.id,
        text: todo.text,
        isCompleted: false,
      })
    },
  }
}
</script>
