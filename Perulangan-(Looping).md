# Daftar Isi
* Definisi Perulangan (Looping)
* Perulangan dalam Bahasa C
  - Perulangan 'For'
  - Perulangan 'While'
  - Perulangan 'Do-While'
  - Perulangan Bersarang 'Nested Loop'

# Definisi Perulangan
Perulangan (Looping) merupakan salah satu _control flow_ yang memiliki cara kerja menjalankan suatu block program yang sama secara berulang hingga menemukan suatu kondisi yang membuat perulangan tersebut berhenti. Suatu perulangan (Looping) akan mengulang program dengan suatu parameter kondisi yang menghasilkan nilai `true` dan akan langsung berhenti jika parameter kondisi tersebut mengasilkan nilai `false`

# Perulangan dalam Bahasa C
Dalam bahasa C, terdapat beberapa jenis perulangan. Namun, pada modul ini akan dijelaskan mengenai perulangan jenis `for`, `while`, `do-while`, dan `nested-loop`.

# Perulangan For
```````c
for(int a = 0; a < 10; a++){
    printf("ini angak : %d",a);
    puts();
}


