# Chapter 9: Unit Tests

> Catatan dari *Clean Code*, Robert C. Martin, bab 9. [Daftar bab](../clean-code.md)

- **The Three Laws of TDD (Test-Driven Development)**
    - Nggak boleh nulis kode produksi sebelum ada _failing unit test_.
    - Nggak boleh nulis unit test lebih banyak dari yang cukup buat bikin gagal (error compile juga dihitung gagal), dan nggak boleh nulis kode produksi lebih banyak dari yang cukup buat bikin test itu lolos(paling minimal).
- **Keeping Tests Clean**
    - Jangan pernah anggep kode test boleh ditulis "quick and dirty", karena test yang berantakan bikin tim malas mantain dan akhirnya kode produksinya ikut berantakan.
- **Clean Tests**
    - Kunci utama _clean test_ itu cuma _readability_ (jelas, simpel, padat makna), bahkan lebih penting daripada di kode produksi.
    - Minimalisir jumlah `assert` per konsep dan pastiin satu fungsi test cuma nguji satu konsep aja.
- **F.I.R.S.T.**
    - **Fast**: Test harus jalan cepat biar kita rajin ngejalaninnya dan bug langsung ketahuan sejak awal.
    - **Independent**: Satu test nggak boleh bergantung sama hasil atau setup test lain biar bisa dijalanin dalam urutan acak.
    - **Repeatable**: Harus bisa jalan di environment mana aja (production, QA, maupun laptop tanpa koneksi jaringan).
    - **Self-Validating**: Output-nya harus boolean (pass atau fail), nggak perlu baca log atau bandingin file teks manual.
