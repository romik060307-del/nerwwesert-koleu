# YMOR V3.7.5 – Video Playback Stability

## Fokus perubahan
Memperbaiki ketahanan pemuatan dan pemulihan stream VIDEO tanpa mengganti mekanisme resolver atau membuat URL stream baru secara manual.

## Perubahan source
Hanya dua file Kotlin yang disentuh:

1. `androidApp/src/main/kotlin/com/metrolist/android/playback/MusicService.kt`
   - Jika resource yang diminta untuk video ternyata audio-only, perlakukan sebagai kegagalan video, bukan sukses.
   - Sebelum fallback audio lama dijalankan, refresh stream untuk video ID yang sama melalui resolver yang sama.
   - Percobaan memakai pemilihan client otomatis dan rung resolusi yang lebih rendah (maksimal 720p, 480p, 360p, dibatasi agar tidak melebihi kualitas awal).
   - Tidak mengubah preferensi kualitas pengguna secara permanen.
   - Jika semua retry video gagal, jalur fallback audio yang sudah ada tetap dipertahankan.

2. `androidApp/src/main/kotlin/com/metrolist/android/playback/RecoveryResourceResult.kt`
   - Pemulihan setelah video renderer/decoder gagal tidak lagi sengaja menghapus `videoUrl` sehingga langsung menurunkan sesi menjadi audio-only.
   - Mencoba refresh video ID yang sama dengan resolusi lebih rendah dan mengecualikan profil yang gagal.
   - Saat pemulihan jaringan/client mengembalikan resource tanpa video, coba rung video lebih rendah sebelum mempertahankan resource sebelumnya.

## Tidak diubah
- URL/resolver stream tidak diganti atau di-hardcode.
- Sumber musik, API, antrian, Beranda, UI, Poster Editor, Video Editor, dan pengaturan tidak disentuh.
- Preferensi kualitas yang dipilih pengguna tidak ditulis ulang.

## Verifikasi
- ZIP source lolos `unzip -t`.
- Build Gradle belum dapat dijalankan di lingkungan ini karena wrapper harus mengunduh Gradle 9.8.2 dari `services.gradle.org`, tetapi DNS tidak tersedia (`UnknownHostException`).
- Wajib jalankan GitHub Actions dan uji video pada perangkat sebelum menyatakan bug selesai.
