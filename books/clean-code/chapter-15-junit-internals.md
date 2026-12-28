# Chapter 15: JUnit Internals

> Catatan dari *Clean Code*, Robert C. Martin, bab 15. [Daftar bab](../clean-code.md)

- **The JUnit Framework**
    - Bab ini ngebahas _code review_ modul `ComparisonCompactor` di JUnit yang tugasnya nyari dan nampilin selisih dua string (misal `<...B[X]D...>`) pas assertion gagal.
    - Karena test suite `ComparisonCompactorTest` udah punya 100% _code coverage_, kita bisa bebas nge-refactor modul ini dengan rasa aman.
    - Langkah bersih-bersih yang dilakuin: hapus prefix `f` di member variables karena scope encoding udah nggak relevan, lalu ganti nama `compact` jadi `formatCompactedComparison` biar nggak nyembunyiin _side effect_ dan sesuai sama hasil return-nya.
    - Hapus operasi `+1` yang bikin bingung dan buang `if` yang nggak perlu di `compactString`, terus pecah penyusunan string-nya ke method kecil yang jelas (`startingEllipsis`, `startingContext`, `delta`, `endingContext`).
- **Conclusion**
    - Refactoring itu proses iteratif yang penuh _trial and error_—kadang satu perubahan malah bikin kita batalin perubahan sebelumnya sampai nemu hasil paling rapi.
    - Walaupun kode aslinya udah bagus, kita tetap wajib nerapin _Boy Scout Rule_ buat ninggalin kode lebih bersih dari waktu kita nemuinnya.
