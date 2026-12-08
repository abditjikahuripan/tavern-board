# SK_COMPLIANCE_STUDY.md — Gnome Tavern Hackathon — Checklist Kepatuhan

> Sumber: STUDY.md (8 Des 2026, dari docs.gno.land + mirror resmi
> MoonHub) + verifikasi langsung halaman DoraHacks via browser
> (8 Des 2026 sore: akun dibuat, pendaftaran acara terkonfirmasi,
> deadline submisi tampil **2026/12/18 08:00 UTC+7**).
> Total pool masih selisih di sumber sekunder ($40k vs $20k termasuk
> retensi) — yang pasti di semua sumber: **upfront $10.000 / 16 pemenang**.

## Fakta hackathon

| Item | Nilai |
|---|---|
| Acara | Gnome Tavern Hackathon by Gno.land |
| Platform | DoraHacks — https://dorahacks.io/hackathon/gnome-tavern/detail |
| Periode submisi | 23 Nov 2026 01:00 UTC → **18 Des 2026 01:00 UTC (= 08:00 WIB)** |
| Penjurian | 18–21 Des 2026 |
| Pengumuman | 21 Des 2026; KYC s.d. 22 Des; bayar 23–24 Des (GNOT / USDC bila diwajibkan) |
| Hadiah upfront | $10.000 / 16 pemenang: 1st $2.000, 2nd $1.000, 14 Builder Award @ $500 |
| Eligibilitas | 18+, worldwide, **Indonesia boleh**, pseudonim boleh |
| Kriteria juri | Teknis 40%, daya tarik pengguna 20%, kreativitas 20%, docs & demo 20% |
| Target internal | Submit **17 Des 2026** (buffer 1 hari) |

## Checklist submisi (semua harus ✅ sebelum submit BUIDL)

- [x] Akun DoraHacks Bos jadi: https://dorahacks.io/builder/u_ed2d40b77ed1c2
      (abdie tjikahuripan, Indonesia, GitHub terverifikasi)
- [x] Terdaftar di acara Gnome Tavern (peserta 617 → 618, "Congratulations!
      You have successfully registered for this hackathon")
- [x] Realm Gno asli: `tavernboard` (quest board + escrow) — `gno test` 12/12,
      `gno fmt` + `gno lint` bersih, deploy lokal + transaksi nyata terverifikasi
- [x] Repo publik (dibuat saat submit — lihat status di bawah)
- [x] README menjelaskan proyek + cara pakai
- [ ] **Deploy live di testnet Onyx** — MENUNGGU faucet Bos (captcha)
      + mesin deploy yang mencapai RPC (lihat DEPLOY_ONYX.md)
- [ ] **Video demo ≤ 3 menit** — skrip siap di VIDEO_SCRIPT.md; rekam
      setelah deploy Onyx live (tampilkan gnoweb + 1 transaksi nyata)
- [ ] Submit BUIDL di DoraHacks sebelum **18 Des 2026 08:00 WIB**

## Jebakan yang dihindari

- [x] **Nama proyek TIDAK pakai prefix "Gno"** → nama: **Tavern Board**
- [x] Bukan mockup/slide/konsep — realm nyata + state + escrow + test
- [x] Bukan hasil salin — kode ditulis dari nol (pola escrow mengikuti
      contoh resmi `atomicswap` Gno, dengan atribusi di komentar kode)
- [x] Satu proyek, satu hadiah — tidak ada entri duplikat
- [x] Tidak ada biaya / layanan berbayar — semua gratis (testnet + faucet)
- [x] IP tetap milik builder — tidak ada pengalihan apa pun

## Yang belum terverifikasi (jujur dicatat)

1. Total pool $40k vs $20k (retensi $30k vs $10k) — tidak memengaruhi
   hadiah upfront $10k; verifikasi ulang di halaman resmi bila sempat.
2. Dokumen KYC yang diminta — hanya diketahui "KYC s.d. 22 Des"; Bos yang
   lakukan sendiri bila menang.
3. Field persis form BUIDL DoraHacks — baru terlihat saat mengisi form;
   siapkan: link deploy, link repo, video, deskripsi singkat.
