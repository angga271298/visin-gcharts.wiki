# Visualisasi Data dengan Berbagai Jenis Diagram


_Merupakan Tugas Ujian Tengah Semester_
***

**Nama  : Angga Rifzki Nugraha**

**NIM   : 1700016005**

**Kelas : Visualisasi Informasi (A)**
***
## Yang Akan Dibuat :
![finish](https://user-images.githubusercontent.com/44694326/79761976-567ce400-834c-11ea-8ae0-8cb82380f118.PNG)
####  Bahan - bahan :
* Install Codeigniter, UIkit, dan Google Charts.
* Aplikasi untuk edior kode seperti Visual Studio Code.

### Pertama : Install CI 
* Download [CI](https://codeigniter.com/)
* Taruh CI (yang sudah di extact dan ubah nama folder nya terserah kalian) ke xampp/htdoc => contoh : D:xampp/htdoc/visin-gcharts

![image](https://user-images.githubusercontent.com/44694326/79763473-541b8980-834e-11ea-8f1c-9e89432b236f.png)


* Buka Viscode => visin-gcharts/aplication/config/autoload.php => `$autoload['helper']=array('url')` "untuk ngeload fungsi - fungsi berkaitan dengan URL (base URL)".

![1](https://user-images.githubusercontent.com/44694326/79630274-2a116e00-817a-11ea-926b-af9d59c95f6e.PNG)

### Kedua : Instal UIkit
* Download [UIkit](https://getuikit.com/)
* Buat Folder dengan nama _vendor_ di dalam folder visin-gcharts

![3](https://user-images.githubusercontent.com/44694326/79764519-ac06c000-834f-11ea-9dc9-17fd8491cfdd.PNG)

* Panggil vendor UIkits dengan mengisi visin-gcharts/application/view/visin.php
> **Ket :** Buat file visin.php pada folder view

`<head>
<link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css"></head>`

### Ketiga : Mempersiapkan Data yang akan dieksekusi
> _Disini kita menggunakan data JSON sebagai pengganti database_
* Anda bisa mendapatkan data dari repositori [GITHUB](https://github.com/faridsurya/dataset)
* Setelah mendownload file JSON tersebut, buat dulu folder assets pada folder visin-gcharts dan taruh file JOSN tadi ke dalam folder assets

***

# Pengerjaan

Dari data sales :
![4](https://user-images.githubusercontent.com/44694326/79769247-0efb5580-8356-11ea-89c7-c7253f009f78.PNG)

### Pertama : Menvisualisasikan Data Penjualan Berdasarkan Region (Wilayah)

![5](https://user-images.githubusercontent.com/44694326/79771165-9cd84000-8358-11ea-9a5a-ecb6e3306b25.PNG) 

* 





 