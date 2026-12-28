# Chapter 4: Comments

> Catatan dari *Clean Code*, Robert C. Martin, bab 4. [Daftar bab](../clean-code.md)

- **Sign of failure**: Kan kode yang baik dia harusnya udah menjelaskan, artinya kalau masih butuh komen ya berarti nulis kodenya jelek
- **Good Liar**: Kadang ketika fitur udah di update , komen lupa ikut diupdate jadinya kayak membohongi pembacanya tetep source utama adalah kode itu sendiri
- **Comments Do Not Make Up for Bad Code**: Sering misalnya kita di tubes liat kodenya berantakan dan kita malah kasih komen doang dan biar orang lain yang beresin, nah itu salah soalnya comments didnt solve any thing
- **Good Comments**: Tapi comments juga masih dibutuhin di beberapa situasi kayak:
    - Legal Comments:  kasih tau tetang hak cipta dan lisensi
    - Informative Comments : info singkat yg mempercepat, kek format regex (tapi lebih baik lagi kalau dipindah ke class khusus)
    - Explanation of Intent : alasan dibalik keputusan desainya kenapa gitu, bukan jelasin ulang
    - Clarification : menerjemahkan maksud argumen atau return value yang agak magic number
    - Warning of Consequences : Peringatan ketika hal itu dilakuin
    - TODO : //TODO rencana kedepanya mau gimana
    - Amplification : Nujukin hal yang biasa sepele menjadi urgent di line/ section itu
    - JavaDocs : membuat API/library untuk publik
- **Bad Comments**
    - **Mumbling** : Asal ketik biar aura aja
    - **Redundant & Misleading**: Komentar yang cuma ngulang yg dah clear, atau penjelasannya ga akurat  jadi bikin bingung.
    - **Mandated & Noise Comments**: Ada lah aturan buat  kasih komentar di setiap fungsi/variabel, atau komentar yang cuma menyatakan hal yang sudah jelas (seperti `/** Default constructor. */` atau meluapkan emosi `// Give me a break!`)
    - **Javadoc/JSDoc (`@param: jelasin input/argumen`, `@return: jelasin output`, `@throws: jelasin error handling`, `@deprecated`)**: Cuma bagus kalau bikin Public API/library buat orang luar; jadi *noise* kalau dipaksa di kode internal padahal cuma ngulang nama. (`@ts-ignore`/`@ignore` beda jenis, ini perintah buat compiler/linter biar ngabaikan error).
    - **Journal** : udah ga usah , dah ada git
    - **Bisa Diganti Fungsi/Variabel**: Kalau kode butuh komentar untuk jelasin dia ngapain, ganti aja nama fungsi atau variabel yg jelas, lalu hapus komentarnya.
    - **Commented-Out Code**: kode yang dah ga kepake terus kita kasih // biar mati - hapus aja! Orang lain mager apus dan kode itu bakal membusuk di situ; sistem _version control_ kan udah ada historynya jadi bisa dibalikin kalo butuh.
    - **HTML Comments**: Menaruh tag HTML di komentar bikin komentar susah dibaca langsung di editor/IDE.
    - **Nonlocal & Inobvious Connection**: Menulis info tentang bagian sistem lain yang jauh dan tidak dikontrol oleh fungsi tersebut, atau komentar yang maksudnya tidak nyambung sehingga komentarnya sendiri butuh penjelasan lagi.
    - **Function Headers & Javadocs di Kode Internal**: Fungsi kecil dengan nama jelas tidak butuh _header_ komentar, dan kode internal yang bukan API publik tidak perlu dibebani formalitas Javadoc.
