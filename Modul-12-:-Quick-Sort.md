# Pengenalan Quick Sort
Quick sort merupakan salah satu jenis algoritma sorting dalam kelompok `comparasion sort` atau melakukan perbandingan nilai dua element untuk menentukkan posisi yang tepat dari element tersebut. Selain itu algoritma quick sort juga termasuk ke dalam `Devide & Conquer Algorithm` yaitu algoritma yang menyelesaikan suatu permasalahan dengan cara membagi permasalahan tersebut menjadi bagian-bagian yang lebih kecil dan menyelesaikannya per bagian kemudian digabung menjadi satu. Dalam melakukan quick sort terdapat implementasi `recursive` di dalamnya, sehingga diperlukan pemahaman `recursive` untuk melakukan Quick Sort

# Pengenalan Recursive
Recursive merupakan suatu kondisi dimana sebuah fungsi memanggil dirinya sendiri. Dengan kondisi tersebut, maka pemanggilan fungsi akan terlihat seperti sebuah `looping` karena suatu fungsi akan melakukan statement yang terdapat di dirinya sendiri secara berulang kali. Karena nampak seperti looping, maka dibutuhkan sebuah kondisi untuk menghentikan perulangan tersebut yang mana disebut dengan `base case`. Jika sebuah fungsi menemukan `base case` maka recursive akan berhenti.

Untuk melakukan recursive maka dapat dituliskan sebagai berikut : 
``````C
#include <stdio.h>

int rekursif(int x){
    printf("%d", x);
    if (x > 0){ // base case --> kondisi yang akan menghentikan recursive ketika bernilai false
        return rekursif(x - 1); // --> Recursive (kondisi memanggil dirinya sendiri)
    }else{
        return;
    }
}

int main(){
    int y = rekursif(10);
}
``````
Output : 
``````
10 9 8 7 6 5 4 3 2 1 0
``````

Untuk lebih memahami recursive maka akan lebih mudah jika divisualisasikan melalui struktur data stack, hal tersebut dikarenakan recursive merupakan salah satu implementasi dari sruktur data stack. Visualisasi struktur data stack pada recursive dapat dilihat pada gambar di bawah ini :

![image](https://user-images.githubusercontent.com/94579033/211184617-93a2ac29-bcc1-4855-b39e-e4eb7c23cd44.png)

Pada gambar kotak di atas merupakan kondisi ketika fungsi memanggil dirinya sendiri dan gambar kotak di bawah merupakan kondisi ketika base case telah ditemukan dan fungsi mulai melakukan return value.

# Quick Sort Algorithm
Pemahaman recursive akan mempermudah kita dalam melakukan implementasi algoritma quick sort. Jika pada algoritma-algoritma sorting sebelumnya dilakukan comparasion sebuah nilai dengan nilai setelahnya, maka pada Quick Sort akan sedikit berbeda. Pada Quick Sort dipilih sebuah nilai yang disebut `pivot` yang akan dijadikan patokan pengurutan dan dijadikan nilai pembanding. Nilai pivot ini diambil dari salah satu nilai dalam sebuah baris nilai yang akan diurutkan, dapat diambil dari nilai awal baris, tengah baris, atau akhir baris. Namun, setiap letak nilai yang diambil memiliki algoritma yang berbeda-beda, sehingga algoritma quick sort untuk nilai pivot tengah akan berbeda dengan  ketika mengambil nilai pivot awal.

![image](https://user-images.githubusercontent.com/94579033/211184924-13aa1cc6-fabd-4cf0-ae0e-60856d86a04a.png)

Selain itu telah dijelaskan di awal bahwa Quick Sort merupakan devide & conquare algorithm yang mana dapat dilihat pada gambar di atas algotitma quick sort melakukan pemecahan partisi atau baris data yang kemudian tiap-tiap pecahan baris data tersebut dilakukan sorting menggunakan algoritma quick sort kembali. Pemecahan tersebut dilakukan secara berulang-ulang hingga semua data dipastikan urut.

Visualisasi dari berjalannya algoritma quick sort dapat dilihat pada gambar di bawah ini : 

![image](https://user-images.githubusercontent.com/94579033/211185024-067b06eb-30b6-4455-b065-6128e33e57b8.png)
