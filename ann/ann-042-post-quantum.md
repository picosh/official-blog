---
title: post-quantum ssh
date: 2026-12-19
tags: [ann]
---

You can now log in to pico with a post-quantum SSH key:

```bash
ssh-keygen -t mldsa44-ed25519
```

The new key type requires OpenSSH 10.6 or newer and works on pico.sh, prose, pgs, pastes, pipe, feeds, tuns and [picd](https://cd.pico.sh). All of them have post-quantum host keys now too. Your existing keys still work.

[pico](https://pico.sh) is a set of hosted services for developers that you use over SSH. Your SSH key is your account.

# why now

Almost every SSH key and HTTPS certificate in use relies on elliptic curves or RSA. A large enough quantum computer breaks both, and we'd been treating that as a problem for later.

On December 5, Anthropic and OpenAI [said](https://www.anthropic.com/news/joint-statement-cryptography) their researchers had each found weaknesses in "some of the cryptography that protects the internet". They didn't say which. They did say it isn't an immediate threat to the public and that NIST's post-quantum standards aren't affected. Two days earlier, Let's Encrypt [announced](https://letsencrypt.org/2026/12/03/crypto-algorithms) it was speeding up its work on post-quantum certificates.

OpenSSH and Go already support the new SSH algorithms.

# what changes in ssh

SSH uses public key cryptography for key exchange and authentication.

The key exchange agrees on the secret that encrypts the session. Someone can record your traffic today and decrypt it once they can break the key exchange, so this part had to be fixed first. All of our services, including tuns and picd, already support `mlkem768x25519-sha256`. OpenSSH 9.9 and newer use it with us by default. You can check what you're getting:

```bash
$ ssh -v pico.sh help 2>&1 | grep "kex: algorithm"
debug1: kex: algorithm: mlkem768x25519-sha256
```

If it says `curve25519-sha256`, update your SSH client, or check your config for a `KexAlgorithms` line that leaves out the new one.

Signatures prove who you are to us, and who we are to you. An attacker has to forge one while you're connecting, so recorded traffic doesn't help them. If Ed25519 breaks, though, they could log in as you or pretend to be pico.sh.

`mlkem768x25519` combines ML-KEM with X25519, and `mldsa44-ed25519` combines ML-DSA with Ed25519. An attacker has to break both halves, so if the newer algorithm turns out to have a flaw, you still have the protection you had before.

# your keys

`ssh-keygen -t mldsa44-ed25519` writes to `~/.ssh/id_mldsa44_ed25519`, and ssh looks for it there by default. Add the `.pub` file to your public keys in `ssh pico.sh`. It's about 1,850 characters on one line, compared to about 80 for Ed25519.

Any key on your account can log in to it, so you only get the full benefit once you remove the old ones. Keep an old key only for machines that can't run OpenSSH 10.6 yet.

[SSH certificates](/ann-041-ssh-certificates) work too. A cert depends on both the CA that signed it and the key it was signed for, so make both the new type:

```bash
ssh-keygen -t mldsa44-ed25519 -f pico-ca -C pico-ca
ssh-keygen -t mldsa44-ed25519 -f ci -C ci
ssh-keygen -s pico-ca -I ci-blog -n pgs:deploy:blog -V +90d ci.pub
```

Add `pico-ca.pub` to your public keys and keep the `pico-ca` private key off the CI machine, which only needs `ci` and `ci-cert.pub`. Leave `ci.pub` out of your public keys, because a plain key has full access to your account.

# our host keys

Each service has an `ssh-mldsa44-ed25519` host key next to its Ed25519 one. The Ed25519 keys haven't changed, so you shouldn't see a host key warning.

Most people don't have to copy the new keys by hand. After you log in, the server lists its host keys and proves it holds them, and OpenSSH 10.6 adds the ones it's missing to `known_hosts`. It does this by default, but some settings turn it off, like a custom `UserKnownHostsFile`. Check that you have the new key for each host:

```bash
ssh-keygen -F pico.sh | grep ssh-mldsa44-ed25519
```

If nothing prints after you've logged in a couple of times, copy the key from our [host keys page](https://pico.sh/host-keys).

OpenSSH 10.6 still prefers Ed25519 when it knows both. Once you have the new key for every host listed here, you can require them in `~/.ssh/config`:

```
Host pico.sh prose.sh pgs.sh pastes.sh pipe.pico.sh feeds.pico.sh tuns.sh cd.pico.sh
  HostKeyAlgorithms ssh-mldsa44-ed25519
```

Older clients need the Ed25519 host keys, so we're keeping them for now. Learning the new keys early means your client will already trust them when we retire the old ones.

# https

Our sites already support post-quantum key exchange over HTTPS, and current browsers use it.

Public certificate authorities don't issue post-quantum certificates yet. Until they do, we're following Let's Encrypt's recommendation and moving from 256-bit to 384-bit ECDSA keys. That covers prose and pgs, including your custom domains, and each certificate switches when it renews. It's a larger elliptic curve key, so it isn't post-quantum.

Let's Encrypt is aiming to introduce Merkle Tree Certificates in early February 2027, depending on its own progress and on browsers and root programs. We'll move to that format once it's available and Caddy, our web server, supports it.

# what's next

- Removing old keys, starting with our own.
- Requiring a post-quantum key exchange. Our services now record the key exchange, host key type and client version of each successful login, so we can see who that would lock out before we do it.

We also removed `diffie-hellman-group14-sha1`, the last key exchange we accepted that used SHA-1. If a very old client can't connect anymore, that's probably why.

Let us know on [IRC](https://pico.sh/irc) if something breaks or you have questions.
