## Prosedur
Prosedur adalah suatu blok program yang terpisah dengan blok utama. Perbedaan prosedur dengan fungsi adalah pada fungsi terdapat return value, sedangkan pada prosedur tidak.
````
//contoh penulisan prosedur
void NamaProsedur (DaftarParameter){  
     /*Code atau Badan Prosedur*/  
}
//contoh pemanggilan prosedur
NamaProsedur(DaftarArgumen);
````
Parameter adalah sebutan untuk nilai inputan fungsi pada saat fungsi itu didefinisikan, sedangkan argumen adalah sebutan untuk nilai inputan fungsi pada saat fungsi itu dipanggil.

````C
void arithmetic(int a, int b){
    printf("\n%d + %d = %d",a,b,a+b);  //dengan prosedur kode 3 kali lebih singkat
    printf("\n%d - %d = %d",a,b,a-b);
    printf("\n%d / %d = %d",a,b,a/b);
    printf("\n%d * %d = %d",a,b,a*b);
    printf("\n");
}

int main (void){
    arithmetic(9,10);
    arithmetic(8,4);
    arithmetic(7,4);
return 0;
}
````
Dengan menggunakan prosedur kode yang ditulis akan lebih singkat dan mudah dibaca.

## Menggunakan pointer dalam prosedur
Setiap variabel yang kita buat pada dasarnya membuat sebuah alamat pada memori. Pemilihan alamat ini akan dilakukan secara acak. Hal inilah yang membuat yang menyebabkan memory dinamakan RAM (Random Access Memory).
````C
int main (void)
{
    int a=2;
    int* b=6;
    printf("%d",a);
    printf("\n%d",&a);
    printf("\n%d",b);
    printf("\n%d",&b);
    return 0;
}
````

Mengubah nilai variabel dalam main menggunakan prosedur
````C
void luasPersegi (int* luas,int a, int b){
    *luas = a * b;
    printf("\nLuas persegi panjang adalah %d",*luas);
}

int main (void){
    int luas,p,l;
    printf("Masukan panjang ");
    scanf("%d",&p);
    printf("Masukan luas ");
    scanf("%d",&l);

    luasPersegi(&luas,p,l);
    printf("\nLuas persegi panjang (main) %d",luas);

    return 0;
}
````
Coba hapus simbol asterik `*` pada void luasPersegi dan hapus simbol ampersand `&` pada int main.

