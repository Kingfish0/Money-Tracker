# Money Tracker – Android via PWA

Aplikasi ini dapat dipasang di Android tanpa Android Studio dengan cara di-host sebagai situs HTTPS lalu dipasang dari Chrome.

## Fitur
- Catat pemasukan/pengeluaran dan saldo bulanan.
- Target biaya hidup (default Rp1.000.000).
- Kategori sesuai anggaran pengguna.
- Scan barcode produk dan QR code memakai kamera (BarcodeDetector browser).
- OCR struk memakai Tesseract.js; pemuatan OCR pertama memerlukan internet.
- Penyimpanan transaksi lokal pada browser (localStorage).
- Ekspor CSV, backup dan restore JSON.
- Service worker untuk cache aplikasi setelah kunjungan pertama.

## Cara termudah dari HP Android
1. Ekstrak ZIP.
2. Buat akun GitHub atau masuk ke github.com melalui Chrome.
3. Buat repository baru bernama `money-tracker`, set Public.
4. Unggah empat file: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` ke root repository.
5. Buka Settings repository → Pages → Build and deployment: Deploy from a branch → `main` → `/ (root)` → Save.
6. Tunggu GitHub Pages menerbitkan situs. Alamat biasanya `https://USERNAME.github.io/money-tracker/`.
7. Buka alamat itu di Chrome Android, pilih menu ⋮ → Install app / Tambahkan ke layar utama.
8. Izinkan akses kamera saat memakai scan.

## Batasan penting
- Ini PWA yang dapat dipasang seperti aplikasi, bukan file APK native.
- Pemindaian kamera memerlukan HTTPS dan izin kamera; gunakan Chrome Android terbaru.
- Barcode produk hanya membaca kode. Nama/harga produk belum otomatis diketahui tanpa layanan katalog produk.
- QRIS hanya membaca payload QR. Aplikasi tidak memproses atau memverifikasi pembayaran.
- OCR memerlukan internet saat pertama memuat Tesseract.js dan bahasa OCR.
- Data transaksi tersimpan lokal pada browser/perangkat tersebut. Jangan hapus data situs/browser tanpa membuat backup JSON.
- Ekspor CSV dan backup JSON tersedia di menu Pengaturan/Riwayat.
