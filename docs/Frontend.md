# Panduan Menjalankan Frontend Menggunakan React

Untuk menjalankan aplikasi frontend berbasis React, diperlukan beberapa langkah sebagai berikut.

### 1. Membuka Folder Project

Buka aplikasi Visual Studio Code, kemudian pilih menu **File → Open Folder**. Selanjutnya, pilih folder utama project, yaitu `PAW-II-Project`.

### 2. Membuka Terminal

Pada Visual Studio Code, pilih menu **Terminal → New Terminal** untuk membuka terminal. Pastikan terminal berada di direktori utama project.

### 3. Masuk ke Folder Frontend

Jalankan perintah berikut pada terminal:

```bash
cd frontend
```

Perintah tersebut digunakan untuk masuk ke direktori `frontend` yang berisi source code aplikasi React.

### 4. Menginstal Dependencies Frontend

Setelah berada di dalam folder frontend, jalankan perintah berikut:

```bash
npm install
```

Perintah tersebut digunakan untuk menginstal seluruh dependencies atau library yang dibutuhkan oleh aplikasi React. Tunggu hingga proses instalasi selesai.

### 5. Menjalankan Frontend React

Setelah proses instalasi selesai, jalankan perintah berikut:

```bash
npm run dev
```

Perintah tersebut digunakan untuk menjalankan development server menggunakan Vite. Jika berhasil, terminal akan menampilkan informasi alamat aplikasi, seperti berikut:

```text
VITE ready

Local: http://localhost:5173/
```

### 6. Membuka Aplikasi di Browser

Buka browser, kemudian masukkan alamat berikut pada kolom URL:

```text
http://localhost:5173/
```

Setelah itu, halaman aplikasi frontend React akan ditampilkan di browser.

### 7. Menjalankan Backend

Agar aplikasi frontend dapat mengambil dan mengelola data dari database melalui API, backend juga harus dijalankan.

Buka terminal baru pada Visual Studio Code, kemudian pastikan terminal berada di direktori utama project `PAW-II-Project`.

Jalankan perintah berikut untuk menginstal dependencies backend:

```bash
npm install
```

Setelah proses instalasi selesai, jalankan backend menggunakan perintah:

```bash
npm run dev
```

Pastikan backend berhasil berjalan dan terhubung dengan MongoDB. Frontend dan backend harus dijalankan secara bersamaan agar aplikasi dapat berfungsi dengan baik.

**Catatan:** Terminal frontend dan backend harus tetap berjalan selama aplikasi digunakan. Jika ingin menghentikan server, tekan `Ctrl + C` pada terminal masing-masing.
