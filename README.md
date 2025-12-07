# week12-vue-todo-list

## Identitas
Nama: Qhaulan Syaqhila
NIM: F1D022152

## Deskripsi Tugas 
Pada tugas ini saya membuat aplikasi To-Do List sederhana menggunakan Vue.js.
Aplikasi memiliki fitur:
- Menambah tugas
- Menghapus tugas
- Menampilkan pesan saat daftar kosong
- Menggunakan reaktifitas dengan `ref()`

## Hasil
### 1. Screenshot Hasil Program
![Alt text](image.png)
### 2. Penjelasan singkat 
Kode di atas adalah sebuah aplikasi daftar tugas sederhana berbasis Vue 3 (Composition API) yang dapat menambahkan, menampilkan, dan menghapus tugas, serta menyimpannya ke dalam localStorage. Ketika pengguna menuliskan teks pada input dan menekan tombol Tambah, fungsi addTask() akan dijalankan. Fungsi ini memeriksa apakah input tidak kosong menggunakan trim(), lalu menambahkan teks tersebut ke dalam array tasks dengan tasks.value.push(newTask.value) dan mengosongkan kembali input setelahnya. Setiap perubahan pada daftar tugas otomatis disimpan ke localStorage melalui watch(tasks, ...), sehingga data tetap ada meskipun halaman direfresh.

Untuk menampilkan data, kode menggunakan v-for di dalam elemen <li>. Direktif ini melakukan perulangan pada setiap item di dalam array tasks, lalu menghasilkan elemen HTML berupa <li> untuk setiap tugas yang ditemukan. Setiap tugas ditampilkan di dalam <span class="task-text">{{ task }}</span>, sehingga pengguna bisa melihat semua daftar tugas yang sudah dimasukkan.

Pada setiap item, terdapat tombol Hapus yang menjalankan fungsi deleteTask(index) ketika diklik. Fungsi ini menerima posisi elemen di dalam array, lalu menggunakan tasks.value.splice(index, 1) untuk menghapus item tersebut dari daftar. Begitu tugas dihapus, tampilan juga ikut diperbarui secara otomatis karena Vue akan merender ulang daftar berdasarkan isi terbaru dari array tasks. Dengan cara ini, pengguna dapat menambah atau menghapus tugas secara dinamis, dan perubahan datanya persist karena tersimpan di localStorage.