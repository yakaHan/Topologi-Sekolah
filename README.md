# 🏫 School Network Topology Project

## 📌 Deskripsi
Project ini merupakan simulasi jaringan sekolah yang dirancang untuk mendukung kebutuhan konektivitas di lingkungan pendidikan. Jaringan ini menghubungkan beberapa bagian seperti ruang kelas, ruang guru, dan administrasi dengan menerapkan segmentasi serta manajemen jaringan yang efisien menggunakan Cisco Packet Tracer.

## 🧩 Topologi Jaringan
Topologi terdiri dari:
- 1 Multilayer Switch (Layer 3 Switch)
- Beberapa Switch (akses layer)
- End devices (PC/Laptop)
- Wireless Access Point (WLAN)
- Segmentasi jaringan berdasarkan kebutuhan

## ⚙️ Konfigurasi yang Digunakan

### VLAN (Virtual Local Area Network)
- Digunakan untuk memisahkan jaringan berdasarkan bagian (kelas, guru, administrasi)
- Meningkatkan keamanan dan efisiensi jaringan
- Mengurangi broadcast domain

### WLAN (Wireless Local Area Network)
- Access Point digunakan untuk menyediakan koneksi wireless
- Memungkinkan perangkat seperti laptop dan smartphone terhubung ke jaringan

### DHCP (Dynamic Host Configuration Protocol)
- Memberikan IP address secara otomatis ke setiap client
- Mengurangi konfigurasi manual dan meminimalisir kesalahan

### Multilayer Switch (Layer 3)
- Digunakan untuk routing antar VLAN (Inter-VLAN Routing)
- Menggabungkan fungsi switch dan router dalam satu perangkat
- Meningkatkan performa routing dalam jaringan lokal

### IP Route (Static Routing)
- Digunakan untuk menentukan jalur komunikasi antar network
- Mengatur arah lalu lintas data secara manual
- Digunakan sebagai pelengkap konfigurasi routing

## 🎯 Tujuan Project
- Memahami implementasi jaringan di lingkungan sekolah
- Menerapkan VLAN untuk segmentasi jaringan
- Menggunakan multilayer switch untuk inter-VLAN routing
- Mengelola IP address menggunakan DHCP
- Mengimplementasikan routing statis (IP route)
