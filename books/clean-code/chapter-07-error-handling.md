# Chapter 7: Error Handling

> Catatan dari *Clean Code*, Robert C. Martin, bab 7. [Daftar bab](../clean-code.md)

- **Error Handling jangan nutupin logika utama**: Mengurus error itu penting, tapi kalau sampe handling error-nya berantakan dan bikin logic program susah dibaca, berarti itu salah.
- **Pakai Exceptions**:
    - Mengembalikan kode error (jangan pake ini) bikin kode pemanggil sering dicek `if` sering banget kelupaan dicek.
    - Lebih rapi menangani error, _exceptions_ , supaya alur utama terpisah dari penanganan error.
- **Tulis Blok `try-catch-finally` Duluan**: Biasakan bikin kerangka `try-catch-finally` dulu di awal sebelum nulis logika programnya. Tujuannya supaya dari awal kita sudah kebayang: kalau nanti ada error di dalam `try`, blok `catch` wajib bikin kondisi program tetap aman dan nggak berantakan.
- **Pakai _Unchecked Exceptions_**: Hindari _checked exceptions_ karena kalau fungsi paling bawah berubah, semua fungsi di atasnya ikut kepaksa ngubah deklarasi `throws` (melanggar _Open/Closed Principle_).
- **Kasih Konteks pada Error**: _Stack trace_ aja nggak cukup buat jelasin maksud operasi yang gagal. Selalu sertakan pesan yang jelas (apa yang gagal dan kenapa).
- **Bikin Kelas Error Sesuai Kebutuhan Pemanggil**: Bungkus _third-party library_ pakai _wrapper_ supaya cuma melempar satu tipe error yang seragam. Lebih rapi daripada ngulang banyak blok `catch`, ngurangin ketergantungan ke vendor, dan gampang di-_mock_ saat testing.
- **Special Case Pattern**: Daripada ngotorin alur utama pakai `try-catch` cuma buat kasus pengecualian, bikin aja kelas khusus yang langsung ngembaliin nilai bawaan.
- **Jangan Mengembalikan `null`**: Bikin pemanggil harus terus nulis `if (x != null)` dan rawan kena `NullPointerException`. Ganti dengan lempar error, objek kasus khusus, atau _list_ kosong (`Collections.emptyList()`).
- **Jangan Mengirim `null` ke Fungsi**: Ngoper `null` sebagai argumen juga rawan bikin error; _assertions_ nggak cukup buat nyelamatin program kalau ada `null` yang lolos.
