%{
  title: "Post-quantum SSH keys with Yubikey",
  author: "Johanna Larsson",
  tags: ~w(ssh post-quantum yubikey tangled),
  description: "Use yubikey-agent and ykman to set up modern SSH keys now that P-256 is no longer considered strong."
}
---

I’ve previously written about moving my SSH keys off disk, using Bitwarden, but unfortunately Bitwarden does not yet support the post-quantum or the so called hybrid keys that the security conscious are moving towards now that [the NSA published their advisory](https://words.filippo.io/nsa-advisory/) and [NIST has changed its recommendations](https://csrc.nist.gov/pubs/ir/8547/final) around the common p256 based keys. Since a lot of infrastructure and tooling is not ready for this switch, this blog post uses a mix of key types where they're all better than the incredibly common P-256-based `ED25519`, but they're not all post-quantum.

It was a weird realization that the old-fashioned RSA 4096 key that I’ve had for a long time now somehow overnight became the most secure key I’ve got, just from its sheer size. Funny how things turn out. Anyway, switching everything to RSA 4096 keys doesn’t seem very fun, and I can’t generate a `mldsa44-ed25519` key and put it in Bitwarden because they, like other password managers, still don’t support it. I don’t want to go back to just keeping the keys on disk, so I did some research and I ended up looking into the new `0.2.0` version of [yubikey-agent](https://github.com/FiloSottile/yubikey-agent/commits/main/) by [Filippo Valsorda](https://github.com/FiloSottile). You can also check out his blogpost on it [here](https://words.filippo.io/yubikey-agent-pqc/).

`yubikey-agent` does this neat thing where it takes a regular series 5 Yubikey (firmware 5.7 or newer) with no post-quantum support, and then creates a hybrid `ssh-mldsa44-ed25519` key on it. The Ed25519 half is bound to the Yubikey and the ML-DSA half is encrypted using a PIV data object key and then stored on the Yubikey. It’s not quite as good as if it natively handled ML-DSA, but it’s not terrible. While it’s at it, it also creates a `ssh-mldsa87-p384` (unfortunately not supported in OpenSSH 10.6) and a `ecdsa-sha2-nistp384`.

Of course just having a hybrid key is not good if it’s not supported anywhere. For fans of [Tangled](https://tangled.org/) there’s good news, they do support `ssh-mldsa44-ed25519`! GitHub and the others are lagging behind, but fortunately `yubikey-agent` will also create a P-384 key for you that they can handle. This is not a post-quantum key type, but it's an upgrade over the previously recommended `ED25519` and still considered secure.

Just to be clear, these SSH keys are created for the specific Yubikey you’re using and if you lose it it’s gone, so make sure you have a backup key set up too. Oh, and `yubikey-agent` does not have the option to make presence checks optional, you have to tap the key every single time you use it. I’ve also documented a similar approach below that gives you a (second) P-384 key in `yubikey-agent` with support for configuring whether to require touching the key.

## `yubikey-agent` to the rescue

Ok, first of all you need `ykman` and `yubikey-agent` `0.2.0` installed, as well as OpenSSH 10.6, for example using Homebrew:

```bash
brew install ykman yubikey-agent openssh
brew services start yubikey-agent
```

Then run this magical command to create the keys:

```bash
yubikey-agent -setup
```

That will output a bunch of text, it’s worth scanning through it to see what it has done, but in short it generated 3 keys for you, one of which is `mldsa44-ed25519`. You can also use the `ecdsa-sha2-nistp384` key on Github and other forges! Next, we need the public key part on disk.

```bash
SSH_AUTH_SOCK=/opt/homebrew/var/run/yubikey-agent.sock ssh-add -L | grep '^ssh-mldsa44-ed25519 ' > ~/.ssh/yk_hybrid.pub

# Optionally run this if you want the p384 key too.
# SSH_AUTH_SOCK=/opt/homebrew/var/run/yubikey-agent.sock ssh-add -L | grep '^ecdsa-sha2-nistp384 ' > ~/.ssh/yk_p384.pub
```

Next it’s time to configure your git server hosts to use the specific agent and keys. You could also set `SSH_AUTH_SOCK` globally, but if you’re using it alongside other agents that might conflict, and it doesn’t hurt to be specific.

```bash
Host tangled.org
    IdentityAgent /opt/homebrew/var/run/yubikey-agent.sock
    IdentityFile ~/.ssh/yk_hybrid.pub
    IdentitiesOnly yes
```

Optionally add any self-hosted knots you frequent here, you can put more hosts after [tangled.org](http://tangled.org), separated by a space. Finally, take the public key and upload it to Tangled, under Settings.

```bash
pbcopy < ~/.ssh/yk_hybrid.pub
```

Ok, now try `git ls-remote` in a repo with a Tangled `origin` and your Yubikey should flash. The manager will also give you a notification if you’re being slow. Tap it and the command runs. Nice!

## But I don’t wanna tap all the time

Big same. The ergonomics of tapping are not great, I can never tell when it has actually registered the touch so I end up tapping repeatedly or weirdly stroking the key. It’s not a great look.

Unfortunately `yubikey-agent` doesn’t come with the option to set `--touch-policy`. You could probably fork the repo and make some tweaks to get that to work, but I’m just going to accept that bit of friction in my life for a while and then we’ll see.

However, you don’t have to do that to get P384. If you too wish to experience the high octane lifestyle of `--touch-policy NEVER`, follow along for some more steps. If you’d rather stick to tapping, you’re already done!

We’re going to generate a P-384 key and a certificate that we pass to `yubikey-agent`. This is basically what `-setup` did earlier, except `ykman` doesn’t have built in functionality to do hybrid keys, so we can just do this with the P-384. `yubikey-agent` supports us manually creating one of these in slot `9A`. To avoid accidentally overwriting anything important you can check that you don’t have anything in slot 9A.

```bash
ykman piv info
```

Make sure it doesn’t list `Slot 9A (AUTHENTICATION)` and then continue with the steps. This creates a `--touch-policy NEVER` P-384 key and generates a certificate for it.

```bash
ykman piv keys generate --algorithm ECCP384 --pin-policy ONCE --touch-policy NEVER 9a /tmp/yk_9a.pem
ykman piv certificates generate --subject "CN=SSH" 9a /tmp/yk_9a.pem
```

Put that into your `~/.ssh` folder as the public key part.

```bash
ssh-keygen -i -m PKCS8 -f /tmp/yk_9a.pem > ~/.ssh/yk_p384_notouch.pub
```

Restart the agent.

```bash
brew services restart yubikey-agent
```

And print the keys in the agent.

```bash
SSH_AUTH_SOCK=/opt/homebrew/var/run/yubikey-agent.sock ssh-add -L
```

That should list a second `ecdsa-sha2-nistp384` now ending with `PIV Slot 9a`. Now you just have to follow the usual steps. Grab the public key, upload to GitHub or whatever, add the configuration to `~/.ssh/config`. Try it out with `ssh -T git@github.com`. It will ask you for your PIN the first time and after a restart, but no more tapping.

## Waiting for the world to catch up

As it is today, if you want to cover your bases you have to take on a little bit of friction. Password managers and hardware keys have limited support for post-P-256 keys. But there’s a strong sense of urgency in the industry so I doubt this will carry on for long. And this blog post lays out a reasonably safe and reasonably ergonomic approach to using a Yubikey for SSH keys. I’m pretty happy with it anyway. Maybe I’ll get used to the constant tapping. We’ll see.
