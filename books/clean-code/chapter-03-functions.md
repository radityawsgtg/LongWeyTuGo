# Chapter 3: Functions

> Catatan dari *Clean Code*, Robert C. Martin, bab 3. [Daftar bab](../clean-code.md)

- **Small and Indentasi**: Bikin fungsi sekecil mungkin (function should be small and smaller than that). Blok di dalam `if`, `else`, atau `while` idealnya cukup **1 baris** biar fungsinya ga lebih dari 1-2 tingkat.
- **Do One Thing**: Fungsi cuma boleh melakukan satu hal aja. Test : **Tingkat abstraksi = tingkat kedetailan.** Isi fungsi hanya boleh berisi langkah-langkah utama yang selevel tepat di bawah nama fungsinya, sedangkan urusan teknis yang lebih rinci dilempar ke fungsi lain agar konsep utama dan detail tidak campur.
- **The Stepdown Rule**: Susun fungsi dari atas ke bawah seperti narasi *TO* (*"To include the setups..."*), jadi pembaca turun turun terus tingkat abstraksi saat membaca kode dari atas ke bawah.
- **Switch Statements**: `switch` (dan `if/else`)  melakukan banyak hal sekaligus dan ukurannya mudah membengkak kalau ada tipe baru. Cara mengakalinya: **taruh switch sekali di dalam kelas pembuat objek (Factory)** untuk menciptakan objek turunan yang sesuai (misal `HourlyEmployee` atau `SalariedEmployee`), lalu  perilakunya pake **polimorfisme**. Dengan begitu, `switch` tersembunyi dari bagian sistem lain dan ga ngulang.
- **Use Descriptive Names**: Pakai susunan verb dan noun yang konsisten antar fungsi supaya alurnya langsung paham kek cerita (contoh: `includeSetupPages`, `includeSuiteSetupPage`, `includeSetupPage`) Don’t be afraid to make a name long. A long descriptive name is better than a short enigmatic name.
- **Function Arguments**
    - Argumen idealnya monadic(kek 1 aja) karena makin banyak makin susah paham dan ngecek kombinasinya contoh `hapusFile(namaFile)` dan `buatLaporan(judul, penulis, tanggal, format, warna, ukuranKertas, tampilkanFooter)`.
- **Flag Arguments**
    - Jangan mengirim nilai `boolean` (`true`/`false`) ke dalam fungsi, karena itu tanda jelas bahwa fungsi tersebut melakukan dua hal berbeda

      ```js
      // Apa maksudnya true di sini? Pembaca nggak bakal tahu tanpa ngecek isi fungsinya
      render(true);

      function render(apakahIniSuite) {
        if (apakahIniSuite) {
          // lakukan hal A
        } else {
          // lakukan hal B
        }
      }
      ```

- **Output Arguments**
    - Kita  menganggap argumen sebagai **input** dan `return` sebagai **output** . Jadi yang di dalem tanda kurung jangan di pake buat nampung hasil.
- **Command Query Separation**: Fungsi itu cuma antar mengubah sesuatu(command) atau menjawab/me-return sesuatu(query). Jadi di pisah
- **Exceptions to Return Error**: Intinya jangan di hardcode erornya kek E_OK tapi pake exceptions aja pake try catch gitu biar tau happy path yg mana
- **Extract try/block**: Intinya strukturnya TRY - ALGO INTI - CATCH , jadi setelah catch itu ga ada apa" lagi. Try: coba lakuin langkah ini , catch: kalau eror
- **Dont Repeat Yourself**: Jangan sampe ada fungsi yang kegunaanya sama / double karena nanti buat masalah dan juga rawan kelewat kalau kita ganti atau ada update
