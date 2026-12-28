# Chapter 2: Meaningful Names

> Catatan dari *Clean Code*, Robert C. Martin, bab 2. [Daftar bab](../clean-code.md)

- **Use Intention-Revealing Names**: **Jawab pertanyaan**: Nama variabel, fungsi, atau _class_ harus menjelaskan mengapa ia ada, apa fungsinya, dan bagaimana ia digunakan. Kalau masih butuh komentar buat jelasin itu masih jelek berarti
- **Avoid Disinformation**
    - Jangan pake nama yang udah umum untuk variabel lain tapi dikasih di konteks beda : hp,aix,ebp
    - Sesuaikan dengan tipe data : jangan pake accountList kalau bukan list tipedatanya gunakan accountGroup
    - Hindari yang mirip" visual : kek l 1, 0 O dan juga kek cuma beda 1 2 huruf di fungsi
- **Make Meaningful Distinctions**: Jangan asal buat nama variabel beda yang penting bisa di compile misal biar ga ribet kita kasih nama dua array Account terus 1 lagi kita kasih Akkount
- **Use Pronounceable Names**: kayak singkatan `genymdhms` (generation date, year, month, day, hour, minute, and second) pas di obrolin kan susah kan mending ganti jadi `generationTimestamp`
- **Searchable Names**: Hindari kayak nama yang satu huruf doang atau kayak magic number konstan, solusinya tulis pake konstanta di atas kek `MAX_CLASS_SMA` walapun kek harus ribet tapi ini lebih udah di trace
- **Avoid Encodings & Mental Mapping**
    - Sekarang udah jarang ketemu sih, praktik encoding seperti menyisipkan kode tipe data (Hungarian Notation) atau awalan scope seperti m_ pada nama variabel udah ga perlu . Dulu dipakai buat alat bantu ingat karena compiler belum mengecek tipe  otomatis, sedangkan sekarang bahasa modern sudah memiliki sistem otomatis.
    - Mental mapping: Basicly jangan kek di CP pake variabel pendek dan kek pengen aura farm gitu cuma itu kalau di dunia profesional  **kejelasan adalah yang utama (clarity is king)**
- **Aturan Penamaan _Class_, _Method_, & Konsistensi Istilah**
    - Class gunakan frasa kata benda `Customer, WikiPage, Account`
    - Method gunakan kata kerja, JavaBean(get,set,is)
    - **Overload Constructor:** Pakai *static factory method* (`Complex.FromRealNumber(23.0)`)
    - Dont be cute: pake nama yang normal aja ga usah pickme
- **Pick One Word per Concept & Don't Pun**: Gunakan satu kata yang konsisten untuk konsep yang sama di repo (jangan mencampur `fetch`, `retrieve`, dan `get`). Sebaliknya, jangan memakai kata yang sama untuk yg  beda, misalnya jika `add` digunakan untuk menggabungkan dua nilai, pakai `insert` atau `append` saat memasukkan elemen ke koleksi.
- **Domain Solusi vs Domain Masalah**: Pake buzzword tech (_solution domain_) seperti `AccountVisitor` atau `JobQueue` biar sesama _programmer_ cepet paham.
- **Berikan konteks yang bermakna**: Bungkus variabel terkait (seperti `state`, `city`) ke dalam *class* (misal `Address`), atau pakai prefiks (`addrState`) kalau kepepet. Jangan lebay/kepanjangan (hindari `GSDAddress`).
