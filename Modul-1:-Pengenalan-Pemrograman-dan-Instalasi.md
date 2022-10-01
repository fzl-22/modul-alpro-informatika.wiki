# Daftar Isi
* Pengenalan Pemrograman
* Instalasi IDE (Integrated Development Environment)
* Pengenalan Hackerrank

# Pengenalan Pemrograman
Berdasarkan KBBI, program adalah urutan perintah yang diberikan kepada computer untuk melaksanakan tugas tertentu. Sedangkan Sedangkan Bahasa pemrograman adalah bahasa yang dimengerti komputer untuk melaksanakan perintah tertentu. Jadi dengan bahasa pemrograman, kita dapat menuliskan perintah-perintah yang akan dilaksanakan komputer.

Bahasa pemrograman berbentuk istilah-istilah atau kata kunci yang memiliki maksud tertentu. Contoh bahasa pemrograman antara lain : C, C++, Java, PHP, Python, dll. Dalam buku ini bahasa pemrograman yang kita gunakan adalah C. Kenapa C? karena C merupakan bahasa yang paling dasar yang mendekati dengan bahasa mesin komputer. Setiap instruksi di C atau Langkah-langkah harus dituliskan dengan detail

```````
#include <stdio.h>

int main()
{
    int a,b;
    printf("A : ");
    scanf("%i\n", &a);
    printf("B : ");
    scanf("%i\n", &b);
    
    float hasil = (float) a/b;
    
    printf("hasilnya adalah : %.2f", hasil);

    return 0;
}

```````
