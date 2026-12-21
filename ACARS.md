**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# ACARS RX List

AM で受けた音から、航空機の ACARS（VHF、2400 bps）の電文を取り出して一覧にします。受信だけで、送信はしません。IC-705 だけです。

> 画面は IC-705 のエミュレーターで撮ったものです（受信の中身は試験の信号）。

![ACARS の一覧](images/acars_list.png)

## 画面

- 左：レーダースコープ（自局を中心に、位置の分かった機体）。左上の数（400km）は距離の目盛りです。
- 右：受けた機体の一覧（機体記号、便名、時刻、距離）。
- 下：［DETAIL］、周波数、時計、［▲］［▼］。

## 操作

- 始めたとき、ACARS の周波数（既定 131.450 MHz）にいなければ「TUNE 131.450 MHz AM?」と聞きます。YES のときだけ、周波数と AM を本体の操作と同じ道で合わせます。
- 下の段の周波数を触ると、次の周波数を聞きます。
- 一覧の行を選んで［DETAIL］を押すと、その機体の最後の電文の本文を出します。

![ACARS の詳細](images/acars_detail.png)

## 使うデータ（SD カード）

- `IC-705\ACARS\REG.BIN`：機体記号の国の旗（`tools/acars` で作る）。
- `IC-705\ACARS\ACDB.BIN`：機体のデータ（あれば詳細に出す）。
- 位置は GPS、なければ設定の緯度・経度を使います。

---

## English

# ACARS RX List

Takes aircraft ACARS messages (VHF, 2400 bps) out of the audio received in AM and lists them. Receive only, it never transmits. IC-705 only.

> The screens were taken in the IC-705 emulator (the received signals are test signals).

![The ACARS list](images/acars_list.png)

## The screen

- Left: a radar scope (you in the middle, aircraft whose position is known). The number at the top left (400km) is the range.
- Right: the aircraft received (registration, flight, time, distance).
- Bottom: [DETAIL], the frequency, the clock, [▲] [▼].

## Use

- When started away from the ACARS frequency (131.450 MHz by default) it asks "TUNE 131.450 MHz AM?"; only with YES are the frequency and AM set, the way the radio's own controls set them.
- Touching the frequency on the bottom line asks for the next frequency.
- Choose a row and press [DETAIL] for the text of that aircraft's last message.

![ACARS detail](images/acars_detail.png)

## Data on the SD card

- `IC-705\ACARS\REG.BIN`: the flag of the registration's country (made by `tools/acars`).
- `IC-705\ACARS\ACDB.BIN`: aircraft data (shown in the detail when present).
- The position is the GPS's, else the latitude and longitude in the settings.
