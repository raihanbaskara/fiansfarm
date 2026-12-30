<div align="center">

# 🥚 EggSync (Fian's Farm) — Smart IoT Egg Conveyor & AI Ecosystem
### *End-to-End Smart Agriculture: Automated Optical Egg Counting, Real-Time Cloud Inventory, Web Motor Control, and Conversational AI Assistant*

[![Live Demo](https://img.shields.io/badge/Live_Storefront-eggsync.web.id-22c55e?style=for-the-badge&logo=vercel&logoColor=white)](https://www.eggsync.web.id)
[![WhatsApp Bot](https://img.shields.io/badge/AI_Assistant-Local_WhatsApp_Bot-0ea5e9?style=for-the-badge&logo=whatsapp&logoColor=white)](#-4-menjalankan-whatsapp-ai-assistant)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32_|_L298N_|_FC--51_|_LCD_I2C-f59e0b?style=for-the-badge&logo=espressif&logoColor=white)](#-skema-rangkaian-elektronika--spesifikasi-hardware)
[![Academic](https://img.shields.io/badge/Academic-Universitas_Negeri_Malang-b91c1c?style=for-the-badge)](#-kontributor--lisensi)

<p align="center">
  <strong>Proyek Inovasi Digitalisasi Rantai Pasok Peternakan Ayam Kampung Tradisional Menuju Industri Peternakan 4.0</strong><br>
  <em>Kolaborasi Akademik Matakuliah Manajemen Inovasi &ndash; Universitas Negeri Malang bersama Mitra Peternak Ayam Kampung Pasuruan, Jawa Timur.</em>
</p>

---

</div>

## 📌 Daftar Isi
1. [Ringkasan Eksekutif & Latar Belakang](#-ringkasan-eksekutif--latar-belakang)
2. [Desain CAD 3D vs Realisasi Perangkat Keras](#-desain-cad-3d-vs-realisasi-perangkat-keras)
3. [Arsitektur Ekosistem Sistem & Alur Node-RED](#-arsitektur-ekosistem-sistem--alur-node-red)
4. [Skema Rangkaian Elektronika & Spesifikasi Hardware](#-skema-rangkaian-elektronika--spesifikasi-hardware)
5. [Fitur Unggulan Sistem](#-fitur-unggulan-sistem)
6. [Struktur Repositori Monorepo](#-struktur-repositori-monorepo)
7. [Panduan Instalasi & Menjalankan Sistem](#-panduan-instalasi--menjalankan-sistem)
8. [Keamanan & Mekanisme Whitelist](#-keamanan--mekanisme-whitelist)
9. [Kontributor & Lisensi](#-kontributor--lisensi)

---

## 📖 Ringkasan Eksekutif & Latar Belakang

Di peternakan ayam kampung tradisional seperti **Fian's Farm** (Pasuruan, Jawa Timur), pencatatan panen telur dan pengelolaan inventaris selama ini masih dilakukan secara manual menggunakan buku catatan fisik. Metode konvensional ini memiliki sejumlah kelemahan kritis:
* ⚠️ **Kesalahan Penghitungan Manual:** Risiko telur terlewat atau dobel hitung saat proses penghitungan panen.
* ⚠️ **Telur Retak / Pecah Tidak Terlacak:** Kesulitan memantau susut stok antara telur di kandang dan stok siap jual.
* ⚠️ **Asimetri Informasi Stok:** Konsumen e-commerce atau pembeli langsung di peternakan sering menerima informasi stok yang tidak akurat (*out-of-stock* mendadak).
* ⚠️ **Beban Operasional Peternak:** Peternak harus membagi fokus antara pekerjaan fisik di kandang dengan melayani chat pemesanan pelanggan.

### 💡 Solusi Inovasi: Fian's Farm IoT Ecosystem
Proyek ini mengintegrasikan **teknologi mekatronika (IoT Conveyor)**, **Edge Computing (Node-RED Gateway)**, **Cloud Database Real-time (Supabase)**, **E-Commerce Web D2C (React + Vercel)**, dan **Kecerdasan Buatan (Google Gemini 3.5 via WhatsApp Bot)** ke dalam satu ekosistem terpadu yang bekerja secara otomatis 24/7.

```
[ Sensor IR + Conveyor ] ➡️ (MQTT) ➡️ [ Node-RED Gateway ] ➡️ (REST API) ➡️ [ Supabase Cloud ]
                                             ↕️                                        ↕️
[ Admin Dashboard ] ⬅️ (HTTP Control) ───────┼──▶ [ ESP32 Motor Start/Stop/Reset ]     ↕️
[ Pelanggan Web   ] ⬅️ (Live Sync) ──────────┼─────────────────────────────────────────┘
[ Mitra Peternak  ] ⬅️ (Voice Note & Teks) ──▶ [ WhatsApp AI Bot (Gemini 3.5) ] ◀──────┘
```

---

## 🎨 Desain CAD 3D vs Realisasi Perangkat Keras

Perangkat conveyor disimulasikan dan dirancang terlebih dahulu menggunakan pemodelan 3D CAD (*SolidWorks / Computer-Aided Design*) dengan memperhitungkan ergonomi peternakan, jalur jatuh telur yang aman, pelindung samping (*guardrails*), dudukan menara optik sensor IR vertikal, serta kotak kontrol tertutup untuk modul elektronik.

| 🖥️ Desain Konseptual 3D CAD | 🛠️ Realisasi Perangkat Keras Fisik |
| :---: | :---: |
| <img src="docs/images/conveyor_cad_3d.jpeg" alt="Desain 3D CAD Conveyor" width="460"/> | <img src="docs/images/conveyor_physical_hardware.jpeg" alt="Perangkat Keras Fisik Conveyor" width="460"/> |
| *Rancangan digital 3D dengan sasis kustom MC3D, menara sensor optik, dan panel display.* | *Implementasi fisik prototipe operasional dengan sasis kayu, belt conveyor, LCD 16x2 I2C, dan ESP32.* |

---

## 🏗️ Arsitektur Ekosistem Sistem & Alur Node-RED

Ekosistem Fian's Farm dibangun dengan arsitektur modular multi-tier yang tangguh dan andal:

```mermaid
flowchart TD
    subgraph HARDWARE["🏭 Lapisan Fisik & IoT (Peternakan)"]
        IR["Sensor Inframerah (FC-51)"] -->|"Deteksi Sinyal LOW (GPIO 4)"| ESP32["Mikrokontroler ESP32 NodeMCU"]
        ESP32 -->|"PWM Kontrol Motor (GPIO 18, 19, 5)"| MOTOR["Driver Motor L298N + DC Gearbox"]
        ESP32 -->|"I2C Bus (GPIO 21, 22)"| LCD["LCD 16x2 I2C Display"]
    end

    subgraph EDGE["💻 Lapisan Edge Gateway (Laptop Peternakan)"]
        ESP32 -->|"MQTT Pub (1883) 'fiansfarm/conveyor/count'"| BROKER["Aedes / Mosquitto Broker"]
        ESP32 -->|"MQTT Pub (3s) 'fiansfarm/conveyor/heartbeat'"| BROKER
        BROKER --> NR["Node-RED IoT Engine (Port 1880)"]
        NR -->|"Background Daemon (VBS Service)"| SYNC["Payload Validator & Akumulasi"]
        NR -->|"MQTT Pub 'fiansfarm/conveyor/motor'"| ESP32
        NR -->|"REST API /api/stok-telur & /api/conveyor/motor"| API_LOCAL["Local Gateway HTTP API"]
    end

    subgraph CLOUD["☁️ Lapisan Basis Data Cloud (Supabase PostgreSQL)"]
        SYNC -->|"PATCH /stok_inventaris"| DB1[("Tabel Stok Inventaris")]
        SYNC -->|"POST /log_aktivitas"| DB2[("Tabel Log Riwayat Sensor")]
    end

    subgraph APPS["📱 Lapisan Aplikasi & AI Pengguna"]
        DB1 -->|"Vercel Edge API /api/stock"| WEB["Web EggSync & Admin (eggsync.web.id)"]
        DB2 -->|"Serverless Realtime CDC"| WEB
        API_LOCAL <-->|"Kontrol Motor & Status ESP32 Live"| WEB
        WA["Fian's Farm AI - WhatsApp Bot Lokal (Port 3001)"] -->|"Function Tools Query & Update"| DB1
        WA -->|"Function Tools Query & Update"| DB2
        WA <-->|"Start/Stop/Reset & Cek Alat Hidup/Mati"| API_LOCAL
        USER["Mitra Peternak / Owner"] <-->|"Chat Suara / Voice Note & Teks"| WA
        BUYER["Konsumen Publik"] <-->|"Belanja Telur D2C"| WEB
    end

    style HARDWARE fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#f8fafc
    style EDGE fill:#142418,stroke:#22c55e,stroke-width:2px,color:#f8fafc
    style CLOUD fill:#1c1917,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style APPS fill:#0f172a,stroke:#8b5cf6,stroke-width:2px,color:#f8fafc
```

### Visualisasi Flow Editor Node-RED (Edge Gateway)
Alur pemrosesan data, sinkronisasi otomatis ke cloud, kontrol motor dua arah, dan heartbeat liveness dikonfigurasi secara visual melalui Node-RED:

<div align="center">
  <img src="docs/images/nodered_flow.png" alt="Node-RED Flow Diagram Sistem IoT Conveyor Telur Fian's Farm" width="950"/>
  <p><em>Alur Pemrosesan Node-RED Terstruktur (1A–6C): Kontrol Motor Manual &amp; Web API &rarr; Broker Aedes (Port 1883) &rarr; Penghitungan Telur &amp; Cloud Sync Supabase &rarr; Monitor Heartbeat ESP32 &rarr; REST API Stok &amp; Status Motor.</em></p>
</div>

**Fungsi Setiap Jalur Node-RED:**
1. **Kontrol Operasional Motor & Web API (`1A–1E`, `fiansfarm/conveyor/motor`):** Menerima trigger tombol Inject manual maupun permintaan HTTP `POST`/`GET /api/conveyor/motor` (dari Admin Dashboard `eggsync.web.id/admin` dan WhatsApp AI Bot) untuk menjalankan motor (`START`), menjeda motor (`STOP`), dan mereset hitungan sesi ke nol (`RESET`). Saat ESP32 pertama kali diberi daya listrik, motor tetap otomatis langsung berjalan (*auto-start on boot*).
2. **Broker MQTT Aedes (`1E`, Port 1883):** Berfungsi sebagai server MQTT lokal independen di laptop peternakan, bekerja 100% offline tanpa bergantung pada broker internet luar.
3. **Pipeline Ingesti & Sinkronisasi Telur (`2A–4C`, `fiansfarm/conveyor/count`):**
   * Node `MQTT <- fiansfarm/conveyor/count` (dan simulator uji `2A`) menerima payload deteksi telur.
   * Node `Parse JSON` & `Akumulasi Hitungan Telur` memvalidasi data sensor dan memperbarui hitungan sesi.
   * Rantai HTTP Request otomatis: **GET Stok Terkini** &rarr; **Hitung Nilai Baru** &rarr; **PATCH Tabel Stok** &rarr; **POST Log Aktivitas Cloud**.
4. **Monitor Heartbeat ESP32 & REST API Status (`5A–6C`):**
   * Node `MQTT <- fiansfarm/conveyor/heartbeat` menerima sinyal *heartbeat* ESP32 setiap 3 detik (berisi status `alive`, `count`, dan `motor`). Jika tidak ada sinyal `> 9 detik`, sistem langsung menandai `esp32_online: false`.
   * Node `GET /api/stok-telur` menyajikan status real-time `esp32_online`, `motor_running`, `motor_last_command`, dan `stok_terkini` untuk Admin Dashboard maupun asisten WhatsApp AI.

---

## ⚡ Skema Rangkaian Elektronika & Spesifikasi Hardware

### Skema Perkabelan Rangkaian (Wiring Diagram Lengkap)
Seluruh jalur kelistrikan, pembagian daya (*power distribution*), dan isolasi tegangan dirancang agar stabil serta bebas dari gangguan *back-EMF* motor DC:

<div align="center">
  <img src="docs/images/circuit_schematic.png" alt="Skema Rangkaian Elektronika IoT Conveyor Fian's Farm" width="850"/>
  <p><em>Skema Pengkabelan Lengkap: DC Jack 12V &rarr; Step-Down LM2596 (5V) &rarr; ESP32, Sensor IR FC-51 &amp; LCD 16x2 I2C &rarr; Driver L298N &rarr; DC Gearbox Motor.</em></p>
</div>

### Arsitektur Kelistrikan & Distribusi Daya
1. **Jalur Utama 12V DC (Adaptor Eksternal):**
   * Masuk melalui **Jack DC Input**.
   * Menyuplai terminal **12V Driver Motor L298N** untuk memberi torsi penuh pada DC Gearbox Motor penggerak sabuk berjalan.
   * Menyuplai terminal **IN+ Step-Down LM2596**.
2. **Jalur Regulasi 5V DC (LM2596 Step-Down):**
   * Menurunkan tegangan dari 12V ke **5V DC yang stabil** untuk mencegah panas berlebih pada regulator internal mikrokontroler.
   * Menyuplai pin **VIN ESP32**, pin **VCC Sensor IR (FC-51)**, dan pin **VCC Modul LCD 16x2 I2C**.
3. **Common Ground Topology:**
   * Seluruh terminal **GND (Ground)** dari Adaptor 12V, Driver L298N, Modul LM2596, ESP32, Sensor IR, dan LCD I2C dihubungkan menjadi satu (*common ground reference*) guna menjamin keandalan sinyal logika digital.

### Matriks Pinout ESP32 (30-Pin)
| Pin ESP32 | Terhubung Ke | Fungsi / Keterangan |
| :--- | :--- | :--- |
| **GPIO 4 (D4)** | Pin `OUT` Sensor IR (FC-51) | Input Digital Active-LOW saat ada telur memantulkan inframerah. |
| **GPIO 18 (D18)** | Pin `IN1` Driver L298N | Kontrol arah putar motor forward. |
| **GPIO 19 (D19)** | Pin `IN2` Driver L298N | Kontrol arah putar motor reverse / brake. |
| **GPIO 5 (D5)** | Pin `ENA` Driver L298N | Sinyal PWM (1 kHz, 8-bit) untuk mengatur kecepatan konstan conveyor. |
| **GPIO 21 (D21)** | Pin `SDA` Modul LCD 16x2 I2C | Jalur Serial Data bus I2C display lokal. |
| **GPIO 22 (D22)** | Pin `SCL` Modul LCD 16x2 I2C | Jalur Serial Clock bus I2C display lokal. |
| **VIN** | Terminal `OUT+` Step-Down | Suplai daya 5V DC mikrokontroler. |
| **GND** | Common Ground Busbar | Ground bersama sistem. |

---

## 🌟 Fitur Unggulan Sistem

### 1. 🤖 "Fian's Farm AI" — Asisten Suara WhatsApp Berbasis Google Gemini
* **Multimodal Voice Assistant:** Peternak di kandang cukup mengirimkan **Pesan Suara (Voice Note WhatsApp)**, dan AI akan langsung memahami intonasi bahasa lokal Jawa Timur / Indonesia santai.
* **Autonomous Function Calling:**
  * `cek_stok_telur`: Mengecek stok terkini di gudang Supabase.
  * `kurangi_stok_telur`: Mencatat penjualan offline spontan (misal: tetangga beli langsung).
  * `tambah_stok_telur`: Menambah stok panen manual.
  * `cek_status_conveyor`: Mendiagnosis kondisi real-time Gateway Node-RED di laptop (`1880`), status **alat ESP32 hidup atau mati** (`esp32_online` berbasis *heartbeat*), status putaran motor conveyor (`BERJALAN` / `DIJEDA`), deteksi telur terakhir, dan stok gudang.
  * `kontrol_conveyor`: Menyalakan (`START`), menjeda/mematikan (`STOP`), atau mereset hitungan sesi (`RESET`) mesin conveyor penghitung telur langsung lewat chat teks maupun *Voice Note* (dilengkapi pengecekan kondisi ESP32 online/offline terlebih dahulu).
* **Reliabilitas AI & Keamanan Whitelist:** Dilengkapi mekanisme *retry* dan fallback model cadangan saat terjadi lonjakan beban API Gemini (`503`/`429`), serta filter ketat sehingga hanya nomor penguji/pemilik di whitelist yang dijawab; pesan dari nomor lain **100% diabaikan**.

### 2. ⚡ Sinkronisasi Stok Cloud & Kontrol Web Real-Time
* Setiap kali ada butir telur melintasi sensor optik, hitungan bertambah di memori ESP32, dikirim via MQTT, dan langsung memperbarui database Supabase PostgreSQL.
* Antarmuka web e-commerce & Admin Dashboard **EggSync** ([`eggsync.web.id`](https://www.eggsync.web.id)) memperbarui jumlah stok telur dan status motor conveyor secara real-time, lengkap dengan tombol **Start / Stop / Reset** motor dari `/admin`.

### 3. 🛡️ Node-RED Self-Healing Edge Gateway
* Dikonfigurasi berjalan di latar belakang (*silent background service*) menggunakan VBScript Windows Startup.
* Dilengkapi mekanisme deteksi putus koneksi (*LWT / Last Will & Testament*) dan *auto-reconnect* jika jaringan hotspot laptop sempat terputus.

---

## 📂 Struktur Repositori Monorepo

```
fiansfarm/
├── api/                           # Vercel Serverless Functions
│   └── stock.js                   # Endpoint proxy aman untuk stok Supabase
├── docs/                          # Dokumentasi, Gambar, dan Aset CAD
│   └── images/
│       ├── circuit_schematic.png  # Diagram skema pengkabelan lengkap (dengan LCD I2C)
│       ├── conveyor_cad_3d.jpeg   # Foto render 3D CAD SolidWorks
│       ├── conveyor_physical_hardware.jpeg # Foto implementasi fisik prototipe
│       └── nodered_flow.png       # Screenshot alur flow editor Node-RED
├── firmware/                      # Kode Program Mikrokontroler
│   └── esp32_conveyor/
│       └── esp32_conveyor.ino     # Firmware C++ ESP32 (IR, MQTT, LCD, Motor)
├── public/                        # Aset Statis Toko Web
│   ├── images/products/           # Foto produk telur ayam kampung
│   └── videos/                    # Video sinematik latar belakang (farm ambiance)
├── src/                           # Frontend React (E-Commerce Storefront)
│   ├── components/                # Komponen UI (Navbar, Hero, Cart, Badges)
│   ├── data/                      # Inventaris & master produk
│   └── pages/                     # Storefront & Admin Dashboard
├── whatsapp-bot/                  # Microservice AI WhatsApp Bot
│   ├── index.js                   # Baileys WhatsApp + Gemini 3.5 Flash Lite
│   ├── package.json               # Dependensi bot
│   ├── railway.json               # Konfigurasi deployment container Railway
│   └── whitelist.json             # Nomor telepon penguji yang diizinkan
├── Jalankan_NodeRED_Background.vbs# Script 1-klik eksekusi gateway lokal
├── Matikan_NodeRED.bat            # Script pemutus layanan Node-RED
├── Cek_Status_IoT.bat             # Diagnostik kesehatan sistem IoT lokal
├── supabase_schema.sql            # Skema DDL tabel database Supabase
├── package.json                   # Dependensi Root Web
└── README.md                      # Dokumentasi utama proyek
```

---

## 🚀 Panduan Instalasi & Menjalankan Sistem

### 1. Persiapan Firmware ESP32
1. Buka [Arduino IDE](https://www.arduino.cc/en/software).
2. Pasang library yang diperlukan:
   * `PubSubClient` (oleh Nick O'Leary)
   * `LiquidCrystal_I2C` (oleh Frank de Brabander)
3. Buka file [`firmware/esp32_conveyor/esp32_conveyor.ino`](firmware/esp32_conveyor/esp32_conveyor.ino).
4. Sesuaikan konstanta `WIFI_SSID`, `WIFI_PASSWORD`, dan `MQTT_BROKER` (default IP Hotspot: `192.168.137.1`).
5. Sambungkan ESP32 via kabel USB dan klik **Upload**.

### 2. Menjalankan Edge Gateway Node-RED
1. Pastikan Node.js dan Node-RED sudah terpasang di laptop.
2. Cukup klik 2x file [`Jalankan_NodeRED_Background.vbs`](Jalankan_NodeRED_Background.vbs).
3. Akses flow editor di browser: `http://localhost:1880`.
4. Untuk memeriksa status koneksi, jalankan [`Cek_Status_IoT.bat`](Cek_Status_IoT.bat).

### 3. Menjalankan Web Storefront Lokal
```bash
# Masuk ke direktori web
npm install

# Jalankan server pengembangan
npm run dev
```
Buka browser di `http://localhost:5173`.

### 4. Menjalankan WhatsApp AI Assistant (Lokal)
Jalankan dari folder utama menggunakan script `Jalankan_WhatsApp_Bot.bat`, atau secara manual via terminal:
```bash
cd whatsapp-bot
npm install
npm start
```
Buka `http://localhost:3001` untuk memindai Kode QR WhatsApp dan mengelola daftar whitelist nomor penguji. Pastikan Node-RED (`http://127.0.0.1:1880`) juga berjalan di laptop yang sama agar perintah kontrol motor (`START` / `STOP` / `RESET`) dan pengecekan status ESP32 dari WhatsApp AI aktif.

---

## 🔒 Keamanan & Mekanisme Whitelist

Untuk mencegah bot AI disalahgunakan atau menjawab pesan pribadi secara sembarangan:
* **Whitelist Otomatis:** Hanya nomor HP terverifikasi yang tersimpan di [`whitelist.json`](whatsapp-bot/whitelist.json) yang dapat berinteraksi dengan AI.
* **Manajemen UI Berbasis Web:** Pengelola peternakan dapat menambah/menghapus nomor penguji secara langsung melalui panel kontrol lokal di `http://localhost:3001` saat bot berjalan.
* **Proteksi Kredensial:** Seluruh token API pihak ketiga (Supabase Secret Key, Gemini API Key) dilindungi dengan enkripsi base64 fallback dan environment variables production.

---

## 👥 Kontributor & Lisensi

### Tim Pengembang & Peneliti
* **Raihan Nauval Aziz**
* **Muhammad Khoirul Nafi’an**
* **Muhammad Taufiqul Nazik**
* **Rafael Wahyu Christian**

### Institusi & Pembina Akademik
* **Matakuliah Manajemen Inovasi** &ndash; **Universitas Negeri Malang (UM)**

### Tim Robotika & Perancangan Mekanikal
* **Tim Robotik Dewantara Research Team Universitas Negeri Malang**

### Mitra Lapangan
* **Fian's Farm**, Dusun Tugusari, Desa Kepulungan, Kecamatan Gempol, Kabupaten Pasuruan, Jawa Timur

---
Dilisensikan di bawah lisensi [MIT License](LICENSE). Seluruh hak cipta inovasi dan desain dilindungi untuk kemajuan peternakan rakyat Indonesia. 🇲🇨