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

* Panggil vendor UIkits dengan mengisi visin-gcharts/application/view/visin.php, pemanggilan bisa dilakukan dengan memasukan css uikit `<link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">` dan js uikit `<script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"></script>`
> **Ket :** Buat file visin.php pada folder view

Gambar untuk skrip css nya :

![6](https://user-images.githubusercontent.com/44694326/79854719-140ee200-83f4-11ea-8433-9ac2b24a71cf.PNG)

Gambar untuk skrip js nya  :

![7](https://user-images.githubusercontent.com/44694326/79855335-09088180-83f5-11ea-8136-2897bb2536cf.PNG)

### Ketiga : Install Google charts
* Mengisi visin-gcharts/application/view/visin.php dengan `<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>`

### Keempat : Mempersiapkan Data yang akan dieksekusi
> _Disini kita menggunakan data JSON sebagai pengganti database_
* Anda bisa mendapatkan data dari repositori [GITHUB](https://github.com/faridsurya/dataset)
* Setelah mendownload file JSON tersebut, buat dulu folder assets pada folder visin-gcharts dan taruh file JOSN tadi ke dalam folder assets

***

# Pengerjaan

Dari data sales :
![4](https://user-images.githubusercontent.com/44694326/79769247-0efb5580-8356-11ea-89c7-c7253f009f78.PNG)

### Pertama : Menvisualisasikan Data Penjualan Berdasarkan Region (Wilayah)

![5](https://user-images.githubusercontent.com/44694326/79771165-9cd84000-8358-11ea-9a5a-ecb6e3306b25.PNG) 

## * Pertama : Membuat Controller Visin.php

**Menambahkan Fungsi index**

![8](https://user-images.githubusercontent.com/44694326/79868495-2f84e780-840a-11ea-88aa-16776f3dd45c.PNG)

> **Ket :** Di dalam controller terdapat berberapa fungsion yang digunakan untuk menghubungkan antara database dengan view

- `$dataUrl=base_url('assets/sales.json');` digunakan untuk menghubungkan data.json
- Variabel $dataStringJson dan $dataJson : digunakan untuk pembacaan data
- `$data=$dataJson[2]->data;`digunakan untuk mengambil data row [2]
- `$output['region']=$this->region($data);` memanggil fungsi region()
- `$this->load->view('visin',$output);` digunakan untuk mengrim variabel output ke view

**Menambahkan Fungsi Region**

![9](https://user-images.githubusercontent.com/44694326/79870711-9526a300-840d-11ea-9fe3-c083dc9f4628.PNG)

- `$result=array();` digunakan untuk membuat variabel hasil (result) dengan data array
- `if(isset($result[$row->Region]) == false)` Pengkondisian dimana menggunakan isset sebagai pengecekan variabel hasil dari data row region.
- `$keys=array_keys($result);` Membuat variabel hasil
- `$tabs=[['Region','Units']];` digunakan untuk konversi dalam format tabulasi

## * Kedua : Membuat View visin.php
> **Ket :** Sebelumnya kita sudah membuat views pada visin.php

![10](https://user-images.githubusercontent.com/44694326/79877431-6a8d1800-8416-11ea-8479-8b6df910b939.PNG)

Untuk menampilkan/menvisualisasikan data yang sudah kita definisikan di controller, kita perlu menambahkan script seperti gambar di atas.
- `google.charts.load('current', {'packages':['corechart']});` digunakan untuk mengambil API visualisasi 
- `var region=[];` digunakan mengambil data dari variabel PHP
- `google.charts.setOnLoadCallback(function(){ drawChart(region['dataArray'], 'pie','region');});` untuk menggambar grafik
- `function drawChart(dataArray,type,container) {` menentukan data yang akan ditampilkan

**Menentukan tata letak**

![11](https://user-images.githubusercontent.com/44694326/79881032-ef7a3080-841a-11ea-96c8-3c286b05c13a.PNG)

**Outputnya**

![12](https://user-images.githubusercontent.com/44694326/79881521-80e9a280-841b-11ea-8e87-e7aa2c504ff7.PNG)

### Kedua : Menvisualisasikan Hasil Penjualan Oleh Sales

![14](https://user-images.githubusercontent.com/44694326/79882091-47656700-841c-11ea-9c79-00bb7e607d23.PNG)

## *Pertama : Membuat Controller Visin.php
**Menambahkan function index**

![13](https://user-images.githubusercontent.com/44694326/79881803-e3db3980-841b-11ea-8e6e-fcf22b14a4e9.PNG)

> **Ket :** Untuk bagian controller kita menggunakan satu controller

Sesuai gambar di atas pertama - tama kita menggunakan controller dan function index yang sama, dan yang membedakan isi index adalah tiap variabel itu didevinisikan berbeda - beda.

**Menambahkan function sales**

![16](https://user-images.githubusercontent.com/44694326/79884805-d9bb3a00-841f-11ea-92a3-2dd72f8fd643.PNG)

- `arsort($result);` digunakan untuk sorting data berdasarkan value array secara menurun

## *Kedua : Membuat Views visin.php
> **Ket :** Sebelumnya kita sudah membuat views pada visin.php

![17](https://user-images.githubusercontent.com/44694326/79885027-4e8e7400-8420-11ea-8d51-ac97d79759e1.PNG)

Struktur kodingan sama dengan yang sebelumnya yang membedakan adalah variabel output yang dideklarasikan

**Menentukan tata letak**

![18](https://user-images.githubusercontent.com/44694326/79885297-d6747e00-8420-11ea-8c2f-5cf28f9e7490.PNG)

**Outputnya**

![19](https://user-images.githubusercontent.com/44694326/79885433-19ceec80-8421-11ea-846c-eda009d3a0cc.PNG)

**kurang lebih struktur kodingan dan hasil tampilan sama dengan bagian produk terlaris**

![20](https://user-images.githubusercontent.com/44694326/79887165-7f70a800-8424-11ea-8496-36a8d488d558.PNG)

### Ketiga : Menvisualisasikan Penjualan Bulanan

![21](https://user-images.githubusercontent.com/44694326/79887480-1f2e3600-8425-11ea-864a-d2adc583cc27.PNG)

## *Pertama : Membuat Controller Visin.php
**Menambahkan function index**

![13](https://user-images.githubusercontent.com/44694326/79881803-e3db3980-841b-11ea-8e6e-fcf22b14a4e9.PNG)

> **Ket :** Menambahkan variabel $output['bulanan']=$this->bulanan($data);

**Menambahkan function bulanan**

![22](https://user-images.githubusercontent.com/44694326/79887791-a5e31300-8425-11ea-8f86-06417f7949eb.PNG)

- var $time, $bulan, $tahun : digunakan untuk mengambil data tanggal 
- `if(isset($result[$tahun]) == false){$result[$tahun][$bulan]=$row->Units;}` digunakan untuk menentukan data yang akan ditampilkan yaitu bulan, tahun dan units.
- `$keys=array_keys($result);` mengkonversi index data $result kedalam array  
- `$tabs=[['Bulan']];` membuat data inisial
- `foreach($keys as $row){array_push($tabs[0],(string)$row);}` untuk menambahkan header data sesuai dengan tahun yang ditemukan
- `$bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];` membuat data bulan dalam satu tahun
- `for($i=1; $i<=12; $i++)
        {
            $dt=[$bulan[$i-1]];
            foreach($keys as $row)
            {
                array_push($dt,(int)$result[$row][$i]);
            }
            array_push($tabs,$dt);
        }` digunakan untuk memasukkan data penjualan bulanan kedalam tabulasi

## *Kedua : Membuat Views visin.php
> **Ket :** Sebelumnya kita sudah membuat views pada visin.php

![17](https://user-images.githubusercontent.com/44694326/79885027-4e8e7400-8420-11ea-8d51-ac97d79759e1.PNG)

Struktur kodingan sama dengan yang sebelumnya yang membedakan adalah variabel output yang dideklarasikan

**Outputnya**

![21](https://user-images.githubusercontent.com/44694326/79887480-1f2e3600-8425-11ea-864a-d2adc583cc27.PNG)

**kurang lebih struktur kodingan dan hasil tampilan sama dengan bagian penjualan bulanan dengan model line chart**

![23](https://user-images.githubusercontent.com/44694326/79889880-d5474f00-8428-11ea-9422-a42ddc12d554.PNG)

Untuk membuat berbagai jenis chart itu pada bagian views, seperti gambar dibawah :

![24](https://user-images.githubusercontent.com/44694326/79890134-3f5ff400-8429-11ea-855f-31b9ef9d6b26.PNG)

 