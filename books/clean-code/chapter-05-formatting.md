# Chapter 5: Formatting

> Catatan dari *Clean Code*, Robert C. Martin, bab 5. [Daftar bab](../clean-code.md)

- **Formatting**: Kode rapi itu bukan cuma kek yg penting enak diliat, tapi biar gampang dibaca dan dipahami tim. Fitur bisa berubah kapan saja, tapi kerapian kode bakal terus memengaruhi gampang-tidaknya proyek dimantain ke depannya.
- **Ukuran File Jangan Kegedean**: Proyek besar pun bisa dibangun dengan ukuran file rata-rata sekitar **200 baris** dan maksimal **500 baris**. File kecil jauh lebih gampang dipahami.
- **Susun Kayak Artikel Koran (_The Newspaper Metaphor_)**:
    - Paling atas = judul (_nama class/file_) dan ringkasan alur besarnya (fungsi-fungsi utama).
    - Makin ke bawah = barulah masuk ke printilan teknis dan fungsi-fungsi helper.
- **Atur Baris Kosong (_Vertical Openness & Density_)**:
    - Kasih **1 baris kosong** buat memisahkan bagian yang beda konsep (misal antara `package`, `import`, dan tiap fungsi).
    - Baris yang masih satu kelompok (misal daftar _instance variables_) **satuin aja**, jangan dipisah-pisah pakai komentar nggak penting.
- **Taruh yang Saling Terkait Berdekatan (_Vertical Distance_)**:  Biar nggak capek _scroll_ naik-turun cari definisi:
    - **Variabel lokal**: Deklarasikan sedekat mungkin sama tempat dipakainya (di atas fungsi pendek, atau langsung di dalam `for` buat variabel _loop_).
    - **Instance variables**: Kumpulin semua di **bagian paling atas _class_** biar semua orang langsung tahu di mana nyarinya.
    - **Fungsi yang saling manggil**: Taruh berdekatan dengan urutan **yang manggil di atas, yang dipanggil di bawah**.
    - **Konsep yang mirip**: Fungsi yang tugasnya mirip atau namanya berpola sama (misal `assertTrue` dan `assertFalse`) taruh berdekatan walau nggak saling memanggil.
- **Lebar Baris Jangan Kepanjangan (_Horizontal Formatting_)**: Usahakan tiap baris tetap pendek (20–60 karakter, batas maksimal **120 karakter**) supaya pembaca nggak perlu _scroll_ ke samping.
- **Pakai Spasi buat Nunjukin Kedekatan (_Horizontal Openness & Density_)**:
    - Kasih spasi di kiri-kanan `=` biar sisi kiri dan kanan kebaca jelas.
    - Jangan kasih spasi antara nama fungsi dan `(`, tapi kasih spasi setelah koma antar-argumen.
        - _Contoh:_ `hitungTotal(harga, diskon)`
        - (bukan `hitungTotal (harga,diskon)`)
    - Pakai spasi buat memperjelas prioritas hitungan matematika (misal `b*b - 4*a*c`).
- **Jangan Dirata-ratain Lurus ke Bawah (_Horizontal Alignment_)**: Nggak usah merapikan nama variabel atau tanda `=` biar lurus sejajar kayak tabel. Itu malah bikin mata kebaca per kolom (nggak nyambung antara tipe data dan namanya), dan ujung-ujungnya bakal diacak lagi sama _auto-formatter_.
- **Indentasi Konsisten & _Dummy Scopes_**:
    - Pakai indentasi yang konsisten buat nunjukin batas blok (_class_, fungsi, `if`, `while`). Jangan memadatkan blok `if`, `while`, atau fungsi pendek jadi 1 baris aja.
    - Kalau ada _loop_ yang badannya sengaja kosong, taruh tanda `;` di baris baru dengan indentasi dan kurung kurawal biar kelihatan jelas dan nggak dikira _typo_.
- **Aturan Tim > Selera Pribadi**: Sepakati satu style _formatting_ bareng tim, masukin aturannya ke _auto-formatter_ IDE, harus implement ketat ke project itu aturanya.
