# Product Requirements Document (PRD)
## Tajuk Projek: Sistem Pengurusan Aset & Inventori Spatial Glassmorphism & 3D Interactive (Asset Tracker Next.js)

### 1. Objektif Produk
Menyediakan aplikasi web Full-Stack (Next.js App Router) bergaya Futuristic Spatial Dark Glassmorphism & 3D Interactive yang pantas, mesra pengguna, dan intuitif untuk membolehkan pengguna memantau, menambah, mengemas kini status, dan menapis peranti hardware/aset pejabat dengan pengalaman visual moden kelas pertama.

### 2. Pengguna Sasaran
Pengurus IT dan Pentadbir Pejabat yang memerlukan rekod inventori peralatan secara berpusat melalui antaramuka futuristik tanpa kebergantungan kepada helaian kerja (spreadsheet) manual.

### 3. Ciri Utama MVP (Minimum Viable Product)
- **Borang Kaca Lutsinar (Frosted Glass Form):** Membenarkan penginputan Nama Aset, Nombor Siri, Kategori (Laptop, Monitor, Aksesori, Telefon), dan Tarikh Perolehan dengan panel `backdrop-blur-xl` dan mikron-interaksi bercahaya.
- **Senarai & Papan Pemuka 3D Tilt:** Paparan kad statistik 3D Perspective Tilt yang bertindak balas mengikut kursor tetikus, serta 3D Holographic Asset Badge/Showcase di bahagian pengepala.
- **Pengurusan Status:** Kebolehan mengubah status aset secara terus (Aktif, Dalam Penyelenggaraan, Dilupuskan) dengan lencana status bercahaya (*glowing status badge*).
- **Penapisan & Carian Beranimasi:** Kemudahan mencari dan menyaring aset secara masa nyata dengan animasi susun atur automatik via Motion (`motion/react`).
- **Penyimpanan Data Tempatan via API:** Semua data diuruskan melalui Next.js Route Handlers (`/api/assets`) untuk operasi CRUD (GET, POST, PATCH, DELETE) dan disimpan secara berterusan ke dalam fail tempatan `data/assets.json`.
- **Eksport Data:** Butang eksport bergaya kaca untuk memuat turun keseluruhan senarai inventori dalam format CSV.

### 4. Keperluan Teknikal & Antara Muka (UI/UX)
- **Teknologi:** Next.js (App Router), TypeScript, Tailwind CSS, Motion (`motion/react`) untuk animasi fizik & 3D tilt, Lucide React (ikon).
- **Reka Bentuk Visual (Aesthetic Direction):** Tema Dark Spatial / Obsidian (`#09090B` / `#0F172A`) dengan latar belakang ambient glowing mesh orbs (Indigo, Cyan, Violet) yang bergerak perlahan. Permukaan Frosted Glassmorphism (`bg-white/5`, `backdrop-blur-xl`, `border-white/10`, inner highlight) dengan kad 3D perspective tilt mengikut pergerakan kursor.
- **Struktur Kod:** Terbahagi secara kemas mengikut seni bina Next.js: `src/types/asset.ts`, `src/app/api/assets/route.ts`, `src/components/AssetForm.tsx`, `src/components/AssetTable.tsx`, `src/components/StatsCards.tsx`, `src/components/HolographicShowcase.tsx`, dan `src/app/page.tsx`.

### 5. Kriteria Kejayaan (Acceptance Criteria)
- Pengguna boleh menambah aset baharu dan melihatnya serta-merta dalam jadual kaca dengan animasi kemasukan yang lancar tanpa *reload*.
- Data kekal wujud dalam fail `data/assets.json` melalui API backend walaupun pelayar atau pelayan dimuat semula.
- Kesan 3D tilt dan mikro-interaksi kursor berjalan lancar (60fps) dengan kontras teks yang tinggi dan mudah dibaca.
- Fail CSV yang dimuat turun mengandungi data paling terkini dengan struktur format yang betul.
