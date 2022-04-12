storage cfrace_utils:rule の値を変更することでレースの設定を変更できます<br>
## Settings
レース自体のシステム設定です。

* Lobby<br>
値が設定されている場合、レース終了後に全プレイヤーをこの座標へtpします。<br>
コースマネージャーからも設定できます。<br>
実行例 : `/data modify storage cfrace_utils:rule Settings.Lobby set value [8,64,8]`
<br>

* Laps<br>
ゴールに必要な周回数です。設定されていない場合1周になります。<br>
実行例 : `/data modify storage cfrace_utils:rule Settings.Laps set value 3b`
<br>

* DisablePersonalBest<br>
個人記録機能を停止します。不特定多数の人が参加する場合、負荷が大きくなるので設定することを推奨します。<br>
実行例 : `/data modify storage cfrace_utils:rule Settings.DisablePersonalBest set value 1b`
<br>

## Generic
レース中の全プレイヤーに適用されるルールです。
* Gamemode<br>
レース開始時に参加プレイヤーを設定したゲームモードに変更します。<br>
実行例 : `/data modify storage cfrace_utils:rule Generic.Gamemode set value "survival"`

| value | gamemode |
|:-----------:|:------------:|
| "survival" | サバイバルモード |
| "adventure" | アドベンチャーモード |
<br>

* Effects<br>
プレイヤーに常時エフェクトをかけます。<br>
実行例 : `/data modify storage cfrace_utils:rule Generic.Effects.Glowing set value 1b`

| path | effect |
|:-:|:-:|
| Glowing | 発光 |
| JumpBoost | 跳躍力上昇5 |
| Resistance | 耐性5(無敵) |
| Saturation | 満腹度回復 |
<br>

* Actionbar<br>
actionbarに表示する情報を変更します。<br>
実行例 : `/data modify storage cfrace_utils:rule Generic.Actionbar.Boat set value 1b`

| path | effect |
|:-:|:-:|
| Boat | ボートに乗っている/いない |
| Elytra | エリトラで飛行している/していない |
<br>

* Items<br>
アイテム関連の処理を行います。<br>
実行例 : `/data modify storage cfrace_utils:rule Generic.Items.Boat set value 1b`

| path | effect |
|:-:|:-:|
| Boat | ボートを配布 |
| BoatAutoDestroy | プレイヤーの乗っていないボートを自動破壊 |
| Elytra | エリトラを配布 |
| ElytraSBoost | 着地時にエリトラスタートブーストを配布 |
| BlockAndMine | ツルハシとブロックを配布 |