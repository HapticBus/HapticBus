# HapticBus

**只震該震。**

[English](README.md) | 繁體中文 | [简体中文](README.zh-CN.md)

HapticBus 是一個社群專案：讓**任何手把**都能享有聲音驅動的觸覺回饋，而且**背景音樂和人聲不會跟著震**。

> ⚠️ **目前狀態：早期開發中**，還沒有能用的版本。想追進度可以 Star 或 Watch，想一起做的話非常歡迎。
>
> ⬇️ **下載**：HapticBus 還沒發布。發布後，只會在這個 GitHub 組織的 [Releases](https://github.com/HapticBus/HapticBus/releases) 提供下載，其他網站的下載檔都不是我們的。

---

## 問題在哪

現有的「聲音轉震動」功能（有些手把內建，也有第三方工具）聽的是遊戲**混好的整段音訊**。它分不出爆炸聲和配樂，所以 BGM 一下、角色一開口，手把就跟著震。AI 過濾能改善一點，但永遠濾不乾淨。

原生觸覺則只存在於少數專門為某款手把寫過的遊戲，而且在 PC 上的支援常常很差。

## 解決的思路

遊戲在最後輸出之前，音訊並不是混成一團的。在遊戲的音效引擎裡（Wwise、FMOD、Unreal、Unity……），**音效、音樂、人聲本來就分在不同的 bus**。

HapticBus 直接接進遊戲的音效引擎，**只把你要的 bus** 送給手把：

```
遊戲音效引擎
 ├─ 音樂 bus ──────────┐
 ├─ 人聲 bus ──────────┼──► 喇叭／耳機（完全不變）
 └─ 音效 bus ──────────┘
        │
        └──► HapticBus ──► 聲音轉觸覺 ──► 手把
```

你聽到的跟原本一模一樣，手上只感受到該感受的。

## 整體組成

| 部分 | 做什麼 | 誰維護 |
|---|---|---|
| **主程式** | 安裝與更新 MOD、辨識手把並請你確認、教學和警告 | 上游＋貢獻者 |
| **引擎轉接器** | 接進一整類遊戲（XAudio2、FMOD、Wwise、CRI、Unity……），取出 MOD 列出的聲音 | 貢獻者提供原始碼，由上游編譯 |
| **音訊基底** | 所有手把共用：什麼聲音對應什麼震動特徵 | 上游＋貢獻者 |
| **實現引擎** | 每種手把一個：細調手感、換成手把的格式、守住最大強度 | 上游＋貢獻者 |
| **遊戲 MOD** | 每款遊戲幾個小小的**資料檔**：哪些聲音送進手把。一份 MOD 適用所有手把 | **所有人** —— 見 [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) |
| **Mod Studio**（規劃中） | 遊戲執行時即時列出所有 bus 和事件，可以試聽、試震，一鍵匯出 MOD | 上游＋貢獻者 |

每支手把都走同一個架構。飛智八爪魚 6 的實現引擎是空的：震動由飛智的引擎產生，HapticBus 把音效交過去。

MOD 都是**純資料**：沒有程式碼、沒有 DLL。審核起來安全，遊戲改版時也容易更新。

詳細架構：[docs/architecture.md](docs/architecture.md)

## 支援的手把（規劃中）

| 等級 | 手把 | 效果 |
|---|---|---|
| 音圈／HD 觸覺 | 飛智八爪魚 6 系列、Sony DualSense / DualSense Edge | 用音效訊號驅動完整細節的觸覺 |
| HD 震動（線性馬達） | 任天堂 Switch Pro 手把、Switch 2 Pro 手把 | 震動的頻率和強度跟著音效走 |
| 轉子馬達 | 任何 XInput 手把（Xbox 及相容手把） | 由音效驅動的震動 —— BGM 和對話不會再讓手把亂震 |

希望支援你的手把？請開一個[手把支援請求](../../issues/new/choose)。

社群做的手把支援會先標示「**實驗性**」，至少兩個人用真的手把實測過才拿掉。詳見[規則](CONTRIBUTING.md#社群做的手把支援)。

## 遊戲的音效引擎

| 狀態 | 音效引擎 |
|---|---|
| 在一款遊戲用過 | XAudio2 2.9 |
| 做好了，目前只在遊戲外測過 | XAudio2 2.7 · FMOD Core · FMOD Ex · Wwise · CRI ADX2 · Unity 內建音訊 · Serious Engine · SCREAM/NCA |
| 規劃中 | Unreal Engine 自己的音訊 |

這些都還沒發布，而且大多只支援特定版本，詳見[完整表格](docs/mod-format.md#which-adapter-which-list)。不需要另外安裝 BepInEx 之類的 MOD 載入器。

## MOD 等級

目前只有 Lv1，Lv2 和 Lv3 還在規劃。

| 等級 | 內容 |
|---|---|
| **Lv1** | 排除音樂和人聲，其他交給通用的聲音轉觸覺 |
| **Lv2** | 把特定 bus／事件分配給特定致動器（例如槍聲 → 右扳機） |
| **Lv3** | 針對特定事件手工調校的觸覺效果 |

有了 Mod Studio 之後，做 Lv1 會很快，大多數遊戲都能很快有人適配。

## 反作弊

遊戲的反作弊在運作時，HapticBus **不會注入**。帶有核心層反作弊的線上遊戲不在支援範圍內。詳見 [docs/anticheat-policy.md](docs/anticheat-policy.md)。

## 參與貢獻

- 幫你玩的遊戲做 MOD → [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods)
- 開發主程式、引擎轉接器或手把支援 → [CONTRIBUTING.md](CONTRIBUTING.md)
- 開發計畫 → [ROADMAP.md](ROADMAP.md)

## 聲明

HapticBus 是獨立的非官方專案，與飛智（Flydigi）、Sony Interactive Entertainment、Nintendo、Microsoft、Audiokinetic、Firelight Technologies、Epic Games、Unity Technologies 以及任何遊戲發行商均無關聯，也未獲其背書或贊助。所有商標皆屬各自的擁有者，這裡僅用於說明相容性。

MOD 一律不包含遊戲的音訊或其他遊戲素材。

## 授權

主程式與引擎轉接器：[GPL-3.0](LICENSE)。[hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) 裡的 MOD：CC0-1.0。
