# Star Citizen 5.0 のテレメトリ (127.0.0.1:2942) 調べたこと

ゲームが自分の PC の中に出しているデータ (テレメトリ) の、つなぎ方・取れる情報・送れる操作のまとめです。

- 最後の更新: 2026-12-20
- 元にした物:
  - **公式の資料**: Star Citizen SDK 5.0.4 (Alpha 5.0.0 用)。[説明のページ](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/) / [GitHub のリリース](https://github.com/cig-oss/starcitizen-sdk/releases)
  - **実際につないだ結果**: 2026-12-18 の PTU 5.0.205.26720 (F7C-M Super Hornet で Levski → QT → ジャンプ → Nyx Gateway に着陸)
  - **LIVE 5.0.205.33738** (2026-12-20): つながること、操作の一覧、メニューの間のデータだけ確かめました。船に乗っての確かめはまだです。

印の意味:

| 印 | 意味 |
|---|---|
| 【公式】 | 公式の資料 (説明・proto) に書いてある事 |
| 【確定】 | 実際につないで見えた事 (断りが無ければ PTU) |
| 【推測】 | 見えた事から考えた意味。確かめていない |

---

## 1. 要点

- 【公式】ゲームが **127.0.0.1:2942** に gRPC のサービス `sc.game.telemetry.v1.GameTelemetryService` を開きます。初めは OFF です。
- 【公式】つなぐには**パスフレーズが必須**です。通信は暗号化されません。
- 【公式】データは初めの設定で 50 ミリ秒ごと (1 秒に約 20 回) に届きます。【確定】PTU では約 52 ミリ秒ごとでした。
- **取れる物**: 船の状態・燃料・シールド・武器、QT の残り時間と残り距離、今いる場所の名前、休戦ゾーンの中か、体の状態、所持金、CrimeStat、追跡中の契約、FPS・ping・シャード名など (3 章)
- **送れる物**: 着陸脚・VTOL・電源・ドア・ライト・NAV/SCM・mobiGlas・エモートなど 191 個の操作 (4 章)
- **できない事**: 座標は出ません。武器の発射・移動・スロットル・チャットは送れません。

---

## 2. つなぎ方

### 2.1 ゲームの設定

【公式】次のどちらか一方で ON になります (中身は同じ設定です)。

**ゲームの画面から**: Options → **Comms, FOIP, VR & Head Tracking** の一番下

| 項目 | 意味 |
|---|---|
| Game Telemetry | テレメトリを出す |
| Game Telemetry Actions | 外から操作を送れるようにする |
| Game Telemetry Debug Info | FPS・通信・シャードの情報も出す |
| Game Telemetry Passphrase | 押すとパスフレーズをコピー (Regenerate で作り直し) |
| Local Services Access | Local Only = この PC だけ / External = ほかの機器からも |

**user.cfg から**: `StarCitizen\LIVE\user.cfg`

| 設定 | 初めの値 | 意味 |
|---|---|---|
| `server.game.telemetry.enabled` | 0 | 1 でテレメトリを出す |
| `server.game.telemetry.trigger.actions.enabled` | 0 | 1 で操作を送れる |
| `server.game.telemetry.debug.displayinfo` | 0 | 1 で FPS・通信・シャードの情報も出す |
| `server.game.telemetry.passphrase` | 空 | 自分で決めるパスフレーズ (128 文字まで)。空ならゲームが作る |
| `server.game.telemetry.stream.interval.ms` | 50 | 送る間隔 (ミリ秒) |
| `grpc.client.server.port` | 2942 | ポート (1024〜65535) |
| `grpc.client.server.external` | 0 | 1 でほかの機器からもつなげる |

- 4.10 で使っていた環境変数 `GRPC_CLIENT_SERVER_ENABLED` は、5.0 の公式の資料に出てきません。
  - 【確定】PTU で試した時は、環境変数と user.cfg の両方を入れていました。user.cfg だけで開くかは試していません。
- 【公式】External にすると、同じネットワークの機器からパスフレーズとデータを読まれるおそれがあります。信頼できるネットワークでだけ使ってください。

### 2.2 パスフレーズ

- 【公式】すべての呼び出しに、gRPC の metadata `authorization: Bearer <パスフレーズ>` を付けます (`Bearer` は大文字・小文字も同じに)。
- 【公式】空のまま ON にすると、ゲームが作ってプロファイルに保存します。
  - 【確定】保存された場所は `USER\Client\0\Profiles\default\attributes.xml` の `GameTelemetryPassphrase` でした。
  - 【確定】LIVE の初めての起動では、Game.log の始まりから 34 秒後にポートが開き、39 秒後にパスフレーズができました。
- パスフレーズを知っているアプリは、データを読めて、操作も送れます。人に見せないでください。

| 断られた時の返事【公式】 | 訳 |
|---|---|
| `UNAUTHENTICATED` | パスフレーズが無い・違う。ゲームで作り直した時も、つながっていた物がこれで切れる |
| `RESOURCE_EXHAUSTED` | 違うパスフレーズを続けて送った。最大 1 秒、正しくても断られる |
| `UNAVAILABLE` | ゲームにまだパスフレーズが無い |

### 2.3 開いたかの確かめ方 (Game.log)

【確定】開いた時は、次の行が出ました。
```
<GRPC Server> Services configured: 1
    [sc.game.telemetry.v1.GameTelemetryService]: 127.0.0.1:2942 [Insecure]
<GameTelemetry> New telemetry passphrase made
```
- 【確定】つなぐと `<GameTelemetry> Client connected`、切ると `Client disconnected` が出ます。
- 【確定】開いていない時は `<GRPC Server> No services configured` でした。

### 2.4 呼び出し

| RPC【公式】 | 働き |
|---|---|
| `TelemetryStream` | データを流し続ける (要求は空) |
| `ListTriggerableActions` | 送れる操作の一覧 |
| `TriggerGameAction` | 操作を 1 つ送る |

- 【公式】proto は SDK の `crates/sc-telemetry-proto/proto/` にあります。ゲームのパッチごとに変わることがあります。
- 【公式】SDK には、見るためのアプリ (Telemetry Viewer) も入っています。
- 【確定】値が 0・空・false の欄は、届きません (protobuf の決まり)。欄が無い = 0 と読みます。

---

## 3. 取れる情報

- 欄の番号は入れ子の道筋です (例: 3.2.8.3.1 = vehicle → state → flight → instruments → speed)。
- 名前と意味は、断りが無ければ【公式】です。「PTU で見えた事」は【確定】です。

### 3.1 枠の頭とゲームの状態

| 欄 | 名前 | 意味 | PTU で見えた事 |
|---|---|---|---|
| 1.1 | header.sequence | 枠の通し番号 | 1 ずつ増えた |
| 1.2 | header.game_time_unix_ms | サーバーに合わせた時刻 (UTC、ミリ秒) | 一致。メニューの間は 12631 のような小さい数 (LIVE) |
| 9.1 | game.state | 1 = メニュー、2 = ロード中、3 = プレイ中 | メニューで 1 (LIVE)、2 → スポーンで 3 |
| 9.2 | game.menu_open | 一時停止のメニューが開いている | 未確認 |
| 9.3 | game.game_mode | ゲームの種類 (`SC_Default`、`EA_Duel` など) | `SC_Default`、メニューで `SC_Frontend` (LIVE) |
| 9.5 | game.debug | 下の表。Debug Info を ON にした時だけ | 試していない |

**game.debug (9.5)**: 約 1 秒ごとに更新

| 欄 | 中身 |
|---|---|
| 9.5.1〜5 | FPS、フレーム時間、メインスレッド・描画スレッド・GPU の時間 (ミリ秒) |
| 9.5.6 | ビデオメモリ (使用量・上限、MiB) |
| 9.5.7 | 通信 (ping、パケットロス %、受信・送信の量) |
| 9.5.8 | サーバーの FPS、フレーム時間の最小・最大、引っかかりの回数 |
| 9.5.9 | ゲームの中の宇宙の時計 |
| 9.5.10 / 11 | **シャードの ID / 表示名** |

### 3.2 自分 (actor = 6)

| 欄 | 名前 | 意味 | PTU で見えた事 |
|---|---|---|---|
| 6.1.1〜4 | health / oxygen / hunger / thirst | 体力・血中酸素・空腹・水分 (今 / 最大) | 100/100、1/1、100/100、100/100 |
| 6.1.5 | body_temperature | 体温 (℃) | 36.5 |
| 6.1.7 | heart_rate | 心拍 | 59〜61。走っても変わらなかった |
| 6.1.8 / 9 | gravity / pressure | 重力 (G) / 気圧 | 1.0 / 1 |
| 6.1.10 | intoxication_level | 酔い: 0 = 無し 〜 3 = 過剰摂取 | 未確認 |
| 6.2.1 | locomotion | 1 = 徒歩、2 = EVA、3 = 着席 | 1、3 |
| 6.2.2 | crew_role | 1 = 操縦、2 = 砲手、3 = その他の乗員 | 1 |
| 6.2.3 | seat_name | 座席の名前 | `ANVL_Hornet_F7CM_Seat_Pilot_…` |
| 6.2.4 | uec_balance | 所持金 | 届いた |
| 6.2.5 | operator_mode | 座席の操作モード (下) | 3、NAV にすると 8 |
| 6.2.6 | location | 場所 (3.3) | 届いた |
| 6.2.7 | tracked_contract | **追跡中の契約** (下) | 未確認 |
| 6.2.8 | crime_stat | **CrimeStat** (0 = 無し) | 未確認 |
| 6.2.9 | player_name | ハンドル名 | 届いた |
| 6.3.1 | external_temperature | 外気温 (℃) | 21 |
| 6.3.2 | ambient_radiation_rate | 放射線 | 未確認 |
| 6.3.3 | breathable_atmosphere | ヘルメット無しで息ができる | 1 |

- **操作モード (6.2.5)**: 1 = 未選択、2 = FLIGHT、3 = COMBAT、4 = TURRET、5 = MISSILE、6 = SCANNING、7 = MINING、8 = QUANTUM_NAVIGATION、9 = REFUEL、11 = SALVAGE
- **契約 (6.2.7)**: 題名、依頼主、今の目標の文、終わった目標の数 / 全部の数、期限。中身が変わった時に 1 回だけ届くので、最後に届いた物を覚えておく必要があります。
- 【確定】走る・しゃがむ・伏せる・立つ・ジャンプは出ませんでした。

### 3.3 場所 (6.2.6)

| 欄 | 名前 | 意味 |
|---|---|---|
| 6.2.6.1 | hierarchy | 星系 → 星 → 場所の順。内部名と表示名の組 |
| 6.2.6.2 | jurisdiction | 管轄区域 (画面に出る名前)。内部名と表示名の組 |
| 6.2.6.3 | armistice_zone | **休戦ゾーン (戦闘禁止の区域) の中** |

【確定】PTU で見えた場所:

| 場面 | 星系 | 星 | 場所 |
|---|---|---|---|
| Levski | `Nyx System` | `Nyx` | `Nyx_Levski` / `Levski` |
| Nyx 側のゲート | 同上 | 同上 | `RR_JP_NyxCastra` / `Stanton Gateway` |
| ジャンプした後 | `Stanton System` | `Stanton` | `RR_JP_StantonMagnus` / `Nyx Gateway` |
| QT 中 | `Nyx System` だけ | (無し) | (無し) |

【確定】PTU で見えた管轄区域:

| 内部名 | 表示名 | 出た場面 |
|---|---|---|
| `UnclaimedSpace` | `無統治区域` | 両方のハンガーの中、QT 中、ジャンプ明け |
| `PeoplesAlliance` | `People's Alliance` | Levski のハンガーを出た後 |
| `UEE` | `UEE` | 両方のゲートの近く |

- 【確定】armistice_zone は、ハンガーを出た時や駅に近づいた時に 1 になり、QT に入る・ハンガーに入ると消えました。
- 【公式】星図に出ない場所にいる時は、その手前までの名前になります。
- **座標と、駅までの距離は出ません。**

### 3.4 船 (vehicle = 3。操縦している時)

| 欄 | 名前 | 意味 | PTU で見えた事 |
|---|---|---|---|
| 3.2.1〜3 | name / class_name / manufacturer | 船名・内部名・メーカー | `Anvil F7C-M Super Hornet Mk I` など |
| 3.2.4 | type | 1 = 宇宙船、2 = 地上車、3 = グラブレブ、4 = ボート | 1 |
| 3.2.5 | lights_enabled | 外のライト | 1 |
| 3.2.6 | doors | ドアの開閉・施錠 | 未確認 |
| 3.2.7.1〜10 | annunciators | 警告灯: pwr・wpn・thr・shld・cool・qdrv・radr・prox・hit・misl | prox は駅やハンガーの近くで点灯 |
| 3.2.8.1.1 | is_landed | 着陸している | 浮くと消えた |
| 3.2.8.1.2 | gear | 着陸脚 (下) | 出し入れに約 3.5 秒 |
| 3.2.8.1.3 / 4 | vtol / transformation | VTOL / 変形 (値は着陸脚と同じ) | 未確認 |
| 3.2.8.2 | settings | 飛行の設定 19 個 (Coupled、G-Safe、ESP、巡航、速度制限、近接アシストなど) | ブースト中は G-Safe の active が消えた |
| 3.2.8.3.1 | speed | 速度 (m/s) | QT 中は入る前の値で止まる |
| 3.2.8.3.2 / 3 | hydrogen_fuel / quantum_fuel | 水素燃料 / 量子燃料 (0〜1) | 0.95 / 0.67 |
| 3.2.8.3.4 | g_meter | 今の G / 最大の G | 届いた |
| 3.2.8.3.5 | boost | 使用中・出力・残量・残りわずか | 届いた |
| 3.2.8.3.6 | altitude | 海面からの高度 (m)。惑星の近くだけ | 出なかった |
| 3.2.8.3.7 | radar_altitude | 地表からの高さ (m) | 離れると 3.4e38 (使えない値) |
| 3.2.8.3.8 | vertical_speed_indicator | 上昇・下降の速さ (m/s) | 降りる時 −8.9 → −0.8 |
| 3.2.8.3.9 | atmospheric_density | 大気の密度 (kg/m³) | ハンガーで 1.2 |
| 3.2.8.3.10 | heading | 方位 (0〜360 度) | 宇宙ではほぼ動かなかった |
| 3.2.9.1〜9 | power | 電源: 発電機・エンジン・武器・冷却・生命維持・重力・センサー・シールド発生器・エミッター | 電源の入切で変わった |
| 3.2.10 | shields | 全体の量と、面ごとの量 (前・後・左・右) | 電源を入れて約 20 秒で 0.93 |
| 3.2.11 | health | 船の状態 (0〜1) | 1 |
| 3.2.12 | master_mode | 1 = NAV、2 = SCM、3 = STEALTH。切り替えが終わったか | 1、2 |
| 3.2.13 | quantum_travel | QT (3.5) | 届いた |

- **着陸脚**: 1 = 格納済み、2 = 下ろしている、3 = 出ている、4 = 格納している
- **警告灯**: 1 = 正常、2 = OFF、3 = 軽い異常 (点滅)、4 = 軽い異常、5 = 重い異常 (点滅)、6 = 重い異常
- 【確定】座ってから船の欄が出るまで、約 8 秒かかりました。

### 3.5 QT (3.2.13)

| 欄 | 名前 | 意味 | PTU で見えた事 |
|---|---|---|---|
| 3.2.13.1 | state | 1 = OFF、2 = 待機、3 = ALIGNING (準備中)、4 = QT 中、5 = クールダウン | 1 → 2 → 3 → 4 → 2 → 5 → 2 |
| 3.2.13.2 | spool_ratio | スプール (0〜1) | 約 10 秒で 1 |
| 3.2.13.3 | calibration_ratio | キャリブレーション (0〜1) | 約 7 秒で 1 |
| 3.2.13.4 | destination | **目的地の名前**。準備中と QT 中、星図に出る場所の時だけ | Stanton Gateway へ飛んだ時は出なかった |
| 3.2.13.5 | eta_seconds | **着くまでの秒数**。QT 中だけ | 79.2 → 0 |
| 3.2.13.6 | remaining_distance_m | **残りの距離 (m)**。QT 中だけ | 約 1,250 万 km → 0 |

### 3.6 武器・砲塔・出来事・フォースフィードバック

| 欄 | 中身 | PTU で見えた事 |
|---|---|---|
| 4.1 | 武器の表示の設定 (ジンバル固定、時間差発射、PIP など) | 未確認 |
| 4.2 / 4.3 | 武器グループの番号 / 名前 | 未確認 |
| 4.4 | 武器ごとの名前・電源・撃てるか・今のグループに入っているか | 6 つ |
| 4.5 | デコイ (1) / ノイズ (2) の残り | 48 / 5 |
| 5.1 | 出来事: 1 = スポーン、2 = 死亡、3 = 着席、4 = 離席、5 = リスポーン、6 = ダウン | 4 |
| 7 | フォースフィードバック (軸の重さ、発射の反動、失速の警告) | 公式のページには「まだ入っていない」とある |
| 8.1 | 砲塔の暗視 | 未確認 |

- ミサイルの残り、弾数、ほかの船の情報、採掘の情報 (レーザーの出力、岩の質量・抵抗・不安定さ)、積荷の量は、proto に欄がありません。

### 3.7 星間ジャンプ

ジャンプ中を示す欄は、proto にもありません。

- 【確定】ジャンプの間 (約 2 分)、速度は 0.00058 のまままったく変わらず、G だけが 1〜20 で動き続けました (最大 203.9)。
- 【確定】抜けると、場所が反対側の駅 (`RR_JP_StantonMagnus` / `Nyx Gateway`) に変わり、約 17 秒後に速度が動き出しました。
- 【推測】入った印は「速度が止まったまま G だけ動く」、抜けた印は「場所が反対側の駅に変わる」です。

---

## 4. 送れる操作 (TriggerGameAction)

### 4.1 決まり

- 【公式】`trigger.actions.enabled` (Game Telemetry Actions) が ON の時だけ送れます。
- 【公式】送るのは、操作の名前 (`action_name`) と、押し続ける時間 (`hold_ms`、最大 10 秒。下の表で ★ の操作だけ) です。
- 【公式】戦闘に使う操作は、一覧から外してあります。
- 【公式】同じ操作は 200 ミリ秒に 1 回までです。

| 返事【公式】 | 意味 |
|---|---|
| 1 OK | 送れた |
| 2 UNKNOWN_ACTION | 一覧に無い名前 |
| 3 MAP_INACTIVE | 今は使えない操作 (例: 船に乗っていない) |
| 4 RATE_LIMITED | 間隔が短すぎる・押し続けの途中 |
| 5 FAILED | 失敗 |
| 6 HOLD_NOT_ALLOWED | 押し続けができない操作 |
| 7 FILTERED | ゲームが止めている (ムービー・メニューの間、気絶中など) |

### 4.2 操作の一覧

【確定】LIVE 5.0.205.33738 で取れた 191 個です (PTU 5.0.205.26720 と同じ)。版によって変わります。★ は押し続けができる操作です。

- 【確定】`ListTriggerableActions` で分かるのは、操作の名前・分類・押し続けができるかの 3 つだけです。説明・割り当てたキー・今の入切は入っていません。
- 【確定】メニューの画面でも、徒歩でも (どちらも LIVE)、一覧は順番まで同じでした。つまり、一覧に有っても今使えるとは限りません (船に乗っている時の一覧は、LIVE ではまだ取っていません)。
- 【公式】今使えるかは、送った時の返事 (3 MAP_INACTIVE など) で分かります。

| 分類 | 数 | 操作 |
|---|---|---|
| 着陸・管制 | 5 | `v_toggle_landing_system`、`v_deploy_landing_system` (出す)、`v_retract_landing_system` (格納)、`v_atc_request` (管制へ申請)、`v_atc_loading_area_request` |
| VTOL・変形 | 6 | `v_vtol_on` / `off` / `toggle`、`v_transform_deploy` / `retract` / `cycle` |
| NAV / SCM | 3 | `v_master_mode_set_nav`、`v_master_mode_set_scm`、`v_master_mode_cycle` |
| 飛行の補助 | 37 | `v_ifcs_…`: G-Safe、ESP、Coupled の切り替え (`vector_decoupling`)、重力・風の補正、安定化、近接アシスト、速度制限 (`speed_limiter_up`★ / `down`★ も)、スロットルの方式、G メーターの最大のリセット。`v_flight_advanced_hud_…` |
| 座席 | 26 | ドア・ポートの開閉と施錠、リモートタレット 1〜3 に入る、暗視、操作モード (flight・guns・mining・quantum・refuel・salvage・scan)、**`v_eject` (緊急脱出)**、**`v_emergency_exit` (非常口)** |
| 電源 | 12 | 全体・シールド・スラスター・武器の ON / OFF / 切り替え |
| QT・レーダー・通信・ドッキング | 4 | `v_toggle_qdrive_engagement`、`v_invoke_ping`★、`v_target_hail`、`v_toggle_docking_request` |
| 船の全体 | 2 | `v_flightready`、**`v_self_destruct` (自爆)** |
| ライト | 3 | `v_lights`、`v_lights_on`、`v_lights_off` |
| 武器の設定 | 21 | ジンバルの固定、PIP の種類・表示、時間差発射、表示の大きさ (発射は無い) |
| 採掘 | 6 | レーザーの種類、消耗品 1〜3、固定の改造、**`v_jettison_volatile_cargo` (揮発性貨物の投棄)** |
| サルベージ | 16 | ビームの間隔・向き、ヘッドの選択、モジュールの切り替え、トラクタービームの距離 |
| スキャン | 3 | `v_scanning_trigger_scan`★、範囲を広げる・狭める |
| 人物 | 6 | `mobiglas`、`v_starmap`、`toggleEquipHelmet`、`toggle_flashlight`、`visor_wipe`、`pc_pit_inventory` |
| カメラ・VR | 7 | FOIP、ヘッドトラッキング、HMD の中心合わせ・入切・シアターモード (`foip_viewownplayer`★) |
| エモート | 34 | `emote_wave`、`emote_salute`、`emote_dance` など |

- **自爆・緊急脱出・非常口・揮発性貨物の投棄も、送ればそのまま実行されるおそれがあります。** 自分で送るアプリを作る時は気を付けてください (これらは試していません)。
- 【確定】一覧に無い物: 前進・スロットル・武器の発射・照準や敵のロック・採掘レーザーの発射と出力・チャット (`/showlocation` も送れません)。

### 4.3 試した結果

| 送った操作 | 結果【確定】 |
|---|---|
| `v_retract_landing_system` | 約 0.6 秒後に動き始め、約 4 秒で格納 |
| `v_deploy_landing_system` | 約 0.7 秒後に動き始め、約 4 秒で出た |
| `mobiglas` | 開く・閉じるの切り替え |

### 4.4 使う時の約束

【公式】SDK の規約と説明のページに書いてある事です。アプリを作る人は、原文も読んでください。

- 操作は、**プレイヤーが自分で押した時だけ**送ります。テレメトリの値に反応して自動で送るのは禁止です。
- ゲームの自動化、有利になる使い方は禁止です。
- プレイヤーのデータは、本人の PC と、つないだ機器の中に置きます。集めたり売ったりしません。
- 公開するアプリは無料で、公式の物ではないことを書きます。

---

## 5. Game.log で分かる事

テレメトリに無い物は、Game.log の行で分かることがあります。どれも PTU で見えた事【確定】です。

| 分かる事 | 行 |
|---|---|
| 入ったシャード | `<Join PU> address[…] port[…] shard[…]` |
| 管轄区域に入った | `Added notification "UEE管轄区域に進入: "` (テレメトリとほぼ同時) |
| 監視区域 | `"監視区域に進入しました: "`、`"監視区域を離脱しました: "` |
| QT の目的地 | `Player has selected point 901754145785 as their destination` (番号だけ) |
| ハンガーの申請 | `… communication partner … ATC_…` (申請と許可のころに出た。【推測】管制との交信の行) |
| mobiGlas を開いた | `<OnRequestFetchVehicles> Fetching player vehicle list` と体の部品の行 |

- **mobiGlas を閉じた印**は、Game.log にもテレメトリにも見つかっていません。
- QT が終わった行 (`Quantum Drive Arrived`) は出ませんでした。テレメトリの QT の状態で分かります。
- Game.log の書き込みは、1 分以上遅れることがありました。

---

## 6. まだ確かめていない事

- LIVE で船に乗った時のデータと、操作を送った時の動き。
- user.cfg だけで開くか (4.10 の環境変数が無くても)。
- 追跡中の契約、CrimeStat、Debug Info (FPS・ping・シャード) の実際の値。
- QT の目的地の名前が、どの場所なら出るか。
- 売買・飲食・船の格納と呼び出しの時の動き。
