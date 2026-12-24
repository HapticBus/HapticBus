# Contributing

English | 中文在下方

## Where to start

| You want to… | Go to |
|---|---|
| Make a mod for a game | [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) — no programming needed once Mod Studio exists |
| Ask for a game | Open a game request in hapticbus-mods |
| Add a controller | Open a controller support request here; include the device's VID/PID and what haptics it has. To build the support yourself, see [the rules](#controller-support-from-the-community) |
| Work on the host app, the haptics engine, a controller engine, an adapter or the mod tools | See [the parts](docs/architecture.md). Pick an issue labelled `help wanted`, or open one to discuss first |

## Ground rules

- **No game assets** in any repo: no audio, textures, in-game text (dialogue, descriptions and so on) or binaries from games. File names, hashes, lengths and categories of sounds are metadata and may be published.
- **No vendor binaries or source** in any repo: protocol docs describe behaviour in our own words.
- **Respect the [anti-cheat policy](docs/anticheat-policy.md).** PRs that weaken it will be closed.
- Reverse engineering is for **interoperability** with hardware you own. Don't publish keys, signatures, or firmware.
- Be kind. Most contributors are players doing this in their free time.

## Pull requests

- The source code has not been published yet. Until then, open an issue to discuss your idea.
- One topic per PR. Explain what and why.
- **Engine adapters: source code only.** They run inside games, so we compile them ourselves. PRs with compiled files are not accepted.
- **Tuning the feel** is welcome. Say which controller, connection and game you tested with. A tuning PR cannot change a controller's maximum strength.
- Code: follow the existing style; add tests where it's practical.
- By contributing code you agree it is licensed under GPL-3.0.

## Controller support from the community

You can add support for a controller that we do not have. What counts is how many people have tested it on a real controller:

| Tested by | Result |
|---|---|
| Nobody yet | Not merged |
| One person, which can be you | Can be merged, marked **experimental** |
| Two or more people | The mark is removed |

Please state in the PR:

- the controller model,
- how it was connected (USB, Bluetooth, 2.4 GHz dongle),
- the games it was tested with.

If you have tested support that somebody else made, tell us the same three things in an issue, so that the mark can be removed.

---

## 參與貢獻（中文）

| 你想要… | 請到 |
|---|---|
| 幫遊戲做 MOD | [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods)（Mod Studio 推出後不需要會寫程式） |
| 許願某款遊戲 | 到 hapticbus-mods 開 game request |
| 新增手把支援 | 在這裡開 controller support request，附上 VID/PID 和它有哪些觸覺硬體。想自己做的話，請看[規則](#社群做的手把支援) |
| 開發主程式、音訊基底、手把的實現引擎、轉接器或製作 MOD 的工具 | 各部分的分工見[架構說明](docs/architecture.md)。挑一個標有 `help wanted` 的 issue，或先開 issue 討論 |

基本規則：

- 任何 repo 都**不放遊戲素材**：音訊、貼圖、遊戲內的文字內容（台詞、說明文字等）、執行檔。音效的檔名、雜湊、長度、分類屬於中繼資料，可以公開。
- 任何 repo 都**不放廠商的執行檔或原始碼**；協議文件用自己的話描述行為。
- **遵守[反作弊政策](docs/anticheat-policy.md)**，削弱它的 PR 會被關閉。
- 逆向工程只為了讓**自己擁有的硬體**能互通。不要公開金鑰、簽章或韌體。
- 友善待人。大部分貢獻者都是利用空閒時間幫忙的玩家。

送 PR 時：

- 原始碼還沒公開。在那之前，請先開 issue 討論你的想法。
- 一個 PR 只做一件事，說明改了什麼、為什麼。
- 程式碼請照現有的風格寫，可行的話加上測試。
- **轉接器只收原始碼。** 它在遊戲裡執行，所以由我們自己編譯，不收編譯好的檔案。
- **歡迎調整手感**，請註明測試用的手把、連線方式和遊戲。調手感的 PR 不能改動手把的最大強度。

貢獻程式碼即表示你同意以 GPL-3.0 授權。

### 社群做的手把支援

我們沒有的手把，歡迎你來做。能不能合併、要不要標示，看有幾個人用真的手把實測過：

| 實測過的人 | 結果 |
|---|---|
| 還沒有人 | 不合併 |
| 一個人（可以是你自己） | 可以合併，標示「**實驗性**」 |
| 兩個人以上 | 拿掉標示 |

請在 PR 寫明：

- 手把型號
- 連接方式（USB、藍牙、2.4 GHz 接收器）
- 測過的遊戲

如果你測過別人做的手把支援，請開 issue 告訴我們同樣這三項，我們才能拿掉標示。
