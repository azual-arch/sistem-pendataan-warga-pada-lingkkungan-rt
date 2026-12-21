<p align="center">
  <img src="logo.png" alt="SIWARGA Logo" width="160" />
</p>

# SIWARGA
**Sistem Pendataan Warga RT**

Aplikasi dan dokumentasi pendataan warga tingkat RT yang terstruktur, mudah diakses, dan terdokumentasi.

---

## Struktur Repository

    sistem-pendataan-warga-pada-lingkkungan-rt/
    ├── dbbuild/
    ├── logo.png
    ├── README.md
    ├── ACTIVITY USE CASE.pdf
    ├── Activity_Diagram_SIWARGA.pdf
    ├── Class_dan_Object_Diagram_SIWARGA.pdf
    ├── Deskripsi_Use_Case_SIWARGA.pdf
    ├── SEQUENCE DIAGRAM.pdf
    ├── Sequence_Diagram_SIWARGA.pdf
    ├── STATE DIAGRAM.pdf
    ├── state_machine_siwarga.pdf
    ├── Sistem pendataan RT.docx
    ├── Sistem pendataan RT 2.0 .pdf
    ├── Sistem pendataan RT 3.0 .docx
    ├── deployment_siwarga (1).pdf
    └── deployment_web_siwarga.pdf

---

## Desain UI/UX dan Wireframe
Desain antarmuka SIWARGA mencakup rancangan tata letak dan alur halaman aplikasi.

Seluruh rancangan dapat dilihat melalui Figma berikut:
* [Figma — SIWARGA.com](https://www.figma.com/design/KpDXYzw91QE5VxbscqaJHk/SIWARGA.com?node-id=0-1&p=f)

---

## Cara Menjalankan Aplikasi
1. Clone repository:
   `git clone https://github.com/azual-arch/sistem-pendataan-warga-pada-lingkkungan-rt.git`
2. Pindahkan berkas aplikasi ke folder web server lokal (misalnya `htdocs/siwarga` pada XAMPP) dan sesuaikan konfigurasi koneksi database (`config.php` bila sudah tersedia).
3. Impor skema/dump database dari `dbbuild/` ke MySQL/phpMyAdmin.
4. Jalankan Apache & MySQL, lalu akses aplikasi melalui browser (`localhost`).
5. **Deployment / Demo Online:** Status deployment repo sedang berjalan; tautan publik akan diperbarui setelah siap.

---

## Dokumentasi Proyek
| Dokumentasi | Keterangan / Link |
| :--- | :--- |
| Deskripsi Use Case | `Deskripsi_Use_Case_SIWARGA.pdf` |
| Activity Diagram | `Activity_Diagram_SIWARGA.pdf` & `ACTIVITY USE CASE.pdf` |
| Sequence Diagram | `Sequence_Diagram_SIWARGA.pdf` / `SEQUENCE DIAGRAM.pdf` |
| State Diagram | `STATE DIAGRAM.pdf` & `state_machine_siwarga.pdf` |
| Class & Object Diagram | `Class_dan_Object_Diagram_SIWARGA.pdf` |
| Dokumen Pendataan RT | `Sistem pendataan RT.docx`, `Sistem pendataan RT 2.0 .pdf`, `Sistem pendataan RT 3.0 .docx` |
| Deployment Diagram | `deployment_siwarga (1).pdf` & `deployment_web_siwarga.pdf` |
| UI/UX Figma | [SIWARGA.com](https://www.figma.com/design/KpDXYzw91QE5VxbscqaJHk/SIWARGA.com?node-id=0-1&p=f) |

---

## Keamanan
Pastikan akses setiap peran dilindungi autentikasi sesi dan otorisasi yang sesuai. Jangan menyimpan password, kredensial database, API key, atau informasi rahasia di dalam repository publik.

---

## Tim Pengembang
**SIWARGA**

| Nama | NPM |
| :--- | :--- |
| Azual Abhassy | 202343502028 |
| Rizq Very Irawan | 202343502050 |
| Sabril Syahputra | 202343502033 |

---

## Repository
* [GitHub — SIWARGA](https://github.com/azual-arch/sistem-pendataan-warga-pada-lingkkungan-rt)

**SIWARGA**  
Pendataan warga RT lebih rapi dan terorganisir.
