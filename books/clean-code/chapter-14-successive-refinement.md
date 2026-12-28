# Chapter 14: Successive Refinement

> Catatan dari *Clean Code*, Robert C. Martin, bab 14. [Daftar bab](../clean-code.md)

- **Args Implementation**
    - Studi kasus ini nunjukin cara bikin parser command-line argument `Args` yang nerima _schema_ string (misal `"l,p#,d*"`) sama array argumen, lalu nilainya diambil lewat method kayak `getBoolean`, `getInt`, dan `getString`.
    - Awalnya kode kelihatan simpel pas cuma ngurus tipe Boolean, tapi begitu ditambah tipe String dan Integer, kodenya langsung berantakan (_festering pile_) penuh instance variables, map terpisah, dan penanganan error yang numpuk.
    - Solusinya pakai interface `ArgumentMarshaler` dan _polymorphism_ biar tiap tipe argumen punya class-nya sendiri, sementara `ArgsException` dipisah ke modul tersendiri.
- **On Incrementalism**
    - Jangan pernah ngerombak struktur program secara besar-besaran sekaligus karena susah banget balikin sistem supaya tetap jalan kayak sebelumnya.
    - Pakai pendekatan TDD dengan unit tests (JUnit) dan acceptance tests (FitNesse) sebagai pengaman, lalu lakukan refactoring lewat puluhan langkah kecil (_tiny steps_) sambil pastiin semua test tetap lolos di tiap langkah.
