# Daftar Isi
* Struktur Bahasa C 
* Tipe Data & Variabel
* Operasi Aritmatika
* Operator Logical/Relasional

# Struktur Bahasa C 
## Program "Hello World!"
Mari kita mulai dengan membuat Program sederhana seperti menampilkan kalimat `Hello World!`. Pertama-tama, Buat file pada IDE Kalian, lalu bisa kalian tuliskan program dibawah ini pada IDE kalian, kemudian compile dan jalankan.

``````` C
#include <stdio.h>

int main()
{
  printf("Hello World!\n");
  return 0;
}
```````
Setelah kode di atas dijalankan, maka akan menghasilkan output sebagai berikut :
```````
Hello World!
```````
## Struktur Program
Untuk lebih memahami cara kerja program diatas, mari kita uraikan bagian-bagian code satu-satu persatu.
### Line 1 : Header File
File dengan ekstensi `.h` dan memiliki preprocessor directive (`#include`). Dalam kasus ini, `#include <stdio.h>` berarti program menyertakan header file `<stdio.h>` yang memungkinkan program untuk melakukan operasi input dan output standar seperti `printf()` (yang ada pada line 4).

### Line 3 : Fungsi `main()`
Fungsi main() adalah fungsi utama, yaitu fungsi yang akan dieksekusi terlebih dahulu oleh compiler.

### Line 4 & 7 : Pembuka dan Penutup Fungsi
Simbol `{` dan `}` secara berturut-turut merupakan awal dan akhir sebuah fungsi. Di antara kedua simbol tersebut, terdapat tubuh fungsi (function body) yang berisikan statement dari fungsi tersebut.

### Line 5 & 6 : Statement
Sebaris program yang berisi perintah tertentu dan diakhiri oleh simbol semicolon (`;`). Dalam kasus ini, `printf("Hello World!\n");` memerintahkan komputer untuk mencetak string bertuliskan "Hello World" dan baris baru (`\n`). Sedangkan, `return 0` pada menandakan bahwa fungsi `main` tidak mengembalikan value apapun.

### Komentar (Comments)
Komentar adalah bagian dari program yang tidak akan dieksekusi. Komentar dapat digunakan untuk menjelaskan kode, dan membuatnya lebih mudah dibaca, misalnya untuk menjelaskan bagian kode sehingga dapat lebih mudah dipahami oleh programmer lainnya atau. Komentar juga dapat digunakan untuk mencegah eksekusi kode aslinya saat menguji kode alternatif.

### Komentar Single-line
Sesuai dengan namanya, komentar Single-line ini hanya bekerja pada satu baris. Komentar Single-line dimulai dengan dua garis miring ( `//` ). berikut merupakan contoh komentar Single-line 1 sebelum baris kode :
``````` C
// Ini adalah komentar

printf("Hello World!");
```````

Komentar Single-line juga bisa diletakkan setelah baris kode seperti contoh dibawah ini : 
``````` C
printf("Hello World!");      // Ini adalah komentar
```````
### Komentar Multi-line
Setelah mengetahui Komentar Single-line, ada juga komentar yang disebut Komentar Multi-line. Jika Komentar Single-line hanya bisa digunakan pada 1 baris, Komentar Multi-line bisa digunakan untuk lebih dari satu baris. Komentar ini dimulai dengan simbol `/*` dan ditutup dengan simbol `*/`. Semau karakter yang ada di dalam kedua simbol tersebut akan diabaikan oleh Compiler

``````` C
/* 
Ini adalah komentar multi-line 
Kode dibawah ini akan me-outputkan
kalimat "Hello World"
*/
printf("Hello World");  
```````

![image](https://user-images.githubusercontent.com/90125356/194712726-0f27b7c4-c95f-430c-91e7-1c308407cb0c.png)

# Tipe Data & Variabel
## Tipe Data















