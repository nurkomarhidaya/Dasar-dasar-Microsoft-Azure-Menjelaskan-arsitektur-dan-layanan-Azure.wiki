Dalam latihan ini, Anda menjelajahi kotak pasir Pelajari. Anda dapat berinteraksi dengan kotak pasir Pelajari dengan tiga cara berbeda. Selama latihan, Anda akan diberikan instruksi untuk setidaknya salah satu metode di bawah ini.

Anda mulai dengan mengaktifkan kotak pasir Pelajari. Kemudian, Anda akan menyelidiki setiap metode yang akan bekerja di kotak pasir Pelajari.

# Aktifkan Kotak Pasir Pelajari

Jika Anda belum melakukannya, gunakan tombol Aktifkan kotak pasir di atas untuk mengaktifkan kotak pasir Pelajari.

Jika Anda menerima pemberitahuan yang mengatakan Microsoft Learn memerlukan izin Anda untuk membuat sumber daya Azure, gunakan tombol Tinjau izin untuk meninjau dan menerima izin. Setelah Anda menyetujui izin, mungkin perlu beberapa menit agar kotak pasir diaktifkan.

# Tugas 1: Menggunakan CLI PowerShell

Setelah kotak pasir diluncurkan, setengah layar akan berada dalam mode antarmuka baris perintah (CLI) PowerShell. Jika Anda terbiasa dengan PowerShell, Anda dapat mengelola lingkungan Azure menggunakan perintah PowerShell.

![image](https://github.com/user-attachments/assets/07afb872-ebcc-4af7-bf0c-c4a090627eb4)

Anda dapat mengetahui bahwa Anda berada dalam mode PowerShell oleh PS sebelum direktori Anda di baris perintah.

Gunakan perintah PowerShell Get-date untuk mendapatkan tanggal dan waktu saat ini.

```
Get-date
```

Sebagian besar perintah khusus Azure akan dimulai dengan huruf az. Perintah Get-date yang baru saja Anda jalankan adalah perintah khusus PowerShell. Mari kita coba perintah Azure untuk memeriksa versi CLI apa yang Anda gunakan saat ini.

```
az version
```

# Tugas 2: Gunakan BASH CLI

Jika Anda lebih akrab dengan BASH, Anda dapat menggunakan perintah BASH sebagai gantinya dengan beralih ke BASH CLI.

Masuk ke bash untuk beralih ke BASH CLI.

```
bash
```

![image](https://github.com/user-attachments/assets/1c69868d-767d-4d75-bdf1-54c8a96100d1)

Sekali lagi, gunakan perintah Get-date untuk mendapatkan tanggal dan waktu saat ini.

```
Get-date
```

Anda menerima kesalahan karena Get-date adalah perintah khusus PowerShell.

![image](https://github.com/user-attachments/assets/50dddc2d-eb7a-4035-931a-bcc7766e7f7d)

Gunakan perintah tanggal untuk mendapatkan tanggal dan waktu saat ini.

```
date
```

Sama seperti dalam mode PowerShell CLI, Anda dapat menggunakan huruf az untuk memulai perintah Azure dalam mode BASH. Coba jalankan pembaruan ke CLI dengan az upgrade.

```
az upgrade
```

Anda dapat mengubah kembali ke mode PowerShell dengan memasukkan pwsh pada baris perintah BASH.

# Tugas 3: Menggunakan mode interaktif Azure CLI

Cara lain untuk berinteraksi adalah menggunakan mode interaktif Azure CLI. Ini mengubah perilaku CLI agar lebih mirip dengan lingkungan pengembangan terintegrasi (IDE). Mode interaktif menyediakan pelengkapan otomatis, deskripsi perintah, dan bahkan contoh. Jika Anda tidak terbiasa dengan BASH dan PowerShell, tetapi ingin menggunakan baris perintah, mode interaktif dapat membantu Anda.

Masukkan az interactive untuk masuk ke mode interaktif.

```
az interactive
```

Putuskan apakah Anda ingin mengirim data telemetri dan masukkan YA atau TIDAK.

Anda mungkin harus menunggu satu atau dua menit untuk memungkinkan mode interaktif diinisialisasi sepenuhnya. Kemudian, masukkan huruf "a" dan pelengkapan otomatis akan mulai bekerja. Jika pelengkapan otomatis tidak berfungsi, hapus apa yang telah Anda masukkan, tunggu sedikit lebih lama, dan coba lagi.

![image](https://github.com/user-attachments/assets/64247523-2c8f-449e-90cb-56fa37b3b82b)

Setelah diinisialisasi, Anda dapat menggunakan tombol panah atau tab untuk membantu menyelesaikan perintah Anda. Mode interaktif disiapkan khusus untuk Azure, jadi Anda tidak perlu memasukkan az untuk memulai perintah (tetapi Anda bisa jika Anda ingin atau terbiasa). Coba perintah peningkatan atau versi lagi, tetapi kali ini tanpa az di depan.

```
version
```

```
upgrade
```

Perintah seharusnya bekerja sama seperti sebelumnya, dan memberi Anda hasil yang sama. Gunakan perintah keluar untuk keluar dari mode interaktif.

```
exit
```

# Tugas 4: Menggunakan portal Microsoft Azure

Anda juga akan memiliki opsi untuk menggunakan portal Microsoft Azure selama latihan kotak pasir. Anda perlu menggunakan tautan yang disediakan dalam latihan untuk mengakses portal Microsoft Azure. Menggunakan tautan yang disediakan, alih-alih membuka portal sendiri, memastikan langganan yang benar digunakan dan latihan tetap gratis untuk Anda selesaikan.

Masuk ke [portal Microsoft Azure](https://portal.azure.com/learn.docs.microsoft.com) untuk memeriksa antarmuka web Azure. Setelah berada di portal, Anda dapat melihat semua layanan yang ditawarkan Azure serta melihat-lihat grup sumber daya dan sebagainya.

# Terus

Anda sudah siap untuk saat ini. Kita akan kembali ke kotak pasir ini nanti dalam modul ini dan benar-benar membuat sumber daya Azure!


