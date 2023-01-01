# Selection Sort
## Pengertian Selection Sort
Algoritma Selection Sort merupakan salah satu algoritma pengurutan data yang bertujuan untuk mengurutkan elemen-elemen data dari yang terkecil sampai yang terbesar atau sebaliknya. Cara kerja algoritma ini adalah dengan memilih elemen terkecil pada setiap iterasi, kemudian menukarkannya dengan elemen pada indeks yang sesuai. Proses ini dilakukan terus-menerus sampai semua elemen terurut dengan benar. Algoritma ini relatif sederhana, namun tidak efisien dibandingkan dengan algoritma pengurutan lainnya.

![](https://zaxrosenberg.com/wp-content/uploads/2017/12/sort_complexity.png)

Salah satu alasan mengapa selection sort tidak efisien adalah karena ia memerlukan banyak operasi pertukaran untuk mengurutkan elemen-elemen data. Algoritma ini mencari elemen terkecil pada setiap iterasi dan menukarkannya dengan elemen pada indeks yang sesuai, yang berarti ia harus melakukan banyak pertukaran elemen untuk mengurutkan seluruh data. Selain itu, algoritma ini juga memerlukan banyak operasi perbandingan untuk mencari elemen terkecil pada setiap iterasi, yang dapat memperlambat proses pengurutan.

## Ilustrasi Selection Sort
![](https://codingconnect.net/wp-content/uploads/2016/09/Selection-Sort.gif)<br>
>Warna **merah** merupakan nilai paling kecil yang ditemukan saat ini, nilai ini dapat berubah apabila ditemukan nilai lain yang lebih kecil dalam satu iterasi, warna **biru** merupakan proses pencarian nilai terkecil pada list, dan warna **kuning** merupakan list yang telah diurutkan.<br><br>>
Untuk dapat lebih memahami ilustrasi di atas, mari kita pahami proses berjalannya ilustrasi tersebut dengan membedah proses dari tiap iterasinya.<br>
Kita memiliki data [8, 5, 2, 6, 9, 3, 1, 4, 0, 7] dan kita mengurutkannya dengan metode ascending.<br><br>
Angka di dalam kurung merupakan angka yang telah terurut.<br>
Iterasi 1: <br>
<u>8</u>, 5, 2, 6, 9, 3, 1, 4, 0, 7 → Min 8 <br>
8, <u>5</u>, 2, 6, 9, 3, 1, 4, 0, 7 → Min 5 <br>
8, 5, <u>2</u>, 6, 9, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, <u>6</u>, 9, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, <u>9</u>, 3, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, 9, <u>3</u>, 1, 4, 0, 7 → Min 2 <br>
8, 5, 2, 6, 9, 3, <u>1</u>, 4, 0, 7 → Min 1 <br>
8, 5, 2, 6, 9, 3, 1, <u>4</u>, 0, 7 → Min 1 <br>
8, 5, 2, 6, 9, 3, 1, 4, <u>0</u>, 7 → Min 0 <br>
8, 5, 2, 6, 9, 3, 1, 4, 0, <u>7</u> → Min 0 <br>
0, 5, 2, 6, 9, 3, 1, 4, 8, 7 → Swap 8 dan 0
<br><br>
Iterasi 2: <br>

<br><br>
Iterasi 3: <br>

<br><br>
Iterasi 4: <br>

<br><br>
Iterasi 5: <br>

<br><br>
Iterasi 6: <br>

<br><br>
Iterasi 7: <br>

<br><br>
Iterasi 8: <br>

<br><br>
Iterasi 9: <br>

<br><br>