# Star Citizen 5.0 PTU のテレメトリ (127.0.0.1:2942) 調べたこと

2026-12-18 に PTU **5.0.205.26720 (Changelist 13461600)** で実際につないで調べた結果です。

- 書き方の決まり:
  - **【確定】**: 実際に見えた物です。ログの行、届いた値、値が変わった時刻、proto ファイルに書いてあること。
  - **【推測】**: 値の動きとゲームでの操作を突き合わせて考えた意味です。確かめてはいません。
- CIG の公式の資料はありません。欄の名前は、有志が 4.10 の時に作った proto (magmahindenburg/StarCitizenTelemetry) から取りました。
- 版が変わると、形も変わるかもしれません。
- ゲームを操作する呼び出し (TriggerGameAction) は、着陸脚・mobiGlas で試しました (3.8)。自爆などの危険な操作も一覧にあるので、送る物に気を付けてください。

---

## 1. 要点

- 【確定】ゲームが **127.0.0.1:2942** に gRPC のサービス `sc.game.telemetry.v1.GameTelemetryService` を開きます。暗号化はなしです。
- 【確定】データは約 52 ミリ秒ごと (1 秒に約 19 回) に届きます。
- 4.10 (LIVE) から変わった点:
  - 【確定】**パスフレーズが必須**になりました。
  - 【確定】欄の番号は、**4.10 の proto とほとんど同じ**でした。速度・燃料・着陸脚・警告灯・電源・武器・体の値などは、同じ番号に、操作と合う値が入っています。
  - 【確定】**足された欄**があります。
    - 枠の頭 (通し番号・時刻)
    - **場所の名前** (星系・星・駅など)
    - **統治の区分**
    - **QT の欄** (状態・残り時間・残り距離など)
  - 【確定】4.10 では 0 のままだった**量子燃料** (quantum_fuel) に値が入りました。
  - 【確定】スポーン前の枠には、足された欄しかありません。そのため 4.10 用の proto で読むと、中身が空 `{}` に見えます。
  - 【確定】**ゲームへ操作を送れる**ようになりました。4.10 では `Unimplemented` だった ListTriggerableActions が 191 個の操作を返し、TriggerGameAction で着陸脚が動きました。
  - 【確定】**チャットは送れません**。送れるのは決まった操作の名前だけです。

---

## 2. つなぎ方

### 2.1 この PC で入れていた設定

【確定】次の設定で開きました。どれが必須かは切り分けていません (未確認)。

- **ユーザーの環境変数**
  - `GRPC_CLIENT_SERVER_ENABLED=true`
  - `GRPC_CLIENT_SERVER_PORT=2942`
  - 入れたら RSI Launcher をトレイまで終了し、起動し直します。
- **`StarCitizen\PTU\user.cfg`**
  ```
  server.game.telemetry.enabled = 1
  server.game.telemetry.trigger.actions.enabled = 1
  ```
  【確定】Game.log に `[User CFG ] server.game.telemetry.enabled=true` と出て、受け入れられていました。

### 2.2 開いたかの確かめ方 (Game.log)

【確定】開いた時は、次の行が出ました。
```
<Register Service> Service 'sc.game.telemetry.v1.GameTelemetryService' registered
<GRPC Server> Services configured: 1
    [sc.game.telemetry.v1.GameTelemetryService]: 127.0.0.1:2942 [Insecure]
<GameTelemetry> New telemetry passphrase made
```
- 【確定】前の PTU (5.0.205.6879) では `<GRPC Server> No services configured` と出て、開きませんでした。
- 【確定】つなぐと `<GameTelemetry> Client connected (id=… total=…)` が、切ると `Client disconnected` が出ます。

### 2.3 パスフレーズ

- 【確定】パスフレーズを付けないと、次のように断られます。
  ```
  Code: Unauthenticated
  Message: Missing or wrong telemetry passphrase. Send 'authorization: Bearer <passphrase>'.
  ```
- 【確定】パスフレーズは、プロファイルの次の場所に入っていました。
  ```
  StarCitizen\PTU\USER\Client\0\Profiles\default\attributes.xml
    <Attr name="GameTelemetryPassphrase" value="…"/>
  ```
  - 【推測】ゲームが自分で作って保存した物です。ログの `New telemetry passphrase made` と、ファイルが書かれた時刻が同じでした。
- 【確定】これを gRPC の metadata `authorization: Bearer <パスフレーズ>` で送ると、受け付けられました。
- パスフレーズは人に見せないでください。

### 2.4 呼び方

- 【確定】RPC は `/sc.game.telemetry.v1.GameTelemetryService/TelemetryStream` です。サーバーから流れてくる形で、要求は空のメッセージです。
- 【確定】1 枠ずつ protobuf のメッセージ (`TelemetryStreamResponse`) が届きます。
- 【確定】値が 0・空・false になると、その欄ごと届かなくなります (protobuf の決まり)。たとえば止まっている時は、速度の欄が無くなりました。
- 【推測】4.10 用の proto に、下の「足された欄」を書き足せば、grpcurl などでもそのまま読めます。

---

## 3. 欄の一覧

- 欄の番号は入れ子の道筋です (例: 3.2.8.3.1 = vehicle → state → flight → instruments → speed)。
- 「4.10 の proto の名前」は、proto ファイルに書いてあることです【確定】。
- 「5.0 で見えた事」は、実際に届いた値です【確定】。
- 「足された欄」の意味は【推測】です。

### 3.1 枠の頭・ゲームの状態 (足された欄)


| 欄 | 5.0 で見えた事【確定】 | 意味【推測】 |
|---|---|---|
| 1.1 | 1 枠ごとに増える数 | 通し番号 |
| 1.2 | その時の UTC の Unix ミリ秒と一致 | 時刻 (UTC、ミリ秒) |
| 9.1 | ロード中は 2、スポーンの直後から 3 | ゲームの状態 |
| 9.3 | `SC_Default` | 不明 |

### 3.2 自分 (actor = 6)


| 欄 | 4.10 の proto の名前 | 5.0 で見えた事【確定】 |
|---|---|---|
| 6.1.1 | vitals.health (current / max) | 100 / 100 |
| 6.1.2 | vitals.oxygen | 1 / 1 |
| 6.1.3 | vitals.hunger | 100 / 100 |
| 6.1.4 | vitals.thirst | 100 / 100 |
| 6.1.5 | vitals.body_temperature | 36.5 / 100 |
| 6.1.7 | vitals.heart_rate | 59〜61 |
| 6.1.8 | vitals.gravity | 1.0013613 |
| 6.1.9 | vitals.pressure | 1 |
| 6.2.1 | state.locomotion (1 = ON_FOOT、3 = SEATED) | 歩いている時 1、操縦席に座ると 3 |
| 6.2.2 | state.crew_role (1 = PILOT) | 船の欄が出た時に 1 |
| 6.2.3 | state.seat_name | `ANVL_Hornet_F7CM_Seat_Pilot_…` |
| 6.2.4 | state.uec_balance | 所持金 |
| 6.3.1 | environment.external_temperature | 21 |
| 6.3.3 | environment.breathable_atmosphere | 1 (true) |

**足された欄**


| 欄 | 5.0 で見えた事【確定】 | 意味【推測】 |
|---|---|---|
| 6.2.5 | 操縦席で 3、QT モード (NAV) にすると 8、戻すと 3。席を離れると消える | 不明 (操縦のモード?) |
| 6.2.6 | 場所の名前と統治の区分 (下の 3.3) | 場所 |
| 6.2.9 | 自分のハンドル名 | (そのまま) |

**歩いている時**

- 【確定】走る・しゃがむ・伏せる・立つ・ジャンプをしても、心拍のほかに変わった欄はありませんでした。
- 【確定】走っても、心拍は 59〜61 のままでした。

### 3.3 場所と統治の区分 (足された欄)

【確定】6.2.6.1 は 3 段で、それぞれ内部名と表示名の組です。

| 場面 | 星系 | 星 | 場所 |
|---|---|---|---|
| Levski | `NyxSolarSystem` / `Nyx System` | `NyxStar` / `Nyx` | `Nyx_Levski` / `Levski` |
| Nyx 側のゲート | 同上 | 同上 | `RR_JP_NyxCastra` / `Stanton Gateway` |
| ジャンプした後 | `StantonSolarSystem` / `Stanton System` | `StantonStar` / `Stanton` | `RR_JP_StantonMagnus` / `Nyx Gateway` |
| QT 中 | `NyxSolarSystem` だけ | (無し) | (無し) |

【確定】6.2.6.2 には、内部名と表示名の組が入ります。表示名は日本語の時もあります。

| 内部名 | 表示名 | 出た場面 |
|---|---|---|
| `UnclaimedSpace` | `無統治区域` | Levski のハンガーの中、QT 中、ジャンプ明け、Nyx Gateway のハンガーの中 |
| `PeoplesAlliance` | `People's Alliance` | Levski のハンガーを出た後 |
| `UEE` | `UEE` | Stanton Gateway の近く、Nyx Gateway (Stanton 側) の近く |

- 【推測】6.2.6.2 は統治の区分 (jurisdiction) です。
- 【推測】表示名はゲームの言語に合わせて出ています。今回は日本語の設定でした。
- 【確定】6.2.6.3 が入った時と消えた時:
  - Levski: ハンガーを出ると 1 が入り、QT に入ると消えました。
  - Nyx Gateway: 近づくと 1 が入り、ハンガーに入ると消えました。
  - 【推測】駅のまわりの区域 (武器を使えない区域など) にいる印です。
- 【確定】**座標は出ません。** 枠の全部の欄を読みましたが、座標らしい数 (3 つ組の数や倍精度の数) はありませんでした。場所として分かるのは名前だけです。駅までの距離も出ません。

### 3.4 船 (vehicle = 3。座っている時)


| 欄 | 4.10 の proto の名前 | 5.0 で見えた事【確定】 |
|---|---|---|
| 3.2.1 / 3.2.2 / 3.2.3 | state.name / class_name / manufacturer | `Anvil F7C-M Super Hornet Mk I` / `ANVL_Hornet_F7CM` / `Anvil Aerospace` |
| 3.2.4 | state.type (1 = SPACESHIP) | 1 |
| 3.2.5 | state.lights_enabled | 途中から 1 |
| 3.2.7.1〜10 | annunciators (pwr, wpn, thr, shld, cool, qdrv, radr, prox, hit, misl。1 = NOMINAL、2 = OFF、4 = MINOR_ON、6 = MAJOR_ON) | 電源・QT モード・離陸・接近で変わる。prox (3.2.7.8) は駅やハンガーに近いと 4・6 |
| 3.2.8.1.1 | flight.state.is_landed | 浮いた瞬間に消え、着陸すると 1 |
| 3.2.8.1.2 | flight.state.gear (1 = RETRACTED、2 = DEPLOYING、3 = DEPLOYED、4 = RETRACTING) | 格納で 3 → 4 → 1 (約 3.5 秒)、下ろすと 1 → 2 → 3 (約 3.4 秒) |
| 3.2.8.2.* | flight.settings (IFCS の各設定) | ブーストの間 3.2.8.2.4.2 が消える など |
| 3.2.8.3.1 | instruments.speed (m/s) | 離陸から増え、止まると消える。QT 中は入る前の値で止まる |
| 3.2.8.3.2 | instruments.hydrogen_fuel (0〜1) | 0.95 前後で、飛んでいる間ゆっくり減る |
| 3.2.8.3.3 | instruments.quantum_fuel (0〜1) | 0.67 (4.10 では 0 のままだった欄) |
| 3.2.8.3.4 | instruments.g_meter (current / max) | current は 0〜15 くらい。max は増えるだけ (15.7 → 16.7 → 203.9) |
| 3.2.8.3.5 | instruments.boost (engaged, output, reserves, critical) | ブーストの間だけ engaged = 1。output が増える。止まっている時は reserves = 1。一度だけ critical = 1 |
| 3.2.8.3.7 | instruments.radar_altitude (m) | 浮くと 0 から増え、離れると 3.4e38 (使えない値)。ハンガーに入ると 25.7、着陸すると 3.43 |
| 3.2.8.3.8 | instruments.vertical_speed_indicator (m/s) | 離陸の時と、ハンガーで降りる時に出る。降りる時は −8.9 → −0.8 |
| 3.2.8.3.9 | instruments.atmospheric_density | ハンガーの中で 1.2、宇宙で消える |
| 3.2.8.3.10 | instruments.heading (度) | 宇宙では 0.0007 のままほとんど動かない。ハンガーに入ると 173.9 |
| 3.2.9.1〜9 | power (powerplants, engines, weapons, coolers, life_support, gravity_generators, sensors, shield_generators, shield_emitters) | 電源を切ると消え、入れると戻る。QT モードでは 8・9 (シールド) が消える |
| 3.2.10 | shields (.1 = level、.2 = faces) | 電源を入れると約 20 秒で 0 → 0.93。QT モードで 0 に |
| 3.2.11 | state.health (船体 0〜1) | 1 |
| 3.2.12 | master_mode (.1 mode: 1 = NAV、2 = SCM。.2 = spooled) | 通常 2、QT モードで 1 |
| 4.4 | weapons.weapons (name, is_powered, ready_to_fire) | 武器 6 つの名前。電源を入れると、2 と 3 が 1 になる |
| 4.5 | weapons.countermeasures (type 1 = DECOY、2 = NOISE、amount) | デコイ 48、ノイズ 5 |
| 5.1.1 | events.type (4 = ACTOR_LEAVE_SEAT) | 席を離れた時に、船の欄が消えるのと同時に 4 が出て消えた |

- 【推測】名前の付いた欄は、どれも 4.10 と同じ意味です。値の動きは、名前とどれも合っていました。
- 【確定】3.2.8.3.6 (altitude) は、今回は一度も出ませんでした。
- 【確定】座っただけでは、船の欄は出ませんでした。約 8 秒後に出ています。
- 【確定】操縦席を離れた時は、次の順に変わりました。
  1. 船の欄 (3.2) がまとめて消え、同時に events (5.1.1 = 4) が出た。
  2. その約 8 秒後に、6.2.1 が 3 から 1 になり、6.2.3 と 6.2.5 が消えた。

### 3.5 QT (量子航行)。3.2.13 は足された欄


| 欄 | 5.0 で見えた事【確定】 | 意味【推測】 |
|---|---|---|
| 3.2.13.1 | 1 → 2 (QT モード) → 3 → 4 (QT に入った) → 2 (着いた) → 5 → 約 10 秒後に 2 | QT の状態。3 = 入る直前、4 = QT 中、5 = クールダウン |
| 3.2.13.2 | QT モードにすると 0 から 1 へ約 10 秒で上がる | スプール |
| 3.2.13.3 | その後 0 から 1 へ約 7 秒で上がる | キャリブレーション |
| 3.2.13.5 | QT に入ると 79.2 から 1 秒に 1 ずつ減り、着く時に約 0 | **残り時間 (秒)** |
| 3.2.13.6 | QT に入ると 12,502,193,337 から減り、着く時に約 0 | **残り距離 (m)**。今回は約 1,250 万 km |

- 【確定】QT モードにすると、master_mode (3.2.12.1) が 2 から 1 (NAV) になり、シールドの電源 (3.2.9.8・9) が消えます。
- 【確定】QT 中は、速度の欄が入る前の値 (317.97) で止まりました。
- 【確定】目的地の名前は、テレメトリには出ませんでした。
  - 【確定】Game.log には番号だけが出ました (`Player has selected point 901754145785 as their destination`)。
  - 【確定】同じ行に `fuel estimate 62511.06` も出ました。
- 【確定】着いた時、場所の欄に `RR_JP_NyxCastra` / `Stanton Gateway` が入りました。
- 【確定】Game.log の `Quantum Drive Arrived` は出ませんでした。

### 3.6 星間ジャンプ

- 【確定】ジャンプの間 (12:35:40〜12:37:31 UTC)、速度は 0.00057679357 のまま、まったく同じ値で止まりました。向き・場所も変わりませんでした。
- 【確定】止まらなかった値もあります。
  - G (g_meter の current) は 1〜20 の間で動き続け、12:35:56 には 203.9 まで跳ねました。G の max の 203.9 は、この時の値です。
  - 心拍も、いつもどおり 59〜61 で動いていました。
- 【確定】この間、master_mode は NAV (QT モード) のままで、shields は 0 でした。
- 【確定】ジャンプを示す欄は、出ても消えてもいません。
- 【確定】抜けた時、場所の欄が `RR_JP_StantonMagnus` / `Nyx Gateway` に変わりました。
  - 【確定】同じ時刻に、Game.log に `requested inventory for Location[RR_JP_StantonMagnus]` が出ました。
- 【確定】その約 17 秒後に、速度が 1293 で動き出しました。
- 【推測】ジャンプの印は 2 つです。
  - 入った印: 「速度が同じ値で止まったまま、G だけが大きく動く」。
  - 抜けた印: 「場所が反対側の駅に変わる」。

### 3.7 ハンガー

#### Levski から出た時

- 【確定】ハンガーの申請の前後で、テレメトリの値は何も変わりませんでした。
- 【確定】申請の時に、Game.log に次の行が出ました。
  ```
  … to track their communication partner ATC_DataManager_Port-001 …
  … to track their communication partner AImodule_ATC_LevskiATC01_… …
  ```
  【推測】これが申請の交信の行です。
- 【確定】ハンガーを出ると、統治の区分が `無統治区域` から `People's Alliance` に変わりました。

#### Nyx Gateway (Stanton 側) に近づいて、申請して、着陸した時

| 時刻 (UTC) | 見えた事【確定】 |
|---|---|
| 12:59:01 | テレメトリ: 統治の区分が `無統治区域` → `UEE` |
| 13:00:20〜 | Game.log: 駅のドッキングチューブの行 (`Station_DockingTube_Reststop-arm`、`Secdock-arm`) |
| 13:00:22 | テレメトリ: 6.2.6.3 = 1 が入る |
| 13:00:33 | Game.log: `LoadingPlatformManager_ShipElevator_HangarSmallFront` などの行のすぐ後に、ATC (`AImodule_ATC_…`) との交信の行 |
| 13:00:35 / 13:00:40 | Game.log: 同じ ATC との交信の行 (ゲームでは「許可された」) |
| 13:01:36〜 | テレメトリ: prox (3.2.7.8) が 4・6 に |
| 13:01:37 | テレメトリ: 着陸脚が 1 → 2 → 3 (下ろした) |
| 13:02:04 | テレメトリ: radar_altitude 25.7・昇降計 −8.9・heading 173.9 が出る。統治の区分が `UEE` → `無統治区域`、6.2.6.3 が消える |
| 13:02:06 | テレメトリ: is_landed が入る。radar_altitude 3.43。Game.log: ATC との交信の行 |

- 【推測】13:00:33 が申請、13:00:40 が許可の交信で、13:02:04 にハンガーへ入り、13:02:06 に着陸しました。
- 【推測】`ShipElevator_HangarSmallFront` は、名前は「船のエレベーター」ですが、ハンガーの入口のドアかもしれません (利用者の見立て)。
- 【確定】申請も許可も、テレメトリには出ませんでした。
- 【確定】「10 km 以内に入った」と分かる印は、テレメトリにも Game.log にも見つかりませんでした。距離に結び付けられる物はありません。

### 3.8 ゲームへ送る操作 (TriggerGameAction)

- 【確定】`ListTriggerableActions` (要求は空) を、パスフレーズを付けて呼ぶと、191 個の操作 (`actionName`・`category`・`holdable`) が返りました。

| 分類 (category) | 数 | 例 |
|---|---|---|
| spaceship_movement | 51 | 着陸脚 (`v_deploy_landing_system`・`v_retract_landing_system`・`v_toggle_landing_system`)、VTOL、NAV / SCM (`v_master_mode_set_nav`・`v_master_mode_set_scm`)、IFCS の各設定、ATC の申請 (`v_atc_request`) |
| player_emotes | 34 | `emote_wave` など |
| seat_general | 26 | ドアの開閉・施錠、操作モード (QT・採掘・スキャンなど)、緊急脱出 (`v_eject`)、非常口 (`v_emergency_exit`) |
| spaceship_weapons | 21 | |
| spaceship_salvage | 16 | |
| spaceship_power | 12 | 電源・スラスターの入切 |
| player_input_optical_tracking | 7 | ヘッドトラッキング |
| spaceship_mining | 6 | |
| player | 5 | `mobiglas`、`v_starmap`、ヘルメット、ライト、バイザーの拭き取り |
| lights_controller | 3 | |
| spaceship_scanning | 3 | |
| spaceship_general | 2 | `v_flightready`、**`v_self_destruct` (自爆)** |
| player_choice / spaceship_docking / spaceship_quantum / spaceship_radar / spaceship_target_hailing | 各 1 | `v_toggle_docking_request`、`v_toggle_qdrive_engagement`、`v_invoke_ping`、`v_target_hail` |

- 【確定】`TriggerGameAction` の要求は `action_name` (文字) と `hold_ms` (押し続ける時間。holdable の操作だけ) です。
- 【確定】空中で送った結果:

| 送った操作 | 返事 | テレメトリの着陸脚 (3.2.8.1.2) |
|---|---|---|
| `v_retract_landing_system` | `TRIGGER_GAME_ACTION_STATUS_OK` | 約 0.6 秒後に 3 → 4、約 4 秒後に 1 (格納) |
| `v_deploy_landing_system` | `TRIGGER_GAME_ACTION_STATUS_OK` | 約 0.7 秒後に 1 → 2、約 4 秒後に 3 (出た) |

- 【確定】前に進む・スロットルを動かす操作は、一覧にありません (速度制限の上げ下げはある)。
- 【確定】チャットを開く・文字を送る操作は無く、`/showlocation` などは送れません。
- 【確定】自爆 (`v_self_destruct`)・緊急脱出 (`v_eject`)・非常口 (`v_emergency_exit`) も一覧にあります。
- 【確定】user.cfg に `server.game.telemetry.trigger.actions.enabled = 1` を入れた状態で試しました。この行が無い時に送れるかは試していません (未確認)。

### 3.9 mobiGlas

- 【確定】`mobiglas` の操作を送ると、mobiGlas が開け閉めされます (開いていれば閉じる切り替えの操作)。
- 【確定】テレメトリには、mobiGlas が開いているかを表す欄はありません。開け閉めの間、値の変化はありませんでした。
- 【確定】開いた時、Game.log に次の行が出ました (3 回とも同じ並び。開く操作を送った時は約 1.5 秒後)。
  ```
  <OnRequestFetchVehicles> Fetching player vehicle list
  … BodyChunk_Torso / skeleton_Head などの体の部品の行 (ItemPortItemParked / ItemPortParkedItemAttached)
  <VehicleListQuery> Fetching vehicle list for player … completed … Retrieved (数) entitlements
  ```
- 【確定】mobiGlas のアプリを左から順に切り替えた時は、行が出たのは 2 回だけでした (船の一覧 + 体の部品、船の一覧だけ)。ほかのアプリに切り替えても行は出ませんでした。
  - 【推測】体の部品の行は、ヘルスのアプリ (体の図) か、開いた時の自分の体の見本です。
- 【確定】**閉じた時の印は、Game.log にもテレメトリにもありません。** 今 mobiGlas が開いているかを確かに知る方法は、見つかっていません。

### 3.10 Game.log の通知 (管轄区域・監視区域)

- 【確定】管轄区域が変わると、Game.log に通知の行が出ます。テレメトリの統治の区分 (6.2.6.2) の変化とほぼ同じ時刻でした (`UEE管轄区域に進入` は 12:59:01.818、テレメトリは 12:59:01.9)。
  ```
  <SHUDEvent_OnNotification> Added notification "UEE管轄区域に進入: " …
  <SHUDEvent_OnNotification> Added notification "無統治区域管轄区域に進入: " …
  ```
- 【確定】`"監視区域に進入しました: "`、`"監視区域を離脱しました: "` の通知も出ます (5.0 PTU でも、4.10 LIVE でも)。
- 【確定】Game.log の書き込みが、実際より 1 分以上遅れることがありました (星間ジャンプの時)。

---

## 4. まだ分からない事

- どの設定 (環境変数か user.cfg か) が必須か。
- heading (3.2.8.3.10) が、宇宙でほとんど動かない理由。
- ピッチとロール (4.10 の proto にも欄がありません)。
- 足された欄 (6.2.5、6.2.6.3、9.1、9.3、3.2.13.*) の正式な名前と意味。
- 売買・飲食・船の格納と呼び出しの時の動き。今回は試していません。
- mobiGlas が閉じたことの印。
- `trigger.actions.enabled` の行が無くても操作を送れるか。
