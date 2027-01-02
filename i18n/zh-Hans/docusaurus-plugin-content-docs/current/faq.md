---
title: 常见问题解答
sidebar_label: FAQ
slug: /faq
---

# 常见问题解答

## 我是不是把 Bluefin 拿错了？ {#am-i-holding-bluefin-wrong}

![不要拿错 Bluefin](/img/user-attachments/6d03851b-5d42-4235-9e1c-3dde7c455946.webp)

你总是可以做你想做的事，但 Bluefin 设计了一套特定的工作流程：

- **把你的开发环境容器化**，而不是与操作系统混用。在由 Git 管理的 `devcontainer.json` 文件中按项目定义它们。
- **使用 Flatpak 和 Homebrew。** 理想情况是保持核心 OS 镜像不变。
- **遵循 XDG 标准**来覆盖文件。`/etc`、`/var`、`/usr/local` 和 `/opt` 可写。大多数每用户覆盖位于 `~/.config` 和 `~/.local`。
- **把老式“糙”操作隔离到容器中。** 直接在主机上打包是一种反模式。
- **不要过度思考重启。** 当你用完它时关机或重启，以便分阶段的 OS 更新自动应用。
- **硬件很重要。** Bluefin 在对 Linux 友好的硬件上运行最佳。

:::tip

我已“化身为神”。

—— [Dominus Ghaul](https://www.youtube.com/watch?v=Og-2axO4Bi0)

:::

## 那它适合谁？

Bluefin 强烈认为用户应该通过现代桌面来接触 Linux。市场拒绝了上一代 Linux 桌面惯例，而 ChromeOS 和 Android 等现代模型取得了成功。**95% 的用户使用浏览器和 Flatpak 就足够了。** Bluefin 被设计为面向这 95% 用户的零维护通用操作系统，同时为开发者开箱即提供云原生工具。

## 编解码器呢？

你需要的一切通过 Universal Blue 开箱即提供。

## Homebrew 是怎么回事？

参见[Homebrew 在 Linux 上很棒](https://www.ypsidanger.com/homebrew-is-great-on-linux/)。Homebrew 管理 CLI 工具，不触及基础镜像，也不需要 `sudo`。

## 为什么有多个 Bluefin 镜像？

Bluefin 力求在各镜像间保持一致——区别在于更新节奏和专门化工具：

- **Bluefin**：当前 Fedora 基础，带把关内核，用于通用桌面。
- **Bluefin Server**：基于 FSDK，DDI 优先的极简服务器 OS。
- **Bluefin DX**：带容器和 devcontainers 的开发工作站。

## 为什么有这么多 Ubuntu 的影响？

Bluefin 的三位联合创建者在 Canonical 工作于 Ubuntu。Bluefin 恢复了经典的 Ubuntu 桌面精神（“为人类/Linux”），构建在现代云原生容器基础设施之上。

## 我应该信任你吗？

一切都在公开构建，使用 Cosign / GPG 签名，并通过 GitHub Actions 发布。参见[Jorge Castro 的简介](https://www.ypsidanger.com/about/)以了解背景。
