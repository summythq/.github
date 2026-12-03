![Summyt banner](banner.png)

<p align="center">we build private, native software that looks and feels good to use.</p>

<br>

<p align="center">
  <a href="https://github.com/summythq/anathema">
    <img src="https://raw.githubusercontent.com/summythq/anathema/main/.github/assets/banner.jpg" alt="Anathema" width="100%">
  </a>
</p>

<p align="center">
  <b>apple's intel macOS 27 kernel, booted on a regular PC by our own UEFI loader.</b><br>
  written in Rust. no OpenCore, no ARM emulation. still early: runs furthest in QEMU.
</p>

```text
UEFI firmware
  └─ anathema-xboot        our loader: memory map, device tree, boot-args, patches
      └─ xnu-13432.41.4    RELEASE_X86_64, build 26B131
          └─ kext collection   AHCI · NVMe · USB · APFS
              └─ launchd → dyld → recovery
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
