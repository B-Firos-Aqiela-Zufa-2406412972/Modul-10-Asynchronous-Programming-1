## Experiment 1.2: Understanding how it works

### Hasil Eksekusi (Screenshot)
![Experiment_1_2.png](img/Experiment_1_2.png)

### Penjelasan Eksekusi
Pada eksperimen ini, saya menambahkan baris `println!("Firos's Komputer: hey hey");` di luar *async block*, tepat setelah pemanggilan `spawner.spawn()`.

teks "hey hey" dicetak lebih dulu. Hal ini terjadi karena perbedaan mekanisme antara pembuatan *task* (*spawning*) dan eksekusinya dalam *asynchronous programming*:

1. **Fase Spawning (Asynchronous):** Saat `spawner.spawn(async { ... })` dipanggil, program tidak langsung menjalankan kode di dalam blok `async` tersebut. Fungsi ini hanya membuat sebuah *Future* baru dan memasukkannya ke dalam antrean (*task channel*).
2. **Eksekusi Lanjutan (Synchronous):** Karena blok `async` hanya dimasukkan ke antrean dan belum dijalankan, alur program utama (*main thread*) langsung melanjutkan ke baris kode berikutnya secara sinkronus. Oleh karena itu, baris `println!("Firos's Komputer: hey hey");` dieksekusi terlebih dahulu.
3. **Fase Polling (Eksekusi Future):** Di akhir fungsi `main`, kita memanggil `executor.run()`. Pada titik inilah *executor* mulai mengambil *task* yang ada di dalam antrean dan menjalankannya (*polling*). Barulah pada tahap ini kode di dalam blok `async` benar-benar dieksekusi, sehingga mencetak "howdy!", menunggu *timer* selesai (selama 2 detik), lalu diakhiri dengan mencetak "done!".