# NiceDash — Admin Dashboard Template

Template admin dashboard modern, responsif, dan ringan berbasis **Bootstrap 5.3** dengan tema hijau emerald (`#165d4b`). Dirancang siap pakai untuk integrasi backend seperti **Laravel Blade** dengan dukungan DataTables, Chart.js, Parsley.js, Select2, SweetAlert2, dan Font Awesome CDN.

---

## Fitur Utama

- **Responsif & Modern**: Sidebar dapat di-collapse di desktop (tersimpan di `localStorage`) dan otomatis menjadi drawer di perangkat mobile.
- **Dashboard Analytics (`index.html`)**:
  - Hero welcome banner & Key Insights card dengan segmented progress bar.
  - Grafik interaktif **Chart.js** (*Website Visits* stacked bar chart dengan filter tahun & *Current Visits* donut chart).
  - KPI summary cards & modal konfirmasi **Sign Out** (`#signOutModal`).
- **Manajemen User (`user.html`)**:
  - Tabel berbingkai terintegrasi **DataTables 2 (Bootstrap 5)** dengan bahasa Indonesia, pencarian, sorting, dan paginasi.
  - Kolom aksi menggunakan tombol icon **Ubah** (link) dan **Hapus** (modal konfirmasi).
- **Form Tambah / Ubah User (`tambah-user.html`)**:
  - Validasi client-side menggunakan **Parsley.js** (`.form`) terintegrasi dengan style validasi Bootstrap 5 (`is-valid` / `is-invalid`).
  - Toggle show/hide password dengan icon Font Awesome.
- **Halaman Login (`login.html`)**:
  - Tata letak split-card responsif dengan fitur toggle show/hide password.
- **SEO & Kontras Tinggi**:
  - Seluruh halaman sudah dilengkapi `meta description`, `meta keywords`, `meta author`, dan `favicon` (`logo.png`).
  - Kontras latar, border card, dan shadow berlapis agar tetap jelas di monitor berkontras rendah.

---

## Struktur Proyek

```text
template-web-2/
├── index.html          # Halaman Dashboard Analytics (sekaligus referensi CDN & modal Sign Out)
├── user.html           # Halaman Manajemen User (DataTables)
├── tambah-user.html    # Halaman Form Tambah / Ubah User (Parsley.js)
├── login.html          # Halaman Login
├── logo.png            # Logo & favicon aplikasi
├── css/
│   └── style.css       # Custom stylesheet tema NiceDash
└── js/
    ├── app.js          # Script utama (sidebar, tooltips, Chart.js, auto-init DataTables)
    ├── users.js        # Handler modal konfirmasi hapus pada preview statis user.html
    ├── user-form.js    # Toggle show/hide password pada tambah-user.html
    └── login.js        # Toggle show/hide password pada login.html
```

---

## Library & CDN yang Digunakan

| Library | Versi | Kegunaan |
| --- | --- | --- |
| **Bootstrap** | 5.3.3 | Grid system, komponen UI, modal, dropdown, form |
| **Font Awesome** | 6.7.2 | Seluruh icon antarmuka |
| **Plus Jakarta Sans** | Google Fonts | Tipografi utama |
| **jQuery** | 3.7.1 | Dependensi DataTables, Parsley.js, dan Select2 |
| **DataTables (BS5)** | 2.2.1 | Pencarian, sorting, dan paginasi tabel |
| **Chart.js** | 4.4.4 | Grafik batang bertumpuk & donut chart |
| **Parsley.js** | 2.9.2 | Validasi form client-side |
| **Select2 (BS5 Theme)** | 4.2.0 / 1.3.0 | Select box interaktif dengan pencarian |
| **SweetAlert2** | 11.26.26 | Notifikasi flash session (siap pakai di Laravel) |

---

## Panduan Class Reusable (Integrasi Laravel)

Beberapa komponen sudah dibuat **general** agar mudah dipakai ulang di berbagai halaman Blade:

### 1. DataTables Otomatis (`.datatable`)
Inisialisasi DataTables berada di `js/app.js`. Cukup tambahkan class `datatable` pada tabel mana pun:

```html
<table class="table table-bordered dash-table datatable align-middle w-100"
  data-search-placeholder="Cari data..." data-page-length="10">
  <thead>
    <tr>
      <th>No</th>
      <th>Nama</th>
      <th class="text-center no-sort">Aksi</th>
    </tr>
  </thead>
  <tbody>
    ...
  </tbody>
</table>
```

- `data-search-placeholder` *(opsional)*: Mengubah placeholder kotak pencarian.
- `data-page-length` *(opsional)*: Mengatur jumlah baris per halaman (default `10`).
- Class `no-sort` pada `<th>`: Menonaktifkan sorting & pencarian pada kolom tertentu (misal kolom **Aksi**).

### 2. Validasi Form Parsley.js (`.form`)
Tambahkan class `form` dan atribut `novalidate` pada `<form>` beserta aturan Parsley pada input:

```html
<form class="form dash-form" action="{{ route('users.store') }}" method="POST" novalidate>
  @csrf
  <input type="text" class="form-control" name="nama" required
    data-parsley-required-message="Nama lengkap wajib diisi." />
</form>
```

### 3. Select2 (`.select2-default`)
Tambahkan class `select2-default` pada elemen `<select>` yang ingin menggunakan Select2 dengan tema Bootstrap 5.

### 4. Preview Upload Gambar (`#upload` / `#upload-2`)
Gunakan input file ber-ID `#upload` dengan elemen `<img id="preview">` (atau `#upload-2` dengan `#preview-2`) untuk pratinjau gambar otomatis.

---

## Cara Menjalankan

Karena template ini berbasis HTML, CSS, dan JavaScript statis dengan CDN:

1. Pastikan komputer terhubung ke internet (untuk memuat aset CDN).
2. Buka langsung `index.html`, `user.html`, `tambah-user.html`, atau `login.html` di browser, atau jalankan menggunakan ekstensi **Live Server**.
