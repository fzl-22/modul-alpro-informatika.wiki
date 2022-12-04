# 1. Pengenalan File Handling
Dalam pemrograman, *file handling* digunakan untuk melakukan operasi file pada penyimpanan eksternal. Operasi-operasi yang dimaksud adalah membuat (*create*), membaca (*read*), memperbarui (*update*), dan menghapus (*delete*) file. Penggunaan *file handling* memungkinkan nilai input/output atau nilai variabel dapat disimpan dan digunakan kembali walaupun program sudah selesai berjalan. Sebagai perbandingan, perhatikan contoh berikut:

**Nilai pada Variabel dan Input/Output Stream:**
``````C
#include <stdio.h>

int main(){
	char str[]; // Ini adalah variabel
	printf("Masukkan nilai variabel str: ") // Ini adalah output stream
	scanf("%[^\n]s", str); // Ini adalah input stream
	printf("Nilai variabel str: ", str); // Ini adalah output stream
	return 0;
}
``````

Pada kedua contoh di atas, nilai dari variabel, input, maupun output stream-nya akan hilang ketika program sudah selesai berjalan karena hanya disimpan pada penyimpanan sementara (*memory*). Pada beberapa kasus, nilai dari variabel atau Input/Output Stream perlu disimpan sebagai *file* agar dapat digunakan kembali walaupun program sudah mati. Perhatikan contoh berikut:

**Menggunakan File Handling:**
``````C
#include <stdio.h>
#include <stdlib.h>

int main(){
	char str[50];
	FILE *fptr;

	/* Tuliskan PATH yang sesuai dengan sistem operasi kalian (Windows atau MacOS)
	Format: <PATH_ke_folder_workspace>/<nama_file>.txt
        atau tuliskan PATH berdasarkan top level directory (folder dimana kamu mengerjakan kodingan)
        Misalkan kamu bekerja di folder 'Tugas', dan di dalam folder 'Tugas' ada folder 'texts',
        maka PATH-nya adalah: texts/<nama_file>.txt */

	fptr = fopen("/home/ahmadfaisal/Documents/ALPRO-Informatika-ITTelkomSurabaya/File Handling/output.txt", "w");

        // Alternatif: fptr = fopen("texts/<nama_file>.txt", "w");

	if(fptr == NULL){
		printf("Error");
		exit(1);
	}

	printf("Masukkan nilai variabel str: ");
	scanf("%[^\n]s", str);

	fprintf(fptr,"%s", str);
	fclose(fptr);

	return 0;
}
``````

Jika program di atas selesai dijalankan, maka nilai dari variabel **str** akan disimpan dalam file baru yang bernama **output.txt**. Nilai dari **output.txt** dapat dilihat dan dipakai kembali walaupun program sudah selesai dijalankan.

![WhatsApp Image 2022-12-04 at 20 36 42](https://user-images.githubusercontent.com/94579033/205493631-39f7bf00-5a90-4d26-bbbf-371e369b33ec.jpeg)

Dapat dilihat di atas bahwa terdapat file baru di dalam folder 'File Handling' setelah program selesai dijalankan. Hal ini menandakan bahwa nilai dari variabel **str** sudah tersimpan sebagai file di penyimpanan eksternal, tidak hanya berada di memory.

# 2. Alur File Handling
Dalam melakukan *file handling*, alur utamanya adalah sebagai berikut:
1. Membuka/membuat file (*open*).
2. Membaca file (*scan*).
3. Menulis isi file (*write*).
4. Menutup file (*close*).

Untuk mendukung operasi-operasi yang disebutkan di atas, tabel di bawah adalah fungsi bawaan dari header **stdio.h** yang sering digunakan:
| Deskripsi | Fungsi yang digunakan |
| -- | -- |
| Membuka file yang sudah ada atau file baru (jika file belum ada) | fopen()
| Menuliskan data di file yang sudah ada | fprintf()
| Membaca data yang ada pada suatu file | fscanf()
writing any character into the program file | fputc()
reading the character from an available file | fgetc()
membaca string dari sebuah file | fgets() |
used to close the program file | fclose()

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
``````C
#include <stdio.h>

int main()
{
    FILE *FileBaru;
    char IsiFile[1000];
    FileBaru = fopen("output.txt", "r");
    while (fgets(IsiFile, sizeof(IsiFile), FileBaru))
    {
        printf("%s", IsiFile);
    }
    fclose(FileBaru);
}
``````