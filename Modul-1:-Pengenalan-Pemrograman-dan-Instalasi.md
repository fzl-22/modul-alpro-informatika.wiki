# Daftar Isi
* [Pengenalan Algoritma dan Pemrograman](#Pengenalan_Algoritma_dan_Pemrograman)
* Instalasi IDE (Integrated Development Environment)
* Pengenalan Github
* Pengenalan Hackerrank
* Input & Output
# Pengenalan Algoritma dan Pemrograman {: #Pengenalan-Algoritma-dan-Pemrograman}
```` Markdown
Algoritma adalah sebuah prosedur yang berisi baris-baris langkah untuk
melakukan komputasi atau menyelesaikan suatu masalah. (Kenneth H. Rosen)
````
Dalam hal ini, maka sebuah algoritma harus memenuhi persyaratan-persyaratan berikut:
* Langkahnya terhingga (_finiteness_)
* Instruksi jelas (_definiteness_)
* Memiliki masukan dan keluaran (_input and output_)
* Efektif (_effectiveness_)
* Bersifat umum dan menghasilkan keluaran yang benar (_generality and correctness_)

Berikut ini adalah contoh algoritma sederhana: [[https://twitter.com/tokopedia/status/1286596493726511105]]. Mari kita analisis!

`````
Bahasa pemrograman adalah bahasa yang menerjemahkan bahasa manusia (natural language) menjadi bahasa
mesin (machine language) untuk mengimplementasikan suatu algoritma ke dalam komputer
`````
Bahasa pemrograman berbentuk istilah-istilah atau kata kunci yang memiliki maksud tertentu. Contoh bahasa pemrograman antara lain : C, C++, Java, PHP, Python, dll. Dalam buku ini bahasa pemrograman yang kita gunakan adalah C. Kenapa C? karena C merupakan bahasa yang paling dasar yang mendekati dengan bahasa mesin komputer. Setiap instruksi di C berupa case sensitive.

# Instalasi IDE (Integrated Development Environment)
### IDE(Integrated Development Environment)
IDE singkatan dari Integrated Development Environment merupakan program komputer sebagai lingkungan pengembangan aplikasi atau program komputer yang memiliki beberapa fasilitas yang diperlukan dalam pembangunan perangkat lunak. Tujuan dari IDE adalah untuk menyediakan semua utilitas yang diperlukan dalam membangun perangkat lunak.

# Pengenalan Github
# Pengenalan Hackerrank
# Input & Output

``````` C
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
