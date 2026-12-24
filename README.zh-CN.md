# HapticBus

**只震该震。**

[English](README.md) | [繁體中文](README.zh-TW.md) | 简体中文

HapticBus 是一个社区项目：让**任何手柄**都能享有声音驱动的触觉反馈，而且**背景音乐和人声不会跟着震**。

> ⚠️ **目前状态：早期开发中**，还没有能用的版本。想追进度可以 Star 或 Watch，想一起做的话非常欢迎。
>
> ⬇️ **下载**：HapticBus 还没发布。发布后，只会在这个 GitHub 组织的 [Releases](https://github.com/HapticBus/HapticBus/releases) 提供下载，其他网站的下载文件都不是我们的。

---

## 问题在哪

现有的「声音转震动」功能（有些手柄内置，也有第三方工具）听的是游戏**混好的整段音频**。它分不出爆炸声和配乐，所以 BGM 一下、角色一开口，手柄就跟着震。AI 过滤能改善一点，但永远滤不干净。

原生触觉则只存在于少数专门为某款手柄写过的游戏，而且在 PC 上的支持常常很差。

## 解决的思路

游戏在最后输出之前，音频并不是混成一团的。在游戏的音效引擎里（Wwise、FMOD、Unreal、Unity……），**音效、音乐、人声本来就分在不同的 bus**。

HapticBus 直接接进游戏的音效引擎，**只把你要的 bus** 送给手柄：

```
游戏音效引擎
 ├─ 音乐 bus ──────────┐
 ├─ 人声 bus ──────────┼──► 音箱／耳机（完全不变）
 └─ 音效 bus ──────────┘
        │
        └──► HapticBus ──► 声音转触觉 ──► 手柄
```

你听到的跟原本一模一样，手上只感受到该感受的。

## 整体组成

| 部分 | 做什么 | 谁维护 |
|---|---|---|
| **主程序** | 安装与更新 MOD、识别手柄并请你确认、教程和警告 | 上游＋贡献者 |
| **引擎转接器** | 接进一整类游戏（XAudio2、FMOD、Wwise、CRI、Unity……），取出 MOD 列出的声音 | 贡献者提供源代码，由上游编译 |
| **音频基底** | 所有手柄共用：什么声音对应什么震动特征 | 上游＋贡献者 |
| **实现引擎** | 每种手柄一个：细调手感、换成手柄的格式、守住最大强度 | 上游＋贡献者 |
| **游戏 MOD** | 每款游戏几个小小的**数据文件**：哪些声音送进手柄。一份 MOD 适用所有手柄 | **所有人** —— 见 [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) |
| **Mod Studio**（规划中） | 游戏运行时即时列出所有 bus 和事件，可以试听、试震，一键导出 MOD | 上游＋贡献者 |

每个手柄都走同一个架构。飞智八爪鱼 6 的实现引擎是空的：震动由飞智的引擎产生，HapticBus 把音效交过去。

MOD 都是**纯数据**：没有代码、没有 DLL。审核起来安全，游戏改版时也容易更新。

详细架构：[docs/architecture.md](docs/architecture.md)

## 支持的手柄（规划中）

| 等级 | 手柄 | 效果 |
|---|---|---|
| 音圈／HD 触觉 | 飞智八爪鱼 6 系列、Sony DualSense / DualSense Edge | 用音效信号驱动完整细节的触觉 |
| HD 震动（线性马达） | 任天堂 Switch Pro 手柄、Switch 2 Pro 手柄 | 震动的频率和强度跟着音效走 |
| 转子马达 | 任何 XInput 手柄（Xbox 及兼容手柄） | 由音效驱动的震动 —— BGM 和对话不会再让手柄乱震 |

希望支持你的手柄？请开一个[手柄支持请求](../../issues/new/choose)。

社区做的手柄支持会先标示「**实验性**」，至少两个人用真的手柄实测过才去掉。详见[规则](CONTRIBUTING.md#社群做的手把支援)。

## 游戏的音效引擎

| 状态 | 音效引擎 |
|---|---|
| 在一款游戏用过 | XAudio2 2.9 |
| 做好了，目前只在游戏外测过 | XAudio2 2.7 · FMOD Core · FMOD Ex · Wwise · CRI ADX2 · Unity 内置音频 · Serious Engine · SCREAM/NCA |
| 规划中 | Unreal Engine 自己的音频 |

这些都还没发布，而且大多只支持特定版本，详见[完整表格](docs/mod-format.md#which-adapter-which-list)。不需要另外安装 BepInEx 之类的 MOD 加载器。

## MOD 等级

目前只有 Lv1，Lv2 和 Lv3 还在规划。

| 等级 | 内容 |
|---|---|
| **Lv1** | 排除音乐和人声，其他交给通用的声音转触觉 |
| **Lv2** | 把特定 bus／事件分配给特定致动器（例如枪声 → 右扳机） |
| **Lv3** | 针对特定事件手工调校的触觉效果 |

有了 Mod Studio 之后，做 Lv1 会很快，大多数游戏都能很快有人适配。

## 反作弊

游戏的反作弊在运作时，HapticBus **不会注入**。带有内核级反作弊的在线游戏不在支持范围内。详见 [docs/anticheat-policy.md](docs/anticheat-policy.md)。

## 参与贡献

- 帮你玩的游戏做 MOD → [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods)
- 开发主程序、引擎转接器或手柄支持 → [CONTRIBUTING.md](CONTRIBUTING.md)
- 开发计划 → [ROADMAP.md](ROADMAP.md)

## 声明

HapticBus 是独立的非官方项目，与飞智（Flydigi）、Sony Interactive Entertainment、Nintendo、Microsoft、Audiokinetic、Firelight Technologies、Epic Games、Unity Technologies 以及任何游戏发行商均无关联，也未获其背书或赞助。所有商标皆属各自的拥有者，这里仅用于说明兼容性。

MOD 一律不包含游戏的音频或其他游戏素材。

## 授权

主程序与引擎转接器：[GPL-3.0](LICENSE)。[hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) 里的 MOD：CC0-1.0。
