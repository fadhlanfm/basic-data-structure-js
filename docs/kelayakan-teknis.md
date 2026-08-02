# KELAYAKAN TEKNIS

SMART EVAC dibangun sebagai **AI-Powered WebGIS Decision Support System** dengan empat lapisan: (1) akuisisi & integrasi data, (2) pemrosesan geospasial dan AI, (3) layanan API, dan (4) antarmuka WebGIS. Intinya sederhana—data yang sudah tersebar digabung, dianalisis, lalu diubah menjadi rekomendasi rute yang bisa langsung dipakai saat banjir.

## Rencana Implementasi

1. **Integrasi data** dari MAPID, OpenStreetMap, BMKG, BNPB/InaRISK, BIG/DEM Nasional, dan fasilitas publik Kota Surabaya.
2. **Analisis spasial** (Overlay, Network, Buffer, Service Area) untuk menilai dampak genangan, aksesibilitas, dan jangkauan fasilitas kritis.
3. **Pemodelan AI** untuk prediksi genangan, skor risiko jalan, optimasi rute multi-moda, redistribusi lalu lintas, dan rekomendasi shelter.
4. **Penyajian WebGIS** lewat layer tematik dan insight operasional yang siap dipakai untuk keputusan di lapangan.

Sistem ini tidak berhenti di peta—ia menghasilkan rekomendasi operasional yang dapat diverifikasi secara spasial.

## Arsitektur dan Stack Teknologi

| Lapisan | Teknologi | Fungsi |
|---|---|---|
| Frontend / WebGIS | React.js + Leaflet.js / MapLibre GL JS | Peta interaktif, layer kontrol, styling dinamis |
| Backend | Node.js + Express.js | API operasional (rute, status layer, dashboard) |
| AI Engine | Python (FastAPI/Flask) | Prediksi banjir, skor risiko, rekomendasi shelter |
| Basis Data | PostgreSQL + PostGIS (indeks GIST) | Penyimpanan spasial terintegrasi, hasil model AI yang dapat diaudit |
| Infrastruktur | VPS + Docker | Containerisasi modular, portabel, dan mudah di-skala |

Arsitektur modular berbasis REST API memungkinkan pengembangan bertahap: MVP → enhancement → scaling, tanpa perangkat keras khusus yang mahal.

## Sumber Data dan Integrasi

| Sumber Data | Peran |
|---|---|
| MAPID (Community Maps, Data Mission, Survey Activities) | Data utama kompetisi; validasi lapangan |
| OpenStreetMap | Jaringan jalan, moda akses, infrastruktur dasar |
| BMKG | Curah hujan untuk prediksi genangan |
| BNPB / InaRISK | Basis risiko banjir |
| BIG / DEM Nasional | Elevasi dan kerentanan genangan |
| Fasilitas publik Kota Surabaya | Shelter, RS, SPBU, posko, titik kritis |

Data digabung lewat ETL geospasial, diseragamkan ke satu sistem koordinat, lalu disimpan di PostGIS. Skor AI dipublikasikan kembali sebagai layer WebGIS—siap dikonsumsi dashboard tanpa aplikasi tambahan.

## Persyaratan Teknis Agar Sistem Berfungsi

Empat syarat utama: **data spasial solid** (jaringan jalan topologis & risiko akurat), **infrastruktur memadai** (API stabil + analitik PostGIS/AI), **antarmuka yang mudah dipahami**, dan **validasi lapangan** lewat Survey Activities MAPID untuk menilai akurasi rekomendasi.

## Justifikasi Kelayakan dan Mitigasi Risiko

SMART EVAC layak dibangun karena komponen intinya sudah terbukti di industri (WebGIS, PostGIS, API, Python AI), data dasar tersedia dari MAPID dan sumber resmi nasional, serta arsitektur modular mendukung pengembangan bertahap sesuai kerangka kompetisi.

Risiko yang diantisipasi: atribut jalan belum sempurna, update cuaca real-time terbatas, dan bias model pada kejadian ekstrem. Mitigasinya melalui validasi survey langsung. Jika data real-time terputus atau model kesulitan memutuskan, sistem otomatis masuk **Safe Mode**—beralih ke aturan spasial dasar yang konservatif agar tetap memberi panduan rute paling aman saat itu juga.

Dengan fondasi ini, SMART EVAC feasible untuk kompetisi dan siap dikembangkan menjadi platform DSS kebencanaan–transportasi yang scalable ke kota lain di Indonesia.
