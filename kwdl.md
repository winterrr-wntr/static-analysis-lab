# Laporan Analisis Statis: Agent Tesla (kWDL.exe)

> **DISCLAIMER**
> Repositori ini dibuat khusus untuk tujuan edukasi mata kuliah Keamanan Siber. Sampel yang dianalisis adalah malware nyata yang didapatkan dari platform riset MalwareBazaar. Seluruh proses bedah *binary* dilakukan murni secara statis. **File eksekutabel asli tidak diunggah ke repositori publik ini untuk mencegah penyalahgunaan.**

## 1. Identifikasi Target & Hash
Langkah pertama dalam *Reverse Engineering* adalah melakukan identifikasi unik terhadap target (*triage*) untuk memastikan integritas file dan mencocokkannya dengan *database* ancaman global (Threat Intelligence).

* **Nama File Asli:** `kWDL.exe`
* **MD5:** `0ee00e8f2a4bfcb3ac8c4e3ecce52921`
* **SHA-256:** `3962e783a7d66e1fcc1a26328c1cb3f9e1af50a1005a447449999d5f5b8bd880`
* **Deteksi Awal:** Pengecekan *hash* pada VirusTotal menunjukkan tingkat deteksi yang sangat tinggi, yaitu 46 dari 66 vendor keamanan mengklasifikasikan file ini sebagai ancaman berbahaya dengan label `trojan.msil/stealer`.

## 2. Tipe File & Anatomi PE (Portable Executable)
Analisis dilanjutkan dengan membedah metadata dan struktur *header* dari file tersebut untuk memahami bagaimana sistem operasi memuatnya ke dalam memori.

* **Tipe & Arsitektur:** Win32 EXE / 32-bit (PE32)
* **Kompiler:** Ditulis menggunakan VB.NET (berbasis Library .NET v4.0.30319).

**Analisis Entropi (Visualisasi Packing):**
Dalam analisis statis, nilai entropi mengukur tingkat keacakan data di dalam *binary* pada skala 0 hingga 8. Semakin tinggi nilainya (mendekati 8), semakin acak datanya, yang merupakan indikator utama dari kompresi (*packing*) atau enkripsi.

*(Simpan file gambar image_5cd555.png di dalam folder docs/ lalu gunakan kode di bawah ini untuk menampilkannya)*
![Grafik Visualisasi Entropi](images/kWDL02.png)

Berdasarkan hasil pemindaian struktur *region* file:
* **Status Keseluruhan:** File terdeteksi sebagai `packed(98%)` dengan nilai entropi total yang sangat tinggi, yaitu **7.85043**.
* **Section `.text`:** Area yang seharusnya berisi kode instruksi program ini memiliki nilai entropi yang sangat ekstrem di angka **7.85593** dan dilabeli secara eksplisit sebagai `packed`. Section ini mendominasi 99.39% dari total ukuran file.
* **Section `.rsrc`:** Bagian sumber daya juga menunjukkan anomali dengan nilai entropi **6.80272** (`packed`).
* **Grafik Visual:** Diagram garis merah pada hasil pemindaian dengan jelas memvisualisasikan lonjakan drastis dari area *header* (entropi rendah) menuju *plateau* yang stabil di angka nyaris 8.0 di sepanjang rentang *section* utama file.

**Penjelasan:** Bukti empiris dari grafik entropi ini mengonfirmasi bahwa struktur kode asli Agent Tesla tidak dapat dibaca secara langsung, karena telah disembunyikan menggunakan teknik *packing* tingkat tinggi untuk mengelabui analisis statis tradisional.

## 3. Ekstraksi Karakter (Strings Analysis)
Meskipun file terindikasi di-*pack*, proses ekstraksi *strings* (*hardcoded text*) masih menyisakan beberapa jejak penting yang tertinggal saat proses kompilasi. Karakter-karakter ini mengungkap niat dan mekanisme pertahanan malware:

* **Penyamaran (Masquerading):** Ditemukan string `Workout Planner`, `set_WeightKg`, dan `get_enRg`. Malware ini mencoba melakukan rekayasa sosial dengan menyamar sebagai aplikasi kebugaran fisik yang tidak berbahaya untuk mengelabui pengguna.
* **Teknik Obfuskasi:** Terdapat fungsi bernama `SiphonReefCascade`. Nama acak ini adalah hasil *obfuscation* yang berfungsi menyembunyikan rutinitas dekripsi *payload* berbasis manipulasi gambar (*steganografi*).
* **Mekanisme Anti-Analysis:** Ditemukan variabel `haltFlag` dan `strataSig`. Ini adalah mekanisme pertahanan diri (*anti-sandbox*). Jika malware mendeteksi bahwa ia sedang dijalankan di lingkungan virtual milik analis keamanan, ia akan memicu bendera (*flag*) ini untuk menghentikan eksekusinya sendiri agar terhindar dari deteksi.
* **Jejak Penyerang:** String `OSWxUkXfot` mengindikasikan nama direktori pengembangan lokal asli milik pembuat malware yang secara tidak sengaja ikut terkompilasi.

![Strings](images/kWDL01.png)

## 4. Analisis Import Table (API Kritis)
Dengan melakukan dekompilasi statis menggunakan *tools* seperti dnSpy, kami menelusuri pustaka (*libraries*) dan pemanggilan API *Application Programming Interface* Windows yang diandalkan oleh program ini. Temuannya sangat merepresentasikan aktivitas *malicious*:

* **`System.Drawing` -> `GetPixel`:** Normalnya, fungsi ini dipakai untuk mengedit gambar. Namun dalam konteks ini, *malware* menggunakannya untuk aktivitas **Steganografi**. *Malware* membaca nilai piksel dari sebuah gambar pembawa (*carrier*) untuk mengekstrak data biner jahat yang disembunyikan di dalamnya.
* **`System.Reflection` -> `Assembly.Load`:**
  Ini adalah indikator ancaman kritis. API ini dimanfaatkan untuk melakukan injeksi kode langsung ke dalam RAM komputer (*Reflective Loading*). Artinya, setelah *payload* jahat diekstrak dari gambar, ia langsung dieksekusi di memori tanpa pernah disimpan menjadi file `.exe` baru di *hardisk* (dikenal sebagai *Fileless Malware*).
* **`Microsoft.VisualBasic` -> `LateBinding` & `Activator.CreateInstance`:**
  Kombinasi API ini digunakan untuk memanggil fungsi-fungsi sistem secara dinamis (*on-the-fly*). Tujuannya adalah untuk membutakan perangkat lunak antivirus, karena fungsi yang dipanggil tidak akan terlihat di tabel *import* statis pada saat kompilasi.

## 5. Kesimpulan Analisis
Berdasarkan bukti-bukti statis yang dihimpun, target `kWDL.exe` secara meyakinkan diklasifikasikan sebagai *malware* jenis **Infostealer dari keluarga Agent Tesla**.

Program ini adalah *loader* tingkat lanjut yang dirancang dengan mekanisme penghindaran (*evasion*) yang sangat kompleks. Hal ini dibuktikan dari tingginya anomali entropi (7.85) yang secara visual memvalidasi keberadaan enkripsi, digunakannya rekayasa sosial "Workout Planner", teknik penyembunyian data steganografi, serta kemampuan eksekusi *fileless* di dalam memori menggunakan `Assembly.Load`. Teknik-teknik ini secara efektif membuat *malware* ini sangat sulit dideteksi oleh analisis statis tradisional maupun mesin antivirus konvensional.