# Akuisisi Barang Bukti Elektronik (BE) — Live Response Windows
 
Panduan *copy-paste* PowerShell untuk akuisisi **live** (sistem masih menyala) pada perangkat Windows: memori (RAM), data volatile, log sistem, hash, dan salinan Master/Working beserta verifikasinya.
 
> **Cara pakai singkat:** jalankan Langkah 1 s.d. 11 **berurutan**, di **satu jendela PowerShell yang sama** (jangan ditutup). Setiap blok kode cukup di-*copy* utuh lalu di-*paste* ke PowerShell dan tekan **Enter**.
 
| Identitas dokumen | |
|---|---|
| Penyusun | Direktorat Penelusuran dan Pengamanan Aset |
| Jenis akuisisi | *Live response* — sistem Windows masih menyala |
| Sumber materi | Skrip *live response* asli (lihat [Perubahan dari Skrip Asli](#perubahan-dari-skrip-asli)), RFC 3227, SNI ISO/IEC 27037:2014 |
| Acuan kompetensi | SKKNI Kepmenaker No. 47 Tahun 2022 (Forensik Digital) |
| Seri panduan | [AkuisisiBE](https://github.com/FraimDinan/AkuisisiBE) — *live response* · [AkuisisiDisk](https://github.com/FraimDinan/AkuisisiDisk) — *dead acquisition / disk imaging* |
| Versi | 1.1 — 3 Desember 2026 (penyeragaman format seri) |
 
---
 
## Daftar Isi
 
1. [Prinsip Dasar](#prinsip-dasar)
2. [Arti Label & Simbol](#arti-label--simbol)
3. [Persiapan](#persiapan)
4. [Langkah 1 — Buka PowerShell sebagai Administrator](#langkah-1--buka-powershell-sebagai-administrator)
5. [Langkah 2 — Isi Variabel Perkara](#langkah-2--isi-variabel-perkara)
6. [Langkah 3 — Buat Struktur Folder & Mulai Perekaman](#langkah-3--buat-struktur-folder--mulai-perekaman)
7. [Langkah 4 — Siapkan & Hash Tools (winpmem)](#langkah-4--siapkan--hash-tools-winpmem)
8. [Langkah 5 — Akuisisi Memori (RAM)](#langkah-5--akuisisi-memori-ram)
9. [Langkah 6 — Akuisisi Data Volatile](#langkah-6--akuisisi-data-volatile)
10. [Langkah 7 — Akuisisi Data Non-Volatile (Event Log)](#langkah-7--akuisisi-data-non-volatile-event-log)
11. [Langkah 8 — Hash Manifest](#langkah-8--hash-manifest)
12. [Langkah 9 — Paket Logis (ZIP) + Hash](#langkah-9--paket-logis-zip--hash)
13. [Langkah 10 — Salinan Master & Working + Verifikasi](#langkah-10--salinan-master--working--verifikasi)
14. [Langkah 11 — Finalisasi](#langkah-11--finalisasi)
15. [Struktur Hasil Akhir](#struktur-hasil-akhir)
16. [Pemecahan Masalah](#pemecahan-masalah)
17. [Perubahan dari Skrip Asli](#perubahan-dari-skrip-asli)
18. [Dasar Hukum & Standar](#dasar-hukum--standar)
 
---
 
## Prinsip Dasar
 
| Prinsip | Penerapan dalam panduan ini |
|---|---|
| **Urutan volatilitas** (RFC 3227) | RAM diambil **paling awal**, karena setiap perintah yang dijalankan sesudahnya ikut mengubah isi memori. Lalu data jaringan dan proses, terakhir log di disk. |
| **Minimalkan perubahan pada BE** | Semua hasil disimpan ke **media eksternal steril**, **bukan** ke drive `C:` milik BE. Menulis ke `C:` dapat menimpa *unallocated space* yang berisi data terhapus. |
| **Integritas (keutuhan)** | Setiap file di-hash **SHA-256** (utama) dan **MD5** (pendamping). Salinan diverifikasi dengan membandingkan nilai hash. |
| **Dapat diaudit (*auditability*)** | Seluruh sesi PowerShell direkam (`Start-Transcript`), termasuk waktu mulai/selesai dan kode keluar tools. |
| **Dapat diulang (*repeatability*)** | Perintah, versi tools, dan hash tools dicatat sehingga pemeriksa lain dapat menilai proses yang sama. |
 
> ⚠️ **Keterbatasan yang wajib dicatat di Berita Acara:** live response **pasti** meninggalkan jejak pada sistem (proses PowerShell, winpmem, driver memori, dsb.). Perintah seperti `ipconfig`, `netstat`, `tasklist` adalah **binari milik sistem BE**; pada sistem yang terindikasi *rootkit*, keluarannya bisa dimanipulasi. Analisis citra RAM (mis. dengan Volatility) menjadi pembanding independen terhadap keluaran perintah-perintah ini.
 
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
 
## Persiapan
 
- [ ] **Media eksternal steril** (SSD/HDD USB 3.0), sudah di-*wipe* dan diformat **NTFS** (exFAT juga bisa; FAT32 **tidak bisa** menampung file > 4 GB).
- [ ] Kapasitas media **≥ 1,5 × kapasitas RAM** BE + ±5 GB untuk log.
- [ ] Di media tersebut sudah ada folder `Tools\` berisi `winpmem_mini_x64.exe` (unduh dari rilis resmi GitHub *Velocidex/WinPmem*), dan **hash SHA-256-nya sudah dicatat** sejak di kantor.
- [ ] Formulir: Berita Acara, *Chain of Custody*, label BE.
- [ ] Kamera untuk dokumentasi layar **sebelum** perangkat disentuh.
- [ ] Jam rujukan (mis. jam ponsel tersinkron jaringan) untuk mencatat **selisih waktu** sistem BE.
 
**Di TKP, sebelum mengetik apa pun:**
 
1. Foto layar, posisi perangkat, kabel, dan perangkat yang terhubung.
2. **Jangan matikan** perangkat. Jika ada *screensaver*/terkunci, catat kondisinya.
3. Catat waktu dari jam rujukan → nanti dibandingkan dengan `system_time.txt`.
4. Hubungkan media eksternal, catat **huruf drive** yang muncul (mis. `E:`).
 
---
 
## Langkah 1 — Buka PowerShell sebagai Administrator
 
Tekan **Win + X** → **Windows PowerShell (Admin)** / **Terminal (Admin)** → klik **Yes** pada UAC.
 
> Hak Administrator **wajib**: winpmem, `wevtutil` (log Security), dan `manage-bde` akan gagal tanpanya.
 
---
 
## Langkah 2 — Isi Variabel Perkara
 
> ✏️ **Ubah 5 baris pertama** sesuai perkara, lalu copy-paste seluruh blok.
 
```powershell
# ======== UBAH SESUAI PERKARA ========
$DestDrive     = "E:"                       # media TUJUAN: media eksternal steril (BUKAN drive BE)
$CaseID        = "DF-001"                   # nomor perkara / LP
$BEID          = "BE-001"                   # nomor barang bukti
$Examiner      = "NAMA / PANGKAT / NRP"     # identitas pemeriksa
$ToolSource    = "$DestDrive\Tools\winpmem_mini_x64.exe"
# =====================================
 
$Case = "$DestDrive\$CaseID\$BEID"
 
# --- Pemeriksaan awal ---
$IsAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if ($IsAdmin) { Write-Host "[OK] Berjalan sebagai Administrator" -ForegroundColor Green } else { Write-Host "[STOP] Bukan Administrator! Tutup & buka ulang PowerShell (Admin)." -ForegroundColor Red }
if (Test-Path "$DestDrive\") { Write-Host "[OK] Media tujuan ditemukan: $DestDrive" -ForegroundColor Green } else { Write-Host "[STOP] Drive $DestDrive tidak ditemukan!" -ForegroundColor Red }
if ($env:SystemDrive -eq $DestDrive) { Write-Host "[STOP] Media tujuan = drive sistem BE! Gunakan media eksternal." -ForegroundColor Red }
if (Test-Path $ToolSource) { Write-Host "[OK] winpmem ditemukan" -ForegroundColor Green } else { Write-Host "[STOP] winpmem tidak ada di $ToolSource" -ForegroundColor Red }
if (Test-Path $Case) { Write-Host "[PERINGATAN] Folder $Case sudah ada. Gunakan BEID lain agar hasil tidak tercampur." -ForegroundColor Yellow }
```
 
✅ Lanjut **hanya jika** semua baris berwarna hijau `[OK]`.
 
> 💡 Jika jendela PowerShell tidak sengaja tertutup: buka lagi sebagai Admin, jalankan ulang **Langkah 2 saja**, lalu lanjutkan dari langkah terakhir yang belum selesai.
 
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
=== INFORMASI AKUISISI ===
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
"@ | Out-File "$Case\01_Documentation\case_info.txt" -Encoding UTF8
 
Get-ChildItem $Case
```
 
---
 
## Langkah 4 — Siapkan & Hash Tools (winpmem)
 
Hash tools dicatat untuk membuktikan bahwa alat yang dipakai adalah alat yang sah dan tidak dimodifikasi.
 
```powershell
Copy-Item $ToolSource "$Case\06_Tools\" -Force
Get-ChildItem "$Case\06_Tools" -File | Get-FileHash -Algorithm SHA256 |
Select-Object Algorithm, Hash, Path |
Export-Csv "$Case\05_Hash\tools_SHA256.csv" -NoTypeInformation
 
Import-Csv "$Case\05_Hash\tools_SHA256.csv" | Format-List
```
 
✅ **Bandingkan** hash yang tampil dengan hash yang dicatat di kantor. Jika **berbeda → STOP**, jangan pakai tools tersebut.
 
---
 
## Langkah 5 — Akuisisi Memori (RAM)
 
### 5a. Cek kapasitas
 
```powershell
$RamBytes = (Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory
$FreeBytes = (Get-PSDrive $DestDrive.TrimEnd(':')).Free
"RAM BE        : {0:N2} GB" -f ($RamBytes/1GB)
"Ruang kosong  : {0:N2} GB" -f ($FreeBytes/1GB)
if ($FreeBytes -gt ($RamBytes * 1.2)) { Write-Host "[OK] Ruang media cukup" -ForegroundColor Green } else { Write-Host "[STOP] Ruang media TIDAK cukup!" -ForegroundColor Red }
```
 
### 5b. Dump RAM
 
⏳ Proses berlangsung beberapa menit (±1–2 menit per 8 GB pada USB 3.0). **Jangan sentuh perangkat** selama proses. Teks berwarna merah dari winpmem umumnya hanya log progres, bukan error.
 
```powershell
$MemOut = "$Case\03_Memory\${BEID}_memory.mem"
$MemLog = "$Case\01_Documentation\winpmem_log.txt"
$t0 = Get-Date
& "$Case\06_Tools\winpmem_mini_x64.exe" $MemOut 2>&1 | Tee-Object -FilePath $MemLog
$ExitCode = $LASTEXITCODE
$t1 = Get-Date
"Exit code: $ExitCode | Mulai: $($t0.ToString('yyyy-MM-dd HH:mm:ss zzz')) | Selesai: $($t1.ToString('yyyy-MM-dd HH:mm:ss zzz')) | Durasi: $($t1 - $t0)" | Tee-Object -FilePath $MemLog -Append
```
 
### 5c. Hash & cek ukuran RAM
 
```powershell
Get-FileHash $MemOut -Algorithm SHA256 |
Select-Object Algorithm, Hash, Path |
Export-Csv "$Case\05_Hash\memory_SHA256.csv" -NoTypeInformation
 
Get-Item $MemOut | Select-Object Name, Length, CreationTime, LastWriteTime | Format-List
Import-Csv "$Case\05_Hash\memory_SHA256.csv" | Format-List
"Ukuran dump : {0:N2} GB  |  RAM fisik : {1:N2} GB" -f ((Get-Item $MemOut).Length/1GB), ($RamBytes/1GB)
```
 
✅ Ukuran dump harus **mendekati atau sedikit di atas** ukuran RAM fisik (selisih wajar karena *memory-mapped I/O*). Jika jauh lebih kecil (mis. 0 KB) → akuisisi gagal, lihat [Pemecahan Masalah](#pemecahan-masalah).
 
📝 **Tulis nilai SHA-256 RAM di Berita Acara.**
 
---
 
## Langkah 6 — Akuisisi Data Volatile
 
Satu blok, langsung copy-paste semuanya. Setiap item menampilkan `[OK]` atau `[GAGAL]`; item yang gagal tetap tercatat pesan error-nya di file masing-masing (tidak menghentikan proses).
 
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
 
# --- 1. Waktu (acuan seluruh timeline) ---
Save-Vol "system_time.txt"  { "Lokal : " + (Get-Date -Format 'yyyy-MM-dd HH:mm:ss.fff zzz'); "UTC   : " + (Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss.fff') }
Save-Vol "timezone.txt"     { Get-TimeZone | Format-List * }
Save-Vol "uptime.txt"       { $os = Get-CimInstance Win32_OperatingSystem; "Last boot: $($os.LastBootUpTime)"; "Uptime   : $((Get-Date) - $os.LastBootUpTime)" }
 
# --- 2. Jaringan (paling cepat berubah) ---
Save-Vol "netstat.txt"      { netstat -ano }
Save-Vol "netstat_binary.txt" { netstat -anob }
Get-NetTCPConnection -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess,
    @{n='ProcessName';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}}, CreationTime |
  Export-Csv "$Case\02_Volatile\tcp_connections.csv" -NoTypeInformation; Write-Host "[OK]    tcp_connections.csv" -ForegroundColor Green
Save-Vol "arp_cache.txt"    { arp -a }
Save-Vol "dns_cache.txt"    { ipconfig /displaydns }
Save-Vol "ipconfig.txt"     { ipconfig /all }
Save-Vol "routing_table.txt" { route print }
Save-Vol "net_shares.txt"   { net share }
Save-Vol "net_sessions.txt" { net session }
Save-Vol "wifi_profiles.txt" { netsh wlan show profiles }
 
# --- 3. Proses & sesi pengguna ---
Save-Vol "processes.csv"    { tasklist /v /fo csv }
Get-Process | Select-Object Id, ProcessName, CPU, WorkingSet64, StartTime, Path |
  Export-Csv "$Case\02_Volatile\process_detail.csv" -NoTypeInformation; Write-Host "[OK]    process_detail.csv" -ForegroundColor Green
Get-CimInstance Win32_Process |
  Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine, CreationDate |
  Export-Csv "$Case\02_Volatile\process_cmdline.csv" -NoTypeInformation; Write-Host "[OK]    process_cmdline.csv" -ForegroundColor Green
Save-Vol "current_user.txt" { whoami /all }
Save-Vol "user_sessions.txt" { query user }
Save-Vol "logged_on_users.txt" { Get-CimInstance Win32_LoggedOnUser | Select-Object Antecedent, Dependent | Format-Table -AutoSize }
 
# --- 4. Layanan, sistem, penyimpanan ---
Save-Vol "services.txt"     { Get-Service | Where-Object Status -eq "Running" | Format-Table Name, DisplayName, Status -AutoSize }
Save-Vol "hostname.txt"     { hostname }
Save-Vol "systeminfo.txt"   { systeminfo }
Save-Vol "volumes.txt"      { Get-Volume | Format-Table -AutoSize }
Save-Vol "mapped_drives.txt" { Get-PSDrive -PSProvider FileSystem | Format-Table -AutoSize; net use }
Save-Vol "usb_devices.txt"  { Get-PnpDevice -PresentOnly | Where-Object InstanceId -like 'USB*' | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize }
Save-Vol "encryption_status.txt" { manage-bde -status }
 
Get-ChildItem "$Case\02_Volatile" | Select-Object Name, Length | Format-Table -AutoSize
```
 
> 📌 `netstat_binary.txt` memetakan koneksi ke nama program; `process_cmdline.csv` memuat **baris perintah lengkap** tiap proses — sangat berguna untuk mengungkap malware, skrip, atau aplikasi yang dijalankan dengan parameter tersembunyi.
 
### 6b. (Opsional, Penting) Kunci Pemulihan BitLocker
 
Jika `encryption_status.txt` menunjukkan **Protection On**, ambil *recovery key* **sekarang** — setelah perangkat dimatikan, disk tidak dapat dibaca tanpa kunci ini.
 
```powershell
Get-Volume | Where-Object { $_.DriveLetter -and $_.DriveType -eq 'Fixed' } | ForEach-Object {
    "===== Drive $($_.DriveLetter): ====="
    manage-bde -protectors -get "$($_.DriveLetter):"
} | Out-String -Width 4096 | Out-File "$Case\02_Volatile\bitlocker_protectors.txt" -Encoding UTF8
Get-Content "$Case\02_Volatile\bitlocker_protectors.txt"
```
 
> 🔒 File ini berisi kunci dekripsi. Perlakukan sebagai **data rahasia**, catat dalam Berita Acara, dan batasi aksesnya.
 
---
 
## Langkah 7 — Akuisisi Data Non-Volatile (Event Log)
 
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
    wevtutil epl "$l" "$out" 2>$null
    if ($LASTEXITCODE -eq 0) { Write-Host "[OK]    $l" -ForegroundColor Green } else { Write-Host "[LEWATI] $l (tidak ada/nonaktif)" -ForegroundColor Yellow }
}
Get-ChildItem "$Case\04_NonVolatile" | Select-Object Name, @{n='MB';e={[math]::Round($_.Length/1MB,2)}} | Format-Table -AutoSize
```
 
> Status `[LEWATI]` wajar: beberapa log tidak aktif secara bawaan pada versi Windows tertentu. Catat di Berita Acara.
 
| Log | Nilai pembuktian |
|---|---|
| Security | Logon/logoff (4624/4625/4634), pembuatan akun, perubahan hak akses, penghapusan log (1102) |
| System | Boot/shutdown (6005/6006), instalasi layanan (7045), perubahan waktu sistem |
| PowerShell/Operational | Script block yang dieksekusi (4104) |
| TerminalServices-* | Jejak akses Remote Desktop |
| TaskScheduler | Persistensi lewat *scheduled task* |
| Windows Defender | Deteksi/karantina malware |
| WLAN-AutoConfig | Riwayat koneksi Wi-Fi |
| DriverFrameworks-UserMode | Riwayat pemasangan perangkat USB |
 
---
 
## Langkah 8 — Hash Manifest
 
Menghitung **SHA-256 dan MD5** untuk setiap file bukti.
 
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
```
 
---
 
## Langkah 9 — Paket Logis (ZIP) + Hash
 
```powershell
$Zip = "$Case\${BEID}_logical.zip"
Compress-Archive -Path "$Case\02_Volatile","$Case\04_NonVolatile" -DestinationPath $Zip -CompressionLevel Optimal -Force
 
Get-FileHash $Zip -Algorithm SHA256 |
Select-Object Algorithm, Hash, Path |
Export-Csv "$Case\05_Hash\logical_SHA256.csv" -NoTypeInformation
 
Import-Csv "$Case\05_Hash\logical_SHA256.csv" | Format-List
```
 
📝 **Tulis nilai SHA-256 ZIP di Berita Acara.**
 
---
 
## Langkah 10 — Salinan Master & Working + Verifikasi
 
- **Master** = salinan arsip, **tidak boleh** dibuka/dianalisis.
- **Working** = salinan untuk analisis di laboratorium.
 
> 💡 Idealnya Master disimpan di **media terpisah**. Untuk itu, ubah baris `$MasterDir` ke drive lain, mis. `"F:\$CaseID\$BEID\Master"`.
 
```powershell
$MasterDir  = "$Case\Master"
$WorkingDir = "$Case\Working"
New-Item -ItemType Directory -Path $MasterDir, $WorkingDir -Force | Out-Null
 
$Items = @($MemOut, $Zip)
foreach ($i in $Items) {
    $n = Split-Path $i -Leaf
    Write-Host "Menyalin $n ..."
    Copy-Item $i "$MasterDir\$n"
    Copy-Item "$MasterDir\$n" "$WorkingDir\$n"
}
 
# --- Verifikasi hash: Original vs Master vs Working ---
$Result = foreach ($i in $Items) {
    $n = Split-Path $i -Leaf
    Write-Host "Verifikasi $n ..."
    $o = (Get-FileHash $i                -Algorithm SHA256).Hash
    $m = (Get-FileHash "$MasterDir\$n"   -Algorithm SHA256).Hash
    $w = (Get-FileHash "$WorkingDir\$n"  -Algorithm SHA256).Hash
    [PSCustomObject]@{
        File     = $n
        Original = $o
        Master   = $m
        Working  = $w
        Status   = if (($o -eq $m) -and ($m -eq $w)) { "MATCH" } else { "MISMATCH" }
    }
}
$Result | Export-Csv "$Case\05_Hash\copy_verification.csv" -NoTypeInformation
$Result | ForEach-Object {
    if ($_.Status -eq "MATCH") { Write-Host "[MATCH]    $($_.File)" -ForegroundColor Green }
    else { Write-Host "[MISMATCH] $($_.File) -> SALIN ULANG!" -ForegroundColor Red }
}
```
 
✅ Semua harus **`[MATCH]`**. Jika ada `[MISMATCH]`, hapus salinan yang bermasalah lalu ulangi Langkah 10 (media atau kabel kemungkinan bermasalah).
 
---
 
## Langkah 11 — Finalisasi
 
```powershell
"Selesai (lokal BE) : $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')" | Out-File "$Case\01_Documentation\case_info.txt" -Append -Encoding UTF8
"Selesai (UTC)      : $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss')) UTC" | Out-File "$Case\01_Documentation\case_info.txt" -Append -Encoding UTF8
Stop-Transcript
 
# Hash dokumentasi (transcript, case_info, log winpmem)
Get-ChildItem "$Case\01_Documentation" -File | Get-FileHash -Algorithm SHA256 |
Select-Object Algorithm, Hash, Path |
Export-Csv "$Case\05_Hash\documentation_SHA256.csv" -NoTypeInformation
 
# Ringkasan untuk Berita Acara
Write-Host "`n========== RINGKASAN UNTUK BERITA ACARA ==========" -ForegroundColor Cyan
Get-Content "$Case\01_Documentation\case_info.txt"
Write-Host "`n--- SHA-256 RAM ---" -ForegroundColor Cyan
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
2. Salin nilai hash ke Berita Acara & formulir *Chain of Custody*.
3. Lepas media dengan **Safely Remove Hardware** (jangan dicabut langsung).
4. Segel & beri label media; tentukan tindakan terhadap BE (dimatikan/disita) sesuai prosedur dan kondisi enkripsi.
 
---
 
## Struktur Hasil Akhir
 
```
E:\DF-001\BE-001\
├── 01_Documentation\   case_info.txt, transcript_*.txt, winpmem_log.txt
├── 02_Volatile\        waktu, jaringan, proses, sesi, layanan, volume, enkripsi
├── 03_Memory\          BE-001_memory.mem
├── 04_NonVolatile\     *.evtx (Security, System, PowerShell, RDP, dll.)
├── 05_Hash\            tools, memory, hash_manifest, logical, copy_verification, documentation
├── 06_Tools\           winpmem_mini_x64.exe
├── Master\             BE-001_memory.mem, BE-001_logical.zip   (ARSIP — jangan dibuka)
├── Working\            BE-001_memory.mem, BE-001_logical.zip   (untuk analisis)
└── BE-001_logical.zip
```
 
---
 
## Pemecahan Masalah
 
| Gejala | Penyebab umum | Solusi |
|---|---|---|
| `Access is denied` / winpmem gagal | Tidak berjalan sebagai Admin | Tutup, buka PowerShell **(Admin)**, jalankan ulang Langkah 2 |
| File `.mem` berukuran 0 / sangat kecil | Driver winpmem diblokir antivirus, *Memory Integrity* (HVCI), atau Secure Boot policy | Catat di Berita Acara; coba versi winpmem lain atau tools alternatif (mis. Magnet RAM Capture, DumpIt). **Jangan** menonaktifkan antivirus BE tanpa pertimbangan & pencatatan |
| `There is not enough space on the disk` | Media penuh / FAT32 | Gunakan media NTFS/exFAT berkapasitas lebih besar |
| `The term '...' is not recognized` | Variabel hilang karena jendela tertutup | Jalankan ulang **Langkah 2** |
| `query user` error | Tidak tersedia di Windows edisi Home | Wajar, data sesi tetap ada di `logged_on_users.txt` |
| `[LEWATI]` pada event log | Log tidak aktif di sistem tersebut | Wajar, catat di Berita Acara |
| Teks merah saat winpmem berjalan | winpmem menulis progres ke *stderr* | Abaikan selama Exit code = 0 dan ukuran file sesuai |
| `Compress-Archive` gagal | File sedang dipakai / path terlalu panjang | Ulangi Langkah 9; pastikan tidak ada file yang sedang dibuka |
 
---
 
## Perubahan dari Skrip Asli
 
| # | Skrip asli | Versi ini | Alasan |
|---|---|---|---|
| 1 | Hasil ditulis ke `C:\DF-001` | Ditulis ke **media eksternal** (`$DestDrive`) | Menulis ke disk BE dapat menimpa data terhapus di *unallocated space* → merusak keutuhan bukti |
| 2 | Data volatile diambil **sebelum** RAM | RAM diambil **paling awal** | Urutan volatilitas RFC 3227: tiap perintah mengubah isi memori |
| 3 | winpmem dipindah **sebelum** folder `06_Tools` dibuat | Folder dibuat dulu, lalu tools disalin | Urutan asli menyebabkan error |
| 4 | Hash RAM berada di bagian Non-Volatile | Dipindah ke langkah RAM | Hash diambil sesegera mungkin setelah akuisisi |
| 5 | `Out-File` biasa | `Out-String -Width 4096` | `Out-File` memotong kolom sesuai lebar konsol → data hilang |
| 6 | Tanpa cek Admin / ruang disk | Ada pemeriksaan awal | Mencegah akuisisi gagal di tengah jalan |
| 7 | Tanpa rekaman sesi | `Start-Transcript` + `case_info.txt` | *Audit trail* untuk pembuktian di persidangan |
| 8 | Tools tidak di-hash | Hash tools dicatat | Membuktikan alat yang dipakai sah & tidak dimodifikasi |
| 9 | Hanya SHA-256 | SHA-256 + MD5 di manifest | Kompatibel dengan format laporan laboratorium yang masih memakai MD5 |
| 10 | Hanya 3 event log | 12 log bernilai pembuktian | PowerShell, RDP, Task Scheduler, Defender, USB, Wi-Fi |
| 11 | Data volatile dasar | + command line proses, koneksi TCP per proses, routing, share, USB, uptime, BitLocker key | Artefak penting untuk analisis intrusi/malware & dekripsi |
| 12 | Hanya RAM yang disalin ke Master/Working | RAM + ZIP logis, dengan status **MATCH/MISMATCH** | Verifikasi lebih lengkap & mudah dibaca |
| 13 | Banyak *backtick* (`` ` ``) untuk lanjut baris | Tanpa *backtick* | *Backtick* rawan gagal saat di-*paste* jika ada spasi tersembunyi |
 
---
 
## Dasar Hukum & Standar
 
- **UU ITE** (UU No. 11/2008 jo. UU No. 19/2016 jo. UU No. 1/2024) — **Pasal 5**: informasi/dokumen elektronik dan hasil cetaknya merupakan alat bukti hukum yang sah; **Pasal 6**: sah sepanjang dapat diakses, ditampilkan, **dijamin keutuhannya**, dan dapat dipertanggungjawabkan → dipenuhi melalui hash, verifikasi salinan, dan *audit trail*.
- **SKKNI — Kepmenaker No. 47 Tahun 2022** (Forensik Digital) — acuan kompetensi akuisisi bukti digital.
- **SNI ISO/IEC 27037:2014** (adopsi ISO/IEC 27037:2012) — Pedoman identifikasi, pengumpulan, akuisisi, dan preservasi bukti digital (prinsip *relevance, reliability, sufficiency*; *auditability, repeatability, reproducibility, justifiability*).
- **RFC 3227** — *Guidelines for Evidence Collection and Archiving* (urutan volatilitas).
- **NIST SP 800-86** — *Guide to Integrating Forensic Techniques into Incident Response*.
- **NIST FIPS 180-4** — *Secure Hash Standard* (SHA-1/SHA-256).
- **WinPmem** — dokumentasi dan rilis resmi *tools* (github.com/Velocidex/WinPmem).
 
---
 
*Dokumen ini adalah panduan teknis lapangan dan bukan pengganti prosedur resmi. Prosedur administrasi penyidikan (surat perintah, penyitaan, berita acara) tetap mengikuti ketentuan dan SOP yang berlaku di satuan masing-masing.*
 
