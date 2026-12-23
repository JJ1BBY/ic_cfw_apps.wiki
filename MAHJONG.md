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

## 対局（全画面）

![MAHJONG の全画面（対局の始まり）](images/mahjong_full.png)

- 上の帯：場（東 1 など）、本場、供託、ドラ、残りの牌の数。その下に 3 人の CPU の点数、真ん中に自分の点数。
- 下に自分の手牌。引いた牌（DRAW）は右の端に黄色の枠で出ます。

![鳴くかを聞く箱](images/mahjong_call.png)

- ほかの人が捨てた牌で鳴ける（ポン、チー、カン、ロン）ときは、箱で聞きます。MULTI か指で選びます。
- ボタンの右の端に、鳴く牌が小さい絵で出ます（チーは手の中の 2 枚）。上の画面は、白をポンするかを聞いているところです。

## DV の卓（4 局で対局）

![DV の卓：開くところから上がりまで](images/mahjong_dv_demo.gif)

- 卓を開き、3 局が入って、上がるまでの約 2 分 20 秒です。卓を開いた局の画面です。
- エミュレーター 4 台を DV でつないで撮りました。4 局とも人の席ですが、打っているのは台本です。早く上がる配牌を選んであります。コールサインは仮のものです。
- 席の名前に出るコールサインは、次の版からの表示です。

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

## A game (whole screen)

![MAHJONG on the whole screen (the start of a game)](images/mahjong_full.png)

- The top bar: the round (EAST 1 and so on), honba, riichi sticks, dora, the tiles left. Below it the 3 CPU players' points, and yours in the middle.
- Your hand at the bottom. The tile drawn (DRAW) is at the right end, in a yellow frame.

![The call box](images/mahjong_call.png)

- When a tile another player discards can be called (pon, chi, kan, ron), a box asks. Choose with MULTI or by touch.
- A button shows the tile it calls as a small picture at its right end (for chi, the two from your hand). Above, the box asks whether to pon the white dragon.

## A DV table (4 stations)

![A DV table, from opening it to the win](images/mahjong_dv_demo.gif)

- About 2 minutes 20 seconds: a table is opened, 3 stations join, and the hand is played to a win. The screen is that of the station that opened the table.
- Taken with 4 emulators linked over DV. All 4 seats are players' seats, played by a script; a deal that is won early was chosen. The call signs are made up.
- The call signs beside the seats come with the next version.

## A game (half screen)

![MAHJONG on half the screen](images/mahjong_half.png)

- A game can use the whole screen or half of it. On the whole screen, touch the top bar or press M.SCOPE for half the screen; on half the screen, touch [FULL] at the right of the bar (or the top bar) for the whole screen.
- On half the screen the radio's frequency, meter and so on stay visible above; the keys and dials stay the radio's (tiles are discarded by touch).
- On the whole screen, turn MULTI to choose a tile and press it or touch the tile to discard. Calls and ron are asked in a box.
- To close it from half the screen, choose MAHJONG again in the launcher (the game is saved).

## Data on the SD card

- `IC-705\MJTILES.BIN`: the tile pictures (made by `tools/mahjong`; without it, text tiles).
- The game in progress is saved in `MJSAVE.BIN`, the top 10 in `MJHISC.BIN`.
