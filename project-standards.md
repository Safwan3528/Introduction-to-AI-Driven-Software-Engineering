---
trigger: always_on
description: Piawaian Reka Bentuk Spatial Dark Glassmorphism, 3D Motion, Kod Modular Next.js & TypeScript, Keselamatan, dan Kebenaran Pakej Projek
---

# Piawaian Pembangunan Projek (Project Development Standards)

### 1. Reka Bentuk & Antara Muka (Spatial Dark Glassmorphism & 3D Motion UI/UX)
- **Tema Gelap Spatial:** Gunakan tema Dark Spatial / Obsidian (`#09090B` / `#0F172A`) secara lalai dengan latar belakang *ambient gradient glow* yang melayang lembut.
- **Frosted Glassmorphism:** Gunakan panel kaca lutsinar (`bg-white/5`, `backdrop-blur-xl`, `border-white/10` dan *inner highlight*) bagi kad, borang, dan jadual aset.
- **Kebolehbacaan Teks (High Contrast):** Pastikan nisbah kontras teks sentiasa tinggi (minimum 4.5:1) di atas permukaan kaca lutsinar menggunakan warna `text-slate-100`, `text-slate-300`, dan aksen Cyan/Indigo bercahaya.
- **3D Interactive & Micro-interactions:** Gunakan pustaka `motion/react` (Motion) untuk mikro-interaksi, kecondongan 3D (*3D tilt hover*) mengikut kursor, dan animasi kemasukan berperingkat (*staggered entrance*) tanpa menjejaskan prestasi pelayar.

### 2. Struktur Kod & Seni Bina Next.js + TypeScript
- Gunakan **TypeScript** secara ketat (`strict mode`). Elakkan penggunaan jenis `any` dan wajib menakrifkan `interface` atau `type` di dalam `src/types/`.
- Patuhi konvensyen **Next.js App Router**: asingkan peranan *Server Components* dan `'use client'` *Client Components* secara berdisiplin.
- Gunakan Next.js Route Handlers (`src/app/api/.../route.ts`) untuk semua interaksi data backend dan pastikan pengurusan keadaan (*state management*) di frontend diselaraskan dengan API.

### 3. Polisi Keselamatan & Privasi
- **DILARANG SAMA SEKALI** meletakkan kunci API (*API Keys*), kata laluan, atau rahsia perkhidmatan secara terdedah (*hardcoded*) dalam kod.
- Gunakan fail `.env.example` untuk menandakan pemboleh ubah persekitaran yang diperlukan.
- Pastikan semua input pengguna disanitasi dan divalidasi pada *API Routes* sebelum disimpan untuk mengelakkan serangan Cross-Site Scripting (XSS) dan pemalsuan data.

### 4. Kebenaran Pelaksanaan Terminal & Pakej
- Ejen **MUSTAHIL** memasang sebarang pakej NPM baru (`npm install`) atau kebergantungan luaran tanpa meminta kelulusan eksplisit daripada pengguna terlebih dahulu dalam panel interaksi.
- Jangan padam fail sedia ada tanpa membuat pengesahan terlebih dahulu.
