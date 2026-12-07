# Dokumentasi Pengujian Pengiriman Notifikasi FCM

## 1. Tujuan Pengujian

Pengujian ini dilakukan untuk memastikan bahwa backend Python Flask berhasil mengirimkan notifikasi menggunakan Firebase Cloud Messaging (FCM) ke aplikasi Flutter `latihan_pertemuan8`.

## 2. Persiapan

Sebelum melakukan pengujian, beberapa hal yang perlu dipastikan:

- Aplikasi Flutter berhasil dijalankan.
- Pengguna sudah login ke aplikasi.
- FCM Token berhasil diperoleh dari perangkat.
- FCM Token berhasil disimpan ke tabel `devices` pada database `kampus_notif`.
- Backend Flask berjalan pada `http://localhost:5000`.

## 3. Pengujian Pengiriman Notifikasi

Pengiriman notifikasi dilakukan menggunakan Postman dengan konfigurasi berikut:

- **Method:** POST
- **Endpoint:** `/api/notifications`
- **Target:** User
- **User ID:** 1

### Request Body

```json
{
    "target_type": "user",
    "user_id": 1,
    "title": "Tes Notifikasi Flutter",
    "body": "Halo! Notifikasi dari backend berhasil dikirim.",
    "data": {
        "kategori": "pengumuman"
    }
}
```

### Hasil Pengujian

Backend berhasil memproses permintaan pengiriman notifikasi dan meneruskannya ke Firebase Cloud Messaging.

Hasil yang diharapkan:
- `recipient_count`: 1
- `sent_count`: 1
- `failed_count`: 0

## 4. Bukti Notifikasi Berhasil Diterima

Notifikasi berhasil diterima pada perangkat Android yang menjalankan aplikasi Flutter `latihan_pertemuan8`.

**Screenshot 1 — Notifikasi Masuk pada Perangkat Android**

Berikut merupakan bukti notifikasi berhasil dikirim melalui Firebase Cloud Messaging dan diterima oleh aplikasi Flutter.

![Bukti Notifikasi Berhasil](a.jpeg)

## 5. Kesimpulan

Berdasarkan hasil pengujian, integrasi backend Python Flask dengan Firebase Cloud Messaging dan aplikasi Flutter `latihan_pertemuan8` berhasil dilakukan.

FCM Token berhasil disimpan ke database, backend berhasil mengirimkan notifikasi kepada user yang dituju, dan notifikasi berhasil diterima pada perangkat Android.

Dengan demikian, pengujian pengiriman notifikasi menggunakan Firebase Cloud Messaging dinyatakan **berhasil**.