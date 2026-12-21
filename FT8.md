**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# FT8 / FT4

受信の音から FT8 または FT4 を解読し、画面の下の帯に出します。CQ への応答など、交信もできます（送信の設定が入のとき）。

> 画面は IC-705 のエミュレーターで撮ったものです（受信の中身は試験の信号）。

![FT8 の帯](images/ft8_band.png)

## 帯（画面の下）

- 上の行：モード、時刻（区切りの始まり）、解読した数、周波数。
- 各行：音の周波数（Hz）、強さ（dB）、文。CQ は青で出ます。
- SD カードに `IC-705\FT8\CTY.BIN` があれば、CQ の行の右に国名を出します（`tools/ft8cty` で作る）。

## パネル（一覧と操作）

帯を長く押すと、全画面のパネルを開きます。

![FT8 のパネル](images/ft8_panel.png)

- 一覧の行を触ると、その局を選びます（CQ への応答など）。
- 下のボタン：［CLOSE］パネルを閉じる、［FT8］モード（FT8／FT4）、［CQ］CQ を出す、［STOP TX］送信を止める、［SET］設定。
- 設定（コールサイン、グリッド、世界時との差、送信の音の周波数、送り直しの回数、送信の回数の上限、ログ、プリセット、始めのモード）は［SET］で変えられ、SD カードの `FT8.SET` に保存されます。

## 送信について

- 送信は、本体のボイス送信のメモリーを使って FT8/FT4 の音を出します。周波数とモードは本体の操作と同じ道で合わせ、送信の範囲には触れません。
- 送信の前に、チャンネルの使用中などを確かめ、時間切れで止まります。

## IC-7300 では

- モードの一覧（左上のモードを触る）の右上に［FT8］ボタンが出ます。押すと、本体のプリセット「2: FT8」を読み込んで始めます。もう一度押すと止めて、前のプリセットに戻します。

---

## English

# FT8 / FT4

Decodes FT8 or FT4 from the received audio and shows it in a band at the bottom of the screen. It can also make QSOs, such as answering a CQ (when its transmit setting is on).

> The screens were taken in the IC-705 emulator (the received signals are test signals).

![The FT8 band](images/ft8_band.png)

## The band (bottom of the screen)

- Top line: the mode, the time (the start of the slot), the number decoded, the frequency.
- Each row: the audio frequency (Hz), the strength (dB), the message. CQs are blue.
- With `IC-705\FT8\CTY.BIN` on the SD card, the country is shown at the right of CQ rows (made by `tools/ft8cty`).

## The panel (list and controls)

A long press on the band opens the full-screen panel.

![The FT8 panel](images/ft8_panel.png)

- Touch a row to choose that station (to answer a CQ, for example).
- Buttons: [CLOSE] closes the panel, [FT8] the mode (FT8/FT4), [CQ] calls CQ, [STOP TX] stops transmitting, [SET] the settings.
- The settings (call sign, grid, offset from UTC, transmit audio frequency, retries, limit of transmissions, log, preset, starting mode) are changed with [SET] and saved in `FT8.SET` on the SD card.

## Transmitting

- The FT8/FT4 audio is sent through the radio's voice-TX memory. Frequency and mode are set the way the radio's own controls set them; the transmit range is never touched.
- Before transmitting the app checks whether the channel is busy, and every transmission stops by a time limit.

## On the IC-7300

- An [FT8] button appears at the top right of the mode list (touch the mode at the top left). It loads the radio's preset "2: FT8" and starts; pressed again, it stops and puts the earlier preset back.
