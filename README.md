# Dan's Karaoke MIDI

Koleksi file General MIDI (`.mid`) multi-channel untuk di-import ke game Roblox **Dan's Karaoke**.

## Daftar Lagu

| Judul | Artis | BPM | Versi | SoundFont | Channel | Raw URL |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| Close to You / Jauh | Reality Club | 94 | **v1 (aktif)** | **Viena** | 6 ch + CC11 + CC64. Vokal Rhodes duet-safe (pc_acc 96.9%, cov 92.2%), Gitar chord-aware + onset-verified (P 93.5%), Bass FFT-verified (0 harm FP), Piano + Pad aktif, Drums bimodal spectral ratio (0% K+S+HH bleed) | [`close_to_you/reality_club_close_to_you.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/close_to_you/reality_club_close_to_you.mid) |
| 2112 | Reality Club | 119 | **v8 (terbaik / aktif)** | **Viena** | 6 ch + CC11. Gitar: gerbang akor (Viterbi) + verifikasi onset audio (re-trigger palsu dibuang, 2139 -> 1650 note) | [`2112/reality_club_2112.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112.mid) |
| 2112 (arsip) | Reality Club | 119 | v7 (arsip) | Viena | 6 ch + CC11 macro-dynamics | [`2112/reality_club_2112_v7.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v7.mid) |
| 2112 (arsip) | Reality Club | 119 | v6 (arsip) | Viena | 6 ch bedah 0:00-5:56 (Rhodes vocal, 78 bass oct-fix) | [`2112/reality_club_2112_v6.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v6.mid) |
| 2112 (arsip) | Reality Club | 119 | v5 (arsip) | Viena | 6 ch (0% quantize, Clarinet 71) | [`2112/reality_club_2112_v5.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v5.mid) |
| 2112 (arsip) | Reality Club | 119 | v4 (arsip) | Viena | 7 ch (quantized + Ch6 Acoustic dup) | [`2112/reality_club_2112_v4.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v4.mid) |
| 2112 (arsip) | Reality Club | 119 | v3 (arsip) | SGM / Viena | 4 ch: Vocal (Voice Oohs 53), Guitar, Bass, Drums (spectral ratio) | [`2112/reality_club_2112_v3.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v3.mid) |
| 2112 (arsip) | Reality Club | 119 | v2 (arsip) | SGM | 4 ch: Vocal (Flute 73), Guitar (ducked), Bass, Drums | [`2112/reality_club_2112_v2.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v2.mid) |
| 2112 (arsip) | Reality Club | 117 | v1 (arsip) | SGM | 4 ch: Vocal (Flute 73), Guitar, Bass, Drums (raw) | [`2112/reality_club_2112_v1.mid`](https://raw.githubusercontent.com/Myopianoda/dans-karaoke-midi/main/2112/reality_club_2112_v1.mid) |

> Dibuat dengan bantuan AI (`#aiassisted`): pemisahan stem menggunakan Demucs (`htdemucs`), konversi nada menggunakan Basic Pitch (ONNX), dan deteksi drum menggunakan `librosa`.
