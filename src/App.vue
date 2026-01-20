<template>
  <div class="app">
    <h1>Vue DevTools Standalone 範例</h1>

    <div class="card">
      <h2>計數器範例</h2>
      <p>當前計數：{{ count }}</p>
      <div class="buttons">
        <button @click="increment">增加</button>
        <button @click="decrement">減少</button>
        <button @click="reset">重置</button>
      </div>
    </div>

    <div class="card">
      <h2>待辦事項</h2>
      <div class="todo-input">
        <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          placeholder="輸入待辦事項..."
        >
        <button @click="addTodo">新增</button>
      </div>
      <ul class="todo-list">
        <li
          v-for="todo in todos"
          :key="todo.id"
          :class="{ completed: todo.completed }"
        >
          <input
            type="checkbox"
            v-model="todo.completed"
          >
          <span>{{ todo.text }}</span>
          <button @click="removeTodo(todo.id)">刪除</button>
        </li>
      </ul>
    </div>

    <div class="card">
      <h2>使用者資訊</h2>
      <div class="form">
        <input v-model="user.name" placeholder="姓名">
        <input v-model="user.email" placeholder="Email">
        <input v-model.number="user.age" type="number" placeholder="年齡">
      </div>
      <div class="user-display">
        <p><strong>姓名：</strong>{{ user.name || '未設定' }}</p>
        <p><strong>Email：</strong>{{ user.email || '未設定' }}</p>
        <p><strong>年齡：</strong>{{ user.age || '未設定' }}</p>
      </div>
    </div>

    <div class="instructions">
      <h3>📖 使用說明</h3>
      <ol>
        <li>開啟終端機，執行 <code>npm run devtools</code> 啟動 Vue DevTools</li>
        <li>在另一個終端機，執行 <code>npm run dev</code> 啟動此應用程式</li>
        <li>Vue DevTools 會自動偵測並連接到此應用程式</li>
        <li>您可以在 DevTools 中查看組件狀態、事件、Vuex 等資訊</li>
      </ol>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// 計數器狀態
const count = ref(0)

const increment = () => count.value++
const decrement = () => count.value--
const reset = () => count.value = 0

// 待辦事項狀態
const newTodo = ref('')
const todos = ref([
  { id: 1, text: '學習 Vue 3', completed: false },
  { id: 2, text: '使用 Vue DevTools', completed: false }
])

let todoId = 3

const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: todoId++,
      text: newTodo.value,
      completed: false
    })
    newTodo.value = ''
  }
}

const removeTodo = (id) => {
  const index = todos.value.findIndex(t => t.id === id)
  if (index > -1) {
    todos.value.splice(index, 1)
  }
}

// 使用者資訊狀態
const user = reactive({
  name: '',
  email: '',
  age: null
})
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  font-family: Arial, sans-serif;
}

h1 {
  color: #42b983;
  text-align: center;
  margin-bottom: 2rem;
}

.card {
  background: #f9f9f9;
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

h2 {
  color: #2c3e50;
  margin-top: 0;
  font-size: 1.5rem;
}

.buttons {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

button {
  background: #42b983;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
}

button:hover {
  background: #359268;
}

.todo-input {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.todo-list {
  list-style: none;
  padding: 0;
}

.todo-list li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  border-bottom: 1px solid #eee;
}

.todo-list li.completed span {
  text-decoration: line-through;
  color: #999;
}

.todo-list li button {
  margin-left: auto;
  background: #e74c3c;
  padding: 0.25rem 0.75rem;
  font-size: 0.875rem;
}

.todo-list li button:hover {
  background: #c0392b;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.user-display {
  background: white;
  padding: 1rem;
  border-radius: 4px;
}

.user-display p {
  margin: 0.5rem 0;
}

.instructions {
  background: #e7f3ff;
  border-left: 4px solid #42b983;
  padding: 1.5rem;
  border-radius: 4px;
}

.instructions h3 {
  margin-top: 0;
  color: #2c3e50;
}

.instructions ol {
  margin: 0;
  padding-left: 1.5rem;
}

.instructions li {
  margin: 0.5rem 0;
  line-height: 1.6;
}

.instructions code {
  background: #f4f4f4;
  padding: 0.2rem 0.4rem;
  border-radius: 3px;
  font-family: 'Courier New', monospace;
  color: #e74c3c;
}
</style>
