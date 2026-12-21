**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# METEOR（流星群）

流星群の極大を時刻の順に、画面の下の帯に出します。流星エコーの数え（ECHO）もできます。送信はしません。

> 画面は IC-705 のエミュレーターで撮ったものです。

![METEOR の帯](images/meteor_band.png)

## 帯

- 開くと、いちばん近い未来の極大を選びます。［▲］で過去、［▼］で未来へ。
- 各行：極大の現地の日時、群の記号（* は昼間群）、強さ（分からなければ ?）、その場所での放射点の高度、昼（D）・薄明（T）・夜（N）。
- 左は空の図（極大の時刻の放射点と太陽）。触ると今の空に替わります。

## DETAIL

![METEOR の詳細](images/meteor_detail.png)

- ［DETAIL］で、24 時間の放射点の高度のグラフと、いちばん高い時刻を出します。

## ECHO（流星エコーの数え）

- 左の図を 3 回目に触ると ECHO になります。周波数の一覧から選ぶと、本体の周波数・バンド・モードを合わせ、エコーの数を数えて `IC-705\METEOR\ECHO.CSV` に書きます。

## 使うデータ（SD カード）

- `IC-705\METEOR\SHOWERS.BIN`（`tools/meteor` で作る。IAU MDC と NASA MEO Report 13 のデータ）。
- 位置は GPS、なければ設定の緯度・経度（IC-7300 は設定だけ）。

---

## English

# METEOR (meteor showers)

Shows the maxima of meteor showers in time order in a band at the bottom of the screen. It can also count meteor echoes (ECHO). It never transmits.

> The screens were taken in the IC-705 emulator.

![The METEOR band](images/meteor_band.png)

## The band

- It opens on the nearest maximum to come. [▲] goes to the past, [▼] to the future.
- Each row: the local date and time of the maximum, the shower's code (* daytime shower), the strength (? when unknown), the radiant's altitude at the maximum where you are, day (D) / twilight (T) / night (N).
- On the left a sky chart (the radiant and the sun at the maximum). Touch it for the sky now.

## DETAIL

![METEOR detail](images/meteor_detail.png)

- [DETAIL] shows a 24-hour graph of the radiant's altitude and the time it is highest.

## ECHO (counting meteor echoes)

- The third touch on the chart on the left opens ECHO. Choosing a frequency from the list sets the radio's frequency, band and mode, counts the echoes and writes them to `IC-705\METEOR\ECHO.CSV`.

## Data on the SD card

- `IC-705\METEOR\SHOWERS.BIN` (made by `tools/meteor`, from IAU MDC and NASA MEO Report 13 data).
- The position is the GPS's, else the latitude and longitude in the settings (only the settings on the IC-7300).
