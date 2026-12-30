# bloodtest

A small, honest internet speed test written in [Blood](https://github.com/anomalyco/blood) —
the tutorial project from [Blood Directory](https://blood-directory-nu.vercel.app/blog/build-a-speed-test-in-blood).

It measures:

- **Ping** — median of 5 zero-byte requests to Cloudflare (first probe is warmup, discarded)
- **Jitter** — median jump between consecutive pings
- **Download** — OVH proof files (1 / 10 / 100 MiB)
- **Upload** — 1 MB POST to Cloudflare
- **History** — every live run appends one CSV line to `bloodtest-history.csv`

The network lives behind a Blood **service**, `Probe`. `main` provides
`Probe.Live` (real `curl` requests); `--fake` and the tests provide
`Probe.Fake` (fixed numbers, zero network). Same math, same report —
that swap is the whole lesson.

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

```sh
blood test            # 7 tests, no network needed
blood run -- --fake   # deterministic demo, offline
blood run             # real test, saves to history
blood run -- --mb 1   # smaller download (1, 10 default, or 100 MiB)
blood run -- --history
blood check && blood lint
blood build bloodtest.main -o bloodtest-bin --release
./bloodtest-bin --fake
```

Example (real run, café wifi, 2026-12-30):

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
| `history.blood` | CSV history append/read |
| `main.blood` | CLI flags, report, service wiring |

Blood is early pre-alpha: no backward compatibility before 1.0, and its
crypto/TLS are unaudited. This project deliberately uses `curl` for HTTPS
instead of Blood's own TLS stack. Built and tested with blood 0.0.28.
