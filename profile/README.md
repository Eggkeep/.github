<p align="center">
  <img src="https://github.com/LinuxHello/.github/raw/main/profile/linuxhello-logo.svg" alt="Linux Hello logo" width="200">
</p>

# Linux Hello

**Sign in to Linux with a PIN, a finger or your face, and to websites without a password.**

<p align="center">
  <a href="https://linuxhello.github.io/demo.html"><img src="https://linuxhello.github.io/assets/demo/passkey-make.webp" alt="A website in Chrome, and in front of it Linux Hello's window: a website wants to make a new passkey for you. Touch the fingerprint sensor, or type your PIN." width="640"></a>
</p>

**[See a day with it](https://linuxhello.github.io/demo.html)** · [Homepage](https://linuxhello.github.io/) · [Questions and answers](https://linuxhello.github.io/questions.html) · [Try it](https://github.com/LinuxHello/linux-hello/blob/main/docs/packages.md)

> [!WARNING]
> **Still being built.** It works on a real laptop, but there are no releases and nobody independent has audited it. Do not let it protect anything important yet. The homepage says [where it stands](https://linuxhello.github.io/#status).

## What it does

- **One touch to get in.** The login screen, the lock screen, `sudo` and KDE's administrator window take a PIN or a finger. The login and lock screens take your face as well.
- **Websites without passwords.** Passkeys work in Firefox and Chrome with nothing added to the browser, which sees Linux Hello as a security key.
- **The PIN comes first.** After each start you type it once. Only then do a finger or your face count.
- **Keys stay in the chip.** Passkeys live in the computer's security chip, the TPM. A rule can keep some of them in a KeePassXC file instead, to take along.
- **Your password still works,** also when Linux Hello stops or is removed.

It is made for KDE Plasma on Ubuntu and Kubuntu first.

## Where to find what

| | |
| :-- | :-- |
| [linux-hello](https://github.com/LinuxHello/linux-hello) | The code, and the issues of the whole project |
| [Architecture](https://linuxhello.github.io/linux-hello-architecture/) ([source](https://github.com/LinuxHello/linux-hello-architecture)) | How the parts fit together, and every decision with its reasons |
| [Code documentation](https://linuxhello.github.io/linux-hello/) | Every module, made from the code |
| [linux-hello-branding](https://github.com/LinuxHello/linux-hello-branding) | The logo, the colours and the brand guide |

## Open about its faults

- [The security review](https://linuxhello.github.io/security-review.html) lists every finding, and which are fixed. An AI model made it, so it is no audit.
- [The design review](https://linuxhello.github.io/design-review.html) says what was confusing on the screens.
- Found a hole yourself? [Report it privately](https://github.com/LinuxHello/linux-hello/security), never in a public issue.

## Join in

[CONTRIBUTING.md](https://github.com/LinuxHello/linux-hello/blob/main/CONTRIBUTING.md) says what to know first. Coding agents write much of the code in [fixed roles](https://github.com/LinuxHello/linux-hello-architecture/blob/main/adr/0004-agent-roles.md), and a person decides. The same [rules](https://github.com/LinuxHello/linux-hello/blob/main/AGENTS.md) and checks apply whoever wrote a line.

Linux Hello is free software under the [LGPL-3.0-or-later](https://github.com/LinuxHello/linux-hello/blob/main/COPYING.LESSER).
