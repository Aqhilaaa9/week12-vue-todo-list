<script setup>
import { ref, onMounted, watch } from "vue";

// STATE
const tasks = ref([]);
const newTask = ref("");

// LOAD DATA DARI LOCALSTORAGE SAAT APLIKASI DIBUKA
onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) {
    tasks.value = JSON.parse(saved);
  }
});

// SIMPAN DATA SECARA OTOMATIS SETIAP ADA PERUBAHAN
watch(tasks, () => {
  localStorage.setItem("tasks", JSON.stringify(tasks.value));
}, { deep: true });

// FUNGSI TAMBAH
const addTask = () => {
  if (newTask.value.trim() === "") return;
  tasks.value.push(newTask.value);
  newTask.value = "";
};

// FUNGSI HAPUS
const deleteTask = (index) => {
  tasks.value.splice(index, 1);
};
</script>

<template>
  <div class="wrapper">
    <div class="card">
      <h1>Daftar Tugas</h1>

      <!-- Form Input -->
      <form @submit.prevent="addTask" class="form-box">
        <input
          type="text"
          v-model="newTask"
          placeholder="Masukkan tugas baru..."
        />
        <button type="submit" class="add-btn">Tambah</button>
      </form>

      <!-- Jika kosong -->
      <p v-if="tasks.length === 0" class="empty">
        Tidak ada tugas
      </p>

      <!-- Daftar Tugas -->
      <ul v-else class="task-list">
        <li v-for="(task, index) in tasks" :key="index" class="task-item">
          <span class="task-text">{{ task }}</span>
          <button class="delete" @click="deleteTask(index)">Hapus</button>
        </li>
      </ul>
    </div>
  </div>
</template>

<style>

.card h1{
  text-align: center;
  color: black;
  font-weight: bold;
  font-family: "Times New Roman";
}
.form-box {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.form-box input {
  flex: 1;
  padding: 8px;
  font-family: "Times New Roman";
}

.add-btn {
  padding: 8px 16px;
  cursor: pointer;
  background-color: blue;
  color: white;
  font-family: "Times New Roman";
}

.task-list {
  list-style: none;
  padding: 0;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 6px 0;
}

.task-text {
  flex: 1;
  font-weight: bold;
  font-family: "Times New Roman";
  word-break: break-word;
}

.delete {
  padding: 5px 12px;
  white-space: nowrap;
  cursor: pointer;
  background-color: red;
  color: white;
  font-family: "Times New Roman";
}
</style>

