# FixLokal

## Deskripsi Aplikasi
Sistem pencarian dan pemesanan jasa
tukang dan reparasi harian.

## Fitur
- Registrasi dan login
- Pencarian jasa
- Pemesanan jasa
- Pembayaran simulasi
- Riwayat pesanan

## Arsitektur
fixlokal/
├── model/
│   ├── Pengguna.java
│   ├── Pelanggan.java
│   ├── Jasa.java
│   ├── Pemesanan.java
│   └── Pembayaran.java
│
├── view/
│   ├── LoginView.java
│   ├── RegistrasiView.java
│   ├── PelangganView.java
│   └── TukangView.java
│
├── controller/
│   ├── LoginController.java
│   ├── RegistrasiController.java
│   └── ...
│
├── service/
│   ├── AuthService.java
│   ├── JasaService.java
│   ├── PemesananService.java
│   └── PembayaranService.java
│
└── util/

## Menjalankan Aplikasi
mvn javafx:run

## Menjalankan Unit Test
mvn test
