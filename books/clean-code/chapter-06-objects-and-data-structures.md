# Chapter 6: Objects and Data Structures

> Catatan dari *Clean Code*, Robert C. Martin, bab 6. [Daftar bab](../clean-code.md)

- **Jangan Asal Kasih Getter/Setter (Data Abstraction)**: Bikin variabel `private` terus  pake _getter_ dan _setter_ itu sebenarnya tetap bocorin isi data aslinya. Menyembunyikan data itu artinya ngasih fungsi yang menggambarkan **inti datanya secara abstrak**(quasi-encapsulation), misalnya pakai `getPercentFuelRemaining()` (sisa bensin dalam persen) daripada `getGallonsOfGasoline()`, biar  nggak perlu tahu data aslinya disimpan dalam satuan galon .
- **Beda Objek vs. Struktur Data**:
    - **Objek (Object)**: Menyembunyikan datanya dan cuma ngasih lihat **fungsi/aksi** (method) untuk mengolah data itu.
    - **Struktur Data (Data Structure)**:  datanya  terbuka dan nggak punya fungsi. Jadi buat fungsi buat olah sendiri
- **Pilih Prosedural atau OOP ?**: Keduanya punya tradeoff:
    - **Gaya Prosedural (pakai Struktur Data)**: **Gampang** nambah fungsi baru tanpa ngubah struktur data yang ada, tapi **ribet** kalau nambah tipe data baru karena semua fungsi harus ikut diubah.
    - **Gaya OOP (pakai Objek)**: **Gampang** nambah _class_/tipe baru tanpa ngubah fungsi yang sudah ada, tapi **ribet** kalau nambah fungsi baru karena semua _class_ harus ikut diubah.
    - **Intinya**: Nggak semua hal harus dipaksakan jadi objek pilih saja mana yang paling sesuai buat project itu.
- **The Law of Demeter**: Sebuah fungsi nggak boleh kepo sama isi jeroan objek lain. Di dalam fungsi `f` milik _class_ `C`, kamu cuma boleh manggil method milik:
    - `C` itu sendiri,
    - objek yang baru dibuat di dalam `f`,
    - objek yang dikirim lewat argumen ke `f`, atau
    - objek yang disimpan di _instance variable_ milik `C`.
    - Jangan manggil method dari objek hasil _return_ fungsi-fungsi di atas.
    - **Kenapa nggak boleh manggil method dari objek hasil return?** Karena kalau fungsi sampai menelusuri rantai objek (misal `a.getB().getC()`), fungsi tersebut jadi terlalu tahu "peta navigasi" internal sistem. Akibatnya, kalau ada update (misal disisipkan objek `Q` antara `B` dan `C`), semua pemanggilnya ikut rusak dan harus diubah satu per satu—bikin arsitektur jadi kaku (_rigid_).
- **Hindari Train Wrecks (Panggilan Berantai Panjang)**:
    - `ctxt.getOptions().getScratchDir().getAbsolutePath()`, harus dihindari kalau mereka itu **objek**, karena membocorkan struktur internalnya dan bikin kode terlalu _coupled_ (ketergantungannya terlalu erat).
    - **Solusinya**: jangan ubah" objek lain, langsung suruh saja objek utamanya ngerjain tugas itu (misal `ctxt.createScratchFileStream(classFileName)`). _(Catatan: kalau isinya murni struktur data tanpa fungsi, aturan ini nggak berlaku)._
- **Jangan Bikin Hybrid**: Jangan bikin _class_ setengah objek setengah struktur data, sudah punya fungsi bisnis yang penting, tapi masih buka variabel publik atau _getter/setter_ sembarangan. Ini kombinasi paling ribet karena bikin **susah nambah fungsi baru sekaligus susah nambah struktur data baru**.
- **DTO & Active Record**:
    - **DTO (Data Transfer Object)**: Bentuk paling murni dari struktur data—_class_ yang cuma berisi variabel publik tanpa fungsi, berguna banget buat komunikasi sama database atau _parsing_ pesan.
    - **Active Record**: Bentuk khusus DTO (biasanya cerminan langsung tabel database) yang punya method navigasi kayak `save` dan `find`. **Jangan taruh aturan bisnis di dalam Active Record** karena bakal jadi _hybrid_ buat saja sebagai struktur data biasa, lalu taruh logika bisnisnya di objek terpisah.
