<script setup lang="ts">
import { ref } from "vue";
import TodoList from "./components/TodoList.vue";
import { Window } from "@tauri-apps/api/window";

const currentWindow = Window.getCurrent();
const alwaysOnTop = ref(true); // 初始置顶

async function toggleAlwaysOnTop() {
  alwaysOnTop.value = !alwaysOnTop.value;
  await currentWindow.setAlwaysOnTop(alwaysOnTop.value);
}
</script>

<template>
  <main class="app-container">
    <h1>桌面行事历</h1>

    <div class="floating-controls">
      <button @click="toggleAlwaysOnTop">
        {{ alwaysOnTop ? "取消置顶" : "置顶所有应用" }}
      </button>
    </div>

    <TodoList />
  </main>
</template>

<style scoped>
.app-container {
  margin: 0 auto;
  padding: 1em;
  max-width: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

h1 {
  margin-bottom: 1em;
}

.floating-controls {
  margin-bottom: 1em;
  width: 100%;
  display: flex;
  justify-content: center;
}

.floating-controls button {
  padding: 0.5em 1em;
  border-radius: 8px;
  border: none;
  background-color: #396cd8;
  color: #fff;
  cursor: pointer;
}

.floating-controls button:hover {
  background-color: #274aa1;
}
</style>