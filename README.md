# 🍺 Tavern Board

**Every village has a notice board. Ours pays.**

Tavern Board is a quest board for the gnome tavern, built on **Gno.land** for the Gnome Tavern Hackathon (Dec 2026). Post a quest, stake the reward in GNOT, and the realm itself holds the coins in **escrow** — no middleman, no "trust me, I'll pay you Friday." A fellow gnome claims the quest, does the work, and the poster releases the reward with one call. Around the board, the tavern lives: notes pinned to the wall, mugs served, tips for the keeper, and a hall of fame for finished quests.

> Built by a Quran teacher from Bandung, Indonesia, who teaches neighbourhood kids in the evenings and builds on-chain after class. In my village, small jobs run on trust and a handshake — Tavern Board is that handshake, written in Gno, where the board itself keeps the promise.

![Tavern Board — every village has a notice board, ours pays](docs/banner.png)

- **▶ Live on Onyx testnet (open it — the board renders right there):** https://onyx.testnets.gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard
- **🎬 Demo video (1:43):** [docs/tavern-board-demo.mp4](docs/tavern-board-demo.mp4)
- **Realm path:** `gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard`
- **Hackathon:** [Gnome Tavern Hackathon on DoraHacks](https://dorahacks.io/hackathon/gnome-tavern/detail) — submissions close **18 Dec 2026, 08:00 WIB**

## Proof it already works (on-chain, check it yourself)

The live board is not a mockup. Two full quest cycles have already run on Onyx with real escrow:

- Quest #1 **"Fix the tavern sign"** — 5000ugnot staked, claimed, completed, reward released.
- Quest #2 **"Polish the brass mugs"** — 2000ugnot staked, claimed, completed, reward released.
- Plus 1 mug served, a 1000ugnot tip to the keeper, and a note pinned: *"Best mead on the chain!"*

Open the live link and you will see the hall of fame and leaderboard exactly as the realm renders them.

![The board, rendered by the realm](docs/screenshot-board.png)

## A night at the tavern (how it plays)

1. **The poster** nails a quest to the board: `PostQuest("title", "details")` with `-send <reward>ugnot` (minimum 1000ugnot). The coins leave the poster's pocket and sit in the realm's escrow — visible to everyone, touchable by no one.
2. **A hunter** reads the board over a mug and takes the job: `ClaimQuest(id)`. Nobody can claim their own quest — no farming your own rewards.
3. **The work gets done.** The poster confirms with `CompleteQuest(id)` and the escrow pays the hunter instantly. Changed your mind before anyone claims? `CancelQuest(id)` refunds you in full. Claimed but can't finish? `UnclaimQuest(id)` puts the quest back on the board for the next gnome.
4. **The tavern hums along:** `PostNote(text)` pins a message to the wall, `ServeMug()` keeps the counter busy, `TipTavern()` (with `-send`) thanks the keeper.

Everything is readable for free on gnoweb — stats, open/claimed/completed quests, leaderboard, notes. No wallet needed just to look around.

## Why escrow is the whole point

Quest boards are easy. **Trustless payment for small jobs is the hard part** — and it is exactly what a realm can do that a web page cannot:

- Functions that move coins only accept **direct user calls** (`maketx call`) and read the sent amount from `unsafe.OriginSend`, so a payment can never be faked through an intermediate realm (the pattern from Gno's official `atomicswap` example).
- Escrow payouts use `banker.BankerTypeRealmSend`, which can only spend this realm's own coins — the board can never pay out money it does not hold.
- Input is bounded (title ≤ 80 chars, details ≤ 500, notes ≤ 280, max 200 quests / 200 notes) so on-chain state cannot grow without limit.

## Try it (testnet Onyx, chain `onyx-1`)

```bash
# Post a quest with a 5000ugnot reward
gnokey maketx call -pkgpath "gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard" -func PostQuest -args "Fix the tavern sign" -args "Repaint the wooden sign by the door." -send 5000ugnot -gas-fee 10000ugnot -gas-wanted 10000000 -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# Claim quest #1, then the poster completes it to release the reward
gnokey maketx call -pkgpath "gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard" -func ClaimQuest -args 1 -gas-fee 10000ugnot -gas-wanted 10000000 -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# Pin a note, serve a mug, or tip the keeper
gnokey maketx call -pkgpath "gno.land/r/g1fzxftmg64d066aqkzqc02suqfjtdnsd65dsg4j/tavernboard" -func PostNote -args "Best mead on the chain!" -gas-fee 10000ugnot -gas-wanted 10000000 -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

## Develop

```bash
gno test -v .   # 12 tests: escrow flow, refunds, access control, render
gno fmt ./...
gno lint ./...
```

Toolchain: Gno **v1.8.0** (Go ≥ 1.25.9). See [docs/LOCAL_DEPLOY_PROOF.md](docs/LOCAL_DEPLOY_PROOF.md) for the full local verification log (12/12 tests + end-to-end transactions on a local `gnoland` chain, including an exact +5000ugnot escrow payout), and [docs/DEPLOY_ONYX.md](docs/DEPLOY_ONYX.md) for the testnet deployment record.

## If the tavern stays open (roadmap)

Should Tavern Board win a Builder Award, the board keeps growing toward the retention milestones: quest deadlines with auto-refund, hunter reputation from completed quests, categories (errands, repairs, deliveries), and a mainnet deployment where real village-scale jobs — the kind my neighbours already trade on handshakes — can carry a guarantee. Small jobs, honest pay, no middleman. That is the tavern we want to run.

## License

MIT
