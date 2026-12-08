# DEPLOY_ONYX.md — Runbook: deploy Tavern Board ke testnet Onyx

> Status: **BELUM deploy ke Onyx.** Key testnet `tavern-dev`
> (`g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j`) BELUM terdanai — faucet
> captcha masih menunggu Bos. Begitu terdanai, jalankan langkah di bawah
> ini secara berurutan. Semua perintah sudah terverifikasi di chain lokal
> (`dev`) dengan kode yang SAMA PERSIS (lihat
> [LOCAL_DEPLOY_PROOF.md](LOCAL_DEPLOY_PROOF.md)).

## 0. Prasyarat

- Toolchain Gno **v1.8.0** (`gno`, `gnokey`, `gnoland`) — ada di
  `~/workspace/goals/gnome-tavern-hackathon/bin/`.
- Key `tavern-dev` ada di keybase (`~/.config/gno`); password di
  `notes/key-info.txt` (testnet-only).
- **Mesin deploy HARUS bisa mencapai RPC Onyx.** VM ini TIDAK BISA
  (`gnokey` gagal TLS handshake lewat egress proxy). RPC sudah
  terverifikasi bisa dijangkau dari **cloud browser**
  (`https://rpc.onyx.testnets.gno.land/status` → JSON valid, network
  `onyx-1`, block 1.710.432, 8 Des 2026 17:49 WIB). Deploy dari mesin
  yang mencapai RPC (host cloud browser / mesin lain) — JANGAN dari VM ini.
- Saldo key ≥ **3 GNOT** (biaya deploy terukur lokal: 2,504,000 ugnot
  ≈ 2.5 GNOT + gas panggilan). Faucet memberi 100 GNOT — lebih dari cukup.

## 1. Danai key (langkah Bos, 2 menit)

1. Buka https://faucet.gno.land di browser.
2. Pilih **Onyx**, paste `g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j`,
   selesaikan captcha, submit.
3. Verifikasi dari mesin deploy:
   ```bash
   gnokey query bank/balances/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j \
     -remote https://rpc.onyx.testnets.gno.land:443
   # harus menunjukkan saldo, mis. "100000000000ugnot"
   ```

## 2. Deploy realm (addpkg)

```bash
cd <repo>/tavernboard   # folder berisi tavernboard.gno + gnomod.toml
export PATH="$PATH:<path-ke-bin-gno>"
printf '<password-tavern-dev>\n' | gnokey maketx addpkg \
  -pkgpath "gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard" \
  -pkgdir . \
  -gas-fee 100000ugnot -gas-wanted 50000000 -broadcast \
  -insecure-password-stdin -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 tavern-dev
```

Nilai gas TERUKUR lokal (bukan tebakan):
- `addpkg` pertama gagal out-of-gas di 10.000.000; sukses di 50.000.000
  (gas terpakai 36.691.999, storage 24.040 byte, storage fee 2.404.000 ugnot,
  total biaya 2.504.000 ugnot ≈ 2.5 GNOT).
- Sukses → `OK!` + `TX HASH` + `PKGPATH`.

⚠️ **PERINGATAN — tidak ada redeploy di path yang sama:** `addpkg` ke
pkgpath yang sudah ada GAGAL dengan `package already exists` (terbukti di
chain lokal v1.8.0, tidak ada flag force/upgrade). Jadi pastikan kode
sudah final SEBELUM deploy Onyx. Kalau butuh perbaikan setelah deploy,
pakai path baru (mis. `.../tavernboard2`) dan perbarui link submisi.

## 3. Smoke test di Onyx (segera setelah deploy)

Tunggu beberapa detik setelah `addpkg` (paket aktif sesaat setelahnya;
bila call langsung gagal, tunggu & coba lagi).

```bash
PKG="gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard"
R="https://rpc.onyx.testnets.gno.land:443"

# 1. Post quest #1 dengan escrow 5000ugnot (harus mengembalikan (1 int))
printf '<pw>\n' | gnokey maketx call -pkgpath "$PKG" -func PostQuest \
  -args "Fix the tavern sign" -args "Repaint the wooden sign by the door." \
  -send 5000ugnot -gas-fee 10000ugnot -gas-wanted 10000000 -broadcast \
  -insecure-password-stdin -chainid onyx-1 -remote "$R" tavern-dev

# 2. Baca state gratis (tanpa gas)
gnokey query vm/qeval -remote "$R" -data "$PKG.GetQuest(1)"
# -> "#1 [open] Fix the tavern sign — 5000ugnot — by g1fzxftm...sg4j"
gnokey query vm/qeval -remote "$R" -data "$PKG.RealmBalance()"
# -> "5000ugnot" (escrow terkunci di realm)

# 3. Claim + complete butuh key KEDUA (hunter). Buat & danai dari tavern-dev:
printf '<pw>\n%s\n' "$PW" | gnokey add -insecure-password-stdin hunter-dev
# (catat alamat hunter), lalu:
printf '<pw>\n' | gnokey maketx send -send 100000000ugnot -to <alamat-hunter> \
  -gas-fee 10000ugnot -gas-wanted 10000000 -broadcast \
  -insecure-password-stdin -chainid onyx-1 -remote "$R" tavern-dev

printf '<pw>\n' | gnokey maketx call -pkgpath "$PKG" -func ClaimQuest -args 1 \
  -gas-fee 10000ugnot -gas-wanted 10000000 -broadcast \
  -insecure-password-stdin -chainid onyx-1 -remote "$R" hunter-dev

# 4. Complete sebagai poster — reward 5000ugnot pindah ke hunter
printf '<pw>\n' | gnokey maketx call -pkgpath "$PKG" -func CompleteQuest -args 1 \
  -gas-fee 10000ugnot -gas-wanted 10000000 -broadcast \
  -insecure-password-stdin -chainid onyx-1 -remote "$R" tavern-dev
# Event harus menunjukkan 5000ugnot dari alamat realm ke hunter.
gnokey query bank/balances/<alamat-hunter> -remote "$R"
# -> saldo hunter naik tepat 5000ugnot dari sebelum complete
```

## 4. Verifikasi visual (untuk video demo + submisi)

1. Buka https://onyx.testnets.gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard
   (alias: https://latest.testnets.gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard)
   — halaman gnoweb harus menampilkan board (stats, quest #1 completed,
   leaderboard, notes).
2. Bila call gagal sesaat setelah deploy, cek status paket di
   https://gpas.latest.testnets.gno.land dengan path persis.
3. Rekam video demo mengikuti [VIDEO_SCRIPT.md](VIDEO_SCRIPT.md) (≤ 3 menit).

## 5. Submit BUIDL di DoraHacks

- Akun: https://dorahacks.io/builder/u_ed2d40b77ed1c2 (abdie tjikahuripan)
- Acara: https://dorahacks.io/hackathon/gnome-tavern/detail — SUDAH terdaftar.
- Isi form BUIDL: link deploy testnet (langkah 4.1), repo publik ini,
  README, video demo, deskripsi singkat.
- **Deadline: 18 Des 2026 08:00 WIB** (target internal: 17 Des).
- **Nama proyek: "Tavern Board" — JANGAN pakai prefix "Gno"** (diskualifikasi).
