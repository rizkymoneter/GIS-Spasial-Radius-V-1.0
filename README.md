# GIS Spatial Checker — Dokumentasi Teknis v1.0

> Aplikasi desktop WPF (.NET 10) untuk analisis kedekatan spasial berbasis radius antara dua kelompok titik geografis.

---

## Daftar Isi

1. [Ringkasan Proyek](#1-ringkasan-proyek)
2. [Arsitektur & Stack Teknologi](#2-arsitektur--stack-teknologi)
3. [Struktur Direktori](#3-struktur-direktori)
4. [Model Data](#4-model-data)
5. [Services](#5-services)
   - [SpatialService](#51-spatialservice)
   - [FileService](#52-fileservice)
6. [ViewModel — MainViewModel](#6-viewmodel--mainviewmodel)
7. [View — MainWindow](#7-view--mainwindow)
8. [Alur Kerja Aplikasi](#8-alur-kerja-aplikasi)
9. [Format File Input](#9-format-file-input)
10. [Format File Output](#10-format-file-output)
11. [NuGet Dependencies](#11-nuget-dependencies)
12. [Cara Build & Menjalankan](#12-cara-build--menjalankan)
13. [Catatan Desain & Trade-offs](#13-catatan-desain--trade-offs)

---

## 1. Ringkasan Proyek

**GIS Spatial Checker** adalah aplikasi desktop Windows yang memungkinkan pengguna untuk:

- Mengimport dua kelompok titik koordinat GPS — disebut **Entity A** dan **Entity B**
- Menetapkan **radius dalam meter**
- Menjalankan analisis **Nearest Neighbor**: setiap titik di Entity A dicocokkan ke titik **terdekat** di Entity B menggunakan formula Haversine
- Menampilkan hasil pada **peta interaktif** (OpenStreetMap) dan **tabel data**
- Mengekspor hasil ke format **CSV** atau **Excel (.xlsx)**

**Use case utama:** validasi spasial seperti mengecek apakah lokasi-lokasi di dataset A berada dalam radius tertentu dari lokasi-lokasi di dataset B (contoh: merchant vs. outlet, tower vs. rumah pelanggan, ATM vs. kantor cabang).

---

## 2. Arsitektur & Stack Teknologi

```
┌─────────────────────────────────────────────────┐
│                  WPF Application                │
│  ┌──────────┐   ┌─────────────────┐   ┌──────┐  │
│  │  View    │◄──│   ViewModel     │──►│Model │  │
│  │ (XAML)   │   │ (MainViewModel) │   │      │  │
│  └──────────┘   └────────┬────────┘   └──────┘  │
│                          │                      │
│             ┌────────────┴────────────┐          │
│             │                        │          │
│     ┌───────┴──────┐       ┌─────────┴──────┐   │
│     │ SpatialService│       │  FileService   │   │
│     │ (Haversine,  │       │ (CSV, Excel    │   │
│     │  Parallel)   │       │  Import/Export)│   │
│     └──────────────┘       └────────────────┘   │
└─────────────────────────────────────────────────┘
```

| Komponen | Teknologi |
|---|---|
| Framework UI | WPF (.NET 10, `net10.0-windows`) |
| Pattern | MVVM (Model-View-ViewModel) |
| MVVM Toolkit | CommunityToolkit.Mvvm 8.3.2 |
| Peta | Mapsui 5.0.0-beta.1 + Mapsui.Tiling |
| Tile Provider | OpenStreetMap (via Mapsui) |
| Excel I/O | EPPlus 7.3.2 |
| CSV I/O | CsvHelper 33.0.1 |
| Koordinat | WGS84 (input) → EPSG:3857 Web Mercator (render peta) |

---

## 3. Struktur Direktori

```
GIS-Spasial-Radius-V-1.0-main/
├── 00. CODE PROJECT.sln               # Solution file Visual Studio
└── GISSpatialChecker/
    ├── GISSpatialChecker.csproj       # Project file & NuGet references
    ├── App.xaml / App.xaml.cs         # Entry point aplikasi WPF
    ├── AssemblyInfo.cs                # Assembly metadata
    │
    ├── Models/
    │   ├── EntityPoint.cs             # Model titik koordinat
    │   └── SpatialResult.cs           # Model hasil pengecekan per pasangan
    │
    ├── Services/
    │   ├── SpatialService.cs          # Logika Haversine + Nearest Neighbor + Progress
    │   └── FileService.cs             # Import CSV/Excel, Export CSV/Excel, Template
    │
    ├── ViewModels/
    │   └── MainViewModel.cs           # Semua state, commands, dan map logic
    │
    ├── Views/
    │   ├── MainWindow.xaml            # Layout UI dark-mode 1200×750
    │   └── MainWindow.xaml.cs         # Code-behind (binding NavigateToCallback)
    │
    └── Helpers/
        └── InverseBoolToVisibilityConverter.cs  # WPF value converter
```

---

## 4. Model Data

### 4.1 `EntityPoint`

Merepresentasikan satu titik koordinat dari file input.

```csharp
namespace GISSpatialChecker.Models
{
    public class EntityPoint
    {
        public string Id          { get; set; }   // Identifier unik (dari kolom "id" atau auto-generated)
        public string Name        { get; set; }   // Nama tampilan (dari kolom "name")
        public string Group       { get; set; }   // "A" atau "B" — ditentukan saat import
        public double Latitude    { get; set; }   // Koordinat lintang (WGS84)
        public double Longitude   { get; set; }   // Koordinat bujur (WGS84)
        public string Description { get; set; }   // Keterangan opsional
    }
}
```

### 4.2 `SpatialResult`

Hasil perbandingan antara satu titik Entity A dengan titik Entity B terdekatnya.

```csharp
namespace GISSpatialChecker.Models
{
    public class SpatialResult
    {
        // Entity A
        public string EntityAId   { get; set; }
        public string EntityAName { get; set; }
        public double EntityALat  { get; set; }
        public double EntityALon  { get; set; }

        // Entity B (titik terdekat)
        public string EntityBId   { get; set; }
        public string EntityBName { get; set; }
        public double EntityBLat  { get; set; }
        public double EntityBLon  { get; set; }

        // Hasil kalkulasi
        public double JarakMeter      { get; set; }
        public double RadiusSetting   { get; set; }

        // Computed properties
        public bool   DalamRadius     => JarakMeter <= RadiusSetting;
        public string Status          => DalamRadius ? "✅ DALAM" : "❌ LUAR";
        public string JarakFormatted  => $"{JarakMeter:F2} m";
    }
}
```

---

## 5. Services

### 5.1 `SpatialService`

Bertanggung jawab atas semua kalkulasi geospasial.

#### `HitungJarak(lat1, lon1, lat2, lon2) → double`

Menghitung jarak antara dua koordinat menggunakan **Formula Haversine**:

```
a = sin²(Δlat/2) + cos(lat1) · cos(lat2) · sin²(Δlon/2)
c = 2 · atan2(√a, √(1−a))
d = R · c          (R = 6,371,000 meter)
```

Hasil dalam **meter**. Akurat untuk jarak pendek hingga menengah di permukaan bumi.

#### `CekSpasial(listA, listB, radiusMeter, progress, cancellationToken) → SpatialSummary`

Algoritma inti: **Nearest Neighbor** dengan eksekusi paralel.

```
Untuk setiap titik A ∈ listA:
    minJarak = ∞
    nearest  = null
    Untuk setiap titik B ∈ listB:
        jarak = HitungJarak(A, B)
        Jika jarak < minJarak:
            minJarak = jarak
            nearest  = {A, B, jarak}
    Tambahkan nearest ke results
```

**Fitur teknis:**
- Menggunakan `Parallel.ForEach` dengan `MaxDegreeOfParallelism = Environment.ProcessorCount`
- Thread-safe via `ConcurrentBag<SpatialResult>` dan `Interlocked.Increment`
- Support `CancellationToken` untuk pembatalan proses di tengah jalan
- Progress reporting via `IProgress<ProgressInfo>` setiap ~300ms

**Kompleksitas:** O(|A| × |B|) — untuk dataset besar, pertimbangkan optimasi spatial index (R-Tree/KD-Tree) pada versi mendatang.

#### `SpatialSummary`

Return type dari `CekSpasial`, berisi:

| Field | Tipe | Keterangan |
|---|---|---|
| `HasilDalam` | `List<SpatialResult>` | Semua hasil (dalam & luar radius) |
| `TotalKombinasi` | `long` | Jumlah titik A yang diproses |
| `CountDalam` | `long` | Jumlah pasangan dalam radius |
| `CountLuar` | `long` | Jumlah pasangan luar radius |

#### `ProgressInfo`

Objek progress yang di-report ke UI setiap ~300ms:

| Property | Keterangan |
|---|---|
| `Current` / `Total` | Kemajuan saat ini / total titik A |
| `Percentage` | Persentase (0–100) |
| `Elapsed` / `EstimatedRemaining` | Waktu berlalu / estimasi sisa |
| `Rate` | Kecepatan pemrosesan (titik/detik) |
| `CountDalam` / `CountLuar` | Running count status |

---

### 5.2 `FileService`

Mengelola semua operasi file: import, export, dan template.

#### Import CSV — `ImportCsv(filePath, group)`

- **Auto-detect delimiter:** membaca baris pertama, jika mengandung `;` maka pakai `;`, selain itu pakai `,`
- **BOM handling:** strip karakter BOM (`\uFEFF`, `\u200B`) secara otomatis
- **Kolom yang dibaca:** `id`, `name`, `latitude`, `longitude`, `description` (case-insensitive, auto-trim)
- **Koordinat:** mengganti koma desimal (`,`) dengan titik (`.`) untuk kompatibilitas format lokal
- **Fallback:** jika `id` kosong → auto-generate `"A1"`, `"A2"`, dst; jika `name` kosong → pakai `id`
- **Error tolerant:** baris yang gagal diparse di-skip tanpa menghentikan import

#### Import Excel — `ImportExcel(filePath, group)`

- Membaca worksheet pertama dari file `.xlsx` menggunakan **EPPlus**
- Header dibaca dari baris 1 (case-insensitive)
- Kolom: `id`, `name`, `latitude`, `longitude`, `description`
- Sama seperti CSV: fallback ID/Name otomatis, baris error di-skip

#### Export CSV — `ExportCsv(results, filePath)`

Output kolom: `Entity A`, `Lat A`, `Lon A`, `Entity B`, `Lat B`, `Lon B`, `Jarak (m)`, `Radius Setting (m)`, `Status`

Nilai kolom `Entity A` / `Entity B` menggunakan **ID** (bukan Name) agar mudah di-VLOOKUP di spreadsheet.

#### Export Excel — `ExportExcel(results, filePath)`

Sama dengan CSV namun dengan formatting Excel:
- Header row: bold, background **steel blue** (#4682B4), teks putih
- Baris **DALAM** radius: background hijau muda (`#C6EFCE`)
- Baris **LUAR** radius: background merah muda (`#FFC7CE`)
- Auto-fit column width

#### Template CSV — `BuatTemplateCsv(filePath)`

Membuat file template dengan header dan 2 contoh baris data (koordinat area Surabaya):

```
Id,Name,Latitude,Longitude,Description
A1,Entity A1,-7.3313865026188445,112.73283711961221,Contoh titik 1
A2,Entity A2,-7.3308331638129935,112.73286930611975,Contoh titik 2
```

---

## 6. ViewModel — `MainViewModel`

Inherits dari `ObservableObject` (CommunityToolkit.Mvvm). Semua property menggunakan source generator `[ObservableProperty]`.

### State Properties

| Property | Tipe | Keterangan |
|---|---|---|
| `RadiusMeter` | `double` | Radius cek spasial dalam meter (default: 100) |
| `StatusBar` | `string` | Pesan status di bagian bawah window |
| `JumlahA` / `JumlahB` | `string` | Jumlah titik yang diimport |
| `JumlahDalam` / `JumlahLuar` | `string` | Hasil count setelah analisis |
| `IsLoading` | `bool` | Flag proses berjalan (menonaktifkan tombol export) |
| `IsProcessing` | `bool` | Flag proses cek spasial berjalan (menampilkan progress bar) |
| `ProgressValue` | `double` | Nilai progress bar (0–100) |
| `ProgressText` / `EtaText` / `RateText` | `string` | Teks info progress |

### Commands (RelayCommand)

| Command | Fungsi |
|---|---|
| `ImportEntityACommand` | Buka file dialog → import CSV/Excel sebagai Entity A |
| `ImportEntityBCommand` | Buka file dialog → import CSV/Excel sebagai Entity B |
| `CekSpasialCommand` | Jalankan analisis Nearest Neighbor (async, dengan progress) |
| `BatalkanProsesCommand` | Kirim `CancellationToken` untuk membatalkan proses |
| `ExportExcelCommand` | Export hasil ke `.xlsx` (disabled jika belum ada hasil) |
| `ExportCsvCommand` | Export hasil ke `.csv` (disabled jika belum ada hasil) |
| `DownloadTemplateCommand` | Simpan template CSV ke lokasi pilihan user |
| `ResetCommand` | Reset semua data, hasil, dan layer peta |

### Map Management

- `MapControl` (tipe `Mapsui.Map`) dibuat sekali di constructor
- Layer ditambahkan: OpenStreetMap tiles → `_layerRadius` (WritableLayer) → `_layerA` → `_layerB`
- Koordinat dikonversi dari **WGS84 → EPSG:3857 (Web Mercator)** via `SphericalMercator.FromLonLat()`
- Menggunakan `MemoryProvider`: semua titik disimpan di memory, Mapsui hanya render titik yang visible di viewport — efisien untuk dataset besar
- Navigasi otomatis ke tengah semua data setelah import
- `NavigateToCallback` adalah `Action<double, double, int>` yang di-set dari code-behind View (karena `Navigator` ada di `MapControl` UI, bukan di model `Map`)

### Style Marker Peta

| Layer | Warna | Deskripsi |
|---|---|---|
| Entity A | Biru (`#1E90FF`) | Titik semi-transparan dengan outline putih |
| Entity B | Oranye (`#FF8C00`) | Titik semi-transparan dengan outline putih |

---

## 7. View — `MainWindow`

### Spesifikasi

- Ukuran: **1200 × 750 px**, `WindowStartupLocation="CenterScreen"`
- Tema: **Dark mode** (background `#1E1E2E`)
- Title: `🗺️ GIS Spatial Checker`

### Layout Panel Kiri (Kontrol)

```
┌─────────────────────────────────┐
│  📁 Import Entity A  [tombol]   │
│  Jumlah: N titik                │
│─────────────────────────────────│
│  📁 Import Entity B  [tombol]   │
│  Jumlah: N titik                │
│─────────────────────────────────│
│  Radius: [____100____] meter    │
│─────────────────────────────────│
│  [🔍 Cek Spasial]  [⛔ Batal]  │
│─────────────────────────────────│
│  Progress Bar                   │
│  Progress% / ETA / Rate         │
│─────────────────────────────────│
│  Dalam Radius: N                │
│  Luar Radius:  N                │
│─────────────────────────────────│
│  [📊 Export Excel] [📄 Export CSV] │
│  [📥 Template CSV] [🔄 Reset]   │
└─────────────────────────────────┘
```

### Layout Panel Kanan (Data & Peta)

```
┌─────────────────────────────────┐
│  [Tab: Peta]  [Tab: Tabel]      │
├─────────────────────────────────┤
│  Peta OpenStreetMap (Mapsui)    │
│  - Titik biru  = Entity A       │
│  - Titik oranye = Entity B      │
├─────────────────────────────────┤
│  DataGrid hasil                 │
│  Entity A | Lat A | Lon A |     │
│  Entity B | Lat B | Lon B |     │
│  Jarak (m) | Radius | Status   │
└─────────────────────────────────┘
```

### Button Styles (XAML Resource)

| Style Key | Warna | Digunakan untuk |
|---|---|---|
| `BtnPrimary` | Biru `#4C8BF5` | Import, Cek Spasial |
| `BtnSuccess` | Hijau `#27AE60` | Export Excel/CSV |
| `BtnDanger` | Merah `#E74C3C` | Batal, Reset |
| `BtnWarning` | Oranye `#E67E22` | Download Template |

### Converter

`InverseBoolToVisibilityConverter` — mengkonversi `bool` ke `Visibility`:
- `true` → `Collapsed`
- `false` → `Visible`

Digunakan untuk menyembunyikan/menampilkan elemen berdasarkan `IsProcessing` secara terbalik.

---

## 8. Alur Kerja Aplikasi

```
1. START
   │
   ▼
2. Import Entity A (CSV/Excel)
   └─ FileService.ImportCsv() / ImportExcel()
   └─ Validasi & parsing koordinat
   └─ RefreshMap() → tampilkan titik biru di peta
   │
   ▼
3. Import Entity B (CSV/Excel)
   └─ Sama seperti Entity A
   └─ RefreshMap() → tampilkan titik oranye di peta
   │
   ▼
4. Set Radius (meter)
   │
   ▼
5. Klik "Cek Spasial"
   └─ Validasi: A dan B harus ada data
   └─ SpatialService.CekSpasial() [background thread, parallel]
       ├─ Untuk setiap titik A → cari titik B terdekat (Haversine)
       ├─ Bandingkan jarak vs. radius → DALAM / LUAR
       └─ Progress report setiap 300ms ke UI
   │
   ▼
6. Tampilkan Hasil
   └─ DataGrid: semua pasangan A↔B terdekat + status
   └─ Counter: Dalam N | Luar N
   └─ StatusBar: ringkasan
   │
   ▼
7. Export (opsional)
   └─ Excel (.xlsx) dengan color coding
   └─ CSV untuk processing lanjutan / VLOOKUP
   │
   ▼
8. Reset (opsional) → kembali ke langkah 2
```

---

## 9. Format File Input

### Kolom yang Dikenali

| Nama Kolom | Wajib | Keterangan |
|---|---|---|
| `latitude` | ✅ Ya | Koordinat lintang (decimal degrees, WGS84) |
| `longitude` | ✅ Ya | Koordinat bujur (decimal degrees, WGS84) |
| `id` | ❌ Opsional | Identifier unik; jika kosong: auto `A1`, `A2`, ... |
| `name` | ❌ Opsional | Nama tampilan; jika kosong: pakai `id` |
| `description` | ❌ Opsional | Keterangan bebas |

> **Note:** Header kolom bersifat **case-insensitive** dan **auto-trim whitespace**.

### Contoh CSV

```csv
Id,Name,Latitude,Longitude,Description
TOKO001,Toko Sinar Jaya,-7.2575,112.7521,Surabaya Pusat
TOKO002,Toko Maju Bersama,-7.2610,112.7480,Surabaya Selatan
```

### Contoh CSV (format koma desimal — didukung)

```csv
Id;Name;Latitude;Longitude
OL001;Outlet A;-7,2575;112,7521
OL002;Outlet B;-7,2610;112,7480
```

### Contoh Excel (.xlsx)

Baris 1 = header, baris 2 dst = data. Sheet pertama yang dibaca.

---

## 10. Format File Output

### CSV Output

```
Entity A,Lat A,Lon A,Entity B,Lat B,Lon B,Jarak (m),Radius Setting (m),Status
TOKO001,-7.2575,112.7521,OUTLET01,-7.2580,112.7525,68.42,100,DALAM
TOKO002,-7.2610,112.7480,OUTLET03,-7.2650,112.7490,451.23,100,LUAR
```

### Excel Output

9 kolom dengan formatting:
- Header: background biru, bold, teks putih
- Baris DALAM: background hijau muda
- Baris LUAR: background merah muda
- Nama file default: `Hasil_SpatialCheck_YYYYMMDD_HHmmss.xlsx`

---

## 11. NuGet Dependencies

| Package | Versi | Fungsi |
|---|---|---|
| `Mapsui` | 5.0.0-beta.1 | Core library peta |
| `Mapsui.Wpf` | 5.0.0-beta.1 | WPF control untuk peta |
| `Mapsui.Tiling` | 5.0.0-beta.1 | OpenStreetMap tile layer |
| `EPPlus` | 7.3.2 | Baca/tulis file Excel (.xlsx) |
| `CsvHelper` | 33.0.1 | Baca/tulis file CSV |
| `CommunityToolkit.Mvvm` | 8.3.2 | MVVM source generator (`[ObservableProperty]`, `[RelayCommand]`) |

> EPPlus dikonfigurasi dengan `LicenseContext.NonCommercial` (gratis untuk penggunaan non-komersial).

---

## 12. Cara Build & Menjalankan

### Prerequisites

- Visual Studio 2022+ atau Rider
- .NET 10 SDK (`net10.0-windows`)
- Windows OS (karena `UseWPF=true` dan `Microsoft.Win32`)

### Langkah Build

```bash
# Clone atau extract repository
cd GIS-Spasial-Radius-V-1.0-main

# Restore NuGet packages
dotnet restore "00. CODE PROJECT.sln"

# Build
dotnet build "00. CODE PROJECT.sln" --configuration Release

# Jalankan
dotnet run --project GISSpatialChecker/GISSpatialChecker.csproj
```

Atau buka `00. CODE PROJECT.sln` di Visual Studio dan tekan **F5**.

---

## 13. Catatan Desain & Trade-offs

### ✅ Keputusan yang Baik

- **Parallel.ForEach** — sangat efektif untuk dataset A yang besar; memanfaatkan semua core CPU
- **ConcurrentBag** — thread-safe tanpa locking manual untuk akumulasi hasil paralel
- **MemoryProvider (Mapsui)** — data disimpan sekali di memory, render hanya viewport yang visible → seperti prinsip QGIS, efisien untuk jutaan titik
- **NavigateToCallback** — pemisahan yang tepat antara View (Navigator) dan ViewModel (koordinat)
- **Auto-detect delimiter CSV** — menghindari error umum format `;` vs `,`
- **BOM stripping** — menangani file CSV yang disimpan dari Excel/Windows dengan benar

### ⚠️ Keterbatasan & Saran Pengembangan

| Keterbatasan | Saran v2.0 |
|---|---|
| Kompleksitas O(|A|×|B|) — lambat untuk dataset sangat besar (>100k titik per grup) | Implementasi KD-Tree atau R-Tree sebagai spatial index |
| Nearest Neighbor saja — tidak ada opsi "semua B dalam radius A" | Tambahkan mode: Nearest Only / All Within Radius |
| Tidak ada validasi range koordinat | Validasi lat ∈ [-90, 90] dan lon ∈ [-180, 180] |
| Progress update setiap 300ms bisa tidak akurat untuk dataset kecil | Adaptive throttle berdasarkan total data |
| Tidak ada preview peta untuk hasil (radius circle) | Render `_layerRadius` dengan lingkaran radius per titik A |
| File template hanya CSV | Tambahkan template Excel |

---

*Dokumentasi ini dibuat berdasarkan analisis source code repository `GIS-Spasial-Radius-V-1.0-main`. Versi: 1.0 | Tanggal: April 2026*
