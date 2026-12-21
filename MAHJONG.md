**[日本語](#user-content-日本語) | [English](#user-content-english)**

## 日本語

# MAHJONG（4 人麻雀）

自分と CPU 3 人で打つリーチ麻雀です。DV（IC-705）または FM の卓で、ほかの無線機と 4 人で打つこともできます。

> 画面は IC-705 のエミュレーターで撮ったものです。

![MAHJONG のメニュー](images/mahjong_menu.png)

## メニュー

- MULTI を回して選び、押して決めます。
- CONTINUE（途中の対局の続き）、NEW GAME、RULES、HIGH SCORES、DV TABLE（IC-7300 では FM TABLE）。
- EXIT で閉じます（対局は保存されます）。

## 対局（半分の画面）

![MAHJONG の半分の画面](images/mahjong_half.png)

- 対局は、全画面と半分の画面を替えられます。全画面のときは、上の帯を触るか M.SCOPE キーで半分の画面にします。半分の画面のときは、帯の右の［FULL］（または上の帯）を触ると全画面に戻ります。
- 半分の画面では、本体の周波数・メーターなどが上に見えたまま打てます。この間、キーとダイヤルは本体のものです（牌は触って打ちます）。
- 全画面では、MULTI を回して牌を選び、押すか牌を触って打ちます。鳴き・ロンは箱で聞きます。
- 半分の画面のまま閉じるときは、ランチャーで MAHJONG をもう一度選びます（対局は保存されます）。

## 使うデータ（SD カード）

- `IC-705\MJTILES.BIN`：牌の絵（`tools/mahjong` で作る。なければ文字の牌）。
- 途中の対局は `MJSAVE.BIN`、上位 10 位は `MJHISC.BIN` に保存します。

---

## English

# MAHJONG (4-player mahjong)

Riichi mahjong, you against 3 CPU players. You can also play 4 players with other radios on a DV (IC-705) or FM table.

> The screens were taken in the IC-705 emulator.

![The MAHJONG menu](images/mahjong_menu.png)

## The menu

- Turn MULTI to choose, press it to decide.
- CONTINUE (the saved game), NEW GAME, RULES, HIGH SCORES, DV TABLE (FM TABLE on the IC-7300).
- EXIT closes it (the game is saved).

## A game (half screen)

![MAHJONG on half the screen](images/mahjong_half.png)

- A game can use the whole screen or half of it. On the whole screen, touch the top bar or press M.SCOPE for half the screen; on half the screen, touch [FULL] at the right of the bar (or the top bar) for the whole screen.
- On half the screen the radio's frequency, meter and so on stay visible above; the keys and dials stay the radio's (tiles are discarded by touch).
- On the whole screen, turn MULTI to choose a tile and press it or touch the tile to discard. Calls and ron are asked in a box.
- To close it from half the screen, choose MAHJONG again in the launcher (the game is saved).

## Data on the SD card

- `IC-705\MJTILES.BIN`: the tile pictures (made by `tools/mahjong`; without it, text tiles).
- The game in progress is saved in `MJSAVE.BIN`, the top 10 in `MJHISC.BIN`.
