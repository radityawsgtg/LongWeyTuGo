# Chapter 12: Emergence

> Catatan dari *Clean Code*, Robert C. Martin, bab 12. [Daftar bab](../clean-code.md)

- **Getting Clean via Emergent Design**
    - Desain yang bagus bisa muncul (_emerge_) otomatis kalau kita ngikutin empat aturan _Simple Design_ Kent Beck secara berurutan.
- **Simple Design Rule 1: Runs All the Tests**
    - Sistem harus bisa diverifikasi dan lolos semua test; bikin kode yang _testable_ otomatis ngedorong kita bikin class kecil, _low coupling_, dan _high cohesion_.
- **Simple Design Rules 2–4: Refactoring**
    - Karena udah ada test yang jadi pengaman, kita bisa rutin _refactoring_ tiap nambah beberapa baris kode tanpa takut ngerusak fitur yang udah jalan.
- **No Duplication**
    - Duplikasi itu musuh utama desain yang baik; hilangkan bukan cuma baris kode yang sama persis, tapi juga duplikasi implementasi atau pola algoritma (misal pakai Template Method atau Strategy pattern).
- **Expressive**
    - Kode harus jelas nunjukin maksud pembuatnya lewat nama yang bagus, fungsi dan class yang kecil, nama design pattern standar, serta unit test yang rapi sebagai dokumentasi.
- **Minimal Classes and Methods**
    - Jangan kebablasan bikin class atau method super kecil karena dogma (misal wajib bikin interface buat tiap class); jaga jumlahnya tetap minimal, tapi ini prioritas paling bawah dibanding tiga aturan di atas.
