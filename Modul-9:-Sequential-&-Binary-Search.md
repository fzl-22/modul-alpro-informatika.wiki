# Sequential Search


# Binary Search
Binary Search merupakan sebuah algoritma **pencarian** untuk mencari nilai tertentu dalam sebuah **array linear**, dengan cara menghilangkan setengah porsi array pada setiap pengulangannya.

### Cara Kerja Binary Search : 
1. Dimulai dari index tengah dari sebuah array sebagai _**Search Key**_.
2. Jika nilai dari _**Search Key**_ sama dengan nilai yang dicari, maka 
   kembalikan nilai _**Search Key**_.
3. Atau jika nilai yang dicari lebih kecil dari _**Search Key**_, maka persempit area pencarian ke bagian bawah.
4. Sebaliknya jika nilai yang dicari lebih besar dari _**Search Key**_, maka persempit area pencarian ke bagian atas.
5. Periksa berulang kali dari poin nomor dua hingga nilainya ditemukan atau intervalnya kosong.