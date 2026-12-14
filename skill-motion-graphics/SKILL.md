---
name: motion-graphics
description: Sistem motion graphics & lyric video vertikal/landscape dengan AI agent — tipografi kinetik, lyric video font pixel, overlay 2D HyperFrames, scene 3D Blender prosedural, director kit 8 tahap dengan 3 approval gate, aturan KATA→VISUAL, subtitle per kata dari timing asli, sound design sistematis (SFX per pergantian caption, loudnorm -14 LUFS), preflight murah sebelum render mahal.
---

# Skill Motion Graphics — Director Kit

Motion graphics yang bagus bukan soal model AI paling mahal. Ia soal
**lapisan director**: kontrak tertulis sebelum satu frame pun di-render,
taste file yang mengunci gaya, beat table yang memaksa setiap kata punya
visual, dan preview murah sebelum render mahal. Skill ini adalah sistem
itu, disuling dari produksi nyata: video edukasi 3D 60 detik, video
40 detik yang dinilai "perfect" oleh penonton pertamanya, dan lyric video
full-song 4 menit 8 detik (371 kata, timing diverifikasi kata per kata).

Pembagian investasinya 75/25: 75% di framework (kontrak, beat table,
loop test), 25% di prompt. **Model bukan pembeda — director yang
membedakan.** Kalau hasil kurang, perbaiki kontrak dan beat table dulu,
jangan kejar ganti model atau beli tool baru.

## 1. Pipeline 8 tahap, 3 gate — tidak ada tahap diloncati

```
0. PREFLIGHT      environment hidup? engine+libs ada? file lengkap?
                  frame range benar? (5 baris cek mencegah render
                  gagal di menit ke-20)
1. BRIEF + RISET  topik, fakta terverifikasi, bedah referensi
                  (frame tiap 2 dtk + waveform)
2. NASKAH+CAPTION teks final + caption per kata
3. STORYBOARD     beat table + kolom KATA→VISUAL
        GATE 1 ── naskah + beat table disetujui sebelum build
4. BUILD          scene 3D modular (A–E) + overlay 2D HyperFrames
5. PREVIEW        5–8 frame test, SATU per pergantian caption
        GATE 2 ── frame test dicek: komposisi, kamera, KATA→VISUAL lolos
6. RENDER PENUH   GPU gratis (Colab), driver resumable
7. ASSEMBLY       ffmpeg: frame + musik/SFX + caption → loudnorm
                  -14 LUFS → verifikasi 5 titik
        GATE 3 ── video final ditonton & disetujui sebelum publish
8. PUBLISH        multi-platform + log "verdict + pelajaran" 1 baris
```

Aturan turunan yang dibayar mahal: **render penuh TIDAK BOLEH jalan
sebelum Gate 2 lolos.** Bug kamera (overshoot, kamera masuk ke dalam
objek) hanya ketahuan dari test frame — 960 frame yang di-render sebelum
gate adalah 25 menit terbuang. Preview 5–8 frame itu murah; render
ulang itu mahal.

Satu video = satu folder seri + satu rencana produksi. Template beat
table: `references/template-beat-table.md`.

## 2. Aturan directing (dikunci)

1. **Hook 3 detik pertama.** Judul/pertanyaan/kejutan di frame 1.
   Tanpa logo intro.
2. **Beat visual baru tiap 3–5 detik.** Tidak ada shot diam >3 detik.
   Satu ide per shot; teks layar ≤6–8 kata per kelompok.
3. **KATA→VISUAL (aturan keras).** Setiap baris caption punya aksi/subjek
   yang KELIHATAN di jendela waktu yang sama. Kata kerja tanpa visual =
   beat gagal, sebagus apa pun rendernya. Caption "TERBANG. TEMBUS
   DINDING. GANTI DUNIA." mewajibkan subjek terlihat terbang + satu
   dinding dilewati + lingkungan berubah — bukan kamera terbang di
   langit bintang 13 detik (itu beat gagal yang pernah terjadi).
4. **Lingkungan mengikuti narasi.** Yang diceritakan harus terlihat
   berubah di scene, bukan cuma kamera yang bergerak.
5. **Caption terakhir 1 baris.** Pendekkan sampai muat. Selalu.
6. **Subtitle per kata**, bukan blok panjang. Dubbing tidak boleh
   overlap; tanpa dubbing, caption kalimat pendek utuh per beat.
7. **Tanpa teks flash besar** — flash tertutup subtitle dan membunuh
   keterbacaan (pelajaran video pertama seri edukasi).
8. **Kamera banyak angle**, tiap ganti shot pakai easing. Jebakan teknis:

---

## Versi teaser berhenti di sini

Ini potongan pembuka. Versi premium lengkap (Rp79.000, bundle dua skill Rp99.000)
berisi seluruh sistem: template siap copy, brief siap kirim ke AI agent,
QA checklist, dan semua aturan yang dikunci dari kegagalan nyata.

Ambil di: https://foundmager.found404.cv
