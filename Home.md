# i2pvanity

i2pvanity generates I2P `.b32.i2p` addresses that start with a prefix you choose, for eepsites and other I2P services. It writes a 679-byte `PrivateKeys` file in the format i2pd reads.

It is fast because it does not make a new keypair for every attempt. It fixes the Ed25519 key and walks the ElGamal key, so each candidate costs one big-integer addition and one SHA-256. See [How it works](How-it-works).

## Pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | Install from crates.io or build from source |
| [Usage](Usage) | Command line, options, output, exit codes, checking a key |
| [How it works](How-it-works) | Address derivation and the search loop |
| [Security notes and limits](Security-notes-and-limits) | Key handling, what a vanity prefix does and does not prove |
| [FAQ](FAQ) | Short answers |

## A quick run

```
$ i2pvanity sam --out eepsite.dat --threads 16
generate: prefix='sam'  threads=16  expected~32768 attempts
HIT: sam4kxhwisjadmtfxgx65mohdarhc3kw66uk3ea2odju3egkvmsa.b32.i2p
     103671 attempts in 0.010s (10678965 keys/sec, 16 threads)
wrote eepsite.dat (679 bytes, mode 0600)
```

## At a glance

| Item | Value |
|---|---|
| License | MIT OR Apache-2.0 |
| Prefix length | 1 to 12 characters, `a-z` and `2-7` |
| Output | 679-byte `.dat`, mode 0600 |
| Network use | None |

Source: <https://sambent.dev/sam/i2pvanity> and <https://github.com/DoingFedTime/i2pvanity>.
