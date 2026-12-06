# Rubik's Cube Solver — make.fun rubiks-cube-solver-01-run-20261206

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/hiduplahzomb/rubiks-cube-solver-01-run-20261206-ka-r2/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/hiduplahzomb/rubiks-cube-solver-01-run-20261206-ka-r2/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Solver kubus Rubik 3×3×3 (Kociemba two-phase) dalam satu file TypeScript,
tanpa dependensi, tanpa network. Entrypoint `main.ts`, dijalankan sebagai
`node /bot/main.ts` (Node 22, type-stripping).

## Cara kerja

- **Model kubus**: representasi cubie (permutasi + orientasi corner/edge),
  dibangun dari string facelet 54 huruf urutan Kociemba (muka U,R,F,D,L,B).
- **Kociemba two-phase**:
  - Fase 1 membawa kubus ke subgroup (gerakan U, D, R2, L2, F2, B2) lewat
    iterative-deepening DFS, memakai tabel pruning yang dibangun saat
    runtime via BFS: orientasi corner, orientasi edge, slice, plus tabel
    pasangan twist-flip, twist-slice, dan flip-slice. Tabel pasangan
    twist-slice / flip-slice memangkas pohon fase-1 sekitar sepuluh kali
    lipat dibanding batas max(twist-flip, slice) saja.
  - Fase 2 menyelesaikan dari subgroup hanya dengan gerakan subgroup
    (IDA*), memakai tabel pruning pasangan (permutasi corner + slice)
    dan (permutasi edge-UD + slice); gerakan dicoba urut berdasarkan
    lower bound hasil (paling menjanjikan dulu).
  - Daun fase-1 menyimpan satu array permutasi corner/edge per level
    kedalaman, diperpanjang satu peta gerakan terkomposisi per gerakan —
    bukan memutar ulang seluruh path per prefix.
- **Tiga sumbu**: kubus diselesaikan juga setelah rotasi utuh yang menaruh
  sumbu F/B dan R/L di posisi U/D; solusi dipetakan kembali ke gerakan
  asli; yang terpendek dari ketiga sumbu yang dipakai.
- **Driver**: cari dulu solusi valid pertama per pasangan (kubus, sumbu)
  sebagai fallback (target ≤ 24 gerakan, fallback ≤ 30), lalu perbaikan
  per pasangan dengan anggaran node bersama (150 juta node; cap 15 juta
  per pasangan, cap 5 juta node phase-2 per prefix). Perbaikan diurutkan
  kubus terburuk dulu — pasangan hanya berarti lewat jawaban terbaik
  kubusnya, jadi pasangan kubus yang sudah di 20 gerakan harus menunggu
  di belakang pasangan kubus yang masih di 23. Semua anggaran dihitung
  dalam NODE pencarian (bukan wall-clock) agar output deterministik;
  wall-clock hanya pengaman darurat (berhenti kalau ≥ 50 detik).
- **Enumerasi fase-1**: prefix dikumpulkan per kedalaman, diurutkan
  berdasarkan lower bound fase-2, lalu phase-2 dijalankan pada prefix
  yang paling menjanjikan dulu.

## Input / output

- Input: `MAKEFUN_INPUT_DIR` (default `/input`), tiap instance
  `<id>/cube.txt` berisi string facelet 54 huruf.
- Output: `MAKEFUN_OUTPUT_DIR` (default `/output`), tiap instance
  `<id>/solution.txt` berisi gerakan dipisah spasi (mis. `U' L' B R2 ...`).
- Metrik half-turn: `U`, `U2`, `U'` masing-masing 1 gerakan.

## Hasil yang diukur (bukan klaim)

Diukur sendiri pada VM ini (Node 24.22.1; grader memakai Node 22.23.4),
dengan scorer resmi kit kompetisi.

| Set | Skor | Rata-rata gerakan | Maks | Selesai | Waktu |
|-----|-----:|------------------:|-----:|--------:|------:|
| Practice kit (i001–i010) | 697.332 | 19,1 | 21 | 10/10 | 19,9 dtk |
| Set acak A (seed sendiri) | 762.100 | 18,0 | 20 | 10/10 | ~27–30 dtk |
| Set acak B (seed sendiri) | 732.644 | 18,2 | 21 | 10/10 | 27,6 dtk |
| Baseline penyelenggara (two-phase) di practice | 585.405 | 21,9 | 22 | 10/10 | 1,9 dtk |

Gerakan per kubus (practice): i001 19, i002 20, i003 19, i004 20, i005 19,
i006 19, i007 20, i008 18, i009 19, i010 18.

Verifikasi lain:

- **Determinisme**: dua run pada practice set menghasilkan byte output
  yang identik (diff kosong).
- **Grader-sim**: dijalankan di direktori bersih hanya berisi `main.ts`
  dan `README.md` ini, tanpa network, `MAKEFUN_OUTPUT_DIR` di-set —
  exit 0, 10/10 output tertulis.
- **Set acak**: dibuat dengan generator kit (`program/generator/draw.ts`)
  dan seed sendiri; scramble 16–18 gerakan, tanpa gerakan tetangga yang
  saling membatalkan.

Catatan jujur: target ideal 750 ribu poin di practice belum tercapai
(697.332). Pencarian di kedalaman fase-1 ≤ 12 sudah jenuh pada set ini:
semua prefix dicoba, tidak ada abort cap phase-2 di fase perbaikan, dan
anggaran node bersama (150 juta) tidak habis terpakai (~40 juta) — jadi
solusi yang lebih pendek di practice butuh fase-1 kedalaman 13, yang
sudah diuji sebelumnya dengan hasil hampir nol perbaikan. Sebagai gantinya,
generalisasi ke set acak justru lebih baik (732–762 ribu): set yang
dinilai adalah undian acak baru, jadi skor di sana diperkirakan sekitar
700–760 ribu. Solver ini mengalahkan baseline penyelenggara (585.405)
dengan margin jelas (+111.927 poin di practice).

## Batas

- Repo total 78.366 byte (hanya `main.ts`, `README.md`, dan
  `main-v1-backup/main.ts` — salinan versi builder sebelum revisi).
- Tabel pruning dibangun saat runtime; tidak ada tabel jawaban
  precomputed yang dikirim sebagai data.
