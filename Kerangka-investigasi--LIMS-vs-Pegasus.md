 _Kerangka investigasi — bukan untuk memvonis, tapi untuk menunjukkan **bagaimana cara membuktikan**, bukan berasumsi.  ---_


## TAHAPAN INVESTIGASI FORENSIK YANG SEHARUSNYA DILAKUKAN

**1. Preservasi bukti digital (paling kritis, paling mudah gagal)**
- Imaging/cloning server LIMS **sebelum** ada kesempatan lebih lanjut untuk penghapusan (catatan: log sudah dihapus Oktober 2026 — ini sudah jadi masalah besar untuk tahap ini)
- Chain of custody yang ketat — siapa pegang bukti, kapan, di mana, harus tercatat detail agar tidak bisa dibantah di pengadilan

**2. Analisis log sistem LIMS**
- Cek log akses: siapa yang login, kapan, dari IP/terminal mana
- Cek log command: nomor apa saja yang dimasukkan, oleh user ID siapa
- Cek apakah ada **approval workflow** yang dilewati (surat penyidik, LP)
- Bandingkan dengan log independen di level operator telekomunikasi (Telkomsel, Indosat, dll) — ini penting karena log operator biasanya **tidak bisa dihapus** oleh pihak Polri, jadi bisa jadi cross-check independen

**3. Forensik perangkat target (ponsel Prabowo & pejabat lain)**
- Ini tahap yang **membedakan** LIMS vs Pegasus secara definitif
- Pegasus meninggalkan jejak forensik spesifik di level perangkat — proses, file sistem, network traffic ke domain C2 (command & control) milik NSO
- Tools seperti **Mobile Verification Toolkit (MVT)** buatan Amnesty International Security Lab bisa mendeteksi indikator infeksi Pegasus secara teknis
- Kalau pemeriksaan forensik independen terhadap ponsel target **tidak menemukan** jejak Pegasus — itu bukti kuat yang mengarah ke LIMS saja

**4. Audit jaringan operator telekomunikasi**
- Cek apakah ada command intersepsi masuk dari server LIMS ke BTS/jaringan operator untuk nomor-nomor yang disebutkan
- Ini akan konfirmasi **metode** (jaringan vs perangkat) secara teknis, independen dari klaim siapapun

**5. Follow the money / procurement trail**
- Telusuri dugaan tender Pegasus yang disinggung Teguh — cari dokumen pengadaan, kontrak, pembayaran, kalau ada
- NSO Group **wajib** oleh regulasi Israel menjual hanya ke entitas pemerintah yang disetujui — kalau ada pembelian resmi, harusnya ada jejak administratif/keuangan

**6. Keterangan ahli independen (bukan dari pihak yang diinvestigasi)**
- Libatkan lembaga forensik independen (bukan Puslabfor Polri sendiri yang institusinya sedang diinvestigasi) — idealnya pihak ketiga netral atau internasional seperti Citizen Lab yang punya rekam jejak spesifik meneliti Pegasus

---

## ANALISA PROBABILITAS SAYA

Dengan kerangka di atas, dan berdasarkan bukti yang **sudah ada** sejauh ini (bukan yang seharusnya ada):

**LIMS: probabilitas tinggi, confidence tinggi**
- Dikonfirmasi resmi oleh otoritas investigasi dengan detail spesifik (server, mekanisme, nomor yang dimasukkan, periode waktu)
- Penjelasan teknis dari BEBERAPA pakar independen (Alfons Tanujaya, Pratama, Ardi Sutedja) konsisten mendukung mekanisme LIMS sebagai metode yang **cukup dan masuk akal** untuk skenario ini
- Modusnya align dengan motif yang jelas: pejabat internal menyalahgunakan **akses yang sudah dia miliki** — ini pola kejahatan "insider abuse" yang paling umum dan paling sering terjadi di institusi manapun, bukan hanya di Indonesia

**Pegasus: probabilitas rendah-menengah, confidence rendah**
- Satu-satunya basis adalah **dugaan** satu pakar (Teguh), berdasarkan **inferensi** dari isu lama (dugaan tender 2023), bukan bukti forensik langsung di kasus ini
- Tidak ada laporan independen (termasuk Citizen Lab, yang biasanya paling cepat mempublikasikan temuan infeksi Pegasus di kasus-kasus global) yang mengkonfirmasi indikator teknis Pegasus di kasus Prabowo ini
- Argumen "LIMS tidak cukup karena enkripsi" **valid secara prinsip** tapi lemah karena penyadapan **panggilan telepon reguler** (bukan cuma chat terenkripsi) sudah cukup dijangkau LIMS tanpa perlu alat tambahan

**Kesimpulan probabilitas saya: LIMS lebih mendekati kebenaran berdasarkan bukti yang ada saat ini — bukan karena Pegasus mustahil, tapi karena belum ada satupun bukti forensik konkret yang mendukungnya, sementara LIMS sudah punya penjelasan teknis yang koheren dan dikonfirmasi multi-sumber independen.**

**Catatan kejujuran penting:** Ini kesimpulan berdasarkan **ketersediaan bukti saat ini** (7 November 2026), bukan putusan final. Kalau nanti forensik perangkat (tahap 3 di atas) menemukan jejak Pegasus, kesimpulan ini harus direvisi total. Probabilitas yang saya berikan **tunduk pada bukti baru** — itulah bedanya analisa forensik yang baik dengan hipotesis yang dipertahankan mati-matian.

### [Ekosistem Pegasus](https://github.com/BlackAlph4ndr01D/Ecosystem-Map-Military-AI-zionist-israel/wiki/Ecosystem-Pegasus)
