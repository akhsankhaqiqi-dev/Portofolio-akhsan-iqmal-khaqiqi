# Portofolio Akhsan Iqmal Khaqiqi

Situs portofolio statis (satu file `index.html`, tanpa build). Alamat target: https://portofolio-akhsan-iqmal-khaqiqi.vercel.app

## Isi folder
- `index.html`: seluruh situs (CSS, JS, font, dan gambar sudah di dalam file)
- `og.png`: gambar pratinjau saat link dibagikan (WhatsApp, LinkedIn)
- `vercel.json`, `robots.txt`, `sitemap.xml`: pengaturan Vercel dan mesin pencari

## Unggah ke GitHub
1. Buka https://github.com/new, beri nama repositori `portofolio-akhsan-iqmal-khaqiqi`, pilih Public, lalu Create repository.
2. Klik "uploading an existing file", seret semua isi folder ini (bukan zip-nya), lalu Commit changes.

## Daftarkan di Vercel
1. Buka https://vercel.com/signup dan masuk dengan akun GitHub.
2. Klik Add New, lalu Project, dan pilih repositori `portofolio-akhsan-iqmal-khaqiqi`.
3. Framework Preset: Other. Build Command dan Output Directory dikosongkan. Klik Deploy.
4. Setelah selesai, alamatnya muncul di dashboard. Jika nama `portofolio-akhsan-iqmal-khaqiqi` sudah dipakai orang lain, Vercel menambahkan akhiran. Kalau itu terjadi, ganti alamat `https://portofolio-akhsan-iqmal-khaqiqi.vercel.app` di `index.html`, `robots.txt`, dan `sitemap.xml` dengan alamat yang sebenarnya (cari dan ganti semua), lalu commit lagi.

Setiap perubahan yang di-commit ke GitHub otomatis dideploy ulang oleh Vercel.
