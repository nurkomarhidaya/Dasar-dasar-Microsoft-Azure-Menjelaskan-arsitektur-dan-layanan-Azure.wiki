Dalam latihan ini, Anda akan menggunakan portal Microsoft Azure untuk membuat sumber daya. Fokus latihan ini adalah mengamati bagaimana grup sumber daya Azure diisi dengan sumber daya yang dibuat.

## Tugas 1: Membuat komputer virtual

Dalam tugas ini, Anda akan membuat komputer virtual menggunakan portal Microsoft Azure.

1. Masuk ke [portal Microsoft Azure](https://portal.azure.com/learn.docs.microsoft.com).
2. Pilih Buat sumber daya > Mesin Virtual > Buat.
3. Panel Buat komputer virtual terbuka ke tab dasar-dasar.
4. Verifikasi atau masukkan nilai berikut untuk setiap pengaturan. Jika pengaturan tidak ditentukan, tinggalkan nilai default.

## Tab dasar-dasar

![image](https://github.com/user-attachments/assets/c46b0380-628d-4f95-a391-ec561120ea8e)

5. Select Review and Create.

Product details will include a cost associated with creating the virtual machine. This is a system function. If you’re creating the VM in the Learn sandbox, you won’t actually incur any costs.

6. Select Create

Wait while the VM is provisioned. Deployment is in progress will change to Deployment is complete when the VM is ready.

##  Tugas 2: Memverifikasi sumber daya yang dibuat

Setelah penyebaran dibuat, Anda dapat memverifikasi bahwa Azure tidak hanya membuat VM, tetapi semua sumber daya terkait yang dibutuhkan VM.

1. Pilih Beranda.
2. Pilih Grup sumber daya.
3. Pilih grup sumber daya [nama grup sumber daya kotak pasir].

Anda akan melihat daftar sumber daya di grup sumber daya. Akun penyimpanan dan jaringan virtual dikaitkan dengan kotak pasir Pelajari. Namun, sumber daya lainnya dibuat saat Anda membuat komputer virtual. Secara default, Azure memberi mereka semua nama yang sama untuk membantu asosiasi dan mengelompokkannya dalam grup sumber daya yang sama.

Selamat! Anda telah membuat sumber daya di Azure dan memiliki kesempatan untuk melihat bagaimana sumber daya dikelompokkan saat pembuatan.

## Bersihkan

Kotak pasir secara otomatis membersihkan sumber daya Anda setelah Anda selesai dengan modul ini.

Saat Anda bekerja dalam langganan Anda sendiri, ada baiknya di akhir proyek untuk mengidentifikasi apakah Anda masih memerlukan sumber daya yang Anda buat. Sumber daya yang Anda biarkan berjalan dapat menghabiskan uang Anda. Anda dapat menghapus sumber daya satu per satu atau menghapus grup sumber daya untuk menghapus seluruh kumpulan sumber daya.



