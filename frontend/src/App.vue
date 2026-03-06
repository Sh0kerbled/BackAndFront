<script>
import axios from "axios";

export default {
  data() {
    return {
      todos: [],
      isComplete: false,
    };
  },
  created() {
    axios
      .get("http://localhost:8000/api/todos/")
      .then((response) => {
        this.todos = response.data;
        this.isComplete = this.todos.some((todo) => todo.completed);
      })
      .catch((error) => {
        console.error(error);
      });
  },
};
</script>

<template>
  <div>
    <ul>
      <li v-for="t in todos" :key="t.id">
        {{ t.title }}
      </li>
      <li v-for="c in isComplete" :key="c.id">
        {{ c.completed }}
      </li>
    </ul>
  </div>
  asfd
</template>

<style scoped></style>
