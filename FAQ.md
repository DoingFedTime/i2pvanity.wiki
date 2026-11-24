# FAQ

**Is the generated key a normal i2pd key?**
Yes. It is the 679-byte `PrivateKeys` layout i2pd reads: destination, ElGamal private key, Ed25519 private key. Load it in i2pd and compare the address with `keyinfo` from i2pd-tools, or use the shell recipe on the [Usage](Usage) page.

**Why is it so much faster than other generators?**
It does not make a new keypair per attempt. See [How it works](How-it-works).

**How long does a 7-character prefix take?**
On the author's 30-thread machine, about 6 minutes on average. Each extra character multiplies the time by 32. Run `--bench` with a long prefix to see your own rate.

**My benchmark number is much lower than the README. Why?**
Most likely a short prefix. With a short target, workers finish and restart, and each restart makes a new keypair. Use 8 or more characters for `--bench`. Also make sure you built with `--release`.

**Can I use uppercase or digits in the prefix?**
Digits 2 to 7 and letters a to z only. Uppercase is lowered. 0, 1, 8 and 9 are not in the base32 alphabet, so the tool rejects them.

**Does it connect to the network?**
No.

**Where do I put the file?**
In your tunnel's `keys =` setting in i2pd's `tunnels.conf`, or in i2pd's `destinations/` directory.

**The search finished but I got exit code 1.**
The final write failed. Look at stderr: the key was saved to a fallback file named after the address, in the current directory, the temp directory or `$HOME`. Move it to where you wanted it.

**Can it make ECIES destinations?**
No. It produces ElGamal plus Ed25519 destinations only.

**Does a vanity address make my site more trustworthy?**
No. Anyone can grind the same prefix. Share and compare the full address.

**Which license?**
MIT or Apache-2.0, your choice.
