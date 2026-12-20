# Mantung Turbo Gaming

Aplikasi Android (Kotlin, tanpa dependensi pihak ketiga) bergaya ROG merah-hitam.
minSdk 26 · targetSdk 34 · paket `com.mantung.turbo`.

## Cara mendapatkan APK
**A. Tanpa PC (GitHub Actions)**: buat repo GitHub, unggah isi folder ini, buka tab *Actions* > *Build APK* > unduh artifact `MantungTurboGaming-apk`.
**B. Android Studio**: File > Open folder ini > Build > Build APK(s) (JDK 17).

## Setelah dipasang
1. Tab **IZIN**: beri izin overlay, akses penggunaan, ubah pengaturan sistem, Jangan Ganggu, notifikasi, rekam layar.
2. (Disarankan) jalankan sekali dari ADB/PC:
   `adb shell pm grant com.mantung.turbo android.permission.WRITE_SECURE_SETTINGS`
   `adb shell pm grant com.mantung.turbo android.permission.DUMP`
3. Tab **BERANDA**: tambah game > LUNCURKAN. Di dalam game, geser dari handle merah di tepi layar untuk membuka panel.

## Fitur dan sumber datanya (semua dibaca langsung dari perangkat)
| Fitur | Sumber nyata |
|---|---|
| RAM | `ActivityManager.MemoryInfo` |
| CPU | `/proc/stat` (beban) dan `scaling_cur_freq` (clock); N/A bila diblokir ROM |
| GPU | sysfs Adreno/Mali; N/A bila diblokir ROM |
| FPS game | `dumpsys SurfaceFlinger --latency` (butuh izin DUMP); N/A + alasan bila ditolak |
| Suhu / baterai / termal | `BatteryManager`, `PowerManager.getCurrentThermalStatus` |
| Ping, jitter, loss | koneksi TCP nyata ke 1.1.1.1:443, jendela 20 sampel |
| Optimasi jaringan | benchmark kueri DNS UDP nyata, lalu Private DNS (butuh WRITE_SECURE_SETTINGS) + WifiLock low-latency |
| Pembersih RAM | `killBackgroundProcesses`; hasil = selisih RAM bebas terukur |
| Mode Hemat/Seimbang/Performa | battery saver sistem, kecerahan, DND, pembersih RAM; governor CPU hanya jika root |
| Optimasi sentuhan | tekan-tahan 250 ms + animasi 0.5x; uji sampling & latensi sentuh nyata |
| AI Script | mesin aturan on-device: baca metrik > temuan > perbaikan yang benar-benar dijalankan |
| Screenshot / rekam layar | MediaProjection (rekaman tanpa audio) |
| Panel swipe + HUD | overlay `TYPE_APPLICATION_OVERLAY` |

## Batasan
Tanpa root tidak ada aplikasi yang dapat menaikkan clock CPU/GPU atau mengubah sampling sentuh hardware.
Aplikasi ini hanya memakai kontrol yang tersedia bagi aplikasi biasa dan menampilkan N/A bila data tak terbaca.
