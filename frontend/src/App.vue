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

// Получаем токен
axios
  .post("http://localhost:8000/api/token/", {
    username: "dauren",
    password: "daurenchik306",
  })
  .then((response) => {
    const token = response.data.access;
    // Теперь можно отправлять запросы с этим токеном
    axios
      .get("http://localhost:8000/api/todos/", {
        headers: {
          Authorization: `Bearer ${token}`, // Передаём токен в заголовке
        },
      })
      .then((response) => {
        // обработка ответа
      });
  });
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
