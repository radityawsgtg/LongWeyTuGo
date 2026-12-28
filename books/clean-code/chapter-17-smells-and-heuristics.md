# Chapter 17: Smells and Heuristics

> Catatan dari *Clean Code*, Robert C. Martin, bab 17. [Daftar bab](../clean-code.md)

- **Comments**
    - **C1: Inappropriate Information**: Jangan taruh info yang harusnya ada di version control atau issue tracker (kayak change history, author, tanggal ubah) di dalam komentar.
    - **C2 & C3: Obsolete & Redundant Comment**: Hapus komentar yang udah basi atau cuma ngulang hal yang udah jelas banget di kode (misal `i++; // increment i`).
    - **C4: Poorly Written Comment**: Kalau emang perlu nulis komentar, tulis pakai bahasa yang rapi, singkat, dan nggak muter-muter.
- **Functions**
    - **F2: Output Arguments**: Hindari _output arguments_ karena pembaca ngarep argumen itu input—kalau harus ubah state, ubah langsung state objek tempat fungsi itu dipanggil.
    - **F3: Flag Arguments**: Jangan lempar argumen boolean ke fungsi karena itu bukti fungsinya ngerjain lebih dari satu hal.
    - **F4: Dead Function**: Method yang nggak pernah dipanggil harus langsung dihapus, nggak usah takut hilang karena version control tetep nyimpen.
- **General**
    - **G1: Multiple Languages in One Source File**: Minimalkan nyampur bahasa lain (misal HTML, XML, JavaScript) di dalam satu file source code.
    - **G2: Obvious Behavior Is Unimplemented**: Ikuti _Principle of Least Surprise_ supaya fungsi atau class punya perilaku yang wajar diharapkan programmer lain.
    - **G9: Dead Code**: Kode yang nggak pernah dieksekusi (misal blok `if` yang mustahil kejadian atau `catch` yang nggak pernah di-throw) harus langsung dihapus biar nggak membusuk.
    - **G14: Feature Envy**: Method harusnya ngurusin data milik class-nya sendiri, bukan ngobok-obok data objek lain lewat getter/setter.
    - **G19–G21: Clarity & Algorithm**: Pakai _explanatory variables_ buat mecah kalkulasi rumit, kasih nama fungsi yang jelas ngasih tahu aksinya (`daysLater` vs `addDaysTo`), dan pahami algoritmanya daripada asal nambal pakai `if` dan flags.
    - **G23 & G25: Polymorphism & Magic Numbers**: Ganti `if/else` atau `switch/case` pakai _polymorphism_, dan ganti angka mentah (_magic numbers_) pakai named constants.
- **Java**
    - **J1: Avoid Long Import Lists by Using Wildcards**: Kalau pakai dua atau lebih class dari package yang sama, pakai wildcard (`import package.*;`) biar nggak bikin daftar import panjang dan nggak nyiptain _hard dependency_.
- **Names**
    - **N2, N4, N5: Abstraction, Clarity & Scope**: Pilih nama di level abstraksi yang pas tanpa bocorin implementasi, bikin nama yang _unambiguous_, dan sesuaikan panjang nama sama panjang _scope_-nya (`i`/`j` oke buat loop pendek, tapi scope panjang butuh nama panjang).
    - **N6 & N7: Encodings & Side-Effects**: Buang prefix _encodings_ kayak `m_` atau `f`, dan pastiin nama fungsi ngejelasin _side-effects_ (misal `createOrReturnOos` daripada `getOos`).
- **Tests**
    - **T1, T8, T9: Coverage & Speed**: Test harus nguji semua kondisi yang mungkin rusak, manfaatin pola _test coverage_ buat nyari penyebab bug, dan pastiin test jalan cepat (_fast_) biar nggak di-skip pas deadline mepet.
