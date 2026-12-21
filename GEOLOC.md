**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# 位置表示（GEOLOC）

今の位置から、市区町村、町丁、JCC、SOTA・POTA の区域などを引いて、全画面に出します。受信も送信もしません。IC-705 だけです。

> 画面は IC-705 のエミュレーターで撮ったものです。

![GEOLOC](images/geoloc.png)

## 操作

- ランチャーで GEOLOC を選ぶか、開くキー（既定 M.SCOPE）で開きます。EXIT か同じキーで閉じます。
- 右の［▲］［▼］でページを替えます。
- 位置は GPS、なければ設定の値を使います。

## 使うデータ（SD カード）

- `IC-705\GEO\` の表（市区町村、町丁、SOTA・POTA の区域）。`tools/geodata` で、公開のデータから作ります。

---

## English

# Position display (GEOLOC)

Looks up the city, town block, JCC, and SOTA / POTA areas for the current position and shows them on the whole screen. It neither receives nor transmits. IC-705 only.

> The screen was taken in the IC-705 emulator.

![GEOLOC](images/geoloc.png)

## Use

- Open it from the launcher (GEOLOC) or with its key (M.SCOPE by default); close it with EXIT or the same key.
- [▲] [▼] on the right change the page.
- The position is the GPS's, else the one in the settings.

## Data on the SD card

- The tables in `IC-705\GEO\` (cities, town blocks, SOTA / POTA areas), made from public data by `tools/geodata`.
