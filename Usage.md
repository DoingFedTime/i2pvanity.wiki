# Usage

## Synopsis

```
i2pvanity <prefix> --out eepsite.dat [--threads N] [--uid N --gid N]
i2pvanity <prefix> --bench [--seconds N] [--threads N]
```

The prefix can also be given as `--prefix X` or `-p X`.

## Options

| Option | Meaning |
|---|---|
| `<prefix>` | 1 to 12 base32 characters, `a-z` and `2-7`. Upper case is accepted and lowered. |
| `--out PATH`, `-o PATH` | Where to write the `.dat` file. Required unless `--bench` is set. |
| `--threads N`, `-j N` | Worker threads. Default is all cores. Values above 4096 are clamped, and 0 becomes 1. |
| `--uid N`, `--gid N` | Change the owner of the written file. The default 0 leaves ownership alone. Useful when running as root in a container. |
| `--bench` | Measure throughput and write nothing. |
| `--seconds N`, `-s N` | Bench duration. Default 10. |
| `--help`, `-h` | Print usage. |

## Generating a key

```
$ i2pvanity ab --out t.dat --threads 4
generate: prefix='ab'  threads=4  expected~1024 attempts
HIT: abmz77x5r37vxmjfeer32afgf3t3mcidlkmq7yijtsjknbucpiea.b32.i2p
     3362 attempts in 0.007s (452887 keys/sec, 4 threads)
wrote t.dat (679 bytes, mode 0600)
abmz77x5r37vxmjfeer32afgf3t3mcidlkmq7yijtsjknbucpiea.b32.i2p
```

Progress and status go to stderr. The address alone goes to stdout, so `ADDR=$(i2pvanity ab --out t.dat 2>/dev/null)` works in a script. On a terminal, a long search shows a live progress line with attempts, rate and an ETA. When stderr is piped it stays quiet.

The path is checked before the search starts. A missing or read-only directory, or a path that is an existing directory, fails at once with exit code 2 instead of after hours of searching.

## Using the file

The file is `Destination (391 bytes) || ElGamal private key (256) || Ed25519 private key (32)`. Put it where i2pd expects server tunnel keys, for example in the `keys =` setting of a tunnel in `tunnels.conf`, or in i2pd's `destinations/` directory.

## Benchmarking

```
i2pvanity zzzzzzzz --bench --seconds 3 --threads 4
```

Use a long prefix. A short one makes workers hit the target and restart, and every restart pays for a new keypair, so the rate comes out too low. An 8-character prefix measured about 11.9 million keys per second on 4 threads and 2.9 million on 1 thread, on a 32-thread machine. Your numbers will differ.

## How long will it take?

Each extra character is 5 more bits, so 32 times the work. Expected attempts are 32^N for an N-character prefix.

| Prefix length | Average attempts | At 95 million per second |
|---|---:|---|
| 3 | 32,768 | instant |
| 5 | 33.5 million | under a second |
| 6 | 1.07 billion | about 11 seconds |
| 7 | 34.4 billion | about 6 minutes |
| 8 | 1.1 trillion | about 3 hours |

95 million per second is the rate the README reports for 30 threads. Measure your own with `--bench`.

## Checking a key without this tool

The address is the base32 of the SHA-256 of the first 391 bytes:

```sh
printf "%s.b32.i2p\n" "$(head -c 391 eepsite.dat | sha256sum | cut -d' ' -f1 \
  | xxd -r -p | base32 | tr -d = | tr A-Z a-z)"
```

`keyinfo` from i2pd-tools prints the same address and the key types.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success, or `--help` |
| 1 | The search finished but the file could not be written, or the search ended without a hit |
| 2 | Bad arguments, invalid prefix, or an output path that cannot be written |

## If the write fails

If the final write fails after a successful search, the key is not thrown away. It is saved as `<address>.dat` with mode 0600 in the first place that works: the current directory, the temp directory, then `$HOME`. The address is printed, and the exit code is 1. The private key is never printed to the terminal. If none of those locations is writable, the program says so and exits 1, and the key is lost.
