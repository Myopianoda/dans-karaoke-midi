# Panduan Agent: Audio → MIDI untuk Dan's Karaoke (Roblox)

Pelajaran dari lagu pertama (*2112* – Reality Club, v1→v8). Baca ini sebelum mulai lagu baru.
Konteks game/aturan upload ada di `2112/antigravity_context_2112.md`.

## 1. Pipeline yang terbukti jalan (Windows, tanpa GPU NVIDIA)
1. Unduh audio: `yt-dlp -x --audio-format wav` → `input_<lagu>.wav`.
2. `uv venv --python 3.11 .venv --seed` (sistem hanya Python 3.13; `uv` otomatis unduh 3.11).
3. Install: `torch` CPU (index `https://download.pytorch.org/whl/cpu`), `numpy<2`, `demucs`, `onnxruntime`, `librosa`, `mido`, `pretty_midi`, `soundfile`, `scipy`, lalu `basic-pitch==0.4.0 --no-deps` (tanpa TensorFlow).
4. Pisahkan stem dengan **`htdemucs_6s`** (vocals, drums, bass, guitar, piano, other). Model 4-stem menggabung gitar+piano+synth ke `other` dan hasilnya datar. CPU 8 core: ±4 menit per lagu 6 menit.
5. Transkripsi nada per stem dengan `basic-pitch` (ONNX, `model_or_model_path=.../nmp.onnx`). **Cache hasil mentahnya** ke `midis_raw_*/` supaya iterasi tidak mengulang inferensi.
6. Drum: jangan pakai `basic-pitch`. Pakai deteksi onset `librosa` (lihat §3).
7. Gabung ke MIDI Format 1, `ticks_per_beat=480`, satu tempo konstan.

## 2. Pemetaan channel yang dipakai
Ch1 vokal (guide melody), Ch2 gitar, Ch3 bass, Ch4 piano (+CC64), Ch5 pad, Ch10 drum. Tiap channel diberi `CC7` volume, `CC10` pan, `CC91` reverb, dan `CC11` expression mengikuti energi lagu.

## 3. Pelajaran teknis (urut dari yang paling mahal kalau terlewat)
- **Jangan quantize.** Quantize 65–80% menggeser jarak vokal↔bass dari 82 ms ke 130 ms dan memperburuk sinkron. Cukup: 1 tempo konstan + 1 offset fase konstan.
- **BPM:** ukur dengan `sr=44100, hop=256` lalu sapu BPM dan hitung kuncian fase. Default librosa (`sr=22050, hop=512`) meleset ±2 BPM (117 vs 119 asli). Catatan: `mido.bpm2tempo(119)` dibulatkan ke bawah oleh game dan tampil 118. Itu wajar.
- **Selalu gerbang dengan RMS stem asli.** Tanpa itu, `basic-pitch` menangkap bleed di bagian hening dan normalisasi velocity mengangkatnya jadi note keras (118 note vokal hantu).
- **Vokal:** koreksi dengan `librosa.pyin` (buang note unvoiced, snap pitch, lipat lompatan oktaf). Satu instrumen guide yang halus lebih enak daripada Flute/Voice Oohs. Di SoundFont Viena, Electric Piano 1 (program 4) paling netral.
- **Bass:** `basic-pitch` sering menangkap harmonik ke-2 (+12 st). Lipat turun ke fundamental (E1–B2). Turunkan velocity dan beri aksen groove, kalau tidak terdengar "tung-tung-tung".
- **Drum:** satu pukulan bocor ke 3 pita frekuensi, jadi K+S+HH bunyi bersamaan (65%). Klasifikasikan dengan rasio `log2(low/mid)` dari histogram lagu itu sendiri, bukan ambang tetap. Hi-hat dipisah di >5,5 kHz; sustain panjang → open hi-hat (46) atau crash (49).
- **Gitar adalah bagian tersulit.** Masalah utamanya bukan nada di luar akor (itu sudah ~92% benar), tapi **re-trigger palsu**: hanya ~39% serangan MIDI punya onset nyata di stem. Solusi yang berhasil: verifikasi serangan terhadap onset audio (`delta` kecil, ±70 ms sebelum / 120 ms sesudah onset karena strum menyebar), gabungkan re-trigger ke nada sebelumnya, dan **pertahankan note di wilayah tanpa onset terdeteksi** (jangan buang buta, itu menghapus bagian yang memang dimainkan).
- **Dinamika harus mengikuti energi asli.** Ducking on/off menimbulkan lonjakan velocity; pakai kurva Gaussian halus. Skalakan velocity dan `CC11` dengan kurva RMS makro lagu. Versi awal malah terbalik (gitar paling keras di bagian paling pelan).
- **Bagian yang terdengar "salah" belum tentu salah.** Modulasi/nada pinjaman (mis. A♭, F♯ di 1:30–2:00) sudah dicek dengan `pyin` dan ternyata asli. Jangan paksa semua nada ke tangga nada utama.

## 4. Cara QC (lakukan sebelum bilang "selesai")
Bandingkan MIDI dengan stem, per 10–30 detik, bukan hanya rata-rata:
- Vokal: coverage, akurasi pitch, false positive vs `pyin`; hitung lompatan ≥9 semitone.
- Gitar: presisi/recall onset, cakupan sustain, kecocokan chroma. Pakai **dua** sensitivitas detektor onset agar tidak mengukur dengan alat yang sama yang dipakai memangkas (ukuran melingkar).
- Bass: lompatan oktaf, kemiripan groove (IOI ~252 ms di 119 BPM).
- Drum: kombinasi hit bersamaan, hit di momen hening.
- Selalu cetak jumlah note, velocity, durasi minimum, dan polifoni per channel.
- Setelah tiap perubahan, ukur ulang. Dua kali perbaikan gitar pertama **gagal** karena tidak diukur dulu (pruning terlalu ketat → gitar menipis, chroma 75%→21% di satu jendela).

## 5. Etika kerja dengan pengguna
- Jangan klaim sukses tanpa angka dari verifikasi. Laporkan kekurangan (mis. chroma turun 3 poin) apa adanya.
- Pengguna menilai dengan telinga, bukan metrik. Tanyakan menit:detik yang janggal, lalu bedah segmen itu.
- Satu perubahan besar per versi. Simpan arsip versi lama (`_v1.mid`, `_v2.mid`, …) supaya bisa dibandingkan dan dikembalikan.
- Peringatan game: mengimpor ulang MIDI menimpa track lirik `@main`. Finalkan MIDI sebelum menulis lirik.

## 6. Hosting & verifikasi
- Catbox permanen sempat menyimpan file 0 byte. Gunakan repo GitHub publik (`Myopianoda/dans-karaoke-midi`), URL raw, dan **cek ukuran + SHA256** setelah push. Tambahkan `?v=N` untuk melewati cache saat impor ulang.
- Struktur repo: satu folder per lagu; hanya `.mid` dan README yang di-commit. Audio, stem, `.venv`, dan `midis_raw*` masuk `.gitignore`.

## 7. Urutan eksekusi cepat untuk lagu baru
1. Unduh audio + siapkan `.venv` (§1).
2. `htdemucs_6s`, lalu `basic-pitch` per stem dan cache.
3. Ukur BPM + offset fase (§3).
4. Bangun tiap channel dengan gerbang RMS + koreksi spesifik (§3).
5. Skalakan dinamika dengan kurva energi (§3), tulis MIDI.
6. QC per segmen (§4), iterasi.
7. Push ke GitHub, verifikasi SHA256, kirim URL `?v=N`.

Referensi implementasi: `2112/refine_midi_v4.py` (helper dasar) → `v6` (vokal/bass/drum) → `v7` (dinamika CC11) → `v8` (gitar). Mulai dari v8; ia mengimpor tiga yang lain.
