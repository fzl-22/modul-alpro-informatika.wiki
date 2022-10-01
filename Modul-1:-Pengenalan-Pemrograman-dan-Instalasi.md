# Daftar Isi
* Pengenalan Pemrograman
* Instalasi IDE (Integrated Development Environment)
* Pengenalan Hackerrank

# Pengenalan Pemrograman
Berdasarkan KBBI, program adalah urutan perintah yang diberikan kepada computer untuk melaksanakan tugas tertentu.
sedangkan Sedangkan Bahasa pemrograman adalah bahasa yang dimengerti komputer untuk melaksanakan perintah tertentu. 
Jadi dengan bahasa pemrograman, kita dapat menuliskan perintah-perintah yang akan dilaksanakan komputer.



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
