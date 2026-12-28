# Chapter 8: Boundaries

> Catatan dari *Clean Code*, Robert C. Martin, bab 8. [Daftar bab](../clean-code.md)

- **Using Third-Party Code**
    - Third-party package biasanya punya interface yang terlalu luas (misal `Map` di Java yang punya method `clear()` dan nggak membatasi tipe data), jadi rawan disalahgunakan.
    - Jangan oper-oper boundary interface kayak `Map` ke seluruh sistem—simpan aja di dalam class khusus milik kita sendiri (misal `Sensors`) biar aturan bisnisnya terjaga.
- **Exploring and Learning Boundaries**
    - Jangan langsung eksperimen pakai library baru di kode produksi karena bakal susah bedain bug-nya ada di kode kita atau di kode mereka.
    - Bikin _learning tests_ aja, yaitu test terisolasi yang manggil API luar sesuai skenario pemakaian kita biar paham cara kerjanya.
- **Learning Tests Are Better Than Free**
    - _Learning tests_ jatuhnya gratis karena kita emang harus belajar API-nya, plus bisa langsung jadi _boundary tests_ buat ngecek apakah kode kita masih aman pas library-nya di-update.
- **Clean Boundaries**
    - Kalau bagian sistem lain belum jadi, definisikan aja interface yang kita butuhin sendiri lalu sambungin pakai Adapter pattern biar tetap bisa lanjut ngoding dan ngetes pakai _fake_.
    - Batasi kode yang tahu soal detail third-party di sedikit tempat aja (lewat wrapper atau Adapter), soalnya lebih baik bergantung sama kode yang kita kontrol sendiri.
