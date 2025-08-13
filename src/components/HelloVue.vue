<template>
  <div class="hello-vue">
    <h1>{{ title }}</h1>
    
    <!-- Отдельный счетчик кнопок -->
    <div class="counter-section">
      <p>Счетчик кнопок: {{ buttonCount }}</p>
      <button @click="incrementButton">Увеличить</button>
      <button @click="decrementButton">Уменьшить</button>
    </div>
    
    <div class="user-info">
      <h3>Информация о пользователе:</h3>
      <input v-model="userName" placeholder="Введите имя" />
      <p v-if="userName">Привет, {{ userName }}!</p>
      <!-- Watcher для userName -->
      <p v-if="userNameHistory.length > 0" class="history">
        История имен: {{ userNameHistory.join(', ') }}
      </p>
    </div>

    <div class="todo-section">
      <h3>Список дел:</h3>
      
      <!-- Статистика и фильтры -->
      <div class="todo-stats">
        <div>Всего заданий: {{ totalTodos }}</div>
        <div>Завершено: {{ completedTodos }}</div>
        <div>Активных: {{ activeTodos }}</div>
      </div>
      
      <!-- Фильтры -->
      <div class="filters">
        <button 
          @click="currentFilter = 'all'"
          :class="{ active: currentFilter === 'all' }"
        >
          Все
        </button>
        <button 
          @click="currentFilter = 'active'"
          :class="{ active: currentFilter === 'active' }"
        >
          Активные
        </button>
        <button 
          @click="currentFilter = 'completed'"
          :class="{ active: currentFilter === 'completed' }"
        >
          Завершенные
        </button>
      </div>
      
      <!-- Добавление новой задачи -->
      <div class="add-todo">
        <input 
          v-model="newTodo" 
          @keyup.enter="addTodo"
          placeholder="Добавить задачу"
        />
        <button @click="addTodo">Добавить</button>
      </div>
      
      <!-- Список задач с фильтрацией -->
      <ul>
        <li 
          v-for="todo in filteredTodos" 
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
      
      <!-- Сообщение если нет задач -->
      <p v-if="filteredTodos.length === 0" class="no-todos">
        {{ getEmptyMessage() }}
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'

// Типы
interface Todo {
  id: number
  text: string
  completed: boolean
}

type FilterType = 'all' | 'active' | 'completed'

// Реактивные переменные
const title = ref('Мой первый Vue компонент')
const buttonCount = ref(0) // Переименовал для ясности
const userName = ref('')
const userNameHistory = ref<string[]>([])
const newTodo = ref('')
const todos = ref<Todo[]>([])
const currentFilter = ref<FilterType>('all')

// Методы для счетчика кнопок
const incrementButton = () => {
  buttonCount.value++
}

const decrementButton = () => {
  buttonCount.value--
}

// Методы для todo
const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value,
      completed: false
    })
    newTodo.value = ''
  }
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

const getEmptyMessage = () => {
  switch (currentFilter.value) {
    case 'all':
      return 'Нет задач. Добавьте первую!'
    case 'active':
      return 'Нет активных задач!'
    case 'completed':
      return 'Нет завершенных задач!'
    default:
      return 'Нет задач'
  }
}

// Вычисляемые свойства
const totalTodos = computed(() => todos.value.length)

const completedTodos = computed(() => {
  return todos.value.filter(todo => todo.completed).length
})

const activeTodos = computed(() => {
  return todos.value.filter(todo => !todo.completed).length
})

const filteredTodos = computed(() => {
  switch (currentFilter.value) {
    case 'active':
      return todos.value.filter(todo => !todo.completed)
    case 'completed':
      return todos.value.filter(todo => todo.completed)
    case 'all':
    default:
      return todos.value
  }
})

// Watcher для отслеживания изменений userName
watch(userName, (newValue, oldValue) => {
  if (oldValue && oldValue !== newValue) {
    if (!userNameHistory.value.includes(oldValue)) {
      userNameHistory.value.push(oldValue)
    }
  }
}, { flush: 'post' })
</script>

<style scoped>
.hello-vue {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.counter-section {
  margin: 20px 0;
  padding: 15px;
  border: 1px solid #eee;
  border-radius: 8px;
  background-color: #f0f8ff;
}

button {
  margin: 5px;
  padding: 8px 16px;
  border: none;
  background-color: #4CAF50;
  color: white;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

button:hover {
  background-color: #45a049;
}

button.active {
  background-color: #2196F3;
}

button.active:hover {
  background-color: #1976D2;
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

.todo-stats {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin: 10px 0;
  font-weight: bold;
}

.filters {
  display: flex;
  justify-content: center;
  gap: 5px;
  margin: 15px 0;
}

.add-todo {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 15px 0;
}

.history {
  font-size: 12px;
  color: #666;
  font-style: italic;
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
  transition: all 0.3s;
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

.no-todos {
  text-align: center;
  color: #999;
  font-style: italic;
  margin: 20px 0;
}
</style>