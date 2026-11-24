# Installation

## From crates.io

```
cargo install i2pvanity
```

## From source

```
git clone https://sambent.dev/sam/i2pvanity
cd i2pvanity
cargo build --release
```

The binary is `target/release/i2pvanity`. The release profile uses LTO, one codegen unit and `panic = "abort"`, which matters for speed. Do not benchmark a debug build.

For a static binary, for example to run in an Alpine container:

```
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

## Requirements

A current stable Rust toolchain. The crate is built with the 2021 edition. Key generation runs on any platform Rust supports. The `--uid` and `--gid` options and the exclusive-create write path are Unix only. On other platforms the file is written with a plain `std::fs::write`.

## Tests

```
cargo test
```

| Suite | What it covers |
|---|---|
| `tests/correctness.rs` | Matcher against an independent base32 derivation, address and file layout, the stored Ed25519 key signing for the published identity, entropy of the ElGamal exponent, argument parsing |
| `tests/cli.rs` | The built binary end to end: the output file and its mode, an output path that is a directory, a read-only directory, several runs writing the same path at once |

The `fuzz/` directory has two cargo-fuzz targets, `matcher` and `parse_args`. They need a nightly toolchain and `cargo-fuzz`:

```
cargo +nightly fuzz run matcher
```
