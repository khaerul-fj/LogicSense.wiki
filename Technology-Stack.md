# 🛠️ Technology Stack: LogicSense Visual Platform

Dokumentasi ini merinci perangkat lunak dan pustaka yang digunakan dalam pengembangan LogicSense. Pemilihan stack ini didasarkan pada kebutuhan performa, skalabilitas, dan kemudahan interaksi pengguna (anak-anak).

## 1. Frontend Framework: React.js
* [cite_start]**Alasan**: Mendukung pengembangan berbasis komponen (*component-based*) yang mempermudah pengelolaan antarmuka yang kompleks dan reaktif[cite: 89, 94].
* [cite_start]**Relevansi KP**: Memenuhi kompetensi pembuatan aplikasi yang terstruktur dan penggunaan fitur bahasa pemrograman modern secara maksimal[cite: 89, 94].

## 2. Core Engine: Google Blockly
* **Alasan**: Library standar industri untuk membangun antarmuka pemrograman berbasis blok (visual). [cite_start]Blockly menyediakan API yang kuat untuk kustomisasi blok logika[cite: 94].
* **Fitur Utama**: Drag-and-drop logic, ekspor kode (JavaScript/Python), dan workspace yang fleksibel.

## 3. Library & Tools Pendukung
* [cite_start]**Tailwind CSS**: Digunakan untuk perancangan antarmuka yang estetis dan responsif dengan waktu pengembangan yang efisien[cite: 94].
* **Zustand**: Library manajemen *state* yang ringan untuk mengelola aliran data antara blok logika dan sistem penilaian (LogicSense Matrix).
* **Vite**: Alat build (*build tool*) generasi terbaru untuk memastikan pengalaman pengembangan yang cepat dan efisien.

## 4. Deployment & Version Control
* [cite_start]**GitHub Pages / Vercel**: Platform hosting untuk mempublikasikan proyek agar dapat diakses oleh dosen penguji selama seminar hasil[cite: 94, 180].
* [cite_start]**GitHub**: Digunakan sebagai sistem kontrol versi dan pusat dokumentasi (Wiki & Projects)[cite: 212].

---
*Catatan: Pemilihan tech stack ini mendukung metodologi SDLC dan MDLC yang dibahas pada [[02. Bab II Landasan Teori]].*