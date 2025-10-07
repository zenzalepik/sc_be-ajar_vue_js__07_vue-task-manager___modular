<!-- D:\Github\vue-task-manager\src\App.vue -->
<script setup>
import HelloWorld from "./components/HelloWorld.vue";

import { ref, computed, watch, onMounted } from "vue";
const localStatus = ref("all");
import TaskForm from "./components/TaskForm.vue";
import TaskList from "./components/TaskList.vue";
import SearchBar from "./components/SearchBar.vue";
import { isDuplicate } from "./helpers/taskUtils";

const page = ref(1);
const pageSize = 5;

const paginatedTasks = computed(() => {
  const start = (page.value - 1) * pageSize;
  return filteredTasks.value.slice(start, start + pageSize);
});

const tasks = ref([
  { id: 1, title: "Belajar Vue dasar", done: false },
  { id: 2, title: "Buat komponen modular", done: false },
]);

const keyword = ref("");
const sortBy = ref("created"); // atau 'title'

const editingTask = ref(null);

const filteredTasks = computed(() => {
  let result = tasks.value.filter((task) =>
    task.title.toLowerCase().includes(keyword.value.toLowerCase())
  );

  if (localStatus.value === "done") {
    result = result.filter((task) => task.done);
  } else if (localStatus.value === "pending") {
    result = result.filter((task) => !task.done);
  }

  if (sortBy.value === "title") {
    result.sort((a, b) => a.title.localeCompare(b.title));
  } else {
    result.sort((a, b) => a.id - b.id);
  }

  return result;
});

function addTask(title) {
  if (isDuplicate(tasks.value, title, editingTask.value?.id)) {
    alert("Judul tugas sudah ada.");
    return;
  }

  // if (isDuplicate) {
  //   alert("Judul tugas sudah ada.");
  //   return;
  // }

  if (editingTask.value) {
    const index = tasks.value.findIndex((t) => t.id === editingTask.value.id);
    tasks.value[index].title = title;
    editingTask.value = null;
  } else {
    tasks.value.push({ id: Date.now(), title });
  }
}

function editTask(task) {
  editingTask.value = task;
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}

function toggleDone(id) {
  const task = tasks.value.find((t) => t.id === id);
  if (task) task.done = !task.done;
}

const stats = computed(() => {
  const total = tasks.value.length;
  const done = tasks.value.filter((t) => t.done).length;
  const pending = total - done;
  return { total, done, pending };
});

function exportTasks() {
  const dataStr = JSON.stringify(tasks.value, null, 2);
  const blob = new Blob([dataStr], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = "tasks.json";
  link.click();
  URL.revokeObjectURL(url);
}

watch(
  tasks,
  (val) => {
    localStorage.setItem("tasks", JSON.stringify(val));
  },
  { deep: true }
);

onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) {
    tasks.value = JSON.parse(saved);
  }
});
</script>

<template>
  <main>
    <h1>Task Manager</h1>
    <TaskForm :initial="editingTask?.title" @add="addTask" /><button
      v-if="editingTask"
      @click="editingTask = null"
    >
      Batal Edit
    </button>

    <hr />
    <SearchBar
      :keyword="keyword"
      :sortBy="sortBy"
      @update:keyword="keyword = $event"
      @update:sortBy="sortBy = $event"
    />
    <select v-model="localStatus">
      <option value="all">Semua</option>
      <option value="done">Selesai</option>
      <option value="pending">Belum selesai</option>
    </select>

    <hr />
    <!-- <TaskList :tasks="tasks" @edit="editTask" @delete="deleteTask" /> -->
    <p>
      Total: {{ stats.total }} | Selesai: {{ stats.done }} | Belum:
      {{ stats.pending }}
    </p>
    <button @click="page--" :disabled="page === 1">Sebelumnya</button>
    <button @click="page++" :disabled="page * pageSize >= filteredTasks.length">
      Berikutnya
    </button>
    <button @click="exportTasks">Export JSON</button>

    <TaskList
      :tasks="paginatedTasks"
      :editingId="editingTask?.id"
      @edit="editTask"
      @delete="deleteTask"
      @toggle="toggleDone"
    />
  </main>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
