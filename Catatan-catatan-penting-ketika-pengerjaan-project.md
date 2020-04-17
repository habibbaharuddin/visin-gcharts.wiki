Langkah penting pertama selain instalasi frameworknya adalah instalasi google chartsnya karena google charts ini merupakan bagian yang sangat penting untuk visualisasi data project yang akan di kerjakan. 

bawah ini merupakan proses instalasi google chart atau penambahan google chart pada codeigniter kita :

![kshd](https://user-images.githubusercontent.com/43957374/79574182-fdae1100-80e9-11ea-8660-421c8cef7629.png)

Setelah di jalankan Codeigniternya maka akan muncul chart yang sudah dibuat :

![gambar 1](https://user-images.githubusercontent.com/43957374/79574409-48c82400-80ea-11ea-8103-84bbb04458a5.png)

langkah terpenting selanjutnya adalah type data, pada project ini di berikan sebuah data berbentuk jason ( sales.json ).
untuk menampilkan data tersebut dengan kode igniter maka perlu menambahkan kode sebagai berikut : 
![gambar 2](https://user-images.githubusercontent.com/43957374/79581053-16232900-80f4-11ea-89bd-df3864788e1b.png)
tampilan dari type data json 
![gambar 3](https://user-images.githubusercontent.com/43957374/79581661-f5a79e80-80f4-11ea-93f3-b83981295669.png)

nah, untuk memmudahkan dalam pembuatan diagram / memvisualisasikan sebuah data maka data json perlu di konvert menjadi bentuk array []. cara untuk mengubah data json menjadi array adalah sebagai berikut 

![gambar 3](https://user-images.githubusercontent.com/43957374/79582139-90a07880-80f5-11ea-8007-006688faf5d2.png)
 
dari data row yang di dapat untuk memvisualisasikan dalam bentuk grafik diagram. maka perlunya data tabulasi supaya data yang ada bisa memiliki makna untuk di tampilkan.pada data sales.json akan di tabulasi dengan cara membandingkan data yang ada dengan jumlah region yang ada. maka hasilnya aka seperti gambar berikut : 
![gambar 5](https://user-images.githubusercontent.com/43957374/79584842-2558a580-80f9-11ea-8eed-2ba3391efe83.png)

dari hasil tabulasi data yang tampilkan dalam bentuk diagram. dapat di ketahui bahwa hasil penjualan paling banyak ada di region : central dan hasil penjualan paling sedikit ada pada region : West

di bawah ini adalah hasil dari data tabulasi oleh banyaknya barang yang di jual oleh sales, dapat di ketahui bahwa sales yang bernama jones yang paling banyak melakukan penjualan. contoh penyajian data dengan bentuk grafik diagram batang seperti ini, sangat cocok untuk memvisualisasikan data dengan perbandingan data dalam jumlah banyak contohnya perbandingan penjualan barang yang di lakukan oleh sales. 

![gambar 6](https://user-images.githubusercontent.com/43957374/79586643-9bf6a280-80fb-11ea-9b95-c31361fe5651.png)

Selanjutnya adalah hasil tabulasi data sales dari banyaknya penjualan di setiap bulannya dan di bandingkan dengan tahun. dari data yang di dapat bahwa data penjualannya hanya terdapat pada tahun 2019 dan tahun 2020 maka nnti pada hasil visualisasi datanya dalam bentuk bar akan terdapat dua diagram batang dengan warna yang berbeda untuk membedakan data yang akan di tampilkan, hasil dari tabulasi datanya adalah sebagai berikut : 
  

![gambar 7](https://user-images.githubusercontent.com/43957374/79588853-be3def80-80fe-11ea-9839-a38a55656661.png)
