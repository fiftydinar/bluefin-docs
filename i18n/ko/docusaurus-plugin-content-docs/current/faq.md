---
title: 자주 묻는 질문
sidebar_label: FAQ
slug: /faq
---

# 자주 묻는 질문

## Bluefin을 잘못 쓰고 있는 걸까요? {#am-i-holding-bluefin-wrong}

![Don't hold Bluefin wrong](/img/user-attachments/6d03851b-5d42-4235-9e1c-3dde7c455946.webp)

원하는 대로 써도 괜찮지만, Bluefin은 특정한 작업 방식을 염두에 두고 설계되었습니다:

- **개발 환경은 컨테이너로 분리하세요.** OS와 섞어 쓰지 말고, Git으로 관리하는 `devcontainer.json` 파일로 프로젝트마다 정의하세요.
- **Flatpak과 Homebrew를 사용하세요.** 핵심 OS 이미지는 변경하지 않고 두는 것이 이상적입니다.
- **파일을 재정의할 때는 XDG 표준을 따르세요.** `/etc`, `/var`, `/usr/local`, `/opt`는 쓰기가 가능합니다. 사용자별 재정의는 대부분 `~/.config`와 `~/.local`에 있습니다.
- **오래된 방식의 지저분한 도구는 컨테이너에 격리하세요.** 호스트에서 패키지를 직접 뜯어고치는 것은 안티패턴입니다.
- **재부팅을 너무 고민하지 마세요.** 사용이 끝나면 PC를 끄거나 재부팅하세요. 스테이징된 OS 업데이트가 자동으로 적용됩니다.
- **하드웨어가 중요합니다.** Bluefin은 Linux 친화적인 하드웨어에서 가장 잘 동작합니다.

:::tip

I have Become Legend.

-- [Dominus Ghaul](https://www.youtube.com/watch?v=Og-2axO4Bi0)

:::

## 그럼 누구를 위한 OS인가요? {#so-who-is-this-for}

Bluefin은 사용자가 현대적인 데스크톱을 통해 Linux를 처음 접해야 한다고 굳게 믿습니다. 시장은 이전 세대의 Linux 데스크톱 관습을 받아들이지 않았고, ChromeOS나 Android 같은 현대적인 모델이 성공했습니다. **사용자의 95%는 브라우저와 Flatpak만으로 충분합니다.** Bluefin은 그 95%를 위해 관리가 필요 없는 OS로 설계되었으며, 개발자에게는 클라우드 네이티브 도구를 기본으로 제공합니다.

## 코덱은 어떻게 하나요? {#what-about-codecs}

필요한 것은 모두 Universal Blue를 통해 기본으로 포함되어 있습니다.

## Homebrew는 왜 쓰나요? {#whats-the-deal-with-homebrew}

[Homebrew is Great on Linux](https://www.ypsidanger.com/homebrew-is-great-on-linux/)를 확인하세요. Homebrew는 기본 이미지를 건드리거나 `sudo`를 쓰지 않고도 CLI 유틸리티를 관리합니다.

## Bluefin 이미지는 왜 여러 개인가요? {#why-are-there-multiple-bluefin-images}

Bluefin은 모든 이미지에서 동일하게 유지되도록 노력합니다. 차이는 업데이트 주기와 특화된 도구뿐입니다:

- **Bluefin**: 일반 데스크톱 사용을 위한, 게이트 커널을 쓰는 현재 Fedora 기반 이미지.
- **Bluefin Server**: FSDK 기반, DDI 우선의 최소 서버 OS.
- **Bluefin DX**: 컨테이너와 devcontainer를 갖춘 개발자 작업 공간.

## Ubuntu의 영향이 많이 보이는 이유는? {#whats-with-all-the-ubuntu-influence}

Bluefin의 공동 창립자 3명은 Canonical에서 Ubuntu 작업을 했습니다. Bluefin은 클래식 Ubuntu 데스크톱의 정신("Linux for Human Beings")을 현대적인 클라우드 네이티브 컨테이너 인프라 위에 되살립니다.

## 믿어도 되나요? {#should-i-trust-you}

모든 것은 공개적으로 빌드되고, Cosign / GPG로 서명되며, GitHub Actions를 통해 게시됩니다. 배경은 [Jorge Castro의 소개](https://www.ypsidanger.com/about/)를 확인하세요.
