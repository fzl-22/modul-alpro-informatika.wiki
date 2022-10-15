# Daftar Isi
* [Array 1 Dimensi](#array-1-dimensi)
* [Array 2 Dimensi](#array-2-dimensi)
* [String](#string)
# Array 1 Dimensi
### Array
```` Markdown
Array adalah struktur data pada memori yang terdiri dari sekumpulan elemen yang bertipe sama.
````
Array digunakan untuk menghindari penggunaan nama-nama peubah yang banyak hanya untuk data dengan tipe yang sama dan proses yang sama. Contohnya ketika terdapat lima buah data yang akan diproses. Apabila tidak menggunakan array, maka kita membutuhkan lima variabel untuk menyimpan nilai masing-masing data seperti data1, data2, data3, data4, data5. Namun, jika menggunakan array, maka kita hanya membutuhkan satu variabel yaitu data[].

* Tidak Menggunakan Array
``````C
#include <stdio.h>

int main()
{
   
***
int data1 = 10;
   int data2 = 20;
   int data3 = 30;
   int data4 = 40;
   int data5 = 50;

   return 0;
}
``````

* Menggunakan Array
``````C
#include <stdio.h>

int main()
{
   int data[] = {10, 20, 30, 40, 50};

   return 0;
}
``````
# Array 2 Dimensi
# String
## Pengenalan String
Secara umum, string merupakan kumpulan dari satu atau lebih karakter. Spesifik pada bahasa C, string didefinisikan sebagai kumpulan karakter yang diakhiri oleh karakter null ('\0').

Sehingga apabila digambarkan seperti berikut :

![](https://www.tutorialspoint.com/functional_programming/images/strings.jpg)

## Representasi String
Pada bahasa C, string direpresentasikan oleh array bertipe char. Contoh pendeklarasian string:
```C
#include <stdio.h>

int main () 
{  
   char str[]= "String";
   return 0;

}
```