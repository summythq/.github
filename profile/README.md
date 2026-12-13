![Summyt banner](banner.png)

<p align="center">we build private, native software that looks and feels good to use.</p>

<br>

<p align="center">
  <a href="https://github.com/summythq/anathema">
    <img src="anathema-banner.png" alt="Anathema" width="100%">
  </a>
</p>

<p align="center">
  <b>macOS 27.3 on a regular PC, booted by our own UEFI loader.</b><br>
  written in Rust. no OpenCore. reaches the desktop in QEMU and on a real Dell OptiPlex; still early.
</p>

```text
UEFI firmware
  └─ anathema-xboot        our loader: memory map, device tree, boot-args, patches
      └─ xnu, macOS 27.3   Apple's x86_64 kernel
          └─ kext collection   AHCI · NVMe · USB · APFS · our own drivers
              └─ launchd → WindowServer → login window → desktop
```

<p align="center">
  <a href="https://github.com/summythq/anathema">source</a> ·
  <a href="https://discord.gg/ZSQxYC8RT7">discord</a> ·
  <a href="https://github.com/summythq/anathema-ideas">ideas</a>
</p>

<br>

<p align="center">
  also open: <a href="https://github.com/summythq/minijs">minijs</a>, a rules-based 2D engine in JS ·
  <a href="https://github.com/summythq/cleanly">cleanly</a>, a macOS CLI that sorts folders by type or custom rules
</p>

<p align="center">
  <sub><a href="https://summyt.net">summyt.net</a> · <a href="mailto:hi@summyt.net">hi@summyt.net</a> · <a href="mailto:legal@summyt.net">legal@summyt.net</a></sub>
</p>
