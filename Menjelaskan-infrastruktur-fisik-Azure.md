Sepanjang perjalanan Anda dengan Microsoft Azure, Anda akan mendengar dan menggunakan istilah seperti Wilayah, Zona Ketersediaan, Sumber Daya, Langganan, dan lainnya. Modul ini berfokus pada komponen arsitektur inti Azure. Komponen arsitektur inti Azure dapat dipecah menjadi dua pengelompokan utama: infrastruktur fisik, dan infrastruktur manajemen.

# Infrastruktur fisik

Infrastruktur fisik untuk Azure dimulai dengan pusat data. Secara konseptual, pusat data sama dengan pusat data perusahaan besar. Mereka adalah fasilitas dengan sumber daya yang diatur dalam rak, dengan daya khusus, pendinginan, dan infrastruktur jaringan.

Sebagai penyedia cloud global, Azure memiliki pusat data di seluruh dunia. Namun, pusat data individu ini tidak dapat diakses secara langsung. Pusat data dikelompokkan ke dalam Wilayah Azure atau Zona Ketersediaan Azure yang dirancang untuk membantu Anda mencapai ketahanan dan keandalan untuk beban kerja penting bisnis Anda.

Situs [infrastruktur Global](https://infrastructuremap.microsoft.com/) memberi Anda kesempatan untuk menjelajahi infrastruktur Azure yang mendasarinya secara interaktif.

# Daerah

Wilayah adalah wilayah geografis di planet ini yang berisi setidaknya satu, tetapi berpotensi beberapa pusat data yang berada di dekatnya dan terhubung bersama dengan jaringan latensi rendah. Azure secara cerdas menetapkan dan mengontrol sumber daya dalam setiap wilayah untuk memastikan beban kerja seimbang dengan tepat.

Saat Anda menyebarkan sumber daya di Azure, Anda sering kali harus memilih wilayah tempat Anda ingin sumber daya Anda disebarkan.

Beberapa layanan atau fitur komputer virtual (VM) hanya tersedia di wilayah tertentu, seperti ukuran VM atau jenis penyimpanan tertentu. Ada juga beberapa layanan Azure global yang tidak mengharuskan Anda memilih wilayah tertentu, seperti ID Microsoft Entra, Azure Traffic Manager, dan Azure DNS.

# Zona Ketersediaan

Zona ketersediaan adalah pusat data yang terpisah secara fisik dalam wilayah Azure. Setiap availability zone terdiri dari satu atau lebih pusat data yang dilengkapi dengan daya, pendinginan, dan jaringan independen. Zona ketersediaan diatur untuk menjadi batas isolasi. Jika satu zona turun, zona lainnya terus bekerja. Zona ketersediaan terhubung melalui jaringan serat optik pribadi berkecepatan tinggi.

![image](https://github.com/user-attachments/assets/4d818f87-5530-42b9-a6ba-4a4f2261ea90)

Untuk memastikan ketahanan, minimal tiga zona ketersediaan terpisah hadir di semua wilayah yang mendukung zona ketersediaan. Namun, tidak semua Wilayah Azure saat ini mendukung zona ketersediaan.

# Menggunakan zona ketersediaan di aplikasi Anda

Anda ingin memastikan layanan dan data Anda berlebihan sehingga Anda dapat melindungi informasi Anda jika terjadi kegagalan. Saat Anda menghosting infrastruktur, menyiapkan redundansi Anda sendiri mengharuskan Anda membuat lingkungan perangkat keras duplikat. Azure dapat membantu membuat aplikasi Anda sangat tersedia melalui zona ketersediaan.

Anda dapat menggunakan zona ketersediaan untuk menjalankan aplikasi penting dan membangun ketersediaan tinggi ke dalam arsitektur aplikasi Anda dengan menempatkan sumber daya komputasi, penyimpanan, jaringan, dan data Anda dalam zona ketersediaan dan mereplikasi di zona ketersediaan lainnya. Perlu diingat bahwa mungkin ada biaya untuk menduplikasi layanan Anda dan mentransfer data antar zona ketersediaan.

Zona ketersediaan terutama untuk VM, disk terkelola, penyeimbang beban, dan database SQL. Layanan Azure yang mendukung zona ketersediaan terbagi dalam tiga kategori:

* Layanan zona: Anda menyematkan sumber daya ke zona tertentu (misalnya, VM, disk terkelola, alamat IP).
* Layanan redundan zona: Platform mereplikasi secara otomatis di seluruh zona (misalnya, penyimpanan redundan zona, SQL Database).
* Layanan non-regional: Layanan selalu tersedia dari geografi Azure dan tahan terhadap pemadaman di seluruh zona serta pemadaman di seluruh wilayah.

Bahkan dengan ketahanan tambahan yang disediakan zona ketersediaan, ada kemungkinan bahwa suatu peristiwa bisa sangat besar sehingga memengaruhi beberapa zona ketersediaan di satu wilayah. Untuk memberikan ketahanan lebih lanjut, Azure memiliki Pasangan Wilayah.

# Pasangan wilayah

Sebagian besar wilayah Azure dipasangkan dengan wilayah lain dalam geografi yang sama (seperti AS, Eropa, atau Asia) setidaknya 300 mil jauhnya. Pendekatan ini memungkinkan replikasi sumber daya di seluruh geografi yang membantu mengurangi kemungkinan gangguan karena peristiwa seperti bencana alam, kerusuhan sipil, pemadaman listrik, atau pemadaman jaringan fisik yang memengaruhi seluruh wilayah. Misalnya, jika wilayah dalam pasangan terkena bencana alam, layanan akan secara otomatis melakukan failover ke wilayah lain dalam pasangan wilayahnya.

Tidak semua layanan Azure secara otomatis mereplikasi data atau secara otomatis mundur dari wilayah yang gagal untuk mereplikasi silang ke wilayah lain yang diaktifkan. Dalam skenario ini, pemulihan dan replikasi harus dikonfigurasi oleh pelanggan.

Contoh pasangan wilayah di Azure adalah AS Barat dipasangkan dengan AS Timur dan Asia Tenggara yang dipasangkan dengan Asia Timur. Karena pasangan wilayah terhubung langsung dan cukup terpisah untuk diisolasi dari bencana regional, Anda dapat menggunakannya untuk menyediakan layanan yang andal dan redundansi data.

![image](https://github.com/user-attachments/assets/b9a4dd38-5010-4e3c-b56a-e1725c23ff86)

# Keuntungan tambahan dari pasangan wilayah:

* Jika terjadi pemadaman Azure yang ekstensif, satu wilayah dari setiap pasangan diprioritaskan untuk memastikan setidaknya satu dipulihkan secepat mungkin untuk aplikasi yang dihosting di pasangan wilayah tersebut.
* Pembaruan Azure yang direncanakan diluncurkan ke wilayah yang dipasangkan satu wilayah pada satu waktu untuk meminimalkan waktu henti dan risiko pemadaman aplikasi.
* Data terus berada dalam geografi yang sama dengan pasangannya (kecuali Brasil Selatan) untuk tujuan yurisdiksi pajak dan penegakan hukum.

Sebagian besar wilayah dipasangkan dalam dua arah, artinya mereka adalah cadangan untuk wilayah yang menyediakan cadangan untuk mereka (AS Barat dan AS Timur saling mendukung). Namun, beberapa wilayah, seperti India Barat dan Brasil Selatan, dipasangkan hanya dalam satu arah. Dalam pasangan satu arah, wilayah Utama tidak menyediakan cadangan untuk wilayah sekundernya. Jadi, meskipun wilayah sekunder India Barat adalah India Selatan, India Selatan tidak bergantung pada India Barat. Wilayah sekunder India Barat adalah India Selatan, tetapi wilayah sekunder India Selatan adalah India Tengah. Brasil Selatan unik karena dipasangkan dengan wilayah di luar geografinya. Wilayah sekunder Brasil Selatan adalah AS Tengah Selatan. Wilayah sekunder AS Tengah Selatan bukanlah Brasil Selatan.

# Wilayah Berdaulat

Selain wilayah reguler, Azure juga memiliki wilayah berdaulat. Wilayah berdaulat adalah instans Azure yang diisolasi dari instans utama Azure. Anda mungkin perlu menggunakan wilayah berdaulat untuk tujuan kepatuhan atau hukum.

Wilayah berdaulat Azure meliputi:

* Pusat DoD AS, Gubernur AS Virginia, Gubernur AS Iowa, dan lainnya: Wilayah ini adalah instans Azure yang terisolasi jaringan fisik dan logis untuk lembaga dan mitra pemerintah AS. Pusat data ini dioperasikan oleh personel AS yang disaring dan menyertakan sertifikasi kepatuhan tambahan.
* China East, China North, dan lainnya: Wilayah ini tersedia melalui kemitraan unik antara Microsoft dan 21Vianet, di mana Microsoft tidak secara langsung memelihara pusat data.


