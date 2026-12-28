# Aplikasi SPV Teknis — 295 Technology Solution

Antarmuka web untuk kontrol harian SPV Teknis: Dashboard, Log Harian, Verifikasi QC, dan Gangguan Site.

Situs standalone: https://295-solution.github.io/app-spv-teknis-295/

Repositori ini hanya berisi kode antarmuka dan dokumentasi. Data operasional disimpan di Google Sheets dan diakses melalui Google Apps Script.

## Sinkronisasi

- \`Index.html\`: antarmuka untuk Google Apps Script.
- \`Index.txt\`: salinan \`Index.html\` untuk memudahkan penyalinan.
- \`docs/index.html\`: salinan yang sama untuk GitHub Pages dari branch \`main\`, folder \`/docs\`.

Di dalam Apps Script, antarmuka menggunakan \`google.script.run\`. Di situs standalone, antarmuka menggunakan API JSON Apps Script v1.3 tanpa mengirim cookie Google.

## Login

Pengguna masuk menggunakan email dan PIN yang diverifikasi oleh server. Hanya akun Manajer dan SPV Teknis yang terdaftar dapat mengakses data. Sesi berlaku selama 30 hari.
