# Daftar Isi
* Definisi Fungsi dan Prosedur
* Fungsi dalam Bahasa C
* Prosedur dalam Bahasa C

# Definisi Fungsi dan Prosedur
Fungsi dan prosedur merupakan suatu bagian dari program (sub-program). Fungsi dan prosedur digunakan untuk menjalankan program tertentu. Biasanya fungsi dan prosedur digunakan untuk mendefinisikan sub-program yang dilakukan berulang kali. Beberapa tujuan dari fungsi dan prosedur adalah :
1. Modularisasi, memisahkan langkah-langkah detail ke satu atau lebih fungsi.
1. Dapat mengurangi pengulangan (duplikasi) kode, sehingga mengurangi ukuran file program.
1. Mudah memahami alur program.
1. Mudah menemukan kesalahan program (bug).

# Fungsi dalam Bahasa C

![image](https://user-images.githubusercontent.com/90125356/200101474-1464d2fa-014d-41a0-916b-c7a0d86d56ad.png)

Fungsi terdiri dari 3 bagian seperti pada Gambar diatas yaitu bagian header, bagian deklarasi dan badan fungsi. Penjelasan masing-masing bagian tersebut adalah sebagai berikut :
1. Header : Tipe data nilai kembalian fungsi, nama fungsi, tipe data argumen, variabel argumen
1. Deklarasi : Deklarasi variabel lokal
1. Badan fungsi : kode sub program, nilai kembalian/output

Agar Dapat lebih memahami pengertian Fungsi, buatlah program seperti pada program dibawah ini
``````` C
#include <stdio.h>

int sum()
{
    int hasil = 5 + 3;
    return hasil;
}

int main(){
    printf("%d", sum());
}
```````
Program diatas merupakan Fungsi `sum` untuk mencetak nilai dari variabel `hasil`. Nilai dari variabel `hasil` dikirimkan menggunakan perintah `return`. Tipe fungsi diatas bernilai integer, karena nilai yang dikirim berupa integer. Pemanggilan fungsi dilakukan pada fungsi `main()` dengan cara menuliskan nama fungsi diikuti tanda kurung `()`. 

Fungsi juga dapat digunakan dengan parameter. Cobalah membuat kode program seperti dibawah ini : 
``````` C
#include <stdio.h>

int sum(int a, int b)
{
    int hasil = a + b;
    return hasil;
}

int main(){
    printf("%d", sum(5,3));
}
```````