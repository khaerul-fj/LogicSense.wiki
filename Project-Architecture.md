# 🏗️ Project Architecture: LogicSense

Dokumentasi ini menjelaskan struktur direktori dan aliran data sistem untuk memastikan pengembangan yang terorganisir.

## 1. Struktur Direktori (Folder Structure)

```text
logicsense-project/
├── public/              # Aset statis (ikon, gambar ramah anak)
├── src/
│   ├── assets/          # Gambar dan gaya global (Tailwind)
│   ├── components/      # Komponen UI reusable (Button, Navbar)
│   ├── core/
│   │   ├── blocks/      # Definisi Custom Blocks (LogicSense Blocks)
│   │   ├── generator/   # Logika translasi blok ke kode
│   │   └── toolbox/     # Konfigurasi kategori blok visual
│   ├── hooks/           # Custom React hooks
│   ├── store/           # State Management (Zustand/Logic Matrix)
│   ├── views/           # Halaman utama (Workspace Area)
│   └── App.js           # Entry point aplikasi
├── package.json         # Daftar dependency library
└── README.md            # Dokumentasi singkat repositori
```

## 2. Aliran Data (Data Flow)
Sistem menggunakan pola aliran data satu arah (Unidirectional Data Flow) untuk memastikan sinkronisasi antara Workspace visual dan sistem penilaian:

1. **Workspace Action**: User (anak-anak) melakukan drag-and-drop blok di editor.
2. **Event Listener**: Blockly Workspace mendeteksi perubahan dan memicu fungsi `onWorkspaceChange`.
3. **Serialization**: Susunan blok dikonversi menjadi format JSON/XML untuk disimpan atau menjadi kode JavaScript untuk dieksekusi.
4. **State Update**: Data hasil konversi dikirim ke **Zustand Store** (State Management).
5. **Matrix Evaluation**: Mesin LogicSense membandingkan kode tersebut dengan matriks indikator kognitif untuk memberikan skor/feedback.
6. **UI Reflection**: Hasil evaluasi ditampilkan kembali ke user melalui komponen `PreviewPanel`.

## 3. Integrasi Metodologi (SDLC & MDLC)
Arsitektur ini dirancang untuk mendukung dua metode utama:
* **MDLC**: Mengelola aset visual dan interaksi pada level komponen UI (`src/components`).
* **SDLC**: Menjamin alur pengkodean dan logika inti pada level core engine (`src/core`).