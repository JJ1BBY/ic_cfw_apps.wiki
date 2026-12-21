**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# ic_cfw_apps のアプリの使い方

[ic_cfw_apps](https://github.com/JJ1BBY/ic_cfw_apps) のアプリの画面と操作方法です。組み立て方、実機への入れ方、純正への戻し方は、リポジトリの README を見てください。

> **画面について**：このページの画面は、すべて **IC-705 のエミュレーター**で撮ったものです（本体の時計は 9:00 に止まっています）。実機の IC-705 でも同じ見え方になる見込みですが、受信の中身（局、文など）は試験のために作った信号です。IC-7300 では画面の配置が少し違うところがあります（README の「IC-7300 での違い」）。

## アプリ

| アプリ | ページ | 送信 |
| --- | --- | --- |
| FT8 / FT4 | [[FT8]] | する（FT8/FT4 の音） |
| ACARS RX List | [[ACARS]] | しない |
| 位置表示（GEOLOC） | [[GEOLOC]] | しない |
| APRS RX / MSG / PLUS / IGATE | [[APRS]] | する（APRS RX・MSG・PLUS）／しない（IGATE） |
| METEOR（流星群） | [[METEOR]] | しない |
| MSK144 RX | [[MSK144]] | しない |
| MAHJONG（4 人麻雀） | [[MAHJONG]] | する（卓のやり取り、DV か FM） |

送信をするアプリは、電波法と、無線局の変更の手続きに従って使ってください（README の「注意：法令と手続き」）。

## 共通の操作：ランチャー（アプリを選ぶ）

![ランチャー 1 ページ目](images/launcher_1.png) ![ランチャー 2 ページ目](images/launcher_2.png)

- **開く**：QUICK キーを長く押す（約 1.5 秒）。IC-705 では、FUNCTION の画面の 2 ページ目の右下の［MODULE］ボタンでも開きます。
- **選ぶ**：アプリの行を触ると、そのアプリを SD カードから読み込んで始めます。ほかのアプリが動いていれば、先に止めてから入れ替えます。
- **止める・閉じる**：動いているアプリの行をもう一度選ぶと、多くのアプリは閉じます（FT8 は止まります、MAHJONG は対局を保存して閉じます）。
- 一覧は 4 行ずつのページです。右の［▲］［▼］でページを替え、［↩］で一覧を閉じます。
- 動いているアプリの行には「IN RAM」が出ます。
- SD カードの `MODS\ACTIVE.TXT` にアプリのファイル名（例：`FT8.ICM`）を書いておくと、電源を入れたときにそのアプリを読み込みます（始めはしません）。

## 共通の決まり

- 画面の下の帯に出るアプリ（FT8、ACARS、APRS、METEOR、MSK144）は、本体の画面の下が空いているときだけ帯を出します。本体のメニューなどが出ている間は隠れます。
- アプリが全画面で入力を使っている間（MAHJONG、GEOLOC、各アプリの設定の画面など）、キーとダイヤルはアプリに渡り、本体の周波数は変わりません。
- 各アプリの設定は、SD カードの `<アプリ>.SET` に保存されます（アプリの設定の画面で変えたとき）。

---

## English

# How to use the ic_cfw_apps apps

Screens and how to use the apps of [ic_cfw_apps](https://github.com/JJ1BBY/ic_cfw_apps). For building, putting the firmware on the radio and going back to the stock firmware, see the repository's README.

> **About the screens**: every screen on these pages was taken in the **IC-705 emulator** (the radio's clock stays at 9:00 there). A real IC-705 should look the same, but what is received (stations, texts) is test signals. On the IC-7300 some layouts differ a little (README, "On the IC-7300").

## Apps

| App | Page | Transmits |
| --- | --- | --- |
| FT8 / FT4 | [[FT8]] | yes (FT8/FT4 audio) |
| ACARS RX List | [[ACARS]] | no |
| Position display (GEOLOC) | [[GEOLOC]] | no |
| APRS RX / MSG / PLUS / IGATE | [[APRS]] | yes (APRS RX, MSG, PLUS) / no (IGATE) |
| METEOR (meteor showers) | [[METEOR]] | no |
| MSK144 RX | [[MSK144]] | no |
| MAHJONG (4-player mahjong) | [[MAHJONG]] | yes (table messages, DV or FM) |

Use the apps that transmit within your country's radio law and your station licence (README, "Note: law and procedures").

## Common: the launcher (choosing an app)

![The launcher, page 1](images/launcher_1.png) ![The launcher, page 2](images/launcher_2.png)

- **Open**: hold QUICK (about 1.5 s). On the IC-705 the [MODULE] button at the bottom right of FUNCTION page 2 opens it too.
- **Choose**: touch an app's row. The app is read from the SD card and started; an app that was running is stopped first.
- **Stop / close**: choosing the running app's row again closes most apps (FT8 stops; MAHJONG saves the game and closes).
- The list shows 4 rows a page: [▲] [▼] on the right change the page, [↩] closes the list.
- The running app's row shows "IN RAM".
- An app's file name in `MODS\ACTIVE.TXT` on the SD card (e.g. `FT8.ICM`) is read when the radio is switched on (not started).

## Common rules

- The apps with a band at the bottom (FT8, ACARS, APRS, METEOR, MSK144) show it only while that part of the radio's screen is empty; while a menu of the radio is shown, the band hides.
- While an app uses the whole screen and the input (MAHJONG, GEOLOC, an app's settings page), the keys and dials go to the app; the radio's frequency does not change.
- An app's settings are saved in `<APP>.SET` on the SD card (when changed on the app's settings page).
