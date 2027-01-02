---
title: Frequently Asked Questions
sidebar_label: FAQ
slug: /faq
---

# Frequently Asked Questions

## Am I holding Bluefin wrong?

![Don't hold Bluefin wrong](/img/user-attachments/6d03851b-5d42-4235-9e1c-3dde7c455946.webp)

You can always do what you want, but Bluefin is designed with a specific workflow in mind:

- **Containerize your developer environments** rather than commingling them with the OS. Define them per project in `devcontainer.json` files managed by Git.
- **Stick to Flatpaks and Homebrew.** The ideal is to leave the core OS image unchanged.
- **Follow XDG standards** for overriding files. `/etc`, `/var`, `/usr/local`, and `/opt` are writable. Most per-user overrides live in `~/.config` and `~/.local`.
- **Isolate old-school jank in containers.** Mangling packages directly on the host is an anti-pattern.
- **Don’t overthink rebooting.** Shut down or reboot your PC when you're done using it so staged OS updates apply automatically.
- **Hardware matters.** Bluefin works best on Linux-friendly hardware.

:::tip

I have Become Legend.

-- [Dominus Ghaul](https://www.youtube.com/watch?v=Og-2axO4Bi0)

:::

## So who is this for?

Bluefin strongly believes that users should be introduced to Linux via a modern desktop. The market rejected previous-generation Linux desktop conventions, while modern models like ChromeOS and Android succeeded. **95% of users will be fine using their browser and Flatpaks.** Bluefin is designed as a zero-maintenance general purpose OS for that 95%, while giving developers cloud-native tooling out of the box.

## What about codecs?

Everything you need is included out of the box via Universal Blue.

## What's the deal with Homebrew?

See [Homebrew is Great on Linux](https://www.ypsidanger.com/homebrew-is-great-on-linux/). Homebrew manages CLI utilities without touching the base image or requiring `sudo`.

## Why are there multiple Bluefin images?

Bluefin strives to be the same across all images — the difference is update cadence and specialized tooling:

- **Bluefin**: Current Fedora base with gated kernel for general desktop use.
- **Bluefin Server**: FSDK-based, DDI-first minimal server OS.
- **Bluefin DX**: Developer workstation with containers and devcontainers.

## What's with all the Ubuntu influence?

Three of the co-creators of Bluefin worked on Ubuntu at Canonical. Bluefin brings back the classic Ubuntu desktop spirit ("Linux for Human Beings") built on top of modern cloud-native container infrastructure.

## Should I trust you?

Everything is built in public, signed with Cosign / GPG, and published via GitHub Actions. See [Jorge Castro's bio](https://www.ypsidanger.com/about/) for background.
