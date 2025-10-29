<script setup lang="ts">
import { ref, onMounted } from "vue";
import { writeTextFile, readTextFile } from "@tauri-apps/plugin-fs";

interface Todo {
  id: number;
  text: string;
}

const STORAGE_FILE = "todos.json";
const todos = ref<Todo[]>([]);
const newTodo = ref("");
let nextId = 1;

async function saveTodos() {
  try {
    await writeTextFile(STORAGE_FILE, JSON.stringify(todos.value));
  } catch (err) {
    console.error("保存失败:", err);
  }
}

async function loadTodos() {
  try {
    const text = await readTextFile(STORAGE_FILE);
    todos.value = JSON.parse(text);
    if (todos.value.length > 0) nextId = Math.max(...todos.value.map(t => t.id)) + 1;
  } catch {
    console.log("没有找到已有的待办数据。");
  }
}

function addTodo() {
  const text = newTodo.value.trim();
  if (!text) return;
  todos.value.push({ id: nextId++, text });
  newTodo.value = "";
  saveTodos();
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(t => t.id !== id);
  saveTodos();
}

function clearTodos() {
  todos.value = [];
  saveTodos();
}

onMounted(loadTodos);
</script>
<template>
  <div class="card" style="max-width: 400px; margin: auto; margin-top: 2rem;">
    <form @submit.prevent="addTodo" style="display: flex; gap: 0.5rem;">
      <input v-model="newTodo" placeholder="输入待办事项..." class="input" />
      <button type="submit" class="btn btn-primary">添加</button>
    </form>

    <ul class="list" style="margin-top: 1rem;">
      <li v-for="todo in todos" :key="todo.id" class="list-item">
        {{ todo.text }}
        <button class="btn btn-danger" @click="removeTodo(todo.id)">删除</button>
      </li>
    </ul>

    <button v-if="todos.length" @click="clearTodos" class="btn" style="background:#999; color:#fff; margin-top:1rem;">清空全部</button>
  </div>
</template>