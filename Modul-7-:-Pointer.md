# Daftar Isi
* [Pengertian Pointer](#pengertian-pointer)
* [Alamat dan Nilai Variabel](#alamat-dan-nilai-variabel)
* [Deklarasi Pointer](#deklarasi-pointer)
* [Penggunaan Pointer dalam Array](#penggunaan-pointer-dalam-array)
# Pengertian Pointer
````
Pointer adalah sebuah variabel yang berisikan alamat memori dari variabel tertentu. 
Pointer nantinya dapat mengakses data dari variabel yang direferensikan.
````
Setiap variabel pada program yang kita buat pasti memiliki alamat memori. Alamat memori berfungsi untuk menentukan lokasi penyimpanan data suatu variabel pada memori (RAM).

![](https://github.com/fzl-22/ALPRO-Informatika-ITTelkomSurabaya/blob/master/image/PENGENALAN%20POINTER.PNG)

# Alamat dan Nilai Variabel
Alamat memori pointer adalah alamat memori yang digunakan untuk menyimpan pointer. Sedangkan alamat referensi adalah alamat yang akan menjadi referensi dari pointer.

Coba Program Berikut :
````C
    int *px, x;

    x = 2038;
    printf("Alamat memori x: %p\n", &x);
    printf("Nilai x: %d\n\n", x); // 2038

    px = &x;
    printf("Alamat memori pointer px: %p\n", px);
    printf("Isi pointer px: %d\n\n", *px); // 2038

    x = 1991;
    printf("Alamat memori pointer px: %p\n", px);
    printf("Isi pointer px: %d\n\n", *px); // 1991

    *px = 2022;
    printf("Alamat memori x: %p\n", &x);
    printf("Nilai x: %d\n\n", x); // 2022
    return 0;
````

# Deklarasi Pointer

# Penggunaan Pointer dalam Array