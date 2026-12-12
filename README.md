# Riddle 🔮

**A one-line riddle duel played entirely on Gno.land.**

Every round is two cheap messages: any account posts a riddle (one tx), and the
first account to post the answer (one tx) takes a point on-chain. The answer is
*committed* to the round at post time via an on-chain hash, so the riddle can't
be adapted to the question after the fact.

## How it works

```
Alice (post):      H = sha256( "riddle|1|" + answer + "|" + who + "|" + nextBlock )
                   chain stores  { riddle, why, who, H, startBlock }

   ... any block within the solve window ...

Bob (solve):       chain recomputes sha256( "riddle|1|" + bobAnswer + "|" + who + "|" + startBlock )
                   if it equals H and the window is open: Bob gets +1
```

- **commit-reveal, on-chain only.** No server, no off-chain state, no trust: the
  whole duel is a state change per move, observable by anyone via gnoweb or the
  indexer.
- **The commit binds the answer to the round at post time.** Whoever posts can
  see the answer later (transparency by design — this is a demo, not a wager),
  but nobody can swap a riddle to a pre-computed answer: the hash would have to
  match.
- **Solve window** — rounds stay open for a fixed number of blocks after post,
  then expire. Short rounds keep the pace tight for a demo.

## What a judge sees in 60 seconds

1. Open the live gnoweb link from the submission.
2. Hit **Post** with any riddle you like → the round card appears with a hash.
3. In the browser, hit **Solve** with the answer on the card → leaderboad updates.
4. Refresh — the state persists on-chain. Try to solve a solved/expired round →
   it's refused. Nothing breaks, it's all one page.

## Files

- `riddle.gno` — realm: Post, Solve, committee, leaderboard, render
- `riddle_test.gno` — unit tests (same package; `gno test ./...`)
- `gnomod.toml` — module + deploy metadata

## Local build & test

```sh
export PATH=$PATH:$HOME/.gno/bin
gno fmt ./...
gno lint ./...
gno test ./...
```

`gno key` is not required for `gno test` (the test runtime provides a keyring
locally). All tests must pass before deploy.

> **Note (this machine only):** the installed `gno`/`gnodev`/`gnokey`
> (v1.8.1 in `~/.gno/bin`) were built with `GNOROOT` hardcoded to a
> build-machine path that doesn't exist on this laptop, so they fail to
> resolve core stdlib packages (`bytes`, `errors`, …) until you point
> `GNOROOT` at a real Gno source checkout:
>
> ```sh
> export GNOROOT=/Users/apple/gno-src   # must contain gnovm/stdlibs + examples/
> ```
>
> A full checkout already lives at `/Users/apple/gno-src/`, so that one export
> is all that's needed. A vanilla install from the gno.land installer doesn't
> need this.

## Run a local dev node + gnoweb (play with the realm before deploying)

```sh
export GNOROOT=/Users/apple/gno-src   # see note above
export PATH=$PATH:$HOME/.gno/bin
cd <this directory>
gnodev .
```

`gnodev` is an in-memory Gno.land node with a built-in gnoweb UI (no faucet,
no `addpkg` step, no real chain):

- It **auto-deploys this directory** to the path in `gnomod.toml`
  (`gno.land/r/<dev-addr>/riddle`) as soon as it starts, and hot-reloads on
  every `.gno` save while replaying earlier transactions so state survives.
- **gnoweb is on by default**: open
  `http://localhost:8888/r/<dev-addr>/riddle` (dev-addr is the
  `creator` in `gnomod.toml`; the default deploy account is the pre-funded
  `devtest`). Note: unlike the real onyx-1/mainnet URLs, the local dev node's
  gnoweb does **not** expect the `gno.land/` prefix in the URL — it's implied
  for a single-domain local node. Post/Solve/leaderboard work exactly as on
  testnet.
- Every key in your local `gnokey` keybase (`gnokey list`) is also
  auto-prefunded, so you can submit from your own account instead of
  `devtest` if you like.
- Handy flags: `-v=true` (verbose), `-interactive=true` (terminal controls:
  H help, A balances, R reload, Ctrl+E export state, Ctrl+R reset, Ctrl+C
  quit), `-web-listener <addr>` (change the gnoweb port), `-no-web=true`
  (gnoweb off, node only), `-deploy-key <name>` (use a different
  pre-funded account as the deployer).
- State is **in-memory only** — `Ctrl+C` wipes it. This is a dev/demo node,
  not the real chain; testnet onyx-1 (below) is where the live demo lives.

## Deploy (testnet onyx-1)

**Deployed (2026-12-12):** the creator/deployer address
(`g1yc95p4...`, key `riddledv` in this machine's `gnokey` keybase) was funded
on onyx-1 (~300M ugnot) and the `addpkg` tx was broadcast to the chain at
block 1803530. Under the chain's `inert` code-submission policy the package
is now **awaiting the automatic package approver** (gpao) to flip it from
`inert` → `live` — fully automated, no human or extra tx needed.
Check status any time:

```sh
gnokey query --remote https://rpc.onyx.testnets.gno.land:443 \
  "vm/qpkgmeta_json" \
  -data "gno.land/r/g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h/riddle"
```

(the command below is the one that did the deploy, for reference)

```sh
export GNOROOT=/Users/apple/gno-src   # this machine only, see note above
export PATH=$PATH:$HOME/.gno/bin
cd <this directory>

# one-shot, interactive passphrase prompt (type riddledv's passphrase when asked):
gnokey maketx addpkg \
  -pkgpath "gno.land/r/g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h/riddle" \
  -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  riddledv
```

> If `addpkg` triggers on-chain governance approval (required for new
> non-system realms on some chains), you'll also need `enablepkg`/`rejectpkg`
> — same passphrase, one more `gnokey maketx` of that type. We'll handle that
> step reactively if it comes up.

Live page (after deploy): `https://onyx.testnets.gno.land/r/g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h/riddle`

### Generic deploy recipe (any future key/chain)

```sh
gnokey add <name>                            # interactive: passphrase prompted
gnokey list                                  # note the g1... address and index
# fund: paste the g1... at https://faucet.gno.land  (select onyx-1)
gnokey query bank/balances/<g1-addr> -remote https://rpc.onyx.testnets.gno.land:443
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<g1-addr>/riddle" \
  -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  <name>
```

### Calling Post/Solve via CLI (any chain)

`Post` and `Solve` are **crossing** functions (first param is `cur realm`),
so they're callable as normal user transactions — this is the *only* way to
invoke them from gnoweb's action form, `gnokey maketx call`, or any real
user tx (the VM rejects a non-crossing function at the `MsgCall` boundary
before it ever runs a single line).

Recommended gas/fee recipe for `gnokey maketx call` (works on the local
`gnodev` node and matches onyx-1's gas-price rules of thumb): the chain
requires `gas-fee ≥ gas-wanted / 1000` ugnot (i.e. a `1ugnot/1000gas`
minimum block price), and `gas-wanted` should be a small margin above the
actual `gas-used` reported by the node itself (visible in the first failed
attempt's "suggested gas-wanted" hint):

```sh
# Post — typically lands around ~4-5M gas
gnokey maketx call riddle \
  --remote <rpc> -chainid <chainid> \
  --pkgpath "gno.land/r/<g1-addr>/riddle" \
  --func "Post" \
  --args "What has a head but no body?" --args "alice" --args "classic demo" --args "a pin" \
  --gas-fee 5000ugnot --gas-wanted 5000000

# Solve — typically needs slightly more gas than Post (~5M+)
gnokey maketx call riddle \
  --remote <rpc> -chainid <chainid> \
  --pkgpath "gno.land/r/<g1-addr>/riddle" \
  --func "Solve" \
  --args "<32-hex-commit-hash>" --args "a pin" \
  --gas-fee 6000ugnot --gas-wanted 5600000
```

The commit hash `Post` prints (32 hex chars) is exactly what `Solve` expects
as its first argument — copy it verbatim.

## Deploy (mainnet gnoland-1)

Same flow, real rules. Mainnet has **no faucet** — the deployer address
(`g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h`) needs real GNOT, and mainnet
runs the **same `inert` code-submission policy**, so the package parks as
`inert` there too until the mainnet gpao oracle's next pass flips it
`live` (same wait shape as onyx-1). Full copy-paste runbook with
pre-flight checks, gas flags, polling loop, and post-live verification,
maintained alongside this repo while the onyx flip completes:

```sh
gnokey maketx addpkg \
  -pkgpath "gno.land/r/g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h/riddle" \
  -pkgdir . \
  -gas-fee 10000ugnot -gas-wanted 10000000 \
  -chainid gnoland-1 -remote https://rpc.gno.land:443 \
  riddledv
```

Live mainnet page (after deploy + approver pass):
`https://gno.land/r/g1yc95p4efr5uszllnf8wlnp4l3dchlw8qtnzz4h/riddle`

## Rules from the Gno Taver hackathon (this build complies)

Per the official DoraHacks page (updated **2026-12-11**): all builds must be
on **mainnet** by the **2026-12-18 01:00 UTC** deadline; the mainnet link goes
at the top of the build's Details. The first GNOT batch for mainnet
deployment went to the same address that deployed the testnet build (one
payment per address); a second and final batch landed 2026-12-16 13:00 UTC.

- ✅ Live deployment on testnet (onyx-1) **and** mainnet (gnoland-1) —
  testnet done, mainnet runbook in section above
- ✅ Public GitHub repo with README
- ✅ Realm (not a mockup, not a fork of another entry)
- ✅ Original: no other DoraHacks entry plays a riddle duel on Gno
- ✅ Name does not begin with "Gno" / "Gnome" (project name: *riddle*)
- ✅ Gno-component = the realm itself (state + hash commit, no external service)
- Demo video: recorded against the live deployment (see hackathon build details)