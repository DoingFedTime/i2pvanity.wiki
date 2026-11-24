# How it works

## What an I2P address is

A `.b32.i2p` address is the base32 encoding of the SHA-256 hash of a destination. The destination i2pvanity builds is 391 bytes:

| Bytes | Content |
|---|---|
| 0-255 | ElGamal-2048 public key |
| 256-351 | 96 zero bytes of padding |
| 352-383 | Ed25519 signing public key |
| 384-390 | Key certificate `05 00 04 00 07 00 00` (certificate type 5, signing type 7 = EdDSA, crypto type 0 = ElGamal) |

To get a prefix you change something in the destination and hash again. Each base32 character is 5 bits of the hash, so a prefix of N characters takes about 32^N attempts on average.

## The usual way is slow

Varying the Ed25519 key means a new keypair per attempt. i2pd stores that key as a seed, so every attempt is a SHA-512 and a scalar multiplication, with no shortcut between neighboring candidates.

## What i2pvanity does instead

Each worker thread:

1. Generates one Ed25519 key from the operating system's random number generator.
2. Picks a random ElGamal exponent `x` below the 2048-bit prime and computes the public key `y = 2^x mod p` once. The prime is the RFC 3526 group 14 modulus used by i2pd, and the generator is 2.
3. Loops: write `y` into the destination, hash it, compare against the target prefix. If it misses, set `y = (y + y) mod p` and `x = x + 1`.

Because the generator is 2, doubling the public key is the same as incrementing the private exponent: `2 * 2^x = 2^(x+1)`. So each attempt is one big-integer addition and one SHA-256 instead of a fresh keypair. The exponent `x` is exactly what i2pd stores as the ElGamal private key, so the result is a normal key file. The same idea as the point-addition trick in mkp224o, applied to the ElGamal side.

The comparison works on the raw hash bits, so the loop never base32-encodes. Workers do not talk to each other except through a shared flag, polled every 8,192 attempts, that tells them a hit was found.

## The output file

```
destination (391) || x, ElGamal private key (256, big-endian) || Ed25519 private key (32)   = 679 bytes
```

The file is written to `<path>.<pid>.tmp`, created exclusively with mode 0600, synced, then renamed over the target. With `--uid` or `--gid` the owner is changed through the open file descriptor, not the path. [Security notes and limits](Security-notes-and-limits) explains why.

## Measured speedup

From the project README, comparing against a naive generator that makes a keypair every attempt:

| Threads | Naive | i2pvanity | Speedup |
|---|---:|---:|---|
| 1 | 47,096 keys/s | 4.3M keys/s | about 91x |
| 30 | 747,572 keys/s | 94.7M keys/s | about 127x |

These are the author's numbers from one machine. Use `--bench` for yours.
