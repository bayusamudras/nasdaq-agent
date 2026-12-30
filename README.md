# Agen Analis Nasdaq (v2)

Agen membaca berita dan harga pasar, menilai dampaknya ke Nasdaq, lalu menulis bias harian ke `docs/report.json`. Dashboard `docs/index.html` (GitHub Pages) membaca file itu.

## Model
- 9 faktor berbobot: berita 30, futures NQ 20, futures ES 5, SOX 10, yield 10 tahun 10, VIX 10, Brent 5, DXY 5, tren 5 sesi 5.
- Berita: kamus 24 pola dengan penjelasan "kenapa berdampak", saham terdampak, horizon, negasi, kredibilitas sumber, usia berita, penggabungan berita kembar.
- Peluang naik: awalnya heuristik; setelah 30 hari dinilai di `docs/history.json`, agen otomatis mengkalibrasi (regresi logistik dengan prior, tanpa tanda terbalik) dan menampilkan skor Brier vs tebakan laju dasar. Dibatasi 18-82%.
- Level: pivot klasik, rentang 1 sigma dari VXN, perkiraan pembukaan dari futures.
- Kalender risiko (`EVENTS`, manual) dan rekam jejak (`docs/history.json`, bermakna setelah 30 hari).

## Uji lokal
    python agent.py --demo
    python agent.py
    python agent.py --fixture f.json --no-history --out /tmp/out

## Manual
Ubah `FED_FUNDS`, `FED_NOTE`, dan `EVENTS` di `agent.py` secara berkala. Opsional: secret `ANTHROPIC_API_KEY` untuk ringkasan Claude.

Bukan nasihat investasi.

## Tambahan terbaru
- **Sesi & waktu eksekusi**: sesi aktif (Asia, London, pra-pasar AS, pembukaan NY, siang NY, Power Hour), hitung mundur, garis waktu WIB, dan jendela terlarang ±15 menit di sekitar rilis Tier-1 (CPI, NFP, FOMC).
- **Korelasi intermarket**: DXY, US10Y, US5Y (proksi US2Y), ES vs NQ, matriks korelasi per jam 24 jam.
- **Log This Setup**: jurnal pribadi di localStorage browser (ekspor CSV/JSON, win rate searah/melawan bias).

## Kalibrasi & validasi (diperbarui)
- Kalibrasi memakai **temperature scaling**: satu parameter T membagi logit peluang heuristik, dicari dengan meminimalkan log-loss (stdlib murni, tanpa scikit-learn).
- Kalibrasi baru aktif bila ≥30 hari dinilai **dan** lolos **validasi walk-forward** (tiap hari diprediksi hanya dari data sebelumnya; Brier harus lebih baik dari heuristik dan dari tebakan laju dasar). Hasilnya tampil di dashboard.
- Dashboard: palet perintah (Ctrl/⌘+K), ekspor JSON/CSV, urutan kartu berorientasi keputusan (bias → risiko → sesi → faktor/berita → detail).

## Analisis lebih tajam (volatilitas, breadth, risiko)
- **Struktur term VIX** (VIX 9 hari, spot, 3 bulan; contango atau backwardation) dan **SKEW** (tail risk, dihitung dari S&P 500).
- **Breadth Nasdaq-100** dihitung sendiri dari ±95 saham: advance/decline, McClellan Oscillator (EMA19−EMA39), % di atas MA50/MA200, high/low 20 hari. Di-cache `docs/breadth.json`, diperbarui tiap 4 jam.
- **Kalibrasi**: ditambah korelasi skor-return (IC) dan selang kepercayaan Wilson 95% untuk akurasi arah.
- **Risiko posisi** (kartu "Risiko jika entry sekarang"): kontrak maksimal dari volatility targeting, Kelly pecahan (hanya bila peluang sudah terkalibrasi), VaR/CVaR 1 hari dari rentang 1σ.

## Menu API & integrasi, backtest, tes
- Tab **API & integrasi** di dashboard menampilkan tiap kunci opsional (Anthropic, Alpaca, webhook, FRED): fungsinya, apa yang terjadi bila kosong, dan status **sudah terisi / belum**. Nilai kunci tidak pernah masuk laporan. Kunci diisi lewat **GitHub Secrets** (halaman publik tidak boleh menerima kunci); tombol "Isi di GitHub" membuka formulir dengan nama secret yang sudah benar.
- `FRED_API_KEY` (gratis) mengaktifkan suku bunga Fed aktual, yield 2 tahun asli, dan tanggal rilis resmi CPI, tenaga kerja, PPI, ritel, PCE, PDB.
- `backtest.py`: backtest faktor harga (berita netral) 5 tahun terakhir, di-cache 24 jam di `docs/backtest.json`.
- `tests/` dan `.github/workflows/ci.yml`: tes otomatis (unittest) tiap push.
- Rekap trade pribadi disimpan di localStorage browser, bukan di repo publik.

## Peringatan berita besar

`headline_alerts` di `report.json` memindai berita 12 jam terakhir untuk perang atau eskalasi, de-eskalasi, gangguan pasokan minyak, kejutan Fed, inflasi di luar perkiraan, tarif dan pembatasan chip, tekanan keuangan, dan kejutan mega-cap. Tiap peringatan memberi sisi LONG atau SHORT untuk Nasdaq, minyak, dan emas, plus cek apakah harga NQ dan Brent sudah bereaksi searah. Gerak Brent 3% atau lebih dan futures Nasdaq turun 2% atau lebih juga memicu peringatan tanpa menunggu berita. Peringatan kritis baru dikirim ke `ALERT_WEBHOOK_URL` bila terisi. Ini daftar periksa risiko, bukan saran beli atau jual.
