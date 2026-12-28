# Chapter 10: Classes

> Catatan dari *Clean Code*, Robert C. Martin, bab 10. [Daftar bab](../clean-code.md)

- **Class Organization**
    - Urutan isi class mulai dari `public static` constants, lalu `private static` variables, `private` instance variables, baru `public` functions.
    - Taruh `private` utility functions tepat di bawah `public` function yang manggilnya biar kebaca mengalir dari atas ke bawah kayak artikel koran.
- **Encapsulation**
    - Usahakan variabel dan utility functions tetap `private`, tapi kalau terpaksa banget buat keperluan test di package yang sama, baru longgarkan jadi `protected` atau package scope.
- **Classes Should Be Small!**
    - Ukuran class diukur dari jumlah _responsibilities_-nya, bukan jumlah baris, class yang kebanyakan tanggung jawab disebut "God class".
- **The Single Responsibility Principle**
    - SRP artinya satu class cuma boleh punya satu _responsibility_, alias satu alasan untuk berubah.
    - Kalau kita nggak bisa jelasin tugas sebuah class dalam 25 kata tanpa kata "if", "and", "or", atau "but", berarti class itu kebanyakan tanggung jawab dan harus dipecah.
- **Cohesion**
    - Class harus punya sedikit instance variables, dan idealnya tiap method memanipulasi sebagian besar variabel itu biar _cohesion_-nya tinggi (saling terkait erat sebagai satu kesatuan logis).
- **Maintaining Cohesion Results in Many Small Classes**
    - Kalau ada beberapa method yang cuma makai sebagian kecil instance variables tertentu, berarti ada class baru yang minta dipisahin , pecah aja biar tiap class tetap kecil dan _cohesive_.
- **Organizing for Change**
    - Perubahan itu pasti terjadi di sistem, jadi susun class dengan tanggung jawab terpisah supaya tiap ada revisi, risiko ngerusak bagian sistem lain jadi makin kecil.
