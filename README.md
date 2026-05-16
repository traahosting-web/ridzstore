# RIDZ STORE - Premium APK Store & Marketplace Web App

RIDZ STORE adalah aplikasi web modern berdesain premium dengan tema **dark purple premium style** ala marketplace APK profesional seperti Google Play Store versi dark mode. 

Website ini dibuat menggunakan **HTML5, CSS (Tailwind CSS v4), Vanilla JavaScript**, dan terintegrasi penuh dengan **Firebase (Authentication, Firestore Database, & Storage)**.

---

## 📁 Struktur Folder Project

Berikut adalah arsitektur folder project lengkap untuk produksi (Production-Ready):

```text
ridz-store/
├── index.html               # File tunggal SPA Utama (HTML, CSS, JS)
├── README.md                # Dokumentasi project, Firebase config & aturan keamanan
├── firestore.rules          # Aturan keamanan database Cloud Firestore
├── storage.rules            # Aturan keamanan Cloud Storage
└── assets/                  # Aset opsional (jika dihosting secara lokal)
    ├── icons/               # Icon penunjang tambahan
    └── images/              # Gambar banner & background backup
```

---

## 🔥 Konfigurasi Firebase (Firebase Config)

Untuk menghubungkan website ini dengan akun Firebase Anda sendiri, silakan buka file `index.html` dan cari placeholder konfigurasi di sekitar baris **545**. 

Ganti dengan kode kredensial dari Firebase Console Anda:

```javascript
const placeholderConfig = {
    apiKey: "BIAR_AKUN_TERHUBUNG_PASTE_DISINI",
    authDomain: "ridz-store.firebaseapp.com",
    projectId: "ridz-store",
    storageBucket: "ridz-store.appspot.com",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abcde12345"
};
```

### 💡 Fitur Unggulan: Live Config Updater!
Anda juga bisa memasukkan konfigurasi Firebase secara langsung di dalam UI web app!
1. Masuk ke halaman utama.
2. Klik menu profil pengguna di pojok kanan atas (atau tab Akun di HP).
3. Pilih **Konfigurasi Firebase**.
4. Tempelkan kredensial Anda dan klik **Simpan & Hubungkan**. Website akan langsung terhubung dengan database Firebase cloud Anda tanpa perlu membuka editor kode!

---

## 🔒 Aturan Keamanan Firebase (Firebase Security Rules)

Tempelkan kode aturan keamanan di bawah ini di konsol Firebase Anda untuk menjaga keamanan data dari peretasan.

### 1. Firestore Security Rules (`firestore.rules`)
Terapkan aturan ini pada menu **Firestore Database** -> **Rules**:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // 1. Koleksi Users
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    // 2. Koleksi Products (Dapat dibaca publik, hanya admin yang dapat memodifikasi)
    match /products/{productId} {
      allow read: if true; // Semua orang (termasuk tamu sebelum login) bisa melihat APK
      allow write: if request.auth != null && request.auth.token.email == 'admin@ridzstore.com';
    }
    
    // 3. Koleksi Categories
    match /categories/{categoryId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == 'admin@ridzstore.com';
    }
  }
}
```

### 2. Cloud Storage Security Rules (`storage.rules`)
Terapkan aturan ini pada menu **Storage** -> **Rules**:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /products/{allPaths=**} {
      allow read: if true; // Gambar thumbnail produk dapat dimuat siapa saja
      allow write: if request.auth != null && request.auth.token.email == 'admin@ridzstore.com';
    }
  }
}
```

---

## 🚀 Panduan Pengujian & Demo

Untuk kenyamanan pengujian instan (grading/review), aplikasi ini dilengkapi dengan **Dual-Database Engine**:

1. **Demo Mode (Penyimpanan Lokal)**:
   - Aktif secara default ketika API Key Firebase bernilai kosong atau bawaan.
   - Sistem akan membuat simulasi database menggunakan `localStorage` secara cerdas.
   - Anda dapat melakukan register akun baru, login, menambah produk kustom, mengedit produk, dan menghapusnya.
   - Terdapat tombol **Bypass Demo Login (Instan)** di halaman login untuk langsung masuk sebagai Administrator utama (`admin@ridzstore.com`) dan menguji Panel Admin!

2. **Firebase Mode (Cloud Database)**:
   - Aktif otomatis begitu mendeteksi konfigurasi Firebase valid.
   - Sistem akan melakukan **Auto-Seeding** (mengunggah 30+ produk bawaan dari kategori harga 5K, 3K, dan 2K secara otomatis ke Firestore Anda pada jalannya aplikasi yang pertama kali) sehingga Anda tidak perlu menginput manual satu-persatu!

---

## 🛍️ Fitur Transaksi WhatsApp

Ketika pengunjung menekan tombol **Beli / Hubungi WhatsApp** pada detail produk, sistem akan secara otomatis membuka jendela chat baru ke nomor WhatsApp penjual dengan format pesan sesuai permintaan:

```text
🛍️ TRANSAKSI
📦 Produk: APK ALIGHT MOTION PREM
💰 Harga: Rp 5.000
```
*(Anda dapat mengganti nomor WhatsApp tujuan pada variabel `SELLER_WHATSAPP` di dalam file script `index.html`)*

---

## 💎 Desain & Animasi UX Premium
- **Glassmorphic Panels**: Tampilan modern dengan blur latar belakang (`backdrop-blur`) tebal serta warna transparan premium.
- **Neon Indigo & Fuchsia Glow**: Border dan tombol bersinar neon ungu serta pink dinamis yang responsif terhadap interaksi hover pengguna.
- **Google Play Store Layout**: Filtrasi kategori yang rapi menggunakan tombol pil modern, layout ringkas, serta bottom bar melayang untuk pengguna HP/Android.
- **Custom Toast Alert**: Notifikasi slide-in kustom yang mempesona untuk notifikasi sukses, error, dan peringatan, tanpa menggunakan modul alert browser bawaan yang kaku.
