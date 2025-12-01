<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
const name = ref('')
const todos = ref<Array<{ id: number; text: string; done: boolean }>>([])
const newTodo = ref('')
const selectedColor = ref('#4CAF50')

const increment = () => count.value++
const decrement = () => count.value--

const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodo.value,
      done: false
    })
    newTodo.value = ''
  }
}

const toggleTodo = (id: number) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.done = !todo.done
  }
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter(t => t.id !== id)
}
</script>

<template>
  <div class="app-container">
    <h1>可交互页面示例</h1>

    <div class="section">
      <h2>计数器</h2>
      <div class="counter">
        <button @click="decrement">-</button>
        <span class="count-display">{{ count }}</span>
        <button @click="increment">+</button>
      </div>
    </div>

    <div class="section">
      <h2>输入框</h2>
      <input
        v-model="name"
        type="text"
        placeholder="输入你的名字"
        class="text-input"
      />
      <p v-if="name" class="greeting">你好, {{ name }}!</p>
    </div>

    <div class="section">
      <h2>颜色选择器</h2>
      <input v-model="selectedColor" type="color" class="color-picker" />
      <div
        class="color-preview"
        :style="{ backgroundColor: selectedColor }"
      >
        选中的颜色: {{ selectedColor }}
      </div>
    </div>

    <div class="section">
      <h2>待办事项</h2>
      <div class="todo-input">
        <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          type="text"
          placeholder="添加新任务"
          class="text-input"
        />
        <button @click="addTodo">添加</button>
      </div>
      <ul class="todo-list">
        <li
          v-for="todo in todos"
          :key="todo.id"
          :class="{ done: todo.done }"
        >
          <input
            type="checkbox"
            :checked="todo.done"
            @change="toggleTodo(todo.id)"
          />
          <span>{{ todo.text }}</span>
          <button @click="removeTodo(todo.id)" class="delete-btn">删除</button>
        </li>
      </ul>
      <p v-if="todos.length === 0" class="empty-state">暂无待办事项</p>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  color: #42b883;
  margin-bottom: 2rem;
}

.section {
  background: #f5f5f5;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  border-radius: 8px;
}

h2 {
  margin-top: 0;
  color: #2c3e50;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 50px;
  height: 50px;
  font-size: 1.5rem;
  border: none;
  background: #42b883;
  color: white;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s;
}

.counter button:hover {
  background: #35a372;
}

.count-display {
  font-size: 2rem;
  font-weight: bold;
  min-width: 60px;
  text-align: center;
}

.text-input {
  width: 100%;
  padding: 0.75rem;
  font-size: 1rem;
  border: 2px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

.text-input:focus {
  outline: none;
  border-color: #42b883;
}

.greeting {
  margin-top: 1rem;
  font-size: 1.2rem;
  color: #42b883;
}

.color-picker {
  width: 100px;
  height: 50px;
  border: none;
  cursor: pointer;
}

.color-preview {
  margin-top: 1rem;
  padding: 1rem;
  border-radius: 8px;
  color: white;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
  font-weight: bold;
}

.todo-input {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo-input button {
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  white-space: nowrap;
}

.todo-input button:hover {
  background: #35a372;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-list li {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: white;
  margin-bottom: 0.5rem;
  border-radius: 4px;
}

.todo-list li.done span {
  text-decoration: line-through;
  color: #999;
}

.todo-list input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.todo-list span {
  flex: 1;
}

.delete-btn {
  padding: 0.5rem 1rem;
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.875rem;
}

.delete-btn:hover {
  background: #cc0000;
}

.empty-state {
  text-align: center;
  color: #999;
  font-style: italic;
}
</style>
