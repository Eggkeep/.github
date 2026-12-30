<p align="center">
  <img src="https://github.com/Eggkeep/.github/raw/main/profile/eggkeep-logo.svg" alt="Eggkeep logo" width="200">
</p>

# Eggkeep

**Sign in to Linux with a PIN, a finger or your face, and to websites without a password.**

<p align="center">
  <a href="https://eggkeep.github.io/demo.html"><img src="https://eggkeep.github.io/assets/demo/passkey-make.webp" alt="A website in Chrome, and in front of it Eggkeep's window: a website wants to make a new passkey for you. Touch the fingerprint sensor, or type your PIN." width="640"></a>
</p>

**[See a day with it](https://eggkeep.github.io/demo.html)** · [Homepage](https://eggkeep.github.io/) · [Questions and answers](https://eggkeep.github.io/questions.html) · [Try it](https://github.com/Eggkeep/eggkeep/blob/main/docs/packages.md)

> [!WARNING]
> **Still being built.** It works on a real laptop, but there are no releases and nobody independent has audited it. Do not let it protect anything important yet. The homepage says [where it stands](https://eggkeep.github.io/#status).

## What it does

- **One touch to get in.** The login screen, the lock screen, `sudo` and KDE's administrator window take a PIN or a finger. The login and lock screens take your face as well.
- **Websites without passwords.** Passkeys work in Firefox and Chrome with nothing added to the browser, which sees Eggkeep as a security key.
- **The PIN comes first.** After each start you type it once. Only then do a finger or your face count.
- **Keys stay in the chip.** Passkeys live in the computer's security chip, the TPM. A rule can keep some of them in a KeePassXC file instead, to take along.
- **Your password still works,** also when Eggkeep stops or is removed.

It is made for KDE Plasma on Ubuntu and Kubuntu first.

## Where to find what

| | |
| :-- | :-- |
| [eggkeep](https://github.com/Eggkeep/eggkeep) | The code, and the issues of the whole project |
| [Architecture](https://eggkeep.github.io/eggkeep-architecture/) ([source](https://github.com/Eggkeep/eggkeep-architecture)) | How the parts fit together, and every decision with its reasons |
| [Code documentation](https://eggkeep.github.io/eggkeep/) | Every module, made from the code |
| [eggkeep-branding](https://github.com/Eggkeep/eggkeep-branding) | The logo, the colours and the brand guide |

## Open about its faults

- [The security review](https://eggkeep.github.io/security-review.html) lists every finding, and which are fixed. An AI model made it, so it is no audit.
- [The design review](https://eggkeep.github.io/design-review.html) says what was confusing on the screens.
- Found a hole yourself? [Report it privately](https://github.com/Eggkeep/eggkeep/security), never in a public issue.

## Join in

[CONTRIBUTING.md](https://github.com/Eggkeep/eggkeep/blob/main/CONTRIBUTING.md) says what to know first. Coding agents write much of the code in [fixed roles](https://github.com/Eggkeep/eggkeep-architecture/blob/main/adr/0004-agent-roles.md), and a person decides. The same [rules](https://github.com/Eggkeep/eggkeep/blob/main/AGENTS.md) and checks apply whoever wrote a line.

Eggkeep is free software under the [LGPL-3.0-or-later](https://github.com/Eggkeep/eggkeep/blob/main/COPYING.LESSER).
