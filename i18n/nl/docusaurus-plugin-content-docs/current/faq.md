---
title: Vaak gestelde vragen
sidebar_label: FAQ
slug: /faq
---

# Vaak gestelde vragen

## Houd ik Bluefin verkeerd vast? {#am-i-holding-bluefin-wrong}

![Houd Bluefin niet verkeerd](/img/user-attachments/6d03851b-5d42-4235-9e1c-3dde7c455946.webp)

Je kan altijd doen wat je wilt, maar Bluefin is ontworpen met een specifieke workflow in gedachten:

- **Containeriseer je ontwikkelomgevingen** in plaats van ze te mengen met het OS. Definieer ze per project in `devcontainer.json`-bestanden beheerd door Git.
- **Blijf bij Flatpaks en Homebrew.** De ideale aanpak is om de kern-OS-image ongewijzigd te laten.
- **Volg XDG-standaarden** voor het overschrijven van bestanden. `/etc`, `/var`, `/usr/local` en `/opt` zijn beschrijfbaar. De meeste per-gebruiker-overschrijven zitten in `~/.config` en `~/.local`.
- **Isoleer “jank” in containers.** Pakketten rechtstreeks op de host wringen is een anti-patroon.
- **Denk niet te veel na over herstarten.** Zet je PC uit of herstart als je hem niet meer gebruikt, zodat geplande OS-updates automatisch worden toegepast.
- **Hardware doet ertoe.** Bluefin werkt het beste op Linux-vriendelijke hardware.

:::tip

Ik heb Become Legend.

-- [Dominus Ghaul](https://www.youtube.com/watch?v=Og-2axO4Bi0)

:::

## Voor wie is dit?

Bluefin gelooft er sterk in dat gebruikers worden voorgesteld aan Linux via een modern bureau. De markt wees eerdere generaties Linux-desktopconventies af, terwijl moderne modellen zoals ChromeOS en Android slaagden. **95% van de gebruikers komt goed weg met hun browser en Flatpaks.** Bluefin is ontworpen als een onderhoudsvrij algemeen besturingssysteem voor die 95%, terwijl het ontwikkelaars cloud-native tooling kant-en-klare biedt.

## Wat met codecs?

Alles wat je nodig hebt is meegeleverd vanaf het begin via Universal Blue.

## Wat is Homebrew?

Zie [Homebrew is Great on Linux](https://www.ypsidanger.com/homebrew-is-great-on-linux/). Homebrew beheert CLI-utiliteiten zonder de base-image aan te raken of `sudo` te vereisen.

## Waarom zijn er meerdere Bluefin-images?

Bluefin streeft naar hetzelfde over alle images — het verschil is updatecadans en gespecialiseerde tooling:

- **Bluefin**: Huidige Fedora-base met gated kernel voor algemeen desktopgebruik.
- **Bluefin Server**: FSDK-gebaseerd, DDI-eerste minimale server-OS.
- **Bluefin DX**: Ontwikkelingwerkplek met containers en devcontainers.

## Wat is al die Ubuntu-invloed?

Drie van de mede-oprichters van Bluefin hebben op Ubuntu bij Canonical gewerkt. Bluefin brengt de klassieke Ubuntu-desktopgeest terug ("Linux for Human Beings") gebouwd op moderne cloud-native container-infrastructuur.

## Moet ik jou vertrouwen?

Alles wordt openlijk gebouwd, getekend met Cosign / GPG, en gepubliceerd via GitHub Actions. Zie [Jorge Castro's bio](https://www.ypsidanger.com/about/) voor de achtergrond.
