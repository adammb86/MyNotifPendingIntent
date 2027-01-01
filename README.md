# MyNotifPendingIntent

Demo PendingIntent di Android (Java): notifikasi yang membuka halaman web saat diketuk.

## Yang bisa dicoba

- Tekan **Send Notif**. Notifikasi muncul setelah 5 detik.
- Ketuk notifikasinya untuk membuka halaman web di browser.

## Isi proyek

- `MainActivity.java`: membuat notifikasi dengan `PendingIntent` ke alamat web

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 5.0 (API 21) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyNotifPendingIntent.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyNotifPendingIntent
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Kode ini belum membuat *notification channel*, sehingga notifikasinya tidak tampil di Android 8.0 (API 26) ke atas. Pakai emulator dengan API 25 atau di bawahnya.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.4. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
