## Experiment 1.2: Understanding how it works

### Hasil Eksekusi (Screenshot)
![Experiment_1_2.png](img/Experiment_1_2.png)

### Penjelasan Eksekusi
Pada eksperimen ini, saya menambahkan baris `println!("Firos's Komputer: hey hey");` di luar *async block*, tepat setelah pemanggilan `spawner.spawn()`.

teks "hey hey" dicetak lebih dulu. Hal ini terjadi karena perbedaan mekanisme antara pembuatan *task* (*spawning*) dan eksekusinya dalam *asynchronous programming*:

1. **Fase Spawning (Asynchronous):** Saat `spawner.spawn(async { ... })` dipanggil, program tidak langsung menjalankan kode di dalam blok `async` tersebut. Fungsi ini hanya membuat sebuah *Future* baru dan memasukkannya ke dalam antrean (*task channel*).
2. **Eksekusi Lanjutan (Synchronous):** Karena blok `async` hanya dimasukkan ke antrean dan belum dijalankan, alur program utama (*main thread*) langsung melanjutkan ke baris kode berikutnya secara sinkronus. Oleh karena itu, baris `println!("Firos's Komputer: hey hey");` dieksekusi terlebih dahulu.
3. **Fase Polling (Eksekusi Future):** Di akhir fungsi `main`, kita memanggil `executor.run()`. Pada titik inilah *executor* mulai mengambil *task* yang ada di dalam antrean dan menjalankannya (*polling*). Barulah pada tahap ini kode di dalam blok `async` benar-benar dieksekusi, sehingga mencetak "howdy!", menunggu *timer* selesai (selama 2 detik), lalu diakhiri dengan mencetak "done!".

## Experiment 1.3: Multiple Spawn and removing drop

### Hasil Eksekusi Tanpa `drop(spawner)`
![Experiment_1_3_no_drop.png](img/Experiment_1_3_no_drop.png)

### Hasil Eksekusi Dengan `drop(spawner)`
![Experiment_1_3_drop.png](img/Experiment_1_3_drop.png)

### Penjelasan dan Analisis

**1. Apa efek dari melakukan spawning (Multiple Spawn)?**
Ketika kita melakukan *spawning* beberapa task (Multiple Spawn), kita memasukkan banyak *Future* ke dalam *task channel* secara berurutan. Saat `executor.run()` dipanggil, *executor* akan memproses task-task tersebut secara konkuren (*concurrently*).

Hal ini terlihat dari urutan *output* di terminal: semua pesan `"howdy!"`, `"howdy2!"`, dan `"howdy3!"` dicetak hampir bersamaan di awal. Kemudian, *executor* akan menunggu masing-masing *timer* selesai secara asinkronus (tidak saling memblokir), lalu mencetak `"done!"`, `"done2!"`, dan `"done3!"` di akhir secara berdekatan.

**2. Apa fungsi dari spawner, executor, dan drop?**
* **Spawner:** Bertugas untuk membuat *task* baru (berupa *Future*) dan mengirimkannya ke dalam antrean (melalui `task_sender` ke *channel* komunikasi).
* **Executor:** Bertugas untuk menarik *task* dari antrean (membaca `ready_queue`) dan menjalankannya (*polling*). Jika sebuah *task* belum selesai (misalnya sedang menunggu timer), *executor* akan beralih mengerjakan *task* lain yang sudah siap.
* **Drop (`drop(spawner)`):** Bertugas untuk menutup jalur pengiriman (*sender*). Dalam konteks Rust, ketika semua *sender* pada sebuah *channel* di-*drop*, maka saluran tersebut akan ditutup. Hal ini memberikan sinyal ke *receiver* (dalam hal ini `ready_queue` milik *executor*) bahwa tidak akan ada lagi *task* baru yang masuk.

**3. Apa korelasi dari semuanya (terutama saat `drop` dihilangkan)?**

Korelasi ketiganya terlihat jelas pada perulangan `while let Ok(task) = self.ready_queue.recv()` di dalam fungsi `executor.run()`.

Fungsi `recv()` akan memblokir (*block*) eksekusi sambil terus menunggu *task* baru masuk ke dalam antrean. Fungsi ini hanya akan mengembalikan `Err` (dan menghentikan *loop*) jika *channel* sudah ditutup.

* **Jika `drop(spawner)` DIHILANGKAN:** Variabel `spawner` (yang memegang `task_sender`) tidak dihancurkan sebelum `executor.run()`. Akibatnya, saluran pengiriman tidak pernah ditutup. Fungsi `recv()` pada *executor* akan berasumsi bahwa masih mungkin ada *task* baru yang akan datang di masa depan. Oleh karena itu, setelah semua task selesai dieksekusi, *executor* akan terus menunggu dalam keadaan *idle/hang*, dan program tidak akan pernah berhenti secara otomatis.
* **Jika `drop(spawner)` DIGUNAKAN:** Kita secara eksplisit menghancurkan satu-satunya pemegang akses pengiriman sebelum menjalankan *executor*. Hal ini memicu penutupan *channel*. Sehingga, setelah *executor* selesai memproses semua antrean *task*, pemanggilan `recv()` berikutnya akan mendeteksi bahwa *channel* sudah ditutup, *loop* akan berhenti, dan program bisa berakhir dengan normal.