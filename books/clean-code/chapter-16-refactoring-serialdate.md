# Chapter 16: Refactoring SerialDate

> Catatan dari *Clean Code*, Robert C. Martin, bab 16. [Daftar bab](../clean-code.md)

- **First, Make It Work & Then Make It Right**
    - Bab ini nunjukin proses _professional review_ dan refactoring pada class `SerialDate` dari library JCommon punya David Gilbert.
    - Nama `SerialDate` diganti jadi `DayDate` (atau idealnya `Date`) karena kata "serial" ngebocorin detail implementasi ke abstract class dan nggak sesuai level abstraksi.
    - Pindahin konstanta dan logika spesifik implementasi (kayak `EARLIEST_DATE_ORDINAL` dan `MINIMUM_YEAR_SUPPORTED`) turun ke `SpreadsheetDate`, lalu pakai Abstract Factory (`DayDateFactory`) supaya base class nggak perlu tahu soal subclass-nya.
    - Hapus komentar redundant/riwayat perubahan dan _dead code_, ubah konstanta angka jadi `enum` (`Month`, `Day`, `WeekInMonth`, `DateInterval`), lalu pindahin method yang kena _feature envy_ ke enum masing-masing.
    - Tarik naik method yang nggak tergantung implementasi ke `DayDate`, ubah ketergantungan logis jadi fisik (`getDayOfWeekForOrdinalZero`), ganti `switch` di `isInRange` pakai polymorphism di `DateInterval`, dan hilangkan _magic numbers_.
- **Conclusion**
    - Dengan nerapin _Boy Scout Rule_, kode jadi jauh lebih ringkas, bug ketahuan dan diberesin, serta _test coverage_ meningkat.
