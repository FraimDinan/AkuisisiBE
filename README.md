# Akuisisi Barang Bukti Elektronik (BE) — Live Response Windows

Panduan *copy-paste* PowerShell (+ FTK Imager) untuk akuisisi **live** (sistem masih menyala) pada perangkat Windows: data volatile (waktu, jaringan, sesi, proses), memori (RAM), log sistem, hash, dan salinan Master/Working beserta verifikasinya.

> **Cara pakai singkat:** jalankan Langkah 1 s.d. 12 **berurutan**, di **satu jendela PowerShell yang sama** (jangan ditutup). Setiap blok kode cukup di-*copy* utuh lalu di-*paste* ke PowerShell dan tekan **Enter**. Langkah yang dikerjakan di **FTK Imager** (GUI) ditandai 🖱️ dan disajikan sebagai tabel isian.

| Identitas dokumen | |
|---|---|
| Penyusun | Direktorat Penelusuran dan Pengamanan Aset |
| Jenis akuisisi | *Live response* — sistem Windows masih menyala |
| Sumber materi | Modul 1B Hands On Live Acquisition (Program Pelatihan Forensik Digital); penyempurnaan dari skrip *live response* asli |
| Acuan kompetensi | SKKNI Kepmenaker No. 47 Tahun 2022 (Forensik Digital), Unit 006 dan 010 |
| Skenario contoh | Perkara **DF-001**, barang bukti **BE-001** |
| Seri panduan | [AkuisisiBE](https://github.com/FraimDinan/AkuisisiBE) — *live response* · [AkuisisiDisk](https://github.com/FraimDinan/AkuisisiDisk) — *dead acquisition / disk imaging* |
| Versi | 1.3 — 3 Desember 2026 (disesuaikan dengan Modul 1B; perbaikan hasil uji) |

---

## Daftar Isi

1. [Prinsip Dasar](#prinsip-dasar)
2. [Arti Label & Simbol](#arti-label--simbol)
3. [Skenario Latihan DF-001](#skenario-latihan-df-001)
4. [Persiapan](#persiapan)
5. [Langkah 1 — Buka PowerShell sebagai Administrator](#langkah-1--buka-powershell-sebagai-administrator)
6. [Langkah 2 — Isi Variabel Perkara & Fungsi Bantu](#langkah-2--isi-variabel-perkara--fungsi-bantu)
7. [Langkah 3 — Buat Struktur Folder & Mulai Perekaman](#langkah-3--buat-struktur-folder--mulai-perekaman)
8. [Langkah 4 — Snapshot Volatile Cepat (Waktu, Jaringan, Sesi, Proses)](#langkah-4--snapshot-volatile-cepat-waktu-jaringan-sesi-proses)
9. [Langkah 5 — Siapkan & Hash Tools (FTK Imager / WinPmem)](#langkah-5--siapkan--hash-tools-ftk-imager--winpmem)
10. [Langkah 6 — Akuisisi Memori (RAM)](#langkah-6--akuisisi-memori-ram)
11. [Langkah 7 — Data Volatile Tambahan & Korelasi](#langkah-7--data-volatile-tambahan--korelasi)
12. [Langkah 8 — Akuisisi Data Non-Volatile (Event Log)](#langkah-8--akuisisi-data-non-volatile-event-log)
13. [Langkah 9 — Hash Manifest](#langkah-9--hash-manifest)
14. [Langkah 10 — Paket Logis (ZIP) + Hash](#langkah-10--paket-logis-zip--hash)
15. [Langkah 11 — Salinan Master & Working + Verifikasi](#langkah-11--salinan-master--working--verifikasi)
16. [Langkah 12 — Finalisasi](#langkah-12--finalisasi)
17. [Referensi Cepat](#referensi-cepat)
18. [Struktur Hasil Akhir](#struktur-hasil-akhir)
19. [Formulir](#formulir)
20. [Pemecahan Masalah](#pemecahan-masalah)
21. [Penyesuaian terhadap Modul 1B](#penyesuaian-terhadap-modul-1b)
22. [Perubahan dari Skrip Asli](#perubahan-dari-skrip-asli)
23. [Evaluasi & Knowledge Check](#evaluasi--knowledge-check)
24. [Dasar Hukum & Standar](#dasar-hukum--standar)

---

## Prinsip Dasar

| Prinsip | Penerapan dalam panduan ini |
|---|---|
| **Urutan volatilitas** (RFC 3227, NIST SP 800-86) | Mulai dari waktu sistem, lalu **snapshot cepat** data yang paling cepat berubah (koneksi jaringan, sesi login, proses). Setelah itu **RAM**, data volatile tambahan, dan terakhir log di disk. Snapshot dibatasi pada perintah ringan supaya jejak pada RAM sekecil mungkin. |
| **Minimalkan perubahan pada BE** | Semua hasil disimpan ke **media eksternal steril**, **bukan** ke drive `C:` milik BE. *Tools* dijalankan dari media eksternal, **tidak diinstal** di BE. Menulis ke `C:` dapat menimpa *unallocated space* yang berisi data terhapus. |
| **Integritas (keutuhan)** | Setiap file di-hash **SHA-256** (utama) dan **MD5** (pendamping). Salinan diverifikasi terhadap **hash referensi awal**, bukan hanya terhadap sesama salinan. |
| **Dapat diaudit (*auditability*)** | Seluruh sesi PowerShell direkam (`Start-Transcript`), termasuk waktu mulai/selesai capture RAM, metode, dan kode keluar *tools*. |
| **Dapat diulang (*repeatability*)** | Perintah, versi *tools*, dan hash *tools* dicatat sehingga pemeriksa lain dapat menilai proses yang sama. |

> **Dasar urutan pengambilan:**
> - **RFC 3227 §2.1** menempatkan *routing table, ARP cache, process table, kernel statistics,* dan *memory* pada **tingkat volatilitas yang sama**.
> - **NIST SP 800-86 §5.2.1.3** menyarankan urutan: koneksi jaringan → sesi login → isi memori → proses berjalan → file terbuka → konfigurasi jaringan → waktu OS. Alasannya, koneksi jaringan dapat *time out* atau terputus.
> - **Modul 1B** juga mengambil waktu, proses, dan koneksi (Praktik 2) **sebelum** RAM (Praktik 3).
>
> Urutan di panduan ini mengikuti ketiganya.

> ⚠️ **Keterbatasan yang wajib dicatat di Berita Acara:**
> - Live response **pasti** meninggalkan jejak pada sistem: proses PowerShell, FTK Imager/winpmem, driver memori, dan sebagainya. Catat setiap tindakan beserta **dampak potensialnya** di *acquisition log*.
> - `ipconfig`, `netstat`, dan `tasklist` adalah **binari milik sistem BE**. Pada sistem yang terindikasi *rootkit*, keluarannya bisa dimanipulasi. Analisis citra RAM (mis. dengan Volatility) menjadi pembanding independen.
> - RAM dump **bukan snapshot atomik**: isi memori terus berubah selama capture, dan ukuran file bisa berbeda dari RAM terpasang. Hash dump hanya membuktikan keutuhan **file hasil** sejak dibuat. Hash itu tidak membuktikan bahwa seluruh RAM tersalin atau stabil selama capture.

---

## Arti Label & Simbol

Label dan simbol berikut dipakai seragam di seluruh seri panduan akuisisi. Tidak semua label muncul di setiap panduan.

| Label di PowerShell | Warna | Arti | Tindakan |
|---|---|---|---|
| `[OK]` | Hijau | Pemeriksaan/langkah berhasil | Lanjutkan |
| `[STOP]` | Merah | Syarat tidak terpenuhi | **Jangan lanjut** sebelum diperbaiki |
| `[PERINGATAN]` | Kuning | Ada hal yang perlu diperhatikan, proses masih bisa lanjut | Periksa, lalu catat di Berita Acara |
| `[GAGAL]` | Merah | Satu item gagal diambil, proses tetap berjalan | Catat pesan error-nya |
| `[LEWATI]` | Kuning | Item tidak tersedia/nonaktif di sistem tersebut | Catat di Berita Acara |
| `[INFO]` | Cyan | Informasi pendukung | Baca dan catat bila relevan |
| `[LOG]` | Cyan | Aktivitas tercatat ke log akuisisi | — |
| `MATCH` / `MISMATCH` | Hijau / Merah | Nilai hash sama / berbeda | `MISMATCH`: jangan hapus/timpa hasil; periksa & dokumentasikan |

| Simbol | Arti |
|---|---|
| ✏️ | Ubah isian sebelum blok dijalankan |
| ✅ | Checkpoint: syarat untuk lanjut ke langkah berikutnya |
| ⏳ | Proses memerlukan waktu; jangan diganggu |
| 📝 | Catat nilai/hasil di Berita Acara |
| ⚠️ | Keterbatasan atau risiko yang wajib dipahami |
| 🔴 | Aspek kritis penilaian/pembuktian |
| 🔒 | Data rahasia; batasi akses |
| 💡 | Tips |
| 📌 | Catatan penting tentang artefak |
| 🖱️ | Langkah dikerjakan di aplikasi GUI (bukan PowerShell) |

---

## Skenario Latihan DF-001

| Item | Keterangan |
|---|---|
| **Dugaan** | Penyalinan dokumen internal tanpa izin (skenario simulasi) |
| **Target** | PC host **fisik** Windows 10/11 (**tanpa VM**). Catat RAM fisik aktual, mis. 4 GB |
| **Kondisi** | Menyala, desktop terbuka. Koneksi jaringan aktif. Browser, Notepad, dan Explorer berjalan |
| **Tugas** | Akuisisi data yang relevan dan dokumentasikan setiap tindakan |
| **Batasan** | Hanya dengan otorisasi lab. **Tidak ada** analisis mendalam atau penetapan pelaku |

**Pemetaan Praktik Modul 1B → langkah panduan ini:**

| Praktik Modul 1B | Waktu modul | Langkah di panduan ini |
|---|---|---|
| 1 — Dokumentasi sebelum interaksi, direktori hasil | 13.05–13.15 | Persiapan, Langkah 1–3, [Formulir](#formulir) |
| 2 — Waktu, identitas, proses, koneksi, ARP/DNS, sesi | 13.15–13.35 | **Langkah 4** (snapshot cepat), **Langkah 7** (tambahan & korelasi PID) |
| 3 — Akuisisi memori fisik (FTK Imager / WinPmem) | 13.35–14.00 | Langkah 5–6 |
| 4 — Ekspor Windows Event Logs | 14.00–14.10 | Langkah 8 |
| 5 — Hashing, manifest, kontainer logis | 14.10–14.25 | Langkah 6c, 9, 10, [Referensi Cepat](#referensi-cepat) |
| 6 — Master/working copy, acquisition log, CoC | 14.25–14.40 | Langkah 11–12, [Formulir](#formulir) |

---

## Persiapan

**Topologi praktikum:**

```
[ PC TARGET FISIK (tanpa VM) ]                    [ FORENSIC WORKSTATION ]
  Windows 10/11, RAM aktual        ──► [ Media eksternal E: ] ──►  verifikasi hash, salinan,
  C: = disk sumber (JANGAN ditulis)      ≥ 3 × RAM + log            kontrol akses, serah terima
  PowerShell + tools dari media eksternal
```

> Jangan gunakan **partisi lain pada disk sumber** sebagai media tujuan. `E:` hanyalah contoh.

**Peralatan:**

- [ ] **Media eksternal steril/tersanitasi** (SSD/HDD USB 3.0), diformat **NTFS** (exFAT juga bisa; FAT32 **tidak bisa** menampung file ≥ 4 GiB).
- [ ] Kapasitas media **≥ 3 × kapasitas RAM** BE + ±5 GB untuk log dan margin. Rinciannya: dump asli + Master + Working.
- [ ] Folder `Tools\` di media tersebut berisi minimal satu *tools* akuisisi RAM. **Hash SHA-256-nya sudah dicatat** sejak di kantor/lab.
  - **Opsi A** — FTK Imager versi **portabel** di `Tools\FTK Imager\` (dijalankan dari media eksternal, **tidak diinstal** di BE).
  - **Opsi B** — `winpmem_mini_x64.exe` dari rilis resmi GitHub *Velocidex/WinPmem*.
- [ ] Formulir: dokumentasi kondisi awal, laporan akuisisi, *acquisition log*, *Chain of Custody*, label BE.
- [ ] Kamera untuk dokumentasi layar **sebelum** perangkat disentuh.
- [ ] Jam rujukan (mis. jam ponsel tersinkron jaringan) untuk mencatat **selisih waktu** sistem BE.
- [ ] Untuk pelatihan: cadangan dump RAM latihan, contoh EVTX, dan citra pemulihan PC lab.

**Di TKP, sebelum mengetik apa pun:**

1. Pastikan **otorisasi** (surat perintah/izin lab) dan ruang lingkup.
2. Foto layar, posisi perangkat, kabel, dan perangkat yang terhubung. Isi [Formulir dokumentasi kondisi awal](#formulir): daya/layar, jaringan, RAM, status enkripsi (boleh "belum diketahui").
3. **Jangan matikan** perangkat. Jika ada *screensaver*/terkunci, catat kondisinya. Jika terkunci dan **tidak ada akses yang sah**, live response tidak dapat dilakukan: catat, lalu tentukan tindakan sesuai SOP (mis. pertimbangkan kondisi enkripsi sebelum mematikan).
4. **Jangan mengubah konfigurasi jaringan** (mencabut kabel, mematikan Wi-Fi) tanpa penilaian risiko. Mengisolasi jaringan mencegah akses/penghapusan jarak jauh, tetapi memutus koneksi aktif yang menjadi bukti. Catat keputusan dan alasannya.
5. Catat waktu dari jam rujukan → nanti dibandingkan dengan `system_time.txt`.
6. Hubungkan media eksternal, catat **huruf drive** yang muncul (mis. `E:`).

---

## Langkah 1 — Buka PowerShell sebagai Administrator

Tekan **Win + X** → **Windows PowerShell (Admin)** / **Terminal (Admin)** → klik **Yes** pada UAC.

> Hak Administrator **wajib**: FTK Imager/winpmem, `wevtutil` (log Security), dan `manage-bde` akan gagal tanpanya. FTK Imager yang dibuka **dari jendela ini** ikut berjalan sebagai Administrator.

**Perintah pertama** sebelum blok lain mana pun: matikan penyimpanan riwayat perintah. Secara bawaan PSReadLine menyimpan setiap perintah ke `ConsoleHost_history.txt` di profil pengguna, yaitu di **drive `C:` milik BE**.

```powershell
if (Get-Command Set-PSReadLineOption -ErrorAction SilentlyContinue) { Set-PSReadLineOption -HistorySaveStyle SaveNothing; Write-Host "[OK] Riwayat perintah tidak disimpan ke disk BE" -ForegroundColor Green } else { Write-Host "[INFO] PSReadLine tidak aktif; riwayat tidak disimpan ke file" -ForegroundColor Cyan }
```

> ⚠️ Jejak yang **tetap** terjadi dan wajib dicatat: event log PowerShell (mis. 4104 bila *script block logging* aktif), *prefetch*, dan proses/driver *tools*. Perintah ini hanya mengurangi penulisan riwayat, tidak menghapus jejak lain.

---

## Langkah 2 — Isi Variabel Perkara & Fungsi Bantu

### 2a. Variabel & pemeriksaan awal

> ✏️ **Ubah isian di antara garis `=====`** sesuai perkara, lalu copy-paste seluruh blok.

```powershell
# ======== UBAH SESUAI PERKARA ========
$DestDrive     = "E:"                                    # media TUJUAN: media eksternal steril (BUKAN drive BE)
$CaseID        = "DF-001"                                # nomor perkara / LP
$BEID          = "BE-001"                                # nomor barang bukti
$Examiner      = "NAMA / PANGKAT / NRP"                  # identitas pemeriksa
$FTKExe        = "$DestDrive\Tools\FTK Imager\FTK Imager.exe"   # opsi A (versi portabel)
$ToolSource    = "$DestDrive\Tools\winpmem_mini_x64.exe"        # opsi B
# =====================================

$Case   = "$DestDrive\$CaseID\$BEID"
$MemOut = "$Case\03_Memory\${BEID}_memory.mem"
$MemLog = "$Case\01_Documentation\memory_capture_log.txt"
$Zip    = "$Case\${BEID}_logical.zip"

# --- Pemeriksaan awal ---
$IsAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if ($IsAdmin) { Write-Host "[OK] Berjalan sebagai Administrator" -ForegroundColor Green } else { Write-Host "[STOP] Bukan Administrator! Tutup & buka ulang PowerShell (Admin)." -ForegroundColor Red }
if (Test-Path "$DestDrive\") { Write-Host "[OK] Media tujuan ditemukan: $DestDrive" -ForegroundColor Green } else { Write-Host "[STOP] Drive $DestDrive tidak ditemukan!" -ForegroundColor Red }
if ($env:SystemDrive -eq $DestDrive) { Write-Host "[STOP] Media tujuan = drive sistem BE! Gunakan media eksternal." -ForegroundColor Red }
$HasFTK = Test-Path $FTKExe; $HasWinpmem = Test-Path $ToolSource
if ($HasFTK) { Write-Host "[OK] FTK Imager (portabel) ditemukan, versi $((Get-Item $FTKExe).VersionInfo.ProductVersion)" -ForegroundColor Green } else { Write-Host "[INFO] FTK Imager tidak ada di $FTKExe (opsi A tidak tersedia)" -ForegroundColor Cyan }
if ($HasWinpmem) { Write-Host "[OK] winpmem ditemukan" -ForegroundColor Green } else { Write-Host "[INFO] winpmem tidak ada di $ToolSource (opsi B tidak tersedia)" -ForegroundColor Cyan }
if (-not ($HasFTK -or $HasWinpmem)) { Write-Host "[STOP] Tidak ada tools akuisisi RAM di $DestDrive\Tools" -ForegroundColor Red }
if (Test-Path $Case) { Write-Host "[PERINGATAN] Folder $Case sudah ada. Untuk akuisisi baru gunakan BEID lain (abaikan jika sedang melanjutkan sesi)." -ForegroundColor Yellow }
```

✅ Lanjut **hanya jika** tidak ada `[STOP]`.

### 2b. Fungsi bantu

Blok ini hanya **mendefinisikan** fungsi `Save-Vol`, belum menjalankan apa pun. Fungsi ini menyimpan keluaran perintah ke `02_Volatile` dan menampilkan `[OK]` atau `[GAGAL]`. Item yang gagal tetap tercatat pesan error-nya di file masing-masing, tanpa menghentikan proses.

```powershell
function Save-Vol {
    param([string]$Name, [scriptblock]$Cmd)
    $f = Join-Path "$Case\02_Volatile" $Name
    try {
        & $Cmd 2>&1 | Out-String -Width 4096 | Out-File -FilePath $f -Encoding UTF8
        Write-Host "[OK]    $Name" -ForegroundColor Green
    } catch {
        "ERROR: $_" | Out-File -FilePath $f -Encoding UTF8
        Write-Host "[GAGAL] $Name -> $_" -ForegroundColor Red
    }
}
Write-Host "[OK] Fungsi bantu siap: Save-Vol" -ForegroundColor Green
```

> 💡 Jika jendela PowerShell tidak sengaja tertutup: buka lagi sebagai Admin, jalankan ulang **Langkah 2a dan 2b**, lalu mulai transkrip baru dengan `Start-Transcript -Path "$Case\01_Documentation\transcript_lanjutan_$(Get-Date -Format 'yyyyMMdd_HHmmss').txt"` dan lanjutkan dari langkah terakhir yang belum selesai. **Catat kejadian ini di Berita Acara.**

---

## Langkah 3 — Buat Struktur Folder & Mulai Perekaman

```powershell
$Folders = "01_Documentation","02_Volatile","03_Memory","04_NonVolatile","05_Hash","06_Tools"
foreach ($f in $Folders) { New-Item -ItemType Directory -Path "$Case\$f" -Force | Out-Null }

# Rekam seluruh sesi (audit trail)
$TranscriptPath = "$Case\01_Documentation\transcript_$(Get-Date -Format 'yyyyMMdd_HHmmss').txt"
Start-Transcript -Path $TranscriptPath

# Catatan identitas akuisisi
@"
=== INFORMASI AKUISISI (LIVE RESPONSE) ===
Nomor Perkara     : $CaseID
Nomor BE          : $BEID
Pemeriksa         : $Examiner
Mulai (lokal BE)  : $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')
Mulai (UTC)       : $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss')) UTC
Hostname          : $env:COMPUTERNAME
Akun yang dipakai : $env:USERDOMAIN\$env:USERNAME
Media tujuan      : $DestDrive
Versi PowerShell  : $($PSVersionTable.PSVersion)
Versi OS          : $((Get-CimInstance Win32_OperatingSystem).Caption) build $((Get-CimInstance Win32_OperatingSystem).BuildNumber)
FTK Imager        : $(if ($HasFTK) { "$FTKExe (versi $((Get-Item $FTKExe).VersionInfo.ProductVersion))" } else { 'tidak tersedia' })
winpmem           : $(if ($HasWinpmem) { $ToolSource } else { 'tidak tersedia' })
"@ | Out-File "$Case\01_Documentation\case_info.txt" -Encoding UTF8

Get-ChildItem $Case
```

---

## Langkah 4 — Snapshot Volatile Cepat (Waktu, Jaringan, Sesi, Proses)

Data ini paling cepat berubah. Koneksi jaringan dapat *time out* atau terputus dalam hitungan detik, jadi diambil **sebelum** RAM. Langkah ini hanya memakai perintah ringan bawaan Windows. Perintah yang lebih berat (`systeminfo`, `netstat -b`, layanan, volume) diambil **sesudah** RAM di Langkah 7.

```powershell
# --- 1. Waktu (acuan seluruh timeline) ---
Save-Vol "system_time.txt"  { "Lokal : " + (Get-Date -Format 'yyyy-MM-dd HH:mm:ss.fff zzz'); "UTC   : " + (Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss.fff') }
Save-Vol "timezone.txt"     { Get-TimeZone | Format-List * }

# --- 2. Koneksi jaringan (paling cepat berubah) ---
Save-Vol "netstat.txt"      { netstat -ano }
Get-NetTCPConnection -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess,
    @{n='ProcessName';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}}, CreationTime |
  Export-Csv "$Case\02_Volatile\tcp_connections.csv" -NoTypeInformation; Write-Host "[OK]    tcp_connections.csv" -ForegroundColor Green
Save-Vol "arp_cache.txt"    { arp -a }
Save-Vol "dns_cache.txt"    { ipconfig /displaydns }
Save-Vol "ipconfig.txt"     { ipconfig /all }

# --- 3. Sesi login ---
Save-Vol "current_user.txt" { whoami /all }
Save-Vol "user_sessions.txt" { query user }
Save-Vol "logged_on_users.txt" { Get-CimInstance Win32_LoggedOnUser | Select-Object Antecedent, Dependent | Format-Table -AutoSize }

# --- 4. Proses berjalan & identitas host ---
Save-Vol "processes.csv"    { tasklist /v /fo csv }
Get-Process | Select-Object Id, ProcessName, CPU, WorkingSet64, StartTime, Path |
  Export-Csv "$Case\02_Volatile\process_detail.csv" -NoTypeInformation; Write-Host "[OK]    process_detail.csv" -ForegroundColor Green
Get-CimInstance Win32_Process |
  Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine, CreationDate |
  Export-Csv "$Case\02_Volatile\process_cmdline.csv" -NoTypeInformation; Write-Host "[OK]    process_cmdline.csv" -ForegroundColor Green
Save-Vol "hostname.txt"     { hostname }

"Snapshot cepat selesai: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')"
```

✅ **Checkpoint (Modul 1B):** `system_time.txt`, `timezone.txt`, `hostname.txt`, `current_user.txt`, `processes.csv`, `ipconfig.txt`, `netstat.txt` tersedia.

> 📌 `process_cmdline.csv` memuat **baris perintah lengkap** tiap proses, berguna untuk mengungkap malware, skrip, atau aplikasi yang dijalankan dengan parameter tersembunyi. `tcp_connections.csv` sudah memetakan koneksi ke PID dan nama proses pada saat yang sama, sehingga menjadi dasar korelasi di Langkah 7c.

---

## Langkah 5 — Siapkan & Hash Tools (FTK Imager / WinPmem)

Hash *tools* dicatat untuk membuktikan bahwa alat yang dipakai adalah **alat yang sama dengan yang telah divalidasi** dan tidak dimodifikasi.

```powershell
if ($HasWinpmem) { Copy-Item $ToolSource "$Case\06_Tools\" -Force }
Get-ChildItem "$DestDrive\Tools" -File -Recurse | Get-FileHash -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path |
  Export-Csv "$Case\05_Hash\tools_SHA256.csv" -NoTypeInformation

Import-Csv "$Case\05_Hash\tools_SHA256.csv" | Where-Object { $_.Path -match 'winpmem|FTK Imager\.exe' } | Format-List
```

✅ **Bandingkan** hash yang tampil dengan hash yang dicatat di kantor/lab. Jika **berbeda → STOP**: jangan pakai *tools* tersebut, lalu laporkan.

---

## Langkah 6 — Akuisisi Memori (RAM)

> 🔴 Aspek dengan bobot terbesar bersama snapshot runtime (20/100). Pilih **satu** metode: **Opsi A (FTK Imager)** sesuai praktik utama Modul 1B, atau **Opsi B (WinPmem)** sebagai alternatif. Keduanya menghasilkan file yang sama: `$MemOut`.

### 6a. Cek kapasitas & estimasi waktu

```powershell
$RamBytes  = (Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory
$FreeBytes = (Get-PSDrive $DestDrive.TrimEnd(':')).Free
$Need      = $RamBytes * 3 + 5GB
"RAM BE              : {0:N2} GB" -f ($RamBytes/1GB)
"Ruang kosong        : {0:N2} GB" -f ($FreeBytes/1GB)
"Kebutuhan (3×RAM+5) : {0:N2} GB" -f ($Need/1GB)
if ($FreeBytes -ge $Need) { Write-Host "[OK] Ruang cukup untuk dump + Master + Working" -ForegroundColor Green } elseif ($FreeBytes -ge ($RamBytes * 1.2)) { Write-Host "[PERINGATAN] Cukup untuk dump saja. Master/Working (Langkah 11) WAJIB ke media lain." -ForegroundColor Yellow } else { Write-Host "[STOP] Ruang media TIDAK cukup untuk dump RAM!" -ForegroundColor Red }
"Estimasi waktu capture @30 MiB/s : {0:N1} menit (belum termasuk overhead)" -f ($RamBytes/1MB/30/60)
if (Test-Path $MemOut) { Write-Host "[PERINGATAN] $MemOut sudah ada. JANGAN ditimpa: ganti nama, mis. `$MemOut = `"$Case\03_Memory\${BEID}_memory_percobaan2.mem`"" -ForegroundColor Yellow }
```

### 6b. Opsi A — 🖱️ FTK Imager *Capture Memory*

**1. Buka FTK Imager** dari jendela PowerShell ini (ikut berjalan sebagai Administrator):

```powershell
Start-Process $FTKExe
Write-Host "Destination Path     : $(Split-Path $MemOut -Parent)" -ForegroundColor Cyan
Write-Host "Destination Filename : $(Split-Path $MemOut -Leaf)" -ForegroundColor Cyan
```

**2. Isi dialog** **File → Capture Memory…**:

| Parameter | Pengaturan | Catatan |
|---|---|---|
| Destination Path | `E:\DF-001\BE-001\03_Memory` (salin dari keluaran di atas) | Harus di media tujuan; **hindari disk sistem** |
| Destination Filename | `BE-001_memory.mem` | |
| Include Pagefile | **Tidak dipilih** | Untuk latihan; catat bila diubah |
| Create AD1 File | **Tidak dipilih** (jika tersedia) | Untuk latihan; catat bila diubah |

**3. Periksa ulang** lokasi tujuan, nama file `.mem`, izin tulis, dan opsi. **Sesaat sebelum** menekan **Capture Memory**, jalankan:

```powershell
$t0 = Get-Date
"Metode: FTK Imager Capture Memory | Versi: $((Get-Item $FTKExe).VersionInfo.ProductVersion) | Pagefile: tidak | AD1: tidak | Mulai: $($t0.ToString('yyyy-MM-dd HH:mm:ss zzz'))" | Tee-Object -FilePath $MemLog -Append
```

**4. Klik Capture Memory.** ⏳ Tunggu hingga selesai; **jangan** tutup aplikasi atau mematikan host. Setelah selesai, jalankan:

```powershell
$t1 = Get-Date
"Selesai: $($t1.ToString('yyyy-MM-dd HH:mm:ss zzz')) | Durasi: $($t1 - $t0) | Pesan/galat FTK: (isi manual bila ada)" | Tee-Object -FilePath $MemLog -Append
```

> 📝 Foto layar hasil FTK, termasuk pesan galat bila ada. Jika gagal, **catat sebabnya** dan **jangan menimpa** dump yang sudah ada. Coba Opsi B dengan nama file baru.

### 6b. Opsi B — WinPmem

⏳ Proses berlangsung beberapa menit (lihat estimasi di 6a). **Jangan sentuh perangkat** selama proses. Teks berwarna merah dari winpmem umumnya hanya log progres, bukan error. Keluaran winpmem berformat RAW meskipun berekstensi `.mem`.

```powershell
$t0 = Get-Date
"Metode: winpmem_mini_x64 | Mulai: $($t0.ToString('yyyy-MM-dd HH:mm:ss zzz'))" | Tee-Object -FilePath $MemLog -Append
& "$Case\06_Tools\winpmem_mini_x64.exe" $MemOut 2>&1 | Tee-Object -FilePath $MemLog -Append
$ExitCode = $LASTEXITCODE
$t1 = Get-Date
"Exit code: $ExitCode | Selesai: $($t1.ToString('yyyy-MM-dd HH:mm:ss zzz')) | Durasi: $($t1 - $t0)" | Tee-Object -FilePath $MemLog -Append
```

### 6c. Hash & cek ukuran RAM

Hash dihitung **segera** setelah capture. Nilai ini menjadi **hash referensi** untuk verifikasi salinan di Langkah 11.

```powershell
Get-FileHash $MemOut -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path |
  Export-Csv "$Case\05_Hash\memory_SHA256.csv" -NoTypeInformation

$RamBytes = (Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory
Get-Item $MemOut | Select-Object Name, Length, CreationTime, LastWriteTime | Format-List
Import-Csv "$Case\05_Hash\memory_SHA256.csv" | Format-List
"Ukuran dump : {0:N2} GB  |  RAM fisik : {1:N2} GB" -f ((Get-Item $MemOut).Length/1GB), ($RamBytes/1GB)
if ((Get-Item $MemOut).Length -ge ($RamBytes * 0.9)) { Write-Host "[OK] Ukuran dump wajar" -ForegroundColor Green } else { Write-Host "[PERINGATAN] Dump jauh lebih kecil dari RAM fisik. Periksa log capture & lihat Pemecahan Masalah." -ForegroundColor Yellow }
```

✅ Ukuran dump harus **mendekati atau sedikit di atas** ukuran RAM fisik (selisih wajar karena *memory-mapped I/O*). Jika jauh lebih kecil (mis. 0 KB), akuisisi gagal; lihat [Pemecahan Masalah](#pemecahan-masalah).

📝 **Tulis nilai SHA-256 RAM, metode (FTK/WinPmem), versi tools, dan waktu mulai/selesai di Berita Acara.**

---

## Langkah 7 — Data Volatile Tambahan & Korelasi

### 7a. Sistem, layanan, penyimpanan, konfigurasi jaringan

```powershell
Save-Vol "uptime.txt"       { $os = Get-CimInstance Win32_OperatingSystem; "Last boot: $($os.LastBootUpTime)"; "Uptime   : $((Get-Date) - $os.LastBootUpTime)" }
Save-Vol "netstat_binary.txt" { netstat -anob }
Save-Vol "routing_table.txt" { route print }
Save-Vol "net_shares.txt"   { net share }
Save-Vol "net_sessions.txt" { net session }
Save-Vol "wifi_profiles.txt" { netsh wlan show profiles }
Save-Vol "services.txt"     { Get-Service | Where-Object Status -eq "Running" | Format-Table Name, DisplayName, Status -AutoSize }
Save-Vol "systeminfo.txt"   { systeminfo }
Save-Vol "volumes.txt"      { Get-Volume | Format-Table -AutoSize }
Save-Vol "mapped_drives.txt" { Get-PSDrive -PSProvider FileSystem | Format-Table -AutoSize; net use }
Save-Vol "usb_devices.txt"  { Get-PnpDevice -PresentOnly | Where-Object InstanceId -like 'USB*' | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize }
Save-Vol "encryption_status.txt" { manage-bde -status }

Get-ChildItem "$Case\02_Volatile" | Select-Object Name, Length | Format-Table -AutoSize
```

> 📌 `netstat_binary.txt` memetakan koneksi ke nama program. Perintah ini lebih lambat, sehingga diambil setelah RAM. `systeminfo.txt` memuat OS, *boot time*, RAM, dan domain (bila ada).

### 7b. (Opsional, Penting) Kunci Pemulihan BitLocker

Jika `encryption_status.txt` menunjukkan **Protection On**, ambil *recovery key* **sekarang**. Setelah perangkat dimatikan, disk tidak dapat dibaca tanpa kunci ini.

```powershell
Get-Volume | Where-Object { $_.DriveLetter -and $_.DriveType -eq 'Fixed' } | ForEach-Object {
    "===== Drive $($_.DriveLetter): ====="
    manage-bde -protectors -get "$($_.DriveLetter):"
} | Out-String -Width 4096 | Out-File "$Case\02_Volatile\bitlocker_protectors.txt" -Encoding UTF8
$nKey = @(Select-String -Path "$Case\02_Volatile\bitlocker_protectors.txt" -Pattern '\d{6}-\d{6}-\d{6}-\d{6}-\d{6}-\d{6}-\d{6}-\d{6}').Count
if ($nKey -gt 0) { Write-Host "[OK] $nKey recovery password tersimpan di bitlocker_protectors.txt (isi TIDAK ditampilkan)" -ForegroundColor Green } else { Write-Host "[INFO] Tidak ada recovery password numerik ditemukan; periksa file secara manual & terbatas" -ForegroundColor Cyan }
```

> Isi kunci sengaja **tidak ditampilkan** di layar, karena semua yang tampil di konsol ikut terekam di `transcript_*.txt`, dan transkrip lebih sering dibuka atau dibagikan.

> 🔒 File ini berisi kunci dekripsi. Perlakukan sebagai **data rahasia**, catat dalam Berita Acara, dan batasi aksesnya.

### 7c. Korelasi proses dan koneksi jaringan (PID)

PID dan waktu pengamatan menjadi penghubung antara proses dan koneksi. Data utama korelasi adalah snapshot `tcp_connections.csv` dari Langkah 4.

```powershell
Import-Csv "$Case\02_Volatile\tcp_connections.csv" |
  Where-Object { $_.State -eq 'Established' -and $_.RemoteAddress -notmatch '^(127\.|::1$)' } |
  Sort-Object { [int]$_.OwningProcess } |
  Format-Table RemoteAddress, RemotePort, OwningProcess, ProcessName -AutoSize
```

Untuk memastikan satu PID, ✏️ ganti `5832` dengan PID aktual dari tabel di atas:

```powershell
$PID_Cek = 5832
Save-Vol "pid_check_$PID_Cek.txt" { "Diperiksa: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')"; tasklist /v /fi "PID eq $PID_Cek" }
Get-Content "$Case\02_Volatile\pid_check_$PID_Cek.txt"
```

> ⚠️ Korelasi PID **bukan bukti** pencurian data. PID dapat sudah berakhir atau dipakai ulang oleh proses lain. Pemeriksaan ini hanya menunjukkan proses yang memakai PID tersebut **pada saat diperiksa**. Nama proses saja tidak cukup untuk menentukan aktivitas berbahaya.

---

## Langkah 8 — Akuisisi Data Non-Volatile (Event Log)

Log dapat dilihat di **Event Viewer** (`eventvwr.msc` → *Windows Logs*). Untuk akuisisi, log diekspor dengan `wevtutil epl` agar file EVTX tersimpan utuh di media tujuan. Target minimal Modul 1B: **System, Application, Security**.

```powershell
$Logs = @(
  "System",
  "Application",
  "Security",
  "Setup",
  "Microsoft-Windows-PowerShell/Operational",
  "Windows PowerShell",
  "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational",
  "Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational",
  "Microsoft-Windows-TaskScheduler/Operational",
  "Microsoft-Windows-Windows Defender/Operational",
  "Microsoft-Windows-WLAN-AutoConfig/Operational",
  "Microsoft-Windows-DriverFrameworks-UserMode/Operational"
)
foreach ($l in $Logs) {
    $out = "$Case\04_NonVolatile\" + ($l -replace '[\\/ ]','_') + ".evtx"
    if (Test-Path $out) { Write-Host "[PERINGATAN] $l sudah diekspor sebelumnya (tidak ditimpa)" -ForegroundColor Yellow; continue }
    wevtutil epl "$l" "$out" 2>$null
    if ($LASTEXITCODE -eq 0) { Write-Host "[OK]    $l" -ForegroundColor Green } else { Write-Host "[LEWATI] $l (tidak ada/nonaktif/akses ditolak)" -ForegroundColor Yellow }
}
Get-ChildItem "$Case\04_NonVolatile" | Select-Object Name, @{n='MB';e={[math]::Round($_.Length/1MB,2)}} | Format-Table -AutoSize
```

> Status `[LEWATI]` wajar: beberapa log tidak aktif secara bawaan pada versi Windows tertentu. Catat di Berita Acara. Log tetap dapat berubah selama sistem hidup; waktu ekspor tercatat di transkrip.

| Log | Nilai pembuktian |
|---|---|
| Security | Logon/logoff (4624/4625/4634), pembuatan akun, perubahan hak akses, penghapusan log (1102). Isi bergantung konfigurasi audit |
| System | Boot/shutdown (6005/6006), instalasi layanan (7045), perubahan waktu sistem |
| Application | Aktivitas dan kesalahan aplikasi |
| PowerShell/Operational | Script block yang dieksekusi (4104) |
| TerminalServices-* | Jejak akses Remote Desktop |
| TaskScheduler | Persistensi lewat *scheduled task* |
| Windows Defender | Deteksi/karantina malware |
| WLAN-AutoConfig | Riwayat koneksi Wi-Fi |
| DriverFrameworks-UserMode | Riwayat pemasangan perangkat USB |

---

## Langkah 9 — Hash Manifest

Menghitung **SHA-256 dan MD5** untuk setiap file bukti di tiga direktori akuisisi.

⏳ Untuk file RAM berukuran besar, langkah ini membutuhkan waktu beberapa menit.

```powershell
$EvidenceFolders = "$Case\02_Volatile","$Case\03_Memory","$Case\04_NonVolatile"
Get-ChildItem -Path $EvidenceFolders -File -Recurse | ForEach-Object {
    Write-Host "Hashing: $($_.Name)"
    [PSCustomObject]@{
        File         = $_.FullName.Replace("$Case\","")
        SizeBytes    = $_.Length
        SHA256       = (Get-FileHash $_.FullName -Algorithm SHA256).Hash
        MD5          = (Get-FileHash $_.FullName -Algorithm MD5).Hash
        LastWriteUTC = $_.LastWriteTimeUtc.ToString('yyyy-MM-dd HH:mm:ss')
    }
} | Export-Csv "$Case\05_Hash\hash_manifest.csv" -NoTypeInformation

Import-Csv "$Case\05_Hash\hash_manifest.csv" | Format-Table File, SizeBytes, SHA256 -AutoSize
"Jumlah file tercatat: $(@(Import-Csv "$Case\05_Hash\hash_manifest.csv").Count) | Jumlah file di folder: $(@(Get-ChildItem -Path $EvidenceFolders -File -Recurse).Count)"
```

✅ Jumlah file tercatat harus sama dengan jumlah file di folder. Jika berbeda, dokumentasikan error-nya.

---

## Langkah 10 — Paket Logis (ZIP) + Hash

> ZIP adalah **kontainer latihan** untuk mengemas data volatile dan event log menjadi satu file. ZIP **bukan** format forensik khusus. Kontainer dibuat dari **salinan baca**, dan hasil akuisisi asli tidak diubah.

```powershell
Compress-Archive -Path "$Case\02_Volatile","$Case\04_NonVolatile" -DestinationPath $Zip -CompressionLevel Optimal -Force

Get-FileHash $Zip -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path |
  Export-Csv "$Case\05_Hash\logical_SHA256.csv" -NoTypeInformation

Import-Csv "$Case\05_Hash\logical_SHA256.csv" | Format-List
```

📝 **Tulis nilai SHA-256 ZIP di Berita Acara.**

---

## Langkah 11 — Salinan Master & Working + Verifikasi

- **Master** = salinan arsip; disimpan dengan kontrol akses, **tidak** untuk pemeriksaan rutin.
- **Working** = salinan untuk pemeriksaan di laboratorium; diverifikasi terhadap master.

> 💡 Idealnya Master disimpan di **media terpisah** (wajib bila Langkah 6a menampilkan `[PERINGATAN]`). Untuk itu, ubah baris `$MasterDir` ke drive lain, mis. `"F:\$CaseID\$BEID\Master"`.
>
> 💡 Modul 1B menempatkan pembuatan kontainer dan salinan di **forensic workstation**. Langkah 10–11 di panduan ini masih berjalan di PC target, sehingga tetap memakai CPU/RAM BE dan meninggalkan jejak PowerShell. Untuk kasus nyata, pertimbangkan menjalankannya di workstation setelah media dilepas: jalankan ulang Langkah 2a di sana (sesuaikan `$DestDrive`), lalu catat perpindahan media di *Chain of Custody*.

```powershell
$MasterDir  = "$Case\Master"
$WorkingDir = "$Case\Working"
$Items = @($MemOut, $Zip)

$Ada = foreach ($i in $Items) { $n = Split-Path $i -Leaf; if ((Test-Path "$MasterDir\$n") -or (Test-Path "$WorkingDir\$n")) { $n } }
if ($Ada) {
    Write-Host "[STOP] Sudah ada salinan: $($Ada -join ', '). JANGAN menimpa; gunakan folder baru & catat." -ForegroundColor Red
} else {
    New-Item -ItemType Directory -Path $MasterDir, $WorkingDir -Force | Out-Null
    foreach ($i in $Items) {
        $n = Split-Path $i -Leaf
        Write-Host "Menyalin $n ..."
        Copy-Item $i "$MasterDir\$n" -ErrorAction Stop
        Copy-Item "$MasterDir\$n" "$WorkingDir\$n" -ErrorAction Stop
    }
}

# --- Verifikasi: Referensi awal vs Original vs Master vs Working ---
$Ref = @{
    (Split-Path $MemOut -Leaf) = (Import-Csv "$Case\05_Hash\memory_SHA256.csv").Hash
    (Split-Path $Zip -Leaf)    = (Import-Csv "$Case\05_Hash\logical_SHA256.csv").Hash
}
$Result = foreach ($i in $Items) {
    $n = Split-Path $i -Leaf
    Write-Host "Verifikasi $n ..."
    $o = (Get-FileHash $i -Algorithm SHA256).Hash
    $m = if (Test-Path "$MasterDir\$n")  { (Get-FileHash "$MasterDir\$n"  -Algorithm SHA256).Hash } else { 'TIDAK ADA' }
    $w = if (Test-Path "$WorkingDir\$n") { (Get-FileHash "$WorkingDir\$n" -Algorithm SHA256).Hash } else { 'TIDAK ADA' }
    [PSCustomObject]@{
        File      = $n
        Referensi = $Ref[$n]
        Original  = $o
        Master    = $m
        Working   = $w
        Status    = if (($Ref[$n] -eq $o) -and ($o -eq $m) -and ($m -eq $w)) { "MATCH" } else { "MISMATCH" }
    }
}
$Result | Export-Csv "$Case\05_Hash\copy_verification.csv" -NoTypeInformation
$Result | ForEach-Object {
    if ($_.Status -eq "MATCH") { Write-Host "[MATCH]    $($_.File)" -ForegroundColor Green }
    else { Write-Host "[MISMATCH] $($_.File) -> periksa & dokumentasikan" -ForegroundColor Red }
}
```

✅ Semua harus **`[MATCH]`**. Artinya file asli belum berubah sejak hash referensi dihitung (Langkah 6c/10), dan Master serta Working identik dengannya.
Jika ada `[MISMATCH]`: **jangan hapus/timpa** hasil lama. Periksa media/kabel, lalu ulangi penyalinan **secara terdokumentasi** ke folder baru.

> Hasil `True/True` antar-salinan saja **belum** menggantikan pengecekan terhadap hash referensi awal (Modul 1B). Karena itu kolom `Referensi` ikut dibandingkan.

---

## Langkah 12 — Finalisasi

```powershell
"Selesai (lokal BE) : $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')" | Out-File "$Case\01_Documentation\case_info.txt" -Append -Encoding UTF8
"Selesai (UTC)      : $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss')) UTC" | Out-File "$Case\01_Documentation\case_info.txt" -Append -Encoding UTF8
Stop-Transcript

# Hash dokumentasi (transcript, case_info, log capture memori)
Get-ChildItem "$Case\01_Documentation" -File | Get-FileHash -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path |
  Export-Csv "$Case\05_Hash\documentation_SHA256.csv" -NoTypeInformation

# Ringkasan untuk Berita Acara
Write-Host "`n========== RINGKASAN UNTUK BERITA ACARA ==========" -ForegroundColor Cyan
Get-Content "$Case\01_Documentation\case_info.txt"
Write-Host "`n--- Log capture memori ---" -ForegroundColor Cyan
Get-Content $MemLog | Select-String 'Metode|Mulai|Selesai|Exit code'
Write-Host "--- SHA-256 RAM ---" -ForegroundColor Cyan
(Import-Csv "$Case\05_Hash\memory_SHA256.csv").Hash
Write-Host "--- SHA-256 ZIP Logis ---" -ForegroundColor Cyan
(Import-Csv "$Case\05_Hash\logical_SHA256.csv").Hash
Write-Host "--- SHA-256 hash_manifest.csv ---" -ForegroundColor Cyan
(Get-FileHash "$Case\05_Hash\hash_manifest.csv" -Algorithm SHA256).Hash
Write-Host "--- Verifikasi salinan ---" -ForegroundColor Cyan
Import-Csv "$Case\05_Hash\copy_verification.csv" | Format-Table File, Status -AutoSize
```

**Setelah itu:**

1. Foto layar ringkasan di atas.
2. Salin nilai hash ke **Berita Acara**, **Laporan Akuisisi**, dan formulir **Chain of Custody**.
3. Lepas media dengan **Safely Remove Hardware** (jangan dicabut langsung).
4. Segel & beri label media. Tentukan tindakan terhadap BE (dimatikan/disita) sesuai prosedur dan kondisi enkripsi.

---

## Referensi Cepat

### Estimasi waktu capture RAM

Contoh pada kecepatan tulis **30 MiB/s**, belum termasuk *overhead*. Waktu aktual bergantung pada media tujuan dan kondisi sistem.

| RAM | Ukuran raw perkiraan | Waktu teoritis |
|---|---|---|
| 4 GiB | 4.096 MiB | 2,3 menit |
| 8 GiB | 8.192 MiB | 4,6 menit |
| 16 GiB | 16.384 MiB | 9,1 menit |
| 32 GiB | 32.768 MiB | 18,2 menit |

### Hashing: apa yang dibuktikan dan apa yang tidak

| Aspek | Penjelasan |
|---|---|
| File hasil | Hash dihitung **setelah** file hasil akuisisi diperoleh dan menjadi hash referensi |
| Salinan | Hash file salinan dihitung lalu dibandingkan dengan referensi |
| *Match* | Konten identik dengan tingkat keyakinan kriptografis tinggi. SHA-256 menghasilkan 64 karakter heksadesimal |
| Batasan | Hash dump **tidak** membuktikan bahwa seluruh RAM tersalin atau stabil selama capture. Dua kali capture RAM pada sistem yang sama **hampir pasti** menghasilkan hash berbeda |

### Eksperimen perubahan hash (latihan)

Jalankan **di workstation pelatihan**, bukan di BE dan bukan di media bukti. Perintah ini menulis file sementara.

```powershell
$T = "$env:TEMP\hash_test.txt"
Set-Content $T "Digital Evidence";  (Get-FileHash $T -Algorithm SHA256).Hash
Set-Content $T "Digital Evidence!"; (Get-FileHash $T -Algorithm SHA256).Hash
Remove-Item $T
```

Hasilnya: satu karakter berubah → nilai hash berubah total (*avalanche effect*).

### Contoh korelasi PID (data simulasi)

| Sumber | Data | PID |
|---|---|---|
| `tasklist` | `explorer.exe` | 4520 |
| `tasklist` | `chrome.exe` | 5832 |
| `netstat -ano` | `203.0.113.10:443` | 5832 |
| `netstat -ano` | `203.0.113.20:443` | 5832 |

Kedua koneksi HTTPS berasal dari proses PID 5832 (`chrome.exe`) pada waktu pengamatan yang sama. Ini **pengamatan**, bukan kesimpulan tentang data yang dikirim.

### Alternatif tools (pengenalan)

| Tools | Fungsi |
|---|---|
| Magnet RAM Capture / WinPmem | Akuisisi memori Windows |
| KAPE / CyLR | Pengumpulan artefak terarah / *triage* |
| Sysinternals Suite | Informasi dan diagnostik sistem |
| Volatility 3 | Pemeriksaan dan analisis RAM dump |
| Autopsy | Pemeriksaan dan analisis bukti digital |

---

## Struktur Hasil Akhir

```
E:\DF-001\BE-001\
├── 01_Documentation\   case_info.txt, transcript_*.txt, memory_capture_log.txt, foto/formulir
├── 02_Volatile\        waktu, jaringan, sesi, proses, layanan, volume, enkripsi, pid_check_*.txt
├── 03_Memory\          BE-001_memory.mem
├── 04_NonVolatile\     *.evtx (Security, System, Application, PowerShell, RDP, dll.)
├── 05_Hash\            tools, memory, hash_manifest, logical, copy_verification, documentation
├── 06_Tools\           winpmem_mini_x64.exe (bila opsi B tersedia)
├── Master\             BE-001_memory.mem, BE-001_logical.zip   (ARSIP — jangan dibuka)
├── Working\            BE-001_memory.mem, BE-001_logical.zip   (untuk pemeriksaan)
└── BE-001_logical.zip
```

---

## Formulir

### Dokumentasi kondisi awal (isi **sebelum** interaksi dengan sistem)

| Parameter | Contoh skenario | Hasil |
|---|---|---|
| Case / Evidence ID | DF-001 / BE-001 | |
| Perangkat / OS | Komputer Windows 10/11 | |
| Daya / layar | Menyala / desktop terbuka | |
| Jaringan / media terhubung | Aktif / sesuai pengamatan | |
| RAM / enkripsi | 4 GB / belum diketahui | |
| Petugas / waktu | Nama / waktu aktual (jam rujukan) | |
| Otorisasi dan tindakan | Lab diotorisasi; foto & keputusan dicatat | |

### Laporan akuisisi

| Bagian | Isi | Hasil |
|---|---|---|
| Identifikasi | Case ID, Evidence ID, petugas, tanggal, kondisi awal | |
| Metode | Waktu mulai/selesai, metode, nama/versi *tools*, media tujuan | |
| Hasil | Nama file, ukuran, algoritma/hash, hasil verifikasi | |
| Keterbatasan & salinan | Dampak potensial, error, lokasi master/working, tanda tangan | |

### Acquisition log (contoh; isi waktu aktual)

| Waktu | Aktivitas / tools | Hasil / dampak potensial |
|---|---|---|
| 13.05 | Dokumentasi / kamera | Foto / tanpa interaksi sistem |
| 13.15 | PowerShell | Console / proses baru |
| 13.18 | Snapshot cepat (`netstat`, `tasklist`, dll.) | TXT/CSV / proses tambahan, penggunaan RAM |
| 13.35 | FTK Imager atau WinPmem | RAM dump / perubahan sebagian RAM, driver dimuat |
| 13.55 | Data volatile tambahan | TXT / aktivitas tambahan |
| 14.00 | `wevtutil` | EVTX / aktivitas tambahan |
| 14.10–14.35 | Hash dan copy | Manifest / baca-tulis media tujuan |

### Chain of custody (contoh)

| Waktu | ID | Dari → Kepada | Aktivitas |
|---|---|---|---|
| 13.05 | BE-001 | Penanggung jawab → Petugas A | Penerimaan untuk penanganan |
| 14.25 | BE-001-MEM | Petugas A → Petugas B | Penyerahan hasil RAM |
| 14.35 | BE-001-MASTER | Petugas B → Custodian | Penyimpanan master copy |

---

## Pemecahan Masalah

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| `Access is denied` / FTK atau winpmem gagal | Tidak berjalan sebagai Admin | Tutup, buka PowerShell **(Admin)**, jalankan ulang Langkah 2 |
| FTK Imager tidak bisa dijalankan dari media eksternal | Versi bukan portabel / dependensi kurang | Gunakan Opsi B (WinPmem); **jangan** menginstal FTK di BE tanpa pertimbangan & pencatatan |
| File `.mem` berukuran 0 / sangat kecil | Driver capture diblokir antivirus, *Memory Integrity* (HVCI), atau Secure Boot policy | Catat di Berita Acara; coba metode lain (FTK ↔ WinPmem, Magnet RAM Capture) dengan **nama file baru**. **Jangan** menonaktifkan antivirus BE tanpa pertimbangan & pencatatan |
| Capture gagal di tengah | Media terlepas/penuh, sistem tidak stabil | Catat sebab; **jangan menimpa** dump yang ada; ulangi dengan nama file baru. Untuk latihan, tandai penggunaan dump cadangan |
| `There is not enough space on the disk` | Media penuh / FAT32 | Gunakan media NTFS/exFAT berkapasitas ≥ 3 × RAM |
| `The term '...' is not recognized` / variabel kosong | Jendela tertutup | Jalankan ulang **Langkah 2a + 2b** |
| `query user` error | Tidak tersedia di Windows edisi Home | Wajar, data sesi tetap ada di `logged_on_users.txt` |
| `Security` gagal diekspor | Hak akses tidak cukup | Pastikan PowerShell Admin; catat bila tetap gagal |
| `[LEWATI]` pada event log | Log tidak aktif di sistem tersebut | Wajar, catat di Berita Acara |
| Teks merah saat winpmem berjalan | winpmem menulis progres ke *stderr* | Abaikan selama Exit code = 0 dan ukuran file sesuai |
| `Compress-Archive` gagal | File sedang dipakai / path terlalu panjang | Ulangi Langkah 10; pastikan tidak ada file yang sedang dibuka |
| Waktu praktikum sempit | — | Prioritaskan **waktu, proses, koneksi, dan RAM** (Modul 1B) |

---

## Penyesuaian terhadap Modul 1B

Panduan ini mengikuti alur Modul 1B. Penyesuaian berikut dilakukan dengan alasan yang dapat dipertanggungjawabkan:

| # | Modul 1B | Panduan ini | Alasan |
|---|---|---|---|
| 1 | Seluruh data runtime (waktu, identitas, proses, jaringan, ARP/DNS, sesi, layanan, volume, enkripsi) diambil sebelum RAM | Snapshot cepat (waktu, jaringan, sesi, proses) sebelum RAM; `systeminfo`, layanan, volume, enkripsi, `netstat -b` sesudah RAM | Sejalan dengan NIST SP 800-86 §5.2.1.3; jumlah perintah sebelum RAM berkurang, sehingga perubahan isi memori lebih kecil |
| 2 | FTK Imager utama, WinPmem sebagai alternatif | Opsi A (FTK) dan Opsi B (WinPmem) dengan nama file, log, dan hash yang sama | Pilihan cadangan bila driver salah satu *tools* diblokir |
| 3 | Lokasi FTK Imager tidak ditentukan | FTK versi **portabel** dijalankan dari media eksternal | Instalasi di BE menulis ke `C:` |
| 4 | Ruang media ≥ 3 × RAM + log (checklist) | Diperiksa otomatis (Langkah 6a) | Mencegah salinan gagal di Langkah 11 |
| 5 | `Out-File` biasa per perintah | `Save-Vol` + `Out-String -Width 4096`, status `[OK]/[GAGAL]` | Kolom tidak terpotong; kegagalan tercatat tanpa menghentikan proses |
| 6 | Hash SHA-256 | SHA-256 + MD5 di manifest; hash *tools* dan dokumentasi | Kompatibilitas laporan laboratorium; membuktikan *tools* tidak dimodifikasi |
| 7 | 3 event log | 12 log (3 log modul tetap menjadi target minimal) | Jejak PowerShell, RDP, *scheduled task*, Defender, Wi-Fi, USB |
| 8 | Verifikasi salinan hanya RAM, `True/True` | RAM + ZIP, dibandingkan juga dengan **hash referensi awal**, status `MATCH/MISMATCH` | Catatan modul: `True/True` belum menggantikan pengecekan hash referensi |
| 9 | Kontainer & salinan di forensic workstation | Di PC target, dengan catatan opsi workstation | Satu alur di satu jendela; dampak tambahan wajib dicatat |
| 10 | Eksperimen hash memakai `E:\hash_test.txt` | Memakai folder sementara di workstation pelatihan | Media tujuan hanya untuk hasil akuisisi |
| 11 | Banyak *backtick* (`` ` ``) untuk lanjut baris | Tanpa *backtick*; baris dipotong setelah `\|` | *Backtick* rawan gagal saat di-*paste* |

---

## Perubahan dari Skrip Asli

| # | Skrip asli | Versi ini | Alasan |
|---|---|---|---|
| 1 | Hasil ditulis ke `C:\DF-001` | Ditulis ke **media eksternal** (`$DestDrive`) | Menulis ke disk BE dapat menimpa data terhapus di *unallocated space* → merusak keutuhan bukti |
| 2 | Seluruh data volatile diambil **sebelum** RAM | Snapshot cepat → **RAM** → data volatile tambahan | NIST SP 800-86 §5.2.1.3 dan Modul 1B; perintah sebelum RAM dibatasi agar perubahan memori minimal |
| 3 | winpmem dipindah **sebelum** folder `06_Tools` dibuat | Folder dibuat dulu, lalu *tools* disalin | Urutan asli menyebabkan error |
| 4 | Hash RAM berada di bagian Non-Volatile | Dipindah ke langkah RAM | Hash diambil sesegera mungkin setelah akuisisi |
| 5 | `Out-File` biasa | `Out-String -Width 4096` | `Out-File` memotong kolom sesuai lebar konsol → data hilang |
| 6 | Tanpa cek Admin / ruang disk | Ada pemeriksaan awal | Mencegah akuisisi gagal di tengah jalan |
| 7 | Tanpa rekaman sesi | `Start-Transcript` + `case_info.txt` + `memory_capture_log.txt` | *Audit trail* untuk pembuktian di persidangan |
| 8 | *Tools* tidak di-hash | Hash *tools* dicatat | Membuktikan alat yang dipakai sah & tidak dimodifikasi |
| 9 | Hanya SHA-256 | SHA-256 + MD5 di manifest | Kompatibel dengan format laporan laboratorium yang masih memakai MD5 |
| 10 | Hanya 3 event log | 12 log bernilai pembuktian | PowerShell, RDP, Task Scheduler, Defender, USB, Wi-Fi |
| 11 | Data volatile dasar | + command line proses, koneksi TCP per proses, routing, share, USB, uptime, BitLocker key, korelasi PID | Artefak penting untuk analisis intrusi/malware & dekripsi |
| 12 | Hanya RAM yang disalin ke Master/Working | RAM + ZIP logis, dibandingkan dengan hash referensi, status **MATCH/MISMATCH** | Verifikasi lebih lengkap & mudah dibaca |
| 13 | Banyak *backtick* (`` ` ``) untuk lanjut baris | Tanpa *backtick* | *Backtick* rawan gagal saat di-*paste* jika ada spasi tersembunyi |

---

## Evaluasi & Knowledge Check

**Checklist unjuk kerja (penilaian formatif; target internal 75/100, bukan asesmen sertifikasi):**

| Indikator | Bobot | Langkah |
|---|---|---|
| Dokumentasi kondisi awal + persiapan media | 15 | Persiapan, 1–3 |
| Waktu dan identitas sistem + proses aktif | 20 | 4 |
| Koneksi jaringan dan korelasi PID | 10 | 4, 7c |
| Akuisisi RAM (FTK Imager / WinPmem) | 20 | 5–6 |
| Akuisisi logik Windows Event Logs | 10 | 8 |
| Hashing dan verifikasi integritas | 15 | 6c, 9–11 |
| Master/working copy + acquisition log dan CoC | 10 | 11–12, Formulir |
| **Total** | **100** | |

**Knowledge check (dengan kunci ringkas):**

1. **Media:** Mengapa hasil tidak disimpan pada disk sumber?
   → Penulisan ke disk sumber mengubah BE. Penulisan itu dapat menimpa *unallocated space* (data terhapus) dan metadata *file system*, sehingga keutuhan bukti tidak dapat lagi dijamin.
2. **Korelasi:** Bagaimana proses dihubungkan ke koneksi jaringan?
   → Melalui **PID**: kolom PID pada `netstat -ano` / `OwningProcess` pada `Get-NetTCPConnection` dicocokkan dengan PID pada `tasklist` dalam waktu pengamatan yang sama. Korelasi ini adalah pengamatan, bukan bukti perbuatan.
3. **RAM:** Mengapa RAM dipertimbangkan sebelum pemadaman?
   → Isi RAM hilang saat daya padam. RAM memuat proses, koneksi, data yang sedang terbuka, kunci enkripsi, dan artefak yang tidak tersimpan di disk.
4. **Hash:** Mengapa dua RAM dump dapat memiliki hash berbeda?
   → RAM terus berubah dan capture tidak atomik, sehingga dua capture pada waktu berbeda menghasilkan isi berbeda. Hash membuktikan keutuhan **file dump** setelah dibuat, bukan kesamaan dua kali pengambilan.
5. **Salinan:** Apa fungsi working copy?
   → Untuk pemeriksaan, sehingga master tetap utuh sebagai arsip. Working copy diverifikasi hash terhadap master; jika rusak, salinan baru dibuat dari master.
6. **Dokumentasi:** Apa yang harus dilakukan jika akuisisi gagal?
   → Catat waktu, sebab, dan pesan galat. **Jangan menimpa** hasil yang ada. Coba metode alternatif dengan nama file baru secara terdokumentasi, lalu laporkan keterbatasannya di Berita Acara.

---

## Dasar Hukum & Standar

- **UU ITE** (UU No. 11/2008 jo. UU No. 19/2016 jo. UU No. 1/2024) — **Pasal 5**: informasi/dokumen elektronik dan hasil cetaknya merupakan alat bukti hukum yang sah; **Pasal 6**: sah sepanjang dapat diakses, ditampilkan, **dijamin keutuhannya**, dan dapat dipertanggungjawabkan → dipenuhi melalui hash, verifikasi salinan terhadap hash referensi, dan *audit trail*.
- **SKKNI — Kepmenaker No. 47 Tahun 2022** (Forensik Digital) — **Unit 006** (hlm. cetak 36–39) dan **Unit 010** (hlm. cetak 52–56), acuan Modul 1B.
- **SNI ISO/IEC 27037:2014** (adopsi ISO/IEC 27037:2012) — Pedoman identifikasi, pengumpulan, akuisisi, dan preservasi bukti digital (prinsip *relevance, reliability, sufficiency*; *auditability, repeatability, reproducibility, justifiability*).
- **RFC 3227** — *Guidelines for Evidence Collection and Archiving*; §2.1 urutan volatilitas.
- **NIST SP 800-86** — *Guide to Integrating Forensic Techniques into Incident Response*; §5.2.1.3 urutan pengumpulan data volatile OS.
- **NIST FIPS 180-4** — *Secure Hash Standard* (SHA-1/SHA-256).
- **Exterro FTK Imager** — dokumentasi dan unduhan *tools* (exterro.com/ftk-downloads).
- **WinPmem** — dokumentasi dan rilis resmi *tools* (github.com/Velocidex/WinPmem).
- **Microsoft `Get-FileHash`** — learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash
- **Microsoft `wevtutil`** — learn.microsoft.com/windows-server/administration/windows-commands/wevtutil

---

*Dokumen ini adalah panduan teknis lapangan dan bukan pengganti prosedur resmi. Prosedur administrasi penyidikan (surat perintah, penyitaan, berita acara) tetap mengikuti ketentuan dan SOP yang berlaku di satuan masing-masing.*
