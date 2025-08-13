<template>
  <div class="hello-vue">
    <h1>{{ title }}</h1>
    <p>Счетчик: {{ count }}</p>
    <button @click="increment">Увеличить</button>
    <button @click="decrement">Уменьшить</button>
    
    <div class="user-info">
      <h3>Информация о пользователе:</h3>
      <input v-model="userName" placeholder="Введите имя" />
      <p v-if="userName">Привет, {{ userName }}!</p>
    </div>

    <div class="todo-section">
      <h3>Список дел:</h3>
      <div style="display: 
      flex; justify-content: center; gap: 10px;">
      <input 
        v-model="newTodo" 
        @keyup.enter="addTodo"
        placeholder="Добавить задачу"
      />
      <button @click="addTodo">Добавить</button>
      <div>Bcего заданий {{ count }}</div>
      <div>  Завершено {{ completedTodos }}</div>
      </div>
      
      <ul>
        <li 
          v-for="todo in todos" 
          :key="todo.id"
          :class="{ completed: todo.completed }"
        >
          <input 
            type="checkbox" 
            v-model="todo.completed"
          />
          {{ todo.text }}
          <button @click="removeTodo(todo.id)">Удалить</button>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// Реактивные переменные
const title = ref('Мой первый Vue компонент')
const count = ref(0)
const userName = ref('')
const newTodo = ref('')
const todos = ref<Array<{id: number, text: string, completed: boolean}>>([])

// Методы
const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value,
      completed: false
    })
    newTodo.value = ''
    increment()
  }
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter(todo => todo.id !== id)
    decrement()
}

// Вычисляемое свойство
const completedTodos = computed(() => {
  return todos.value.filter(todo => todo.completed).length
})
</script>

<style scoped>
.hello-vue {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

button {
  margin: 5px;
  padding: 8px 16px;
  border: none;
  background-color: #4CAF50;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #45a049;
}

input {
  margin: 5px;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.user-info, .todo-section {
  margin: 20px 0;
  padding: 15px;
  border: 1px solid #eee;
  border-radius: 8px;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  padding: 8px;
  margin: 5px 0;
  background-color: #f9f9f9;
  border-radius: 4px;
}

li.completed {
  text-decoration: line-through;
  opacity: 0.6;
}

li input[type="checkbox"] {
  margin-right: 10px;
}

li button {
  margin-left: auto;
  background-color: #f44336;
  font-size: 12px;
  padding: 4px 8px;
}

li button:hover {
  background-color: #da190b;
}
</style>