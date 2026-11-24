# Security notes and limits

## The key file

The `.dat` file is a private key stored in plaintext, because i2pd needs it that way. i2pvanity writes it with mode 0600. Treat it like any private key: keep it off shared machines, back it up somewhere encrypted, and do not paste it into tickets or chats.

In memory, the exponent, the Ed25519 secret and the assembled file contents are wiped when they are dropped (`zeroize`). That is best effort. It does not cover copies the operating system makes, such as swap or core dumps.

## How the file is written

| Concern | What the code does |
|---|---|
| Symlink planted at the staging path | The staging file is `<path>.<pid>.tmp`. Any existing entry is removed, then the file is created with `O_CREAT\|O_EXCL`, which fails if the path is a symlink. |
| Ownership change redirected by a race | `--uid` and `--gid` use `fchown` on the file descriptor already held, not `chown` on the path, so a path swapped for a symlink cannot change someone else's file. |
| Half-written files | A failed write removes the staging file. |
| Lost key after a long search | If the final write fails, the key goes to a 0600 file named after the address in the current directory, the temp directory or `$HOME`. It is never printed. |
| Bad output path found late | The path is probed before the search starts. |
| Network | The program makes no network connections. |

These protections matter most when the tool runs as root over a directory other users can write to, for example a container bind mount. They are not a substitute for keeping the output directory private.

## What a vanity prefix does not prove

A prefix is easy to forge. Anyone can search for the same prefix, and for 6 or 7 characters that takes seconds to minutes on a modern machine. A matching prefix therefore does not show that an address belongs to who you think. Compare the whole address, or verify it through some other channel.

Short prefixes also say nothing about the key quality. The search starts from a random point and counts upward, so a result is a valid key with a random-looking exponent. The test suite checks that the stored exponent is large, not small. That is a sanity check, not a proof of the distribution.

## Limits

| Limit | Detail |
|---|---|
| Destination type | Only ElGamal plus Ed25519 destinations. There is no ECIES-only destination option. Confirm your router version still accepts this type. |
| Not audited | Nobody outside the project has reviewed the code. |
| Prefix length | 1 to 12 characters. Past 8 the search takes hours on one machine. |
| Prefix visibility | The prefix is a command-line argument, so other local users can see it in the process list. It is not secret. |
| Platform | The hardened write path and `--uid`/`--gid` are Unix only. On other platforms the file is written with a plain write. |
| Threads | One independent search per thread. More threads than cores adds nothing. |

## Reporting a problem

Open an issue on <https://github.com/DoingFedTime/i2pvanity> or <https://sambent.dev/sam/i2pvanity>. For a vulnerability, ask for a private channel before posting details.
