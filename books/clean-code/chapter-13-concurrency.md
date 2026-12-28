# Chapter 13: Concurrency

> Catatan dari *Clean Code*, Robert C. Martin, bab 13. [Daftar bab](../clean-code.md)

- **Why Concurrency?**
    - _Concurrency_ itu strategi _decoupling_ buat misahin _apa_ yang dikerjain dari _kapan_ dikerjainnya, biar throughput dan waktu respons sistem bisa ningkat. Jujur ni materi kayak di OS.
- **Myths and Misconceptions**
    - _Concurrency_ nggak selalu bikin performa lebih cepat (cuma ngefek kalau banyak _wait time_ yang bisa dibagi), dan desain sistem _concurrent_ itu beda banget sama _single-threaded_.
    - Tetap harus paham cara kerja container (kayak Web/EJB container) supaya bisa cegah _concurrent update_ dan _deadlock_.
- **Concurrency Defense Principles**
    - **Single Responsibility Principle**: Pisahkan kode yang ngurusin _threading_ dari kode logika bisnis biasa karena _concurrency_ punya tantangan dan siklus tuning sendiri.
    - **Limit the Scope of Data**: Batasi akses ke _shared data_ seminimal mungkin dan lindungi _critical section_ pakai `synchronized`.
    - **Use Copies of Data**: Kalau bisa, hindari _sharing_ data sama sekali—bikin _copy_ objek buat tiap thread lalu gabungin hasilnya di akhir.
    - **Threads Should Be as Independent as Possible**: Bikin tiap thread jalan di dunianya sendiri pakai local variables tanpa saling berbagi data.
    - **Beware Dependencies Between Synchronized Methods**: Hindari ketergantungan antar-method `synchronized` di satu shared class karena bisa memicu bug tersembunyi.
    - **Keep Synchronized Sections Small**: _Lock_ itu mahal dan bikin antrean (_contention_), jadi jaga bagian yang di-`synchronized` sekecil mungkin.
- **Writing Correct Shut-Down Code Is Hard**
    - Bikin sistem _multithreaded_ mati dengan rapi (_graceful shutdown_) itu susah dan gampang kena _deadlock_, jadi pikirkan dan kerjakan logika shut-down sejak awal.
- **Testing Threaded Code**
    - Anggap kegagalan sesekali (_spurious failures_) sebagai indikasi bug threading, beresin dulu kode _non-threaded_-nya, dan bikin kode thread yang _pluggable_ serta _tunable_.
    - Jalanin test di berbagai platform dengan jumlah thread lebih banyak dari prosesor, dan pakai teknik _jiggling_ (misal tool kayak ConTest) buat memaksa bug threading yang jarang muncul agar ketahuan.
