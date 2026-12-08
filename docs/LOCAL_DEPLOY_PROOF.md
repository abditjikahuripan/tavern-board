# LOCAL_DEPLOY_PROOF.md — Tavern Board (final source)

> Bukti verifikasi lokal dengan transaksi NYATA di chain `gnoland` lokal
> (chain `dev`). Ini membuktikan kode realm — BUKAN kesiapan testnet.
> Deploy Onyx masih menunggu faucet (lihat [DEPLOY_ONYX.md](DEPLOY_ONYX.md)).

## Ringkasan

| Item | Hasil |
|---|---|
| `gno test -v .` | **12/12 PASS** (escrow, refund, access control, Render) |
| `gno fmt` | bersih |
| `gno lint` | bersih (exit 0) |
| Deploy lokal (addpkg) | **OK!** — gas 36.691.999, biaya 2.504.000 ugnot, height 11 |
| Alur escrow on-chain | Post → Claim → Complete, hunter **+5.000 ugnot persis** |
| Cancel refund on-chain | **+2.000 ugnot persis** kembali ke poster (diuji di build v1) |
| Note / Mug / Tip | semua berhasil (TX tercatat) |
| Render (qrender) | board lengkap, stats/leaderboard/notes benar |

Toolchain: Gno **v1.8.0**, Go 1.27.4. Realm:
`gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard`
(alamat realm: `g1zc3mnclyjtursxm6lzt5km36q7wac5t3chzwjx`).

## 1. Unit test — 12/12 PASS

```
TestPostQuest, TestPostQuestRequiresSend, TestPostQuestValidation,
TestClaimFlow, TestCompleteFlowPaysHunter, TestCompleteByNonPosterPanics,
TestCancelRefundsPoster, TestCancelClaimedPanics, TestUnclaimFlow,
TestNotes, TestMugsAndTips, TestRender — semua PASS
```

Yang diuji: posting butuh `-send` ≥ 1000ugnot, validasi panjang teks,
poster tidak bisa claim quest sendiri, hanya poster yang bisa complete/
cancel, hanya claimer yang bisa unclaim, refund & payout tepat jumlah,
Render memuat semua seksi.

## 2. Deploy lokal (source final, chain fresh)

```
OK!
GAS WANTED: 50000000
GAS USED:   36691999
HEIGHT:     11
STORAGE DELTA: 24040 bytes
STORAGE FEE:    2404000ugnot
TOTAL TX COST:  2504000ugnot
TX HASH:    7qKe2CFeI9VRxbDT/S0cNzCQhmfX3Tb0OhnZ7sipMww=
PKGPATH:    gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard
```

Catatan gas: `addpkg` gagal out-of-gas di gas-wanted 10.000.000
(gas terpakai 36.685.410) — pakai 50.000.000 seperti di atas.

## 3. Alur escrow end-to-end (transaksi nyata, chain lokal)

Key: poster `tavern-dev` (`g1fzxftm...sg4j`, didanai genesis 10.000 GNOT),
hunter `hunter-dev` (`g1mmhtpq...2ty0`, didanai 100 GNOT dari poster).

| Langkah | Hasil |
|---|---|
| Fund hunter 100 GNOT | TX `EzOibToefhZ84GOueoRP2dA57TvYIus0BQYmK69I1UQ=` |
| PostQuest #1, -send 5000ugnot | `(1 int)`, TX `HtlHAZFrIZxYkTQo6aWt72ryz6Fzv7MnWz0oXV5drF4=` — event: 5000ugnot masuk alamat realm (escrow) |
| GetQuest(1) / RealmBalance() | `"#1 [open] Fix the tavern sign — 5000ugnot — by g1fzxftm...sg4j"` / `"5000ugnot"` |
| ClaimQuest #1 (hunter) | TX `CGXjOjEWvv2bIP3+PRQGYdp/rkqLxeUF6fHYzsQiRsY=` |
| Hunter sebelum Complete | `99982100ugnot` |
| CompleteQuest #1 (poster) | `"quest #1 completed — 5000ugnot released to g1mmhtpq...2ty0"`, TX `znhga++4iFHqx3Kbe4Ot3a8BTiGHJ1oHn3z2Lz7+17A=` — event: 5000ugnot realm → hunter |
| Hunter sesudah Complete | `99987100ugnot` — **+5.000 persis** |
| PostNote "Best mead on the chain!" | TX `UyQiGFL1piQywrP6ZWoRR+pVIDy+F3nQlqHNgx3j++U=` |
| ServeMug | `(1 int)` |
| TipTavern -send 700ugnot | `(700 int64)` |

Cancel-refund (diuji di build v1, kode identik): PostQuest #2
2000ugnot lalu CancelQuest → event refund 2000ugnot realm → poster.

## 4. Render akhir (qrender)

```
# 🍺 Tavern Board
- Open quests: 0 · Claimed: 0 · Completed: 1 · Cancelled: 0
- Mugs served: 1
- Tips to the keeper: 700ugnot
- Notes pinned: 1
## Hall of fame — #1 Fix the tavern sign (5000ugnot) — completed by g1mmhtpq...2ty0
## Leaderboard — 1. g1mmhtpq...2ty0 — 1 quest(s)
## Tavern notes — "Best mead on the chain!" — g1mmhtpq...2ty0
## How to play — perintah gnokey dengan gas terverifikasi (10000ugnot / 10000000)
```

## 5. Pelajaran selama build (juga dicatat di skill gno-realm-dev)

- `any` adalah identifier builtin Gno — tidak boleh jadi nama variabel.
- `testing.SetRealm`/`SetOriginSend` bekerja per-frame pemanggil: harus
  dipanggil langsung di badan fungsi test, bukan lewat helper.
- Panic dari crossing call ditangkap dengan builtin `revive()`, BUKAN
  `recover()`.
- `addpkg` ke pkgpath yang sudah ada gagal `package already exists`
  (tidak ada flag force/upgrade) — kode harus final sebelum deploy Onyx.
- Chain lokal fresh dengan data-dir baru membuat validator key baru yang
  TIDAK ada di genesis → node bukan validator, height macet di 0. Solusi:
  salin `priv_validator_key.json` lama (tanpa state lama) lalu restart.
- `gnokey add` butuh `-insecure-password-stdin` untuk input password
  non-interaktif (piping biasa gagal "inappropriate ioctl for device").
- Node lokal bisa mati mendadak (process group exec ikut terminate) —
  jalankan dengan `setsid nohup ... & disown` agar detached.
