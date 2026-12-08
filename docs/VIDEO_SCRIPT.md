# VIDEO_SCRIPT.md — Demo video Tavern Board (≤ 3 menit)

> Rekam SETELAH deploy Onyx live. Tampilkan layar gnoweb + transaksi
> nyata. Narasi Inggris (audiens juri internasional), gaya tenang dan
> jelas. Total target: ~2 menit 30 detik.

## Shot list

| # | Durasi | Visual | Narasi (Inggris) |
|---|---|---|---|
| 1 | 0:00–0:15 | Halaman gnoweb realm Onyx (board kosong/awal) | "This is Tavern Board — a quest board at the gnome tavern, running live on the Gno.land testnet." |
| 2 | 0:15–0:45 | Terminal: `gnokey maketx call PostQuest` dengan `-send 5000ugnot` → hasil `(1 int)`; refresh gnoweb → quest #1 muncul di Open quests | "Anyone can post a quest and stake a real reward. The five thousand ugnot goes straight into escrow — held by the realm itself, not by me." |
| 3 | 0:45–1:15 | Terminal: `ClaimQuest` sebagai hunter (key kedua) → refresh → quest pindah ke Claimed; lalu `CompleteQuest` sebagai poster → event 5000ugnot realm → hunter; cek saldo hunter naik tepat 5000 | "A hunter claims it. When the poster confirms the work, the escrow releases — exactly five thousand ugnot, straight to the hunter. No middleman." |
| 4 | 1:15–1:45 | gnoweb: Hall of fame + Leaderboard + Notes; terminal: `PostNote`, `ServeMug`, `TipTavern` | "Completed quests build a hall of fame and a leaderboard. And the tavern itself is alive — notes on the board, mugs served, tips for the keeper." |
| 5 | 1:45–2:15 | Layar kode (tavernboard.gno, sekilas) + terminal `gno test -v` → 12/12 PASS | "Under the hood: real escrow with the realm banker, direct user calls only, and twelve passing tests — including exact payout and refund amounts." |
| 6 | 2:15–2:30 | Kembali ke gnoweb board, tampilkan URL realm + repo | "Tavern Board — post a quest, stake a reward, and let the tavern do the rest. Links in the description." |

## Catatan produksi

- Rekam layar gnoweb Onyx ASLI (bukan mockup) — juri menilai deployment nyata.
- Tampilkan TX hash di terminal sekilas (bukti transaksi nyata).
- Musik latar ringan saja; narasi Inggris, kecepatan sedang.
- Nama proyek di video: **Tavern Board** (tanpa prefix "Gno").
- Simpan hasil sebagai `tavern-board-demo.mp4` di folder ini dan tautkan
  di form BUIDL DoraHacks.
