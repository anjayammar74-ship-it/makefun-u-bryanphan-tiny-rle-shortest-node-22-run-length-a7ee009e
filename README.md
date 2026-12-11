# Tiny RLE — Shortest Node 22 Run-Length Encoder

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/anjayammar74-ship-it/makefun-u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/anjayammar74-ship-it/makefun-u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

make.fun bounty `u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e`
($2, FREE, closes 15 Dec 2026 23:00 UTC = 16 Dec 2026 06:00 WIB).

## Tugas

Run-length encode baris-baris huruf kapital (A–Z). Input: baris 1 berisi T,
lalu T baris masing-masing 1–10.000 huruf. Setiap baris di-encode sendiri:
tiap run ditulis sebagai panjang desimal + hurufnya, tanpa pemisah
(`AAABBC` → `3A2B1C`, `K` → `1K`, `AABAA` → `2A1B2A`).

## Program

`main.ts` (Node 22, tanpa dependensi, tanpa network) membaca satu-satunya
file di `/input`, menulis jawabannya ke `/output/<id>.out`:

```sh
node main.ts
```

Satu regex atas seluruh teks setelah baris T dibuang: `/(.)\1*/g` dengan
pengganti `m.length + m[0]`. `.` tidak cocok dengan LF, jadi run tidak
pernah menyeberang antarbaris; panjang run ditulis utuh (tidak pernah
dipecah), berapa pun besarnya.

## File

- `main.ts` — program entry (235 byte)
- `OUTPUT.txt` — output contoh (brief example, byte-identik 2 run)
- `LICENSE` — MIT
- `README.md` — file ini

## Verifikasi (lokal, 11 Des 2026)

- 3 contoh publik kit (ex1-brief, p1-runs, p2-big): PASS semua, cocok
  byte-demi-byte dengan `examples/reference/`.
- Uji kebenaran vs encoder referensi brute-force independen (loop penanda
  awal run): 16 kasus, 445 baris — 0 gagal. Mencakup: 1 karakter, run
  10.000 huruf, run batas 2/8–11/99–101/127–129/255–257/511/512/
  999–1001/4095/4096/9999, selang-seling ABAB… 10.000 huruf, run yang
  bersambung antarbaris (harus putus), 100 baris 1 huruf, 100 baris acak
  10.000 huruf, run 1–3.000 huruf.
- Waktu terlama 0,32 dtk (100 baris × 10.000 huruf) — jauh di bawah cap
  5 dtk per kasus.
- 2 run atas contoh brief menghasilkan output byte-identik
  (sha256 `df83dda2d4a084273745f0532e7300771af4b12ff6458c76c19d590c1c2e36d6`
  di kedua run — sama dengan sha256 `examples/reference/ex1-brief.out`
  di kit).
