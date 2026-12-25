# Naming

> CONTOH PENGISIAN. Tulis ulang dengan kata-katamu sendiri, lalu hapus baris ini.

> Intinya: nama yang baik membuat pembaca paham tanpa harus menelusuri isi kodenya.

## Masalahnya

Nama seperti `d` atau `list1` memaksa pembaca menebak. Penulisnya masih ingat artinya hari ini, tapi belum tentu bulan depan.

## Caranya

- Nama menjawab "ini apa" beserta satuannya, misalnya `durationInMinutes`.
- Fungsi memakai kata kerja, class memakai kata benda.
- Angka yang punya arti diberi nama lewat konstanta.

## Contoh

Sebelum:

```java
static boolean check(int s) {
    return s >= 75;
}
```

Sesudah:

```java
// Nilai terendah untuk dinyatakan lulus
static final int PASSING_SCORE = 75;

// Mengecek apakah sebuah nilai memenuhi batas lulus
static boolean isPassing(int score) {
    return score >= PASSING_SCORE;
}
```

Apa yang membaik: `if (isPassing(score))` langsung terbaca, dan batas lulus cukup diubah di satu tempat.

## Kapan tidak perlu

Nama pendek seperti `i` tetap wajar di loop kecil yang cuma beberapa baris.

## Dipakai di mana

Belum diisi.

## Sumber

- Clean Code, Robert C. Martin, bab 2
