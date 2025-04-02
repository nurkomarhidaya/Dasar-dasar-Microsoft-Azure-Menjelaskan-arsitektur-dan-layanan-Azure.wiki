Infrastruktur manajemen mencakup sumber daya Azure dan grup sumber daya, langganan, dan akun. Memahami organisasi hierarkis akan membantu Anda merencanakan proyek dan produk Anda dalam Azure.

## Sumber daya dan grup sumber daya Azure

Sumber daya adalah blok penyusun dasar Azure. Apa pun yang Anda buat, sediakan, sebarkan, dll. adalah sumber daya. Mesin Virtual (VM), jaringan virtual, database, layanan kognitif, dll. semuanya dianggap sebagai sumber daya dalam Azure.

![image](https://github.com/user-attachments/assets/57da1c1b-131a-4d4c-adc5-3cf81b473e4b)

Grup sumber daya hanyalah pengelompokan sumber daya. Saat membuat sumber daya, Anda diharuskan menempatkannya ke dalam grup sumber daya. Meskipun grup sumber daya dapat berisi banyak sumber daya, satu sumber daya hanya dapat berada dalam satu grup sumber daya pada satu waktu. Beberapa sumber daya dapat dipindahkan di antara grup sumber daya, tetapi ketika Anda memindahkan sumber daya ke grup baru, sumber daya tidak akan lagi dikaitkan dengan grup sebelumnya. Selain itu, grup sumber daya tidak dapat bersarang, artinya Anda tidak dapat menempatkan grup sumber daya B di dalam grup sumber daya A.

Grup sumber daya menyediakan cara yang nyaman untuk mengelompokkan sumber daya bersama-sama. Saat Anda menerapkan tindakan ke grup sumber daya, tindakan tersebut akan berlaku untuk semua sumber daya dalam grup sumber daya. Jika Anda menghapus grup sumber daya, semua sumber daya akan dihapus. Jika Anda memberikan atau menolak akses ke grup sumber daya, Anda telah memberikan atau menolak akses ke semua sumber daya dalam grup sumber daya.

Saat Anda menyediakan sumber daya, ada baiknya untuk memikirkan struktur grup sumber daya yang paling sesuai dengan kebutuhan Anda.

Misalnya, jika Anda menyiapkan lingkungan pengembang sementara, mengelompokkan semua sumber daya bersama-sama berarti Anda dapat membatalkan penyediaan semua sumber daya terkait sekaligus dengan menghapus grup sumber daya. Jika Anda menyediakan sumber daya komputasi yang memerlukan tiga skema akses yang berbeda, mungkin yang terbaik adalah mengelompokkan sumber daya berdasarkan skema akses, lalu menetapkan akses di tingkat grup sumber daya.

Tidak ada aturan keras tentang cara Anda menggunakan grup sumber daya, jadi pertimbangkan cara menyiapkan grup sumber daya Anda untuk memaksimalkan kegunaannya bagi Anda.

# Langganan Azure

Di Azure, langganan adalah unit manajemen, penagihan, dan skala. Mirip dengan bagaimana grup sumber daya adalah cara untuk mengatur sumber daya secara logis, langganan memungkinkan Anda mengatur grup sumber daya secara logis dan memfasilitasi penagihan.

![image](https://github.com/user-attachments/assets/e1db63d0-4449-40bf-942e-fbeca26e2c0d)

Menggunakan Azure memerlukan langganan Azure. Langganan memberi Anda akses yang diautentikasi dan disahkan ke produk dan layanan Azure. Ini juga memungkinkan Anda untuk menyediakan sumber daya. Langganan Azure ditautkan ke akun Azure, yang merupakan identitas di Microsoft Entra ID atau di direktori yang dipercaya Microsoft Entra ID.

Akun dapat memiliki beberapa langganan, tetapi hanya perlu memiliki satu. Dalam akun multi-langganan, Anda dapat menggunakan langganan untuk mengonfigurasi model penagihan yang berbeda dan menerapkan kebijakan manajemen akses yang berbeda. Anda dapat menggunakan langganan Azure untuk menentukan batas seputar produk, layanan, dan sumber daya Azure. Ada dua jenis batas langganan yang dapat Anda gunakan:

* Batas penagihan: Jenis langganan ini menentukan bagaimana akun Azure ditagih untuk menggunakan Azure. Anda dapat membuat beberapa langganan untuk berbagai jenis persyaratan penagihan. Azure menghasilkan laporan penagihan dan faktur terpisah untuk setiap langganan sehingga Anda dapat mengatur dan mengelola biaya.
* Batas kontrol akses: Azure menerapkan kebijakan manajemen akses di tingkat langganan, dan Anda dapat membuat langganan terpisah untuk mencerminkan struktur organisasi yang berbeda. Contohnya adalah bahwa dalam bisnis, Anda memiliki departemen berbeda tempat Anda menerapkan kebijakan langganan Azure yang berbeda. Model penagihan ini memungkinkan Anda mengelola dan mengontrol akses ke sumber daya yang disediakan pengguna dengan langganan tertentu.

# Membuat langganan Azure tambahan

Mirip dengan menggunakan grup sumber daya untuk memisahkan sumber daya berdasarkan fungsi atau akses, Anda mungkin ingin membuat langganan tambahan untuk tujuan manajemen sumber daya atau penagihan. Misalnya, Anda dapat memilih untuk membuat langganan tambahan untuk memisahkan:

* Lingkungan: Anda dapat memilih untuk membuat langganan untuk menyiapkan lingkungan terpisah untuk pengembangan dan pengujian, keamanan, atau untuk mengisolasi data untuk alasan kepatuhan. Desain ini sangat berguna karena kontrol akses sumber daya terjadi di tingkat langganan.
* Struktur organisasi: Anda dapat membuat langganan untuk mencerminkan struktur organisasi yang berbeda. Misalnya, Anda dapat membatasi satu tim untuk sumber daya berbiaya lebih rendah, sambil mengizinkan departemen TI jangkauan lengkap. Desain ini memungkinkan Anda mengelola dan mengontrol akses ke sumber daya yang disediakan pengguna dalam setiap langganan.
* Penagihan: Anda dapat membuat langganan tambahan untuk tujuan penagihan. Karena biaya pertama kali dikumpulkan di tingkat langganan, Anda mungkin ingin membuat langganan untuk mengelola dan melacak biaya berdasarkan kebutuhan Anda. Misalnya, Anda mungkin ingin membuat satu langganan untuk beban kerja produksi dan langganan lain untuk beban kerja pengembangan dan pengujian.

# Grup manajemen Azure

Bagian terakhir adalah kelompok manajemen. Sumber daya dikumpulkan ke dalam grup sumber daya, dan grup sumber daya dikumpulkan menjadi langganan. Jika Anda baru memulai di Azure, itu mungkin tampak seperti hierarki yang cukup untuk menjaga semuanya tetap teratur. Tapi bayangkan jika Anda berurusan dengan banyak aplikasi, beberapa tim pengembangan, di berbagai geografi.

Jika Anda memiliki banyak langganan, Anda mungkin memerlukan cara untuk mengelola akses, kebijakan, dan kepatuhan secara efisien untuk langganan tersebut. Grup manajemen Azure menyediakan tingkat cakupan di atas langganan. Anda mengatur langganan ke dalam kontainer yang disebut grup manajemen dan menerapkan kondisi tata kelola ke grup manajemen. Semua langganan dalam grup manajemen secara otomatis mewarisi kondisi yang diterapkan ke grup manajemen, dengan cara yang sama seperti grup sumber daya mewarisi pengaturan dari langganan dan sumber daya mewarisi dari grup sumber daya. Grup manajemen memberi Anda manajemen tingkat perusahaan dalam skala besar, apa pun jenis langganan yang mungkin Anda miliki. Grup manajemen dapat bersarang.

# Hierarki grup manajemen, langganan, dan grup sumber daya

Anda dapat membangun struktur grup manajemen dan langganan yang fleksibel untuk mengatur sumber daya Anda ke dalam hierarki untuk kebijakan terpadu dan manajemen akses. Diagram berikut menunjukkan contoh pembuatan hierarki untuk tata kelola dengan menggunakan grup manajemen.

![image](https://github.com/user-attachments/assets/8b6bd63e-3701-4e16-98cf-ebde98406e30)

Beberapa contoh cara menggunakan grup manajemen mungkin adalah:

* Buat hierarki yang menerapkan kebijakan. Anda dapat membatasi lokasi VM ke Wilayah Barat AS dalam grup yang disebut Produksi. Kebijakan ini akan mewarisi ke semua langganan yang merupakan keturunan dari grup manajemen tersebut dan akan berlaku untuk semua VM di bawah langganan tersebut. Kebijakan keamanan ini tidak dapat diubah oleh pemilik sumber daya atau langganan, yang memungkinkan tata kelola yang ditingkatkan.
* Berikan akses pengguna ke beberapa langganan. Dengan memindahkan beberapa langganan di bawah grup manajemen, Anda dapat membuat satu penetapan kontrol akses berbasis peran Azure (Azure RBAC) pada grup manajemen. Menetapkan Azure RBAC di tingkat grup manajemen berarti bahwa semua grup sub-manajemen, langganan, grup sumber daya, dan sumber daya di bawah grup manajemen tersebut juga akan mewarisi izin tersebut. Satu penugasan pada grup manajemen dapat memungkinkan pengguna memiliki akses ke semua yang mereka butuhkan alih-alih membuat skrip Azure RBAC melalui langganan yang berbeda.

# Fakta penting tentang kelompok manajemen:
* 10.000 grup manajemen dapat didukung dalam satu direktori.
* Pohon grup manajemen dapat mendukung hingga enam tingkat kedalaman. Batas ini tidak termasuk tingkat root atau tingkat langganan.
* Setiap grup manajemen dan langganan hanya dapat mendukung satu induk
