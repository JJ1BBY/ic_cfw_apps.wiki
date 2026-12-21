**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# APRS（RX / MSG / PLUS / IGATE）

FM で受けた音から APRS（1200 bps）のパケットを取り出し、画面の下の帯に受けた局の一覧を出します。IC-705 だけです。4 つのアプリは受信の部分が同じで、足した機能が違います。

| アプリ | 足した機能 | 送信 |
| --- | --- | --- |
| APRS RX | 一覧、DETAIL、地図、手で送るビーコン | する（ビーコン） |
| APRS MSG | メッセージ（地図の代わりに［MSG］） | する（メッセージ、ビーコン） |
| APRS PLUS | ひとりでに送るビーコン（［AUTO］） | する（ビーコン、メッセージ） |
| APRS IGATE | 本体の無線 LAN から APRS-IS へ（受信専用の I ゲート） | しない |

> 画面は IC-705 のエミュレーターで撮ったものです（受信の中身は試験の信号）。

![APRS の一覧](images/aprs_list.png)

## 一覧と DETAIL

- 各行：時刻、局、距離と方角、コメントの頭（新しい順）。自分あてのメッセージはオレンジで知らせます。
- 行を選んで［DETAIL］：位置、グリッド、速さ、コメントの全文、生のパケット。
- 受けたパケットは `IC-705\APRS\LOG.TXT` に書きます（フォルダーが要ります）。
- 始めたとき 144.660 MHz（設定 freq）にいなければ「TUNE 144.660 MHz FM?」と聞き、YES のときだけ合わせます。

## 地図（APRS RX）

![APRS の地図](images/aprs_map.png)

- ［MAP］で全画面の地図を開きます。［+］［−］で縮尺、［GPS］で自局を中心に、指でずらせます。
- 地図は SD カードの `IC-705\APRS\MAP.BIN`（`tools/aprsmap` で OpenStreetMap のデータから作る）。

## メッセージ（APRS MSG）

![APRS MSG](images/aprsmsg.png)

- ［MSG］のページで、受けたメッセージと送ったメッセージを見ます。［NEW］［REPLY］でキーボードから書いて送ります（67 文字まで）。
- 自分あての番号つきのメッセージには、ack を返します。

## 送信のページ（APRS RX・MSG・PLUS）

![APRS の送信のページ](images/aprsplus_tx.png)

- ［TX］のページで、送信を入にしてからビーコンを送ります。始めるたびに送信は切に戻ります。
- APRS PLUS は［AUTO］でひとりでにビーコンを送ります（間隔は設定 beacon、速さに合わせる SMART も）。
- 送信は、チャンネルが空くのを待ち、本体のボイス送信のメモリーの音を差し替えて送ります。周波数の範囲には触れません。

## APRS IGATE

![APRS IGATE](images/aprsigate_net.png)

- ［NET］のページで［NET: ON］にすると、設定のサーバーにログインし、まわりの局を一覧と地図に別の色で出します。
- サーバーがパスコードを認めたときだけ［IGATE: ON］にでき、電波で受けたパケットを APRS-IS へ送ります。電波の送信はしません。

---

## English

# APRS (RX / MSG / PLUS / IGATE)

Takes APRS (1200 bps) packets out of the audio received in FM and lists the stations heard in a band at the bottom of the screen. IC-705 only. The four apps share the receiving part and differ in what they add.

| App | Adds | Transmits |
| --- | --- | --- |
| APRS RX | list, DETAIL, map, beacons sent by hand | yes (beacons) |
| APRS MSG | messages ([MSG] in the place of the map) | yes (messages, beacons) |
| APRS PLUS | automatic beacons ([AUTO]) | yes (beacons, messages) |
| APRS IGATE | the radio's WLAN to APRS-IS (a receive-only I-gate) | no |

> The screens were taken in the IC-705 emulator (the received signals are test signals).

![The APRS list](images/aprs_list.png)

## List and DETAIL

- Each row: time, station, distance and direction, the start of the comment (newest first). A message to you is shown in orange.
- Choose a row and press [DETAIL]: position, grid, speed, the whole comment, the raw packet.
- Packets received are written to `IC-705\APRS\LOG.TXT` (the folder must exist).
- When started away from 144.660 MHz (setting freq) it asks "TUNE 144.660 MHz FM?"; only with YES is it set.

## The map (APRS RX)

![The APRS map](images/aprs_map.png)

- [MAP] opens the full-screen map: [+] [−] the scale, [GPS] centres on you, drag with a finger.
- The map is `IC-705\APRS\MAP.BIN` on the SD card (made from OpenStreetMap data by `tools/aprsmap`).

## Messages (APRS MSG)

![APRS MSG](images/aprsmsg.png)

- The [MSG] page shows messages received and sent. [NEW] and [REPLY] write one with the keyboard (up to 67 characters) and send it.
- Numbered messages to you are acknowledged.

## The transmit page (APRS RX, MSG, PLUS)

![The APRS transmit page](images/aprsplus_tx.png)

- On the [TX] page, switch transmitting on, then send a beacon. Transmitting is off again at every start.
- APRS PLUS sends beacons by itself with [AUTO] (interval: setting beacon; SMART follows the speed).
- It waits for a free channel and sends by replacing the audio of the radio's voice-TX memory. The frequency range is never touched.

## APRS IGATE

![APRS IGATE](images/aprsigate_net.png)

- [NET: ON] on the [NET] page logs in to the server of the settings and shows the stations around in the list and on the map in another colour.
- [IGATE: ON] is possible only when the server accepts the passcode; packets received over the air are then sent to APRS-IS. It never transmits over the air.
