# Static Analysis Lab

Selamat datang di **Static Analysis Lab**.

Repositori ini dibuat sebagai tempat untuk mendokumentasikan proses **static analysis** pada berbagai *file binary* Windows, terutama yang menggunakan format **Portable Executable (PE)**. Tujuannya adalah untuk mempelajari bagaimana sebuah program disusun dan bekerja dari sisi struktur file, tanpa menjalankannya.

Di sini saya mendokumentasikan setiap proses analisis secara bertahap, mulai dari pemeriksaan dasar hingga menemukan indikator yang dapat membantu memahami perilaku suatu program, baik itu aplikasi biasa (*benign*) maupun *malware*.

---

## Disclaimer Riset & Etika

> Seluruh sampel yang dianalisis berasal dari sumber riset publik, termasuk perangkat lunak normal (*benign*) dan *malware* (misalnya dari MalwareBazaar).
>
> **Repositori ini tidak menyimpan atau membagikan file malware dalam bentuk executable.** Semua analisis dilakukan secara statis di lingkungan yang terisolasi (*isolated environment*). Yang dibagikan hanyalah dokumentasi hasil analisis berupa file Markdown, nilai hash, dan tangkapan layar untuk keperluan pembelajaran, penelitian, dan edukasi keamanan siber.

---

## Metodologi Analisis

Karena analisis dilakukan secara **statis**, file tidak pernah dijalankan. Fokusnya adalah mempelajari informasi yang sudah ada di dalam file untuk memahami karakteristik dan kemungkinan perilakunya.

Beberapa hal yang dianalisis antara lain:

1. **Identifikasi Hash**
   Menghitung dan mencocokkan nilai hash (MD5, SHA-256, dan lainnya) untuk memastikan identitas serta integritas sampel yang dianalisis.

2. **Analisis PE Header dan Entropi**
   Menggunakan tools seperti **Detect It Easy (DIE)** dan **PE-bear** untuk melihat struktur file, compiler yang digunakan, serta tingkat entropi. Nilai entropi yang tinggi sering menjadi indikasi bahwa file menggunakan *packer* atau enkripsi.

3. **Analisis Strings**
   Mengekstrak teks yang tersimpan di dalam file untuk mencari informasi penting, seperti nama fungsi, URL, pesan, konfigurasi, atau petunjuk lain mengenai cara kerja program.

4. **Analisis Import Table**
   Memeriksa Windows API yang digunakan oleh program. Informasi ini dapat memberikan gambaran mengenai kemampuan program, misalnya akses ke file, jaringan, registry, atau teknik tertentu yang sering digunakan oleh malware.

---
