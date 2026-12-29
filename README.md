# NFSHP2 PS2 Physics Mod

**A driving feel close to the PlayStation 2 version** in *Need for Speed: Hot Pursuit 2* (PC).

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `ps2physics.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (included) | PCs that need DXVK to run the game. Needs Vulkan 1.3 |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who already use ASI mods |

Already using another of my mods ([Weather](https://github.com/m002017jp/NFSHP2-Weather-Mod), [Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod), [Track Slots](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod), [PS2 AI](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod))? Take the package with the same name. If yours is Weather 0.9.4.0, Car Slots 1.0.0.0, or older, copy this package last, so that the newer mod host stays.

---

## English

The PC and the PlayStation 2 version of the game drive differently. This mod changes tires, steering, sliding, down force, and collisions so that the PC game comes close to the feel of the PS2 version.

- **Quick steering:** the car answers the wheel at once, and countersteering follows the slide.
- **Slides you can hold, in two handling modes.** They are the two modes of the PS2 version:
  - *Classic* (default): the rear slides out easily, and the car then helps you straighten it.
  - *Extreme*: more grip, but no help. Catch the slide yourself, or the car spins.
  - To switch, open `Mod\ps2physics\NFSHP2-ps2physics.ini` and set `Model=1` for Classic or `Model=2` for Extreme. It works while you play, about two seconds after you save the file. It is mainly about your own car; in *Extreme*, the other cars get slightly softer tires, too.
- **Steering while you brake:** the foot brake no longer locks your front wheels so easily. The handbrake still locks the rear ones.
- **More down force:** the car stays planted at high speed.
- **Calmer collisions:** touching a wall, a car, or a sign turns your car less.
- **Rivals, police, and traffic** are included. Each group has its own switches.
- Settings can be changed while you play.

The mod aims to come close to the PS2 version, not to copy it: engines, gears, brake power, and suspension are still those of the PC game, so some things will feel different.

What rivals and police decide is not changed. For that there is a separate mod, [PS2 AI](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod). Each works without the other. Nothing outside the `Mod` folder is changed.

### Requirements

- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY**. On any other version the mod stays off.
- Windows 10 / 11

You do not need the PS2 game.

> [!IMPORTANT]
> **Do not combine this mod with mods that change how the original cars drive**, for example mods that replace `car.ini`, `car_hp.ini`, `carracer.ini`, or `car_cop.ini` in the game's `Cars` folder, such as *HOT PURSUIT 2 Gameplay+*. Both change the same thing, and the effects add up.
> Those mods overwrite files of the game. Put the original files back first (from your backup, or by installing the game again).

### Install

1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** if there is a `d3d8.dll` from another wrapper (dgVoodoo, DXVK), rename it to `d3d8.dll.bak`. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Standard or DXVK package of one of my mods). Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game and drive. There is no new menu.

`readme.txt` in each zip has the full guide, including how to uninstall.

### Settings — `Mod\ps2physics\NFSHP2-ps2physics.ini`

Every setting is explained in English, Japanese, and Chinese. Save the file while the game is running, and the change takes effect within two seconds.

| Setting | Default | |
|---|---|---|
| `Enabled` | 1 | 0 = the mod is off |
| `Model` | 1 | 1 = Classic, 2 = Extreme |
| `Ps2Steering` | 1 | 0 = the PC game's steering |
| `Ps2GripFront`, `Ps2GripRear` | 1.11, 1.15 | tire grip. More front: turns in harder. More rear: harder to spin |
| `Ps2Downforce` | 1.0 | strength of the down force, 0 = the PC game's |
| `Ps2Collision` | 1 | 0 = your car reacts to hits as in the PC game |
| `Ps2Props` | 1 | the same for signs, barriers, and cones |
| `Ps2Others` | 1 | 0 = rivals, police, and traffic drive as in the PC game |

Rivals, police, and traffic have three more settings each, for tires, down force, and collisions. They are explained in the file.

### Good to know

- Computer-driven cars hardly ever slide, not even on grass. If you want them to, set `RivalTires`, `CopTires`, or `TrafficTires` to 2 or 0.
- Cars that you have replaced or added use estimated down force.
- Multiplayer: only your own car changes.

### Bug reports

The mod writes no log to your disk while you play. If the game crashes with an error window, a log is saved at that moment. For any other problem, set `Log=1` in `Mod\NFSHP2-host.ini`, play until it happens again, and set it back to 0 afterwards. Then open an [Issue](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod/issues), attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`), and say which car and which track. The log can contain folder names of your PC, so look through it before you post it.

---

## 日本語

PC 版と PlayStation 2 版では、車の動きが違います。この MOD はタイヤ、ステアリング、ドリフト、ダウンフォース、衝突を変えて、PC 版の走りを **PS2 版に近い感覚**にします。

- **すばやいステアリング：** ハンドルにすぐ反応し、カウンターは滑りに合わせて当たります。
- **コントロールできるドリフト、2 つのハンドリングモード。** PS2 版にある 2 つのモードです：
  - *Classic*（初期値）：リアが滑りやすく、滑ったあとは車が立て直しを助けます。
  - *Extreme*：グリップは高めですが、補助はありません。自分でカウンターを当てないとスピンします。
  - 切り替え：`Mod\ps2physics\NFSHP2-ps2physics.ini` を開き、`Model=1`（Classic）か `Model=2`（Extreme）にします。プレイ中でも、保存して約 2 秒で反映されます。主に自分の車の設定ですが、*Extreme* ではほかの車のタイヤも少し柔らかくなります。
- **ブレーキ中も曲がれる：** 強く踏んでも前輪がロックしにくくなります。ハンドブレーキは今までどおり後輪をロックします。
- **強めのダウンフォース：** 高速でも車が安定します。
- **おだやかな衝突：** 壁、車、看板に触れても向きが変わりにくくなります。
- **ライバル、警察、一般車**も対象です。種類ごとに切り替えられます。
- 設定はプレイ中に変更できます。

目指しているのは PS2 版に近い体験で、完全な再現ではありません。エンジン、ギア、ブレーキの強さ、サスペンションは PC 版のままなので、違いを感じる部分もあります。

ライバルと警察の判断は変えません。そちらは別の MOD、[PS2 AI](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod) です。どちらも単独で動きます。`Mod` フォルダーの外のファイルは変更しません。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**、Windows 10 / 11。PS2 版のゲームは必要ありません。

**パッケージ：** 標準版（Standard）はほとんどの方向け、DXVK 版は Vulkan 1.3 が必要、ASI 版は Ultimate ASI Loader 用です。**1 つだけ**選び、混ぜないでください。私のほかの MOD を使っている場合は、同じ名前のパッケージを選んでください。Weather 0.9.4.0 以前、Car Slots 1.0.0.0 以前の場合は、このパッケージを最後にコピーしてください。

> [!IMPORTANT]
> **元からある車の走りを変える MODとは、一緒に使わないでください。** ゲームの `Cars` フォルダーにある `car.ini`、`car_hp.ini`、`carracer.ini`、`car_cop.ini` を置き換える MODのことで、たとえば *HOT PURSUIT 2 Gameplay+* です。同じ部分を両方が変えるため、効果が重なります。
> こうした MOD はゲームのファイルを上書きします。先に元のファイルへ戻してください（バックアップから戻すか、ゲームを入れ直します）。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピーします。新しいメニューはありません。そのまま走ってください。詳細は zip 内の `readme.txt` にあります。

**設定：** `Mod\ps2physics\NFSHP2-ps2physics.ini` に日本語の説明があり、保存して 2 秒以内に反映されます。`Model` は 1 = Classic、2 = Extreme です。`Ps2Others=0` にすると、ほかの車は PC 版の走りに戻ります（[一覧](#settings--modps2physicsnfshp2-ps2physicsini)）。

**知っておいてほしいこと：**

- コンピューターの車は、草の上でもほとんど滑りません。滑るようにしたい場合は `RivalTires`、`CopTires`、`TrafficTires` を 2 か 0 にしてください。
- 差し替えた車や追加した車のダウンフォースは推定値です。
- マルチプレイで変わるのは自分の車だけです。

**不具合の報告：** プレイ中、ログはディスクに書き込みません。エラーのウィンドウが出て落ちたときは、その時点でログが保存されます。それ以外の場合は `Mod\NFSHP2-host.ini` を `Log=1` にし、もう一度起きるまで遊んでください（終わったら 0 に戻します）。`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を [Issue](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod/issues) に添付し、車とコースも書いてください。ログには PC のフォルダー名が含まれることがあるので、公開する前に中身を確認してください。

---

## 繁體中文

PC 版和 PlayStation 2 版的行車感受不同。這個 mod 調整輪胎、轉向、甩尾、下壓力與碰撞，讓 PC 版帶來**近似 PS2 版的駕駛體驗**。

- **反應快的轉向：** 方向盤一打車子就有反應，反打會跟著側滑。
- **控得住的甩尾，有兩種操控模式。** 就是 PS2 版裡的那兩種：
  - *Classic*（預設）：車尾容易甩開，甩開後車子會幫你拉正。
  - *Extreme*：抓地較高，但沒有輔助，要自己反打收車，不然會打轉。
  - 切換方法：打開 `Mod\ps2physics\NFSHP2-ps2physics.ini`，把 `Model` 改成 `1`（Classic）或 `2`（Extreme）。遊玩中也能改，存檔後約兩秒生效。主要影響你自己的車；選 *Extreme* 時，其他車的輪胎也會稍微變軟。
- **煞車時仍能轉向：** 重踩煞車時，前輪不容易鎖死；拉手煞仍會鎖住後輪。
- **較強的下壓力：** 高速時車子更穩。
- **較溫和的碰撞：** 擦到牆、車或路牌時，車頭較不容易被帶偏。
- **對手、警車、一般車**也包含在內，每一種都能分開開關。
- 遊玩中就能改設定。

目標是接近 PS2 版的體驗，不是完全重現。引擎、檔位、煞車力道和懸吊仍是 PC 版的，所以有些地方感覺會不一樣。

對手和警車的判斷不變，那部分是另一個 mod：[PS2 AI](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod)。兩個 mod 都能單獨使用。不修改 `Mod` 資料夾以外的檔案。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**、Windows 10 / 11。不需要 PS2 版遊戲。

**套件：** 標準版（Standard）適合大多數玩家，DXVK 版需要 Vulkan 1.3，ASI 版給 Ultimate ASI Loader 使用。**只選一種**，不要混用。已經在用我的其他 mod 的話，請選同名套件。如果是 Weather 0.9.4.0、Car Slots 1.0.0.0 或更舊的版本，請最後才複製本套件。

> [!IMPORTANT]
> **請不要和改變原版車輛手感的 mod一起使用**，也就是會替換遊戲 `Cars` 資料夾裡 `car.ini`、`car_hp.ini`、`carracer.ini` 或 `car_cop.ini` 的 mod，例如 *HOT PURSUIT 2 Gameplay+*。兩邊改的是同一件事，效果會疊加。
> 這類 mod 會覆蓋遊戲檔案，請先還原成原版檔案（用備份還原，或重新安裝遊戲）。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。沒有新的選單，直接上路就行。詳細說明見 zip 內的 `readme.txt`。

**設定：** `Mod\ps2physics\NFSHP2-ps2physics.ini` 裡有中文說明，存檔兩秒內生效。`Model` 1 = Classic、2 = Extreme。`Ps2Others=0` 會讓其他車回到 PC 版的行駛方式（[設定一覽](#settings--modps2physicsnfshp2-ps2physicsini)）。

**使用前先知道：**

- 電腦開的車幾乎不會打滑，在草地上也一樣。想讓它們會滑，把 `RivalTires`、`CopTires`、`TrafficTires` 設成 2 或 0。
- 你換過或加入的車，下壓力是估計值。
- 多人連線時只改變你自己的車。

**回報問題：** 遊玩時不會把 log 寫進硬碟。遊戲跳出錯誤視窗當掉時，當下會存一份 log。其他問題請把 `Mod\NFSHP2-host.ini` 的 `Log` 設成 1，玩到問題再次出現（之後請改回 0），再到 [Issue](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod/issues) 附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`），並寫明車款和賽道。log 可能含有你電腦的資料夾名稱，公開之前請先看過內容。

---

Fan-made mod by Mori. Freeware; the source code is not published. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Electronic Arts or Sony Interactive Entertainment. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc. *PlayStation* and *PS2* are trademarks of Sony Interactive Entertainment Inc.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
