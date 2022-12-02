Pemograman di dalam bahasa C untuk melakukan operasi file yang terdiri dari membaca dan menulis sebuah file.
|operator|deskripsi|
|--------|---------|
|   w    | membuat file baru untuk ditulis, jika terdapat file dengan nama yang sama, maka file tersebut akan ditimpa dengan file baru|
| r      |    membuka file untuk dibaca isi dari file tersebut    |
| a      |  membuka file untuk dilakukan pengeditan terhadap isi filenya, jika file tidak ada maka akan dibuat baru. Perbedaan dengan operator w adalah jika file dengan nama yang sama ada maka file tersebut tidak akan ditimpa dengan file baru, sehingga isi dari file lama masih ada|
| w+     | operator yang sama dengan w, namun selain dapat ditulis file tersebut juga dapat dibaca|
| r+     | operator yang sama dengan r, namun selain dapat dibaca file tersebut juga dapat ditulis |
| a+     | operator yang sama dengan a, namun selain dapat ditulis file tersebut juga dapat dibaca |

# Menulis File
Tahapan dalam menulis file
1. Melakukan deklarasi/pembuatan file dan membuka file
``````C
File *FileBaru;
FileBaru = fopen("namafile.txt","w");
``````
2. Menulis Isi dari File
``````C
fprint(FileBaru,"%s","Hello World"); // Struktur : fprint(VariabelFile, "format Specifier", "input");
``````
3. Menutup File
Setelah selesai melakukan operasi penulisan file, maka file harus ditutup dengan fungsi seperti berikut :
``````C
fclose(FileBaru);
``````
Berikut merupakan keseluruhan syntax untuk melakukan operasi penulisan file : 
``````C
File *FileBaru;
FileBaru = fopen("namafile.txt","w");
fprint(FileBaru,"%s","Hello World"); // Struktur : fprint(VariabelFile, "format Specifier", "input");
fclose(FileBaru);
``````
# Membaca File