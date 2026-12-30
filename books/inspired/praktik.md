# Praktik: Kapan Pakai yang Mana

> Dirangkum dari catatan *INSPIRED*, Marty Cagan, semua bab. [Daftar bab](../inspired.md)

## Alur Tiap Mau Bikin Project

- **1. Bentuk tim (ch 9, 10, 11, 12)**
    - Tentuin siapa PM, designer, dan engineer-nya. Harus ada satu orang yang tanggung jawab sama "ini layak dibangun ga?".
    - **Lanjut kalau**: tiap peran udah ada namanya.
- **2. Tentuin arah (ch 24, 25, 27)**
    - Tulis visi satu kalimat, terus pilih **satu** target user dulu. Tambahin satu prinsip buat pegangan pas ada pilihan yang bentrok.
    - **Lanjut kalau**: semua anggota jawabnya sama pas ditanya "ini buat siapa?".
- **3. Pasang target (ch 28)**
    - 1 objective + 1-3 key result yang berupa angka hasil, bukan daftar fitur.
    - **Lanjut kalau**: jelas angka apa yang harus berubah.
- **4. Perjelas masalahnya (ch 35, 36, 37)**
    - Fitur biasa: 4 pertanyaan opportunity assessment. Kerjaan besar: surat pelanggan. Produk baru banget: startup canvas.
    - **Lanjut kalau**: udah ketemu asumsi yang paling berisiko.
- **5. Ketemu user (ch 41, 42)**
    - Wawancara, tanya yang udah mereka lakuin. Kalau bisa, kerjain tugas mereka secara manual.
    - **Lanjut kalau**: masalah yang sama muncul dari beberapa orang. Kalau ga muncul, balik ke langkah 4.
- **6. Bikin prototype (ch 38, 45, 47)**
    - Petakan alurnya pakai story map, terus bikin prototype yang bisa diklik. Belum ngoding produk.
    - **Lanjut kalau**: alur utamanya bisa dicoba dari awal sampai akhir.
- **7. Uji ke user (ch 50, 53)**
    - Usability dulu, habis itu value: mau ga dia ngasih uang, waktu, atau rekomendasi?
    - **Lanjut kalau**: mereka bisa pakai **dan** beneran mau. Kalau ga, balik ke langkah 6, atau simpan idenya.
- **8. Cek bisa dibangun dan boleh dirilis (ch 46, 55, 56, 61)**
    - Engineer ngecek teknisnya, stakeholder ditemuin satu-satu sambil lihat prototype. Engineer-nya udah ikut dari langkah 5, jadi di sini tinggal mastiin.
    - **Lanjut kalau**: ga ada lagi yang bisa tiba-tiba nahan rilis.
- **9. Baru janji tanggal, terus bangun (ch 8, 23, 66)**
    - Bangun versi yang layak rilis, keluarin sedikit-sedikit tapi sering.
    - **Lanjut kalau**: analytics-nya udah kepasang.
- **10. Rilis, lihat angkanya, ulang (ch 54, 62)**: Bandingin sama target di langkah 3. Belum kena? Cari kenapanya ke user, balik ke langkah 5. Rilis itu belum selesai.

## Best Practice

- **Hackathon atau tugas besar (waktunya mepet)**: Satu target user > 4 pertanyaan (ch 35) > ngobrol sama 3-5 orang (ch 41) > prototype (ch 47) > uji (ch 50) > baru ngoding alur utamanya. Kalau punya seminggu, pakai discovery sprint (ch 58).
- **Nambah fitur di produk yang udah jalan**: 4 pertanyaan (ch 35) > fake door (ch 52) > prototype dan uji (ch 47, 53) > rilis ke sebagian user (ch 54). Kalau risikonya kecil, langsung bikin aja (ch 34).

## Lagi Ngalamin Ini? Buka Chapter Ini

| Situasi | Pakai | Chapter |
|---|---|---|
| Bingung mulai dari mana | Opportunity assessment | 35 |
| Ga yakin ada yang butuh | Fake door / landing page test | 52 |
| User bilang suka tapi ga dipakai | Uji value, minta "bayaran" | 51, 53 |
| User bingung pakainya | Usability test | 50 |
| Engineer ragu bisa dibikin | Feasibility prototype | 46, 55 |
| Mau bikin AI atau otomatisasi | Wizard of Oz | 49 |
| Butuh bukti berupa angka | Live-data prototype + A/B test | 48, 54 |
| Kehabisan ide | Concierge test, user yang "salah pakai", hack day | 42, 43, 44 |
| Backlog berantakan | Story map | 38 |
| Diminta fitur sama atasan atau klien | Gali masalahnya, ganti jadi target | 23, 60 |
| Ditagih tanggal | High-integrity commitment | 23 |
| Stakeholder nolak atau beda pendapat | Temuin satu-satu, bawa data | 15, 61 |
| Kompetitor rilis fitur baru | Balik lihat user sendiri | 26 |
| Mau jualan ke bisnis | 6 reference customers | 39 |
| Ga tahu udah PMF (Product/Market Fit, produknya udah pas sama kebutuhan pasarnya) atau belum | Sean Ellis test | 39 |
| Tim cuma nunggu disuruh | Missionaries, evangelism | 9, 31 |
| Tim makin lambat | Cek penyebab velocity turun | 66 |
| Mau ngubah cara kerja organisasi | Pilot team | 59 |
