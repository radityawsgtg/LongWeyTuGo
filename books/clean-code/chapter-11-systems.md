# Chapter 11: Systems

> Catatan dari *Clean Code*, Robert C. Martin, bab 11. [Daftar bab](../clean-code.md)

- **Separate Constructing a System from Using It**
    - Pisahkan proses startup (bikin objek dan nyambungin _dependencies_) dari _runtime logic_ setelah aplikasi jalan.
    - Hindari nyebar _lazy initialization_ di mana-mana karena bikin ada _hard-coded dependency_ dan strategi setup-nya jadi tercecer.
- **Separation of Main & Factories**
    - Pindahin semua urusan bikin objek ke `main` (atau modul builder) biar aplikasi tinggal pakai objek yang udah jadi tanpa tahu cara bikinnya.
    - Kalau aplikasi butuh kontrol _kapan_ objek dibuat saat runtime, pakai Abstract Factory pattern biar detail pembuatannya tetap terpisah dari logika aplikasi.
- **Dependency Injection**
    - Pakai _Dependency Injection_ (DI) biar class nggak usah nyari atau bikin _dependencies_-nya sendiri,cukup sediakan constructor atau setter, nanti DI container yang nyuntikin.
- **Cross-Cutting Concerns & AspectJ Aspects**
    - Urusan kayak _persistence_, _security_, atau _transactions_ itu sifatnya _cross-cutting concerns_ karena motong banyak batas objek sekaligus.
    - Pakai pendekatan berbasis _aspects_ (kayak Spring AOP atau AspectJ) buat misahin _cross-cutting concerns_ dari logika domain yang ditulis pakai POJO.
- **Test Drive the System Architecture**
    - Kalau logika domain pakai POJO yang bersih dari urusan arsitektur, kita nggak perlu _Big Design Up Front_ (BDUF) dan bisa _test drive_ serta berevolusi dari arsitektur simpel ke kompleks sesuai kebutuhan.
- **Optimize Decision Making**
    - Tunda keputusan arsitektur sampai _last possible moment_ biar kita bisa milih berdasarkan informasi dan feedback paling lengkap, bukan tebak-tebakan di awal.
