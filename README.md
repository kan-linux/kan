<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="assets/kanlinux-banner.png"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="assets/kanlinux-banner.png"
    />
    <img
      src="assets/kanlinux-banner.png"
      alt="Kan-Linux — a **Simplicity**, **Source‑Built**, **Agent‑First** Linux distro."
      width="1086"
    />
  </picture>
</p>

<!--<h1 align="center">Kan-Linux</h1>-->

<p align="center">
  <strong>English</strong> |
  <a href="/docs/README.zh-CN.md">中文</a>
</p>

<br>

## Description

**Kan-Linux**(or KanLinux) is a **Concise**, **Security** and **Agent‑First** Linux distribution\. The name **Kan(勘)** derives from *Instructions for Practical Living* by [Wang Yangming](https://en.wikipedia.org/wiki/Wang_Yangming), representing the philosophy of breaking through technical obscurations and returning to the system’s original simplicity\. The name **Kan(勘)** also stands for "*see through the delusions and return to simplicity*".

The main goal of Kan-Linux is to build a <b>concise, secure and Agent-First</b> Linux distro at the edge --- locally and in the cloud.

#### Design Principles
- Simplicity --- Eliminate overly complex wrapper layers and overengineering, following the core philosophy of [ggml/llama.cpp](https://github.com/ggml-org/llama.cpp). **Kan-Linux is not dependent on any existing Linux distribution.**
  - Keep the LiveISO compact while supporting a rich set of modern desktop features.
  - The full self-hosting bootstrapping pipeline covers only the OS base system. Heavy desktop applications(chromium,[office suite](https://www.libreoffice.org/download-other/)...) are built separately on top of a fully bootstrapped Kan-Linux instance and distributed as optional artifacts (similar to the pinned official Firefox tar.gz/tar.xz releases).
  - **No GNOME or KDE desktop stacks.** While GTK and Qt are capable toolkits, Kan-Linux builds a lean, minimal desktop environment from scratch. Applications are pluggable, with no mandatory global metadata, introspection subsystems, or complex hidden runtime contracts.

- Monorepo --- Drawing lessons from many existing Linux distributions and the highly complicated [Yocto Project](https://www.yoctoproject.org/), Kan-Linux adopts an AOSP-style single-repository architecture. All source code resides in one repository to simplify development, builds, and maintenance.

- Secure --- Our goal is not an unbreakable system, but to shrink the TCB and attack surface, while maximizing SBOM clarity and supply-chain security.
  - Optimized for single-user desktop workflows to reduce attack surface.
  - Source-built --- The base OS and its components are compiled from source, with a small explicit exception list: prebuilt artifacts such as Go, Rust, Firefox, Vulkan SDK, and user-installed software. This maximizes SBOM transparency and supply-chain auditability.
  - **SELinux is excluded intentionally to keep the TCB minimal.**
  - AI-native security audit pipeline --- Kan-Linux embeds LLM-powered source-level security auditing (GLM-5.3 and other high-capability models) as a mandatory pre-compilation gate, complementing human review. Security validation shifts from post-hoc binary scanning to source-code admission review.
  - 100% full self-hosting; 100% reproducible builds.
  - No telemetry, no phoning home, no ads. 

- Agent-First
  - **No traditional package manager (such as apt, dnf, pacman......) is included. Kan‑Agent is the native system component manager, and Flatpak is provided as supplementary app delivery (since v0.3.4).** [AI agents are a core component of Kan-Linux](https://github.com/kan-linux/kan-agent): they autonomously compile, deploy, install components, run system health checks, and resolve issues.
  - llama.cpp-First --- A native, integrated llama.cpp edge inference engine is provided for local AI deployment.
  - Maintain a balance between Agent-first automation and plain human-readable interfaces and workflows.


## How to contribute

#### Open-KanLinux vs KanLinux OS

The implementation of Kan-Linux OS is not fully open-sourced for now:
  - This repository hosts **Open‑KanLinux**, which is the open‑source subset of Kan‑Linux OS. This separation is conceptually similar to the relationship between OpenHarmony (open‑source foundation) and HarmonyOS (commercial product built upon OpenHarmony): the open‑source part exposes base components, while the complete commercial product includes additional closed‑source proprietary layers.

  - Similarly, it is clear that Xiaomi HyperOS will not be fully open-sourced, although its mobile variant is built upon Android.

  - We do not seek open-source sponsorship and are self-funded.

  - We will make Kan-Linux as secure as possible(verify with the built-in Wireshark or your white-box environment).
  That said, community contributions to other fully open components (such as Kan-Agent, desktop-shell) or upstream components (such as
          <a href="https://github.com/hyprwm/Hyprland" target="_blank" rel="noopener">Hyprland</a>,
          <a href="https://github.com/quickshell-mirror/quickshell" target="_blank" rel="noopener">Quickshell</a>,
          <a href="https://github.com/lgse/strata" target="_blank" rel="noopener">Strata</a>)
  of Kan-Linux are still welcome, pls refer to [our contributions to Linux community](https://kan-linux.org/about.html#oss).


#### Fully open-source projects in Project Kan-Linux

1. Kan-Agent(based on pi,  we maintain our standalone repo):  https://github.com/kan-linux/kan-agent
2. Kan-Desktop-Shell(based on Omarchy desktop shell, we maintain our standalone repo):     https://github.com/kan-linux/kan-desktop-shell
3. Hyprland(we maintain our own downstream fork):     https://github.com/kan-linux/Hyprland
4. strata:       https://github.com/kan-linux/strata
5. quickshell:   https://github.com/kan-linux/quickshell
6. screenshot(we maintain our own downstream fork): https://github.com/kan-linux/screenshot
7. ggml-hexagon(based on llama.cpp, we maintain our own downstream fork): https://github.com/kan-linux/ggml-hexagon
8. kernel: https://github.com/kan-linux/kernel
9. noctalia(candidate desktop shell, already verified on Kan-Linux v0.3.3):https://github.com/kan-linux/noctalia
10. fcitx(we maintain our own downstream fork): https://github.com/kan-linux/fcitx5
11. shirudo: https://github.com/kan-linux/shirudo
12. linger(Linger is An Open-Source Personal Agent That Runs Fully on Your PC, TypeScript  + Go ): https://github.com/kantv-linux/linger

All of these fully open-source projects can be built and tested since Kan-Linux v0.3.3(screenshot can be built and tested since Kan-Linux v0.3.4, which will be released on Nov 28, 2026) . **Feel free to join the corresponding projects according to your expertise.**  Details can be found at [how to contribute](https://kan-linux.org/contribute.html). 


## Quick Start

#### Screenshots and LiveISO

Please refer to https://github.com/kan-linux/kan/releases/latest

#### Living with Kan-Linux

[Quick start](https://github.com/kan-linux/kan/discussions/54)

#### Limitations
- Currently focus on x86-64 laptops, PCs and hardware
- [Kan-Agent](https://github.com/kan-linux/kan-agent) is under development
- Tested and verified on limited x86-64 laptops and PCs
- Built-in support for AMD and Intel GPUs. Nvidia GPU support requires assistance from the built-in Agent or a domain specialist
- The installer supports only single-OS installation to a specified partition or a standalone disk among multiple disks(this is a design choice, pls refer to ["why we do not offer dual‑boot or multi‑boot installation modes in Kan‑Linux"](https://github.com/kan-linux/kan/discussions/27)); LUKS encryption is not yet supported
- Potential undisclosed vulnerabilities in the Linux kernel and featured components
- UI/UX issues(such as workspace focus issue, other focus issue...)

## Acknowledgements
- Inspired by Omarchy(**"Convention over Configuration"**) and [Omarchy's desktop shell](https://github.com/omacom/omarchy)
- Inspired by [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Thanks to the entire Linux community(various tech orgs, such as Redhat(RHEL/Fedora/QEMU), SPI(Debian), Linux Foundation, Linaro, Canonical(Ubuntu), System76(Pop!_OS), UnionTech(Deepin/UOS)... and tech stacks)
- Thanks to the entire local AI community
- The Kan Linux project wants to recognize and thank the hard work of Linux community & local AI community put in. We are grateful to be part of the Linux community & local AI community and provide this modern Desktop Linux operating system

## Trademarks
This project may include trademarks or logos belonging to third parties. Use of any third-party trademarks is governed by their respective policies.

