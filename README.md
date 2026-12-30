# bloodtest

A small, honest internet speed test written in [Blood](https://github.com/anomalyco/blood) —
the tutorial project from [Blood Directory](https://blood-directory-nu.vercel.app/blog/build-a-speed-test-in-blood).

It measures:

- **Ping** — median of 5 zero-byte requests to Cloudflare (first probe is warmup, discarded)
- **Jitter** — median jump between consecutive pings
- **Download** — runs at least **6 seconds** by default so the connection
  can stabilize: it streams the OVH 100 MiB proof file on one connection,
  stops at 6 s, and discards the first warmup second (setup + TCP
  slow-start), so the reported speed is the settled one measured over the
  following ~5 s. A link fast enough to finish 100 MiB early starts the
  file again; a slow link stops at 6 s instead of grinding through it.
  `--mb 1|10|100` is an exact-size quick test instead, and `--seconds N`
  changes the minimum (0 = exact `--mb` file). Note the data: at
  ~100 Mbps the default run transfers roughly 70 MB — use `--mb 10`
  when data matters more than stability
- **Upload** — 1 MB POST to Cloudflare
- **History** — every live run appends one CSV line to `bloodtest-history.csv`

The network lives behind a Blood **service**, `Probe`. `main` provides
`Probe.Live` (real `curl` requests); `--fake` and the tests provide
`Probe.Fake` (fixed numbers, zero network). Same math, same report —
that swap is the whole lesson.

While it measures, the terminal draws a fast.com-style gauge: three
concentric red arcs, a needle that sweeps as the speed climbs (fixed
200 Mbps download / 50 Mbps upload scale, so the needle means the same
thing every run), the number huge underneath, and the load wave still
rolling along the bottom. Ping samples land one by one, download counts
real bytes arriving on curl's stdout pipe every ~80 ms, upload follows
curl's progress bar. The frame is composed with real
[batatui](https://github.com/orhun/batatui) widgets (rounded Block panel,
Paragraph dial/number, Sparkline load wave). That is the second service
swap: `Progress.Tui`
draws the gauge, `Progress.Silent` (`--no-ui`) prints plain text, and
the probe code never knows which. `--fake` plays the whole show offline
with deterministic ticks. `NO_COLOR` keeps the animation without colour.

## Screenshots

Real run on café wifi, 2026-12-30 — ping probes landing one by one,
the download gauge at 5.6 of 6.0 seconds, and the final card:

![bloodtest ping phase: gauge needle at 165 ms, probe 1 of 6](docs/screenshots/bloodtest-ping.png)

![bloodtest download phase: needle sweeping to 172.3 Mbps, load wave along the bottom](docs/screenshots/bloodtest-download.png)

![bloodtest done: 172.6 Mbps download, 22.5 Mbps upload, ping 152 ms](docs/screenshots/bloodtest-done.png)

## Install Blood

Linux x86-64 needs glibc 2.27+ and Clang 16+. macOS 15+ on Apple Silicon
needs Xcode Command Line Tools.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Run

The UI depends on [orhun/batatui](https://github.com/orhun/batatui), which
Blood resolves as a workspace sibling (a fetched copy is refused because
batatui's own gallery `main` provides `std.sys.Host`). Clone both side by
side and drop a workspace file next to them:

```sh
git clone https://github.com/LinuxCTRL/bloodtest
git clone https://github.com/orhun/batatui
echo 'Workspace { members: ["bloodtest", "batatui"] }' > workspace.blood
cd bloodtest
```

```sh
blood test bloodtest  # 14 tests, no network needed
blood run -- --fake   # deterministic demo, offline
blood run             # real test, download at least 6 s, saves to history
blood run -- --mb 1   # exact 1 MiB quick test (1, 10, or 100 MiB)
blood run -- --seconds 10  # longer, steadier download
blood run -- --no-ui  # plain text, no animated gauge
blood run -- --history
blood check && blood lint
blood build bloodtest.main -o bloodtest-bin --release
./bloodtest-bin --fake
```

Example (animated `--fake` run — frames redraw in place, needle
sweeping toward 89.0 on the 200 Mbps scale):

```text
╭ ● bloodtest ────────────────────────────────◐╮
│                   ▓▓▓▓▓▓▓▓▓                  │
│             ▓▓▓  ██           ▓▓▓            │
│          ▓▓       █▓▓▓▓▓▓▓        ▓▓         │
│       ▓▓     ▓▓▓  ██         ▓▓▓     ▓▓      │
│      ▓     ▓       ██▓▓▓▓        ▓     ▓     │
│     ▓    ▓     ▓▓   █       ▓▓     ▓    ▓    │
│    ▓    ▓    ▓▓     ██        ▓▓    ▓    ▓   │
│   ▓    ▓▓   ▓▓       ██        ▓▓   ▓▓    ▓  │
│   ▓    ▓    ▓        █●█        ▓    ▓    ▓  │
│ 0                   DONE            200 Mbps │
│        ████ ████    ████ Mbps · fast         │
│        █  █ █  █    █  █                     │
│        ████ ████    █  █                     │
│        █  █    █    █  █                     │
│        ████ ████ ██ ████                     │
│ ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▃▃▃▃▃▃ │
│ ping 42 ms (best 42, jitter 0) · upload 22.9 │
│ needle is download, wave is your ping        │
╰──────────────────────────────────────────────╯
```

Plain mode (`--no-ui`) ends with the same summary either way:

```text
bloodtest: probing...
ping      162 ms (best 149 ms, jitter 20 ms)
download  96.3 Mbps (fast)
upload    22.9 Mbps
saved to bloodtest-history.csv
```

## Files

| File | What |
|---|---|
| `stats.blood` | Pure math: Mbps, median, jitter, grade — no I/O |
| `probe.blood` | `Probe` service + `Probe.Live` (curl) + `Probe.Fake` |
| `ui.blood` | Dial/big-number math + batatui frame composition + `Progress` service (Tui/Silent) |
| `history.blood` | CSV history append/read |
| `main.blood` | CLI flags, report, service wiring |

Blood is early pre-alpha: no backward compatibility before 1.0, and its
crypto/TLS are unaudited. This project deliberately uses `curl` for HTTPS
instead of Blood's own TLS stack. Built and tested with blood 0.0.28.
