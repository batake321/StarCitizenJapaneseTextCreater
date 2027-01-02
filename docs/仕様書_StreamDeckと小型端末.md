# 仕様書: Stream Deck と小型端末 (ESP32)

- 作成日: 2027-01-02
- 状態: 実装中
- 版: 5.1.0 で出す (利用者の指示)
- 元にした調査: 調査の担当の報告 4 つ (2027-01-02。アプリのコード・この PC の道具と繋いだ機器・外の資料 (端末・ESP-IDF・esptool・Stream Deck の SDK と公開・公式のテレメトリの規約)・売れている ESP32 + タッチ LCD)
- 印: 【決定】利用者の指示か、利用者に伝えて異論の無かった事。【担当が決める】指示の範囲で実装の担当が決める細部。【決定 (担当)】担当が決めた細部。【Todo】まだ確かめていない事。(親の案) 指示の原文に無い親の案。

## 利用者の指示の原文

(親の問い「Stream Deck への対応は、大きく 3 つのやり方が考えられます。」で示した案 2「アプリに「操作の口」(HTTP) を足し、Stream Deck から呼ぶ」・案 3「専用の Stream Deck プラグインを作る」への答え)

> 2 3 を実装し、5.1.0 にしよう。
> テレメトリの各操作も 3 で選んで実行できるようなものがいい。
> USB に ESP32-P4-WiFi6 Touch-LCD-4B を繋いだ。
> プラグインを作ってほしい。昨日は以下の通り
> 小型端末 タブを新設
> タブではESP32 端末には USB での書き込みをサポート
> タブでは、ESP32 端末の種類によって計器パネルの配置やフォントサイズ変更(大中小程度)が可能
> ESP32 のアプリは他の LCD 付きの ESP32 でも動くように LCD 部分は汎用性のある形(ライブラリを入れ替えるなど派生を作りやすいように)で作成
> ESP32 のアプリはミニマップ表示機能と計器パネル表示機能を切り替え可能
> PC との接続は USB(com) とWiFi の両方が可能

- 「昨日は以下の通り」は「機能は以下の通り」と読んで進めています。

(以下、調査中に来た追加の指示。来た順)

> 3 のプラグインでは、http などではなく直接通信で可能ならそうしてほしい

> Stream Deck のプラグインの公開方法も調べてほしい

> Amazon で買えるよく売れてる ESP32 + LCD(touch panel) はサポートして、タブで選択できるといい。その場合、ESP32 Firmware はその都度サーバーから落とす形がいいから、cl-dns にもそう産して。

- 「cl-dns にもそう産して」は「cl-dns にもそう伝えて」と読んで進めています。

> テレメトリの操作は、数が多く指定が大変なので、plugin での表示は機能分けして指定がしやすいように工夫してください。

> 分け方はお勧めでよい

> ESP32 + LCD はタッチのみ対象

> ESP32-S3-Touch-LCD-7B も USB につないだのでサポートしてほしい。
> ESP32-P4-Wifi6 のあるので対応してほしい。
> Discord の文には対応する ESP32 の機種と、希望があれば対応機種のリクエストをしてほしいと書いてください。

(親の問い 5 つへの答え。問い: 1「ESP32-P4-Wifi6」はどの機種か / 2 最初に対応にする端末 (親の勧め: 手元の 2 台と米国 Amazon の売れ筋の上位 4 つ。ほかの 9 種 (Guition・Sunton・Waveshare S3・LILYGO・M5Stack など) も足すか) / 3 書き込みの道具 (ア esptool の単体の exe をサーバーから落とす・イ C# のライブラリ) / 4 外の部品 (ESP32 の LVGL・esp_lcd の部品と XPT2046 のコミュニティの部品、プラグインの System.IO.Ports) を足してよいか / 5 Stream Deck のプラグインの配り方 (ア ファイルを GitHub のリリースに・イ Elgato Marketplace にも))

> 1 Tpuch-LCD-4B
> 2 私の用意した 3 機種と LILYGO・M5Stack
> 3 ア
> 4 OK
> 5 まずは ア で。 README にリクエストが多ければElgato Marketplace にも出すと書いてほしい

> (2027-01-02、試しの後の指示) 端末の機種で IF 悪い。複数繋ぐと設定できない
> 本来 端末 1 追加 みたいな端末ごとの設定(機種、接続方法) と、 com 指定での書き込みは分けないと

> (2027-01-02、試しの後の指示) シリアルでデバッグ情報を出してないのも良くない

> (2027-01-02、試しの後の指示) 画面で WiFi / COM Wifi が繋がってるかわからないと

> (2027-01-02、試しの後の指示) com / Wifi 接続状態はアイコンと色で

> (2027-01-02、試しの後) 試した。OKだが、マップのフィンチやフリックでの移動は可能？
> (親の問い「1. 端末で縮尺を変えた時、窓のミニマップの縮尺も一緒に変わってよいか、それとも端末だけの縮尺にするか 2. 画面を触った時の、計器パネルとミニマップの切り替えを、何で行うか」への答え) 1 一緒でよい / 2 左上にアイコン

> (2027-01-02) CST816Sはピンチ無し

> (2027-01-02、親の問い「ESP32 のテレメトリの操作: 作りますか？」への答え) 計器パネルは車両船舶と歩行の2種類。自動切換え
> 操作も入れて、状態がわかるものは状態表示を兼ねる感じで。

> (2027-01-02) 完成したら新しい 5.1.0 として出して

> (2027-01-02) 5.1.0 出して
> (2027-01-02) WiFi のパスワードが毎回入れ直しなのは直して

## 1. 操作の口 (アプリ本体)

- 【決定】(案 2) アプリに、外から操作を受ける HTTP の口を足す (Stream Deck の HTTP を送るプラグインなどから呼べる)。
- 【決定 (親)】HTTP の口は、Web チャットサーバーの `POST /api/control` (本文は下の 5.1 の頼みと同じ JSON。返事も同じ)。受ける所は今の計器の API (`/api/instruments/action`) と同じ (LAN からも受ける・合言葉なし)。`subscribe` と `minimap.render` は HTTP では受けない (計器の値は今の計器の API で取れる)。
- 【決定】(「3 のプラグインでは、http などではなく直接通信で可能ならそうしてほしい」) 専用の Stream Deck のプラグインと小型端末のプラグインは、HTTP ではなく、この PC の中の名前付きパイプでつなぐ (Node の net で名前付きパイプにつなげる事を資料で確かめた)。パイプと HTTP は同じ処理を呼ぶ。
- 【決定 (親)】受ける操作: テレメトリの操作 (一覧を取る・押す・押し続ける)、AFK の入り切り、オーバーレイ (方位の帯・ミニマップ・鉱石) の入り切り、配信の窓の入り切り、ミニマップの縮尺、現在位置を取る、船を止めた位置を覚える。今ある入口 (InstrumentsOverlayHub・InstrumentsStreamHub・InstrumentsAfkHub・GameTelemetry.TriggerAsync・SurfaceMapOverlayWindow.SetShown/Zoom・MapPanel の現在位置・止めた位置) を、画面のボタン・キーと同じ処理で呼ぶ。
- 【決定 (親)】流す物: 計器の値 (計器の API の平らな JSON と同じ物)・オーバーレイ・配信・AFK の様子。
- 【決定 (親)】ミニマップの絵: 窓を出していなくても、頼まれた大きさで描いて返す (小型端末に送るため)。
- つなぎの形は下の「5. つなぎの形」。

## 2. Stream Deck のプラグイン

- 【決定】専用の Stream Deck プラグインを作る (Elgato の SDK。Node.js)。
- 【決定】テレメトリの各操作も、このプラグインで選んで実行できる。
- 【決定】操作を選ぶ所は、機能ごとに分けて出す。分け方は、テレメトリの一覧に付いている分類を元にする (親の勧め。利用者「分け方はお勧めでよい」)。
- 【決定】(親の問い「Stream Deck のボタンでも、この 4 つは 3 秒押し続けた時だけ送るようにしますか？」への答え「3秒ルールで」) 自爆・緊急脱出・緊急離席・揮発性貨物の投棄の 4 つは、計器のパネルと同じく、3 秒押し続けた時だけ送る。
- 【決定 (親)】パネルの秒数は［カスタマイズ］で 0.5〜30 秒に変えられる (既定 3 秒。Config.DangerHoldSeconds) ので、Stream Deck もパネルと同じ値を使う (アプリが hello の返事と state の知らせで dangerHoldMs を渡す。届いていない時は 3 秒)。押している間の見せ方・途中で離した時の扱いは、パネル (instruments.html の makeActionButton) をそのまま移す。
- 【決定 (担当)】Stream Deck の担当が移した形: 押し始めた時の dangerHoldMs で数える。押している間は 100 ms ごとに「<名前> あと x.x 秒」を赤の地の絵に出す。過ぎたら action.trigger を 1 回送る。途中で離した・押している最中にボタンが消えた時は送らず、⚠ とパネルと同じ文をログに出す。1 つを押している間、ほかの危険な操作は受けない。Property Inspector では、危険な 4 つの時は押す長さの欄を隠し「(x 秒押し続けると送ります)」を出す。
- 【Todo】マルチアクションの中に危険な操作を置いた時、keyUp がすぐ来るなら、いつも「離した」扱いになり送られない (推測。SDK の資料で確かめられなかった)。
- 【決定 (親)】ボタンの上に、その操作に関わる様子 (入か切か・QT の残りなど) を出せる物は出す。
- 【決定】(利用者の指示「Gemini に気の利いたアイコンを作ってもらってほしい」→ Gemini が使えず「エージェントが作ってみて」、「シールド・スタスタ・武器・LandingGear・VTOL なども」「アイコン欲しい」、親の問い「この 2 組のアイコン (ボタンとプラグインの絵 10 種、テレメトリの操作ごとの絵 28 個) を Stream Deck のプラグインに入れて作り直し、v5.1.0 のリリースに付けてあるファイルを置き換えていいですか？」への答え「それで進めて」) 担当が描いた絵に差し替える:
  - ボタンの絵 (imgs/actions/<名前>/key.svg、入り切りは key-on.svg・key-off.svg。telemetry・instrument・overlay・stream・afk・minimap-wider・minimap-narrower・location・park) を、描いた絵 (144x144) にする。manifest.json の道、操作の一覧の小さい icon.svg、category-icon.svg は変えない。
  - プラグインのアイコン (imgs/plugin/marketplace.png 256x256・marketplace@2x.png 512x512) を、描いた plugin.svg から Edge のヘッドレスで撮った PNG にする。
  - テレメトリのボタンは、操作ごとの絵を出す (src/telemetry-glyphs.ts。操作の名前ごとの 27 個と、一覧に無い操作・操作を選んでいない時の共通の絵 1 個)。危険な 4 つ (自爆・緊急脱出・緊急離席・揮発性貨物の投棄) は、押していない時は赤い絵、押し続けている間は今までどおり赤の地に名前と残りの秒。灯・様子の文の位置と色 (statusKey・dangerKey の描き方) は変えない。
  - 【決定 (担当)】tools/make-icons.mjs・make-plugin-icon.mjs は古い絵を書くので走らせていない (走らせると描いた絵が古い絵に戻る)。README の「アイコンを作り直す時は npm run icons」の文は直していない。
- 【決定】配り方: まずはファイル (.streamDeckPlugin) を GitHub のリリースに付けて配る。README に「リクエストが多ければ Elgato Marketplace にも出す」と書く。
- 要る物: Stream Deck のソフト 7.1 以上 (資料)。この PC は 7.0.3 (2027-01-02)。
- ゲームの規約 (公式のテレメトリの SDK の LICENSE の 4 節): 利用者が自分で押して送るのは認められ、テレメトリに応じて自動で操作を送るのは禁止。Stream Deck のボタンで送るのは前者に当たると読んでいる (親の読み。RSI の判断ではない)。プラグインは、押された時だけ送る。

## 3. 小型端末 (ESP32) のプラグイン
- 【決定】(上の 2027-01-02 の指示) タブは、端末ごとの設定 (「端末を追加」で端末 1・端末 2… を足し、それぞれに機種とつなぎ方 (USB の COM か WiFi)) と、COM を指定しての書き込みを分ける。複数の端末を同時につなげる。
- 【決定 (親)】計器パネルの配置と字の大きさは、元の指示 (「端末の種類によって計器パネルの配置やフォントサイズ変更」) のとおり機種ごとのまま。表示 (計器パネル・ミニマップ) は端末ごと。書き込みの欄は、COM と機種を選んで書く (P4 は石の版を読んで選ぶ作りのまま)。
- 【決定 (親)】WiFi で来た端末を端末の設定に結びつけるため、HELLO に端末の番号 `id` (esp_efuse_mac_get_default の基の MAC を、小文字の 16 進 12 桁で。例 e8f60ae0efc9) を足す。

- 【決定】「小型端末」タブを新しく作る。今のプラグインの仕組み (別プロセスの exe、タブはプラグインが出す Web ページを WebView2 で開く) で作る。
- 【決定】タブから、ESP32 の端末へ USB で書き込める。書き込みの道具は Espressif の esptool の単体の exe (答え 3「ア」)。ファームウェアと esptool は、書き込むたびにサーバーから落とす。
- 【決定】タブで、ESP32 の端末の種類を選べる。種類ごとに、計器パネルの配置と字の大きさ (大・中・小) を変えられる。
- 【決定】PC とのつなぎは、USB (COM) と WiFi の両方ができる。
- 【決定】シリアルポートは NuGet の System.IO.Ports を使う (答え 4「OK」)。
- 【決定 (担当)】作り: Plugins\SmallTerminal\ (net10.0-windows の窓の無い exe。タブのページ page.html、plugin.json の tab「小型端末」、SCMT_TAB_PORT・SCMT_TAB_KEY で出す。/stop と SCMT_APP_PID で終わる)。NuGet は System.IO.Ports 10.0.3 だけ。
- 【決定 (担当)】機種の表は data\boards.json の 1 つ (id・name・chip (esptool の --chip)・w・h・字の大きさの既定・配置の既定)。id は Firmware\SmallTerminal\board\ の下のフォルダの名前 (= HELLO の board = サーバーの一覧の機種の名前) と同じ: waveshare_p4_wifi6_touch_lcd_4b・waveshare_s3_touch_lcd_7b (1024x600。Waveshare の wiki で確かめた)・lilygo_t_display_s3_touch・m5stack_cores3。機種を足す時は表に 1 つ足す。計器パネルに置ける値の表は data\values.json (計器の API の欄を . でつないだ key・日本語の名前・単位・タブの一覧の分け方 (船・量子トラベル・警告の灯・人物・場所・契約・サーバー・AFK))。
- 【決定 (担当)】計器パネルの配置 (プラグインが持ち、CONFIG の layout で送る形): `{cols, rows, cells:[{key, x, y, w, h, label, unit}]}`。cols×rows の升目に、値 (key = 計器の API の JSON の道を . でつないだ物。例 `ship.qt.remainingSec`) を x・y (左上、0 から)・w・h (升の数) で置く。label・unit は送る時に values.json から足す (日本語の名前と単位)。升目の外に出る物は保存の時に外す。重なりは画面で知らせるだけ。5.3 の「計器パネルの配置の形」はファームウェアの担当の【担当が決める】なので、この形で読むように合わせてもらう (親へ)。
- 【決定 (担当)】タブ: 端末の機種 / USB で書き込む (COM・［書き込む］［やめる］・進み・esptool の出力) / つなぐ (USB (COM) か WiFi (待ち受けの番号)・［つなぐ］［切る］・つないでいる様子 (端末の機種・ファームウェアの版・画面の大きさ・返事の有無)・表示の［計器パネル］［ミニマップ］) / WiFi の設定を端末に覚えさせる (SSID・パスワード・PC の番地 (この PC の動いている LAN の IPv4 から選ぶ)・番号。USB でつないでいる時だけ送れる) / 計器パネルの配置 (機種ごと: 表示・字の大きさ 大中小・升目・値の表と見本)。
- 【決定 (担当)】設定は %LOCALAPPDATA%\StarCitizenJapaneseTextCreater\PluginData\SmallTerminal\settings.json (選んだ機種・つなぎ方・COM・待ち受けの番号・SSID・PC の番地・機種ごとの表示と字の大きさと配置)。【決定】(利用者の指示「WiFi のパスワードが毎回入れ直しなのは直して」) WiFi のパスワードも、SSID と同じく (タブ全体で 1 つ) 覚え、タブを開いた時に欄へ入れておく。【決定 (担当)】保存は settings.json の WifiPassProtected に、Windows の DPAPI (今の Windows のユーザーだけが戻せる形。.NET の ProtectedData の DataProtectionScope.CurrentUser と同じ呼び方の crypt32 の CryptProtectData) で暗号化した base64 で置く (平文では置かない)。覚えるのは［WiFi の設定を送る］の時 (SSID・PC の番地と一緒)。タブは開いた時に `GET /wifi/pass` (localhost・鍵の付いた要求だけ) で取って伏せ字の欄へ入れる (欄がもう埋まっていれば入れない)。戻せない時 (別のユーザー・壊れている) は空。ログ・画面の文には出さない。ProtectedData の部品は net10.0-windows の既定 (Microsoft.NETCore.App) に無く、WindowsDesktop の部品か NuGet が要るため、部品を足さずに crypt32 を直接呼ぶ。
- 【決定 (担当)】COM の一覧には、レジストリ (HKLM\SYSTEM\CurrentControlSet\Enum\USB の PortName。読むだけ) から機器の名前と VID・PID を添える。同じ COM の名前が幾つもある時は Control のキーのある物 (今つながっている物と読んでいる。推測) を選び、選べなければ添えない。
- 【決定 (担当)】CONFIG を送る時: つないだ時・HELLO が来た時・配置を保存した時 (その機種の端末とつないでいれば)・表示を切り替えた時。使う機種は、HELLO の board が表にあればそれ、無ければ (HELLO がまだ) タブで選んでいる機種。INSTR は、アプリの instruments の知らせのたびに最新の物を送る (つないだ時も 1 回。表示によらず送る)。端末のタッチの INPUT `{mode}` は、その機種の表示として保存する。
- 【決定 (担当)】サーバーの上の置き方 (アプリがプラグインの一覧を落とす所と同じ土台。アドレスはアプリと同じ崩した値から作り、ソース・文書・画面に平文で書かない):
  - `GET <土台>smallterm/index.json` … 一覧。形:
    `{"esptool":{"version":"5.7.0","exe":"esptool.exe","files":[{"name":"esptool.exe","size":<バイト>,"sha256":"<64 桁の 16 進>"}]},"boards":{"<機種の id>":{"version":"1.0.0","baud":921600,"parts":[{"offset":"0x0","name":"<ファイル名>","size":<バイト>,"sha256":"<16 進>"}]}}}`
    esptool の files は、esptool の exe と、それが要るファイル (単体の exe なら 1 つ)。parts は書き込む位置とファイル (esptool merge-bin で 1 つにまとめた物なら 0x0 の 1 つ)。baud は書き込みの速さ (無ければ付けない = esptool の既定)。
  - `GET <土台>smallterm/files/<ファイル名>` … ファイル。名前は英数字と . _ - だけ (. で始まらない)。同じ一覧の中で名前が重ならないようにする (機種と版を名前に入れる。例 `smallterm-m5stack_cores3-1.0.0.bin`)。
  - esptool は v5 以降を置く (プラグインは v5 の書き方 `write-flash` で走らせる)。
  - プラグインは、書き込むたびに一覧とファイルを作業用のフォルダ (PluginData\SmallTerminal\flash-<番号>\) に落とし、大きさと SHA-256 が一覧と合わなければ書き込まない。終わったら (失敗・やめた時も) フォルダを消す。返事の頭は 30 秒、途中で何も届かない時間は 60 秒で切る (アプリのプラグインのダウンロードと同じ)。転送 (redirect) には付いていかない。
- 【決定 (担当)】書き込み: `esptool --chip <機種の chip> --port <COM> [--baud <baud>] write-flash <offset> <ファイル> …`。書く前に確かめの窓を出す。同じ COM でつないでいれば先に切る。進みは出力の「NN %」を拾い、出力は画面に出す。
- 【決定 (担当)】ESP32-P4 の石の版でファームウェアを分ける (利用者の答え「1 ア」)。どの機種を分けるかは data\boards.json の機種に `firmwareByRevision: [{minMajor, id}]` を付けて持つ (付けるのは waveshare_p4_wifi6_touch_lcd_4b だけ: `{minMajor:0, id:"waveshare_p4_wifi6_touch_lcd_4b_v1"}`・`{minMajor:3, id:"waveshare_p4_wifi6_touch_lcd_4b_v3"}`。ほかの 3 機種は付けず、今のまま機種の id のファームウェアを書く)。タブの機種は 1 つのまま。付けた機種の書き込みは: 一覧を読む → esptool だけ落とす (大きさと SHA-256 を確かめる) → `esptool --chip <chip> --port <COM> chip-id` で石の版を読む → 主の版が minMajor 以上の項の中で minMajor の一番大きい項の id を一覧の boards から選び、そのファームウェアを落とす → 今と同じ `write-flash`。石の版は、esptool v5 の出力の `Chip type:` の行の `(revision vX.Y)` から読む (espressif/esptool の v5.0.0・v5.7.0 の esptool/__init__.py の `log.print(f"{'Chip type:':<20}{esp.get_chip_description()}")` と targets/esp32p4.py の `f"{chip_name} (revision v{major_rev}.{minor_rev})"` で確かめた。4.x の「Chip is …」の形は読まない)。読んだ石の版と選んだ鍵はタブのログに出す (「石の版: v1.3 → ファームウェア waveshare_p4_wifi6_touch_lcd_4b_v1 を選びました」)。esptool が 0 以外で終わった・出力に石の版が無い時は書かずに止め、「石の版を読めませんでした … 書き込みません」を結果に出す。選んだ鍵のファームウェアが一覧に無い時も書かずに止める。書く前の確かめの窓は今のまま (石の版は窓の後に読むので、窓の文に選んだ方は入れない)。chip-id と write-flash の間に待ちは入れない (esptool の既定のまま)。
- 【決定 (担当)】(2027-01-02 の作り直し。上の「タブ」「設定」「CONFIG を送る時」の担当の決定を、次のとおり置き換える)
  - タブ: アプリ / 端末 (端末 1・端末 2… の欄と［端末を追加］［COM ポートを読み直す］。欄ごとに［消す］・機種・つなぎ方 (USB (COM) か WiFi)・COM・［つなぐ］［切る］・つないでいる様子・表示の［計器パネル］［ミニマップ］・［WiFi の設定を送る］・端末の番号 (id)・端末のログ) / WiFi (待ち受けの番号・SSID・パスワード・PC の番地。送るのは端末の欄のボタンで、その端末と USB でつないでいる時だけ) / USB で書き込む (機種・COM・［書き込む］［やめる］・進み・esptool の出力) / 計器パネルの配置 (機種を選んで編集。字の大きさ・升目・値の表と見本。表示の選択はここから外し、端末の欄へ移した)。
  - 端末の欄の機種・つなぎ方・COM は、変えた時にすぐ保存する (つなぎはそのまま)。［つなぐ］は、切れている時と、設定のつなぎ方・COM が今のつなぎと違う時に押せる (押すと前のつなぎを切ってつなぎ直す)。同じ COM をほかの端末がつないでいる時は「COMn は 端末 N がつないでいます」で断る。表示の切り替えは、つないでいない時も保存でき、つないでいれば送る。［消す］は確かめの窓を出し、つないでいれば切ってから消す。足した端末の番号は、今ある一番大きい番号の次 (機種は表の頭、つなぎ方は USB)。
  - 設定 (settings.json): TcpPort・WifiSsid・WifiHost・FlashBoard・FlashCom (書き込みの欄で選んだ機種と COM)・Devices ([{Num, Board, LinkKind, Com, Id, Mode, AutoConnect}])・Boards (機種ごとの Font・Layout)。前の形 (Board・LinkKind・Com と機種ごとの Mode) のファイルは、読んだ時に移す: 前の Board があれば端末 1 = その機種・つなぎ方・COM と、その機種の Mode。書き込みの欄 = 前の機種と COM。移した後は前の形の項を書かない (利用者の今の設定は、端末 1 = 4B・USB・COM5 になる)。
- 【決定】(利用者の指示「起動に ESP のつなぎを毎回やるのもどうにかしてほしい」) プラグインの起動の時に、前につないでいた端末をつなぐ (plugin.json の version 1.0.2):
  - 端末の設定 (Devices) に、つなぐ事を覚える AutoConnect (真偽) を足す。前の settings.json に無い時は false。
  - 利用者がタブの［つなぐ］を押してつないだ (つなぐのが成功した) 時は true にして保存する。利用者がタブの［切る］を押した時は false にして保存する。内側から切る時 (つなぐ前に切る・終了・端末を消す・書き込みで同じ COM を切るなど) は変えない。プラグインを閉じても覚えたまま。
  - プラグインの起動の時、覚えている端末を、その端末の設定のつなぎ方でつなぐ (WiFi は今の待ち受けの番号 TcpPort)。
  - 起動の時の USB で COM を開けなかった時は、3 秒おきにつなぎ直す (3 秒は親の決め。前の試しの、2 回目で開けた事から)。やめるのは、つながった時、または利用者がその端末の［つなぐ］か［切る］を押した時、端末を消した時、プラグインを閉じる時。つなぎ直している間は、端末の文に、つなぎ直している事と前の失敗の訳を出す。
  - CONFIG を送る時: その端末とつないだ時 (WiFi は結びついた時)・HELLO が来た時・配置を保存した時 (その機種の、つないでいる端末の全部)・表示を切り替えた時・端末の機種を変えた時 (つないでいれば)。使う機種は、HELLO の board が表にあればそれ、無ければ端末の設定の機種。INSTR は、つないでいる端末の全部へ送る。端末のタッチの INPUT `{mode}` は、その端末の表示として保存する。
  - WiFi: 待ち受けは 1 つ。WiFi の端末の［つなぐ］で待ち受けを始め (番号を変えていれば待ち受けだけ替える。もうつないでいる端末はそのまま)、WiFi で待つ端末が無くなったらやめる。つなぎに来た端末は、HELLO の id が来るまで結びつけずに持ち、id が WiFi で待っている端末の設定の Id と同じなら、その端末のつなぎにする (その端末が前のつなぎを持っていれば切って替える)。端末の設定の Id は、その端末を USB でつないで HELLO を受けた時に覚える (小文字にする。16 進 12 桁でない物は覚えない)。Id を覚えていない WiFi の端末で［つなぐ］を押した時は、待ち受けは始め、「番号 (id) をまだ覚えていないので…先に USB でつないでください」と出す。
  - 【決定 (担当)】結びつく設定の無い id の端末 (id が無い端末も) が WiFi で来た時: つなぎは切らずに持ち (CONFIG・INSTR・IMAGE は送らない。PING・PONG はする)、タブの端末の欄の下に「端末の設定に結びつかない端末が WiFi でつないでいます (番地・機種・id)。その端末を USB でつなぐと、端末の番号 (id) を覚えます」を出す。後でその id の端末の設定が WiFi で待ち始めたら、その時に結びつける。WiFi で待つ端末が無くなった時は切る。
  - 端末のログ (利用者の指示「シリアルでデバッグ情報を出してないのも良くない」): USB のつなぎで、枠の頭を探す間に読み飛ばしたバイト (枠の外の文) を \n で行に分け、端末ごとにタブに出す (新しい方が下。下を見ている時だけ付いていく)。\r と色の符号 (ESC[…m) は除き、UTF-8 で読む。覚えておく行の数は端末ごとに 500 行 (古い方から捨てる)。\n の来ないまま 1000 バイトたまった時は、そこで 1 行にする (捨てない)。A5 の後に 5A が来なかった時の A5 は文に戻す (UTF-8 の文の途中にもあるため)。文の中にたまたま A5 5A があると、そこから枠として読み、CRC が合わなければ捨てる (その分の文は出ない)。WiFi のつなぎの枠の外のバイトは拾わない。ログはつなぎ直しても消さず、端末の設定を消した時に消える (設定には残さない)。
  - ミニマップ: ミニマップ表示のつないでいる端末ごとに、その端末の大きさ (HELLO の w・h。まだ無ければ機種の表の w・h) で minimap.render を頼んで送る。全部の端末へ送り終えてから 1 秒おいて次を頼む。質 60。
  - ミニマップの指の操作 (ピンチ・フリック): 端末の INPUT `{zoom:1|-1}` は、アプリのパイプの `minimap.zoom {dir}` をそのまま呼ぶ (窓のミニマップと同じ縮尺。返りが ok でなければタブの赤い文に出す)。INPUT `{pan:{dx,dy}}` は、その端末のずらし panX・panY に足し込む (上限は付けない。設定ファイルには残さない。プラグインを閉じるまでは、つなぎ直しても残る)。minimap.render には、いつも `panX`・`panY` を付ける (ずらしが無ければ 0)。ずらしを 0 に戻すのは、端末から INPUT `{mode:"minimap"}` が来た時と、タブで計器パネルからミニマップに切り替えた時 (タブで、もうミニマップの端末の［ミニマップ］を押した時は戻さない。切り替わっていないため)。zoom (アプリの返りの後)・pan を受けたら、1 秒の待ちを切り上げて次の絵を頼む (頼んでいる最中に受けた時は、その回を送り終えたらすぐ。待ちの間に幾つ受けても、次の 1 回にまとまる)。INPUT の mode・zoom・pan は、1 つの INPUT に幾つあってもそれぞれ扱う。
  - (2027-01-02 の「車両船舶と歩行の2種類。自動切換え / 操作も入れて、状態がわかるものは状態表示を兼ねる」) 計器パネルの配置は、機種ごとに「車両・船舶」(ship) と「歩行」(foot) の 2 つ (字の大きさは機種ごとに 1 つのまま)。設定は Boards.<機種>.Ship・Foot。前の機種ごとの Layout は読んだ時に Ship へ移す (Foot は既定から。移した後は Layout を書かない)。既定は data\boards.json の layout (ship) と、足した layoutFoot (foot)。【決定 (担当)】layoutFoot は 4 機種とも、ship の既定と同じ升目の数で、人物の値 (体力・酸素・体温・空腹・渇き・心拍・外気温・呼吸できるか・放射線) と場所 (location・休戦ゾーン など) を並べた (機種ごとの中身は boards.json)。
  - タブの配置の欄に［車両・船舶］［歩行］の切り替えを足し、升の選びを「値」と「操作」の両方から選べる形にした (値は values.json の分け方、操作は「操作: <分類>」の分け方)。［操作を足す］は、アプリの actions.list を取り直し、一覧の頭の操作を空いている升に置く。操作の一覧は、分類 (categoryLabel。無ければ category) ごとに分け、分類と操作を日本語の名前で並べる (Stream Deck のプラグインの telemetryCatalog と同じ)。危険な 4 つには「(危険)」を付ける。一覧が無い時は「ゲームのテレメトリの操作の一覧が届いていません…」を出す。保存は ship と foot を一緒に保存して、その機種のつないでいる端末へ送る。［既定に戻す］は字の大きさと 2 つの配置を既定に戻す。
  - 升の形 (保存): 値 `{key, x, y, w, h}` か操作 `{action, x, y, w, h}` (key と action のどちらか 1 つの物だけ受ける)。送る時 (CONFIG) に、値には label・unit、操作には label (アプリの actions.list の label。無ければ危険な操作はパネルの DANGER_LABEL の名前、それも無ければ操作の名前) と、危険な 4 つには danger:true を足す。
  - CONFIG: `{mode, layouts:{ship, foot}, font, dangerHoldMs}`。dangerHoldMs は、アプリの hello の返事と state の知らせの値 (そのため subscribe の topics に state を足した)。届いていなければ 3000。dangerHoldMs が変わった時と、アプリにつながった時 (actions.list を取り直した後) は、つないでいる端末の全部へ CONFIG を送り直す。
  - INSTR: アプリの計器の JSON に、端末ごとに `_screen` と `_act` を足して送る。_act は、その端末の機種の ship と foot の配置に置いた操作のうち、状態の分かる物だけ。
  - _screen: パネル (instruments.html の handle) の `msg.receiving && (msg.piloting === true || msg.pilotSeat === true) ? 'ship' : 'person'` をそのまま移した (person を foot にした)。親の決め (piloting) に加えて、移植元にある pilotSeat (地上車は運転席でも piloting が false のままのため) も入る。
  - _act: パネルの灯の表の act と of を Lamps.cs へそのまま移した。状態の分かる操作: v_weapon_gimbals_state_toggle・v_toggle_landing_system・v_vtol_toggle・v_toggle_all_doors・v_lights・v_master_mode_cycle・v_transform_cycle (状態の灯。文あり)、v_power_toggle_weapons (電源の灯)、v_ifcs_* の 11 個と v_light_amplification_toggle (飛行の設定の灯)、v_power_toggle・v_power_toggle_thrusters・v_power_toggle_shields (警告の灯)。c は灯の色 (green・yellow・red・"")、flash は点滅、t は状態の灯の文 (ほかの灯は "")。乗り物の値が無い (receiving でない・ship が null)・その灯の欄が無い時は c "" ・t "—"。同じ操作が幾つもの灯にある時は、状態 → 電源 → 飛行の設定 → 警告 の順で先の物を使う (v_toggle_landing_system・v_vtol_toggle は状態の灯 (文が出る。VTOL は警告の灯では色を変えないため)、v_power_toggle_weapons は電源の灯 (入切。警告の WPN の灯ではなく))。
  - パネルの data (GameTelemetry.ToJson) と、プラグインが受ける計器の JSON (InstrumentsApiJson.Snapshot。ControlApi が instruments の知らせに使う) の欄の対応 (ソースで確かめた): receiving && vehicle → ship が null でない / annunciators → ship.warn / power.gravityGenerators → ship.power.gravity (ほかの電源は同じ名前) / flightSettings.<key> の {enabled, active} → ship.flight.<key> の段 (2 = enabled かつ active、1 = enabled だけ、0 = ほか。パネルの緑・黄・消灯と同じ) / flightSettings.flightLightAmplification → ship.flight.lightAmplification (入 = 2) / isLanded → ship.landed / boostEngaged → ship.boostActive / transformation → ship.transform / masterMode → ship.mode / masterSpooled → ship.modeReady / inQt・gear・vtol・doorOpen・doorLock・lights・gimbalsLocked → ship の同じ名前 / piloting・pilotSeat → 同じ名前 (Snapshot は receiving の時だけ true)。
  - INPUT `{action}`: アプリの action.trigger {name} を呼ぶ (プラグインは押し続けを数えない。端末が数える)。返りが ok でない時は「操作 <名前> を送れません: <訳>」、sent が false の時は「操作 <名前> をゲームへ送れませんでした: <result>」をタブの赤い文に出す。次に送れた時に消す。

## 4. ESP32 のアプリ (ファームウェア)
- 【決定】(上の「画面で WiFi / COM Wifi が繋がってるかわからないと」) 端末の画面に、PC と USB (COM) と WiFi のどちらでつながっているかと、WiFi の様子 (アクセスポイント・IP・PC へのつなぎ) を、つながっている間も出す (親の読み: 端末の画面)。 【決定】(「com / Wifi 接続状態はアイコンと色で」) 出し方はアイコンと色。

- 【決定】LCD の部分を汎用の形にする (ライブラリを入れ替えるなどで、ほかの LCD 付きの ESP32 向けの派生を作りやすく)。
- 【決定】ミニマップの表示と計器パネルの表示を切り替えられる。
- 【決定】対応にするのはタッチパネル付きの ESP32 + LCD だけ。
- 【決定】作る道具: ESP-IDF 5.5 (この PC の D:\Espressif\frameworks\esp-idf-v5.5.1) と、Espressif の LVGL・esp_lcd の部品、抵抗膜タッチの XPT2046 のコミュニティの部品 (答え 4「OK」)。
- 【決定】対応の機種 (答え 2「私の用意した 3 機種と LILYGO・M5Stack」):
  - Waveshare ESP32-P4-WiFi6-Touch-LCD-4B (4" 720x720、MIPI-DSI、GT911、WiFi は載っている ESP32-C6 を ESP-Hosted で)
  - Waveshare ESP32-S3-Touch-LCD-7B
  - LILYGO T-Display-S3 Touch (1.9" 170x320、ST7789V・i8080、CST816)
  - M5Stack CoreS3 (2" 320x240、ILI9342C・SPI、FT6336U)
- 【決定】(親の問い「「私の用意した 3 機種」の 3 つ目は、どの機種ですか？」への答え「ひとつを差し替えて、さっき上げた2つが繋がってる。2つでいい」) 利用者の用意した機種は ESP32-P4-WiFi6-Touch-LCD-4B と ESP32-S3-Touch-LCD-7B の 2 つ。対応は、この 2 つと LILYGO・M5Stack の 4 機種。
- 【決定】ファームウェアは、書き込むたびにサーバーから落とす。サーバー (cl-dns) にもその形を伝える。【Todo】cl-dns の担当のセッションが一覧に無い (2027-01-02)。
- 【決定】5.1.0 の Discord の文に、対応する ESP32 の機種と、「希望があれば対応機種のリクエストをしてほしい」旨を書く。
- 2027-01-02 に繋いである機器 (読むだけで確かめた): COM3 = Espressif の USB (VID 303A・PID 1001。チップの USB の口)、COM4 = CH343 (VID 1A86・PID 55D3)。どちらがどの端末かは USB の番号からは分からない。
- 【決定 (担当)】ファームウェアの作り: Firmware\SmallTerminal\ (README.md)。ESP-IDF 5.5.7 (2027-01-02 に 5.5.1 から上げた。IDF_PATH D:\Espressif\frameworks\esp-idf-v5.5.7・IDF_TOOLS_PATH D:\Espressif557。build.ps1 の中だけで設定)、LVGL 9.3.0、esp_lvgl_port 2.8.0 (2.9 は ESP-IDF 5.5.1 の MIPI-DSI でビルドが通らない)、esp_jpeg 1.3.2。機種の LCD・タッチの部品は各機種のフォルダの idf_component.yml (Component Registry)。4 機種とも抵抗膜のタッチではないので、XPT2046 の部品は入れていない。字は M PLUS 1p Medium (SIL OFL 1.1) を埋め込み、LVGL の Tiny TTF で描く。ビルドは build.ps1 (out\<出力の名>\ に bootloader・partition-table・app・flash_args・merged.bin。出力の名は、作り分けの無い機種は機種の名、ある機種は <機種>_<名>)。
- 【決定 (担当)】画面: 画面のどこを触っても計器パネルとミニマップを切り替え、INPUT で知らせる (2027-01-02 のピンチ・フリックで、左上のアイコンに替えた。下の【決定 (担当)】(2027-01-02 のピンチ・フリック))。PC とつながっていない (どの口にも 6 秒、正しい枠が来ていない) 時は「PC とつながっていません」とつなぎの様子を出す。計器パネルで計器の値の receiving が false の間は「ゲームのテレメトリを待っています」を出す。CONFIG が来るまでは 2×4 の既定の配置 (速度・高度・水素燃料・量子燃料・シールド・船体・場所) を出す。受けた CONFIG は NVS に覚え、次の起動でも使う。ミニマップの JPEG は画面に入るまで 1/2・1/4・1/8 に縮めて出す。
- 【決定 (担当)】ESP32-P4 は、ESP-IDF 5.5.1 では石の版 v0.1〜v1.99 向けしか作れない。v3.x の石には ESP-IDF の更新が要る (Waveshare は v1.x 用と v3.x 用の出荷ファームウェアを別々に出している)。【Todo】利用者の P4 の石の版。 【決定】(親の問い「COM3 と COM4 の両方で esptool の chip-id を流して、石の版とどちらがどの端末かを確かめてよいですか？」への答え「更新して。流していい」) ESP-IDF を更新する。2027-01-02 に流した結果: COM3 は無かった (見つからない)。COM4 (CH343) は 2 回とも「No serial data received」で読めなかった。 その後、利用者の「com5 4B」で COM5 (CH343) を読み、石は ESP32-P4 revision v1.3 だった (1 回目は COM5 が「アクセスが拒否されました」、3 秒後の 2 回目で読めた)。 利用者の「COM4 7B」: COM4 (CH343) は 7B の UART の口。 COM4 は 3 回とも「No serial data received」(自動で書き込みの待ちに入らない)。 利用者の「com4 7B slide switch の切り替え UART 1 2 が原因。」: 7B のスライドスイッチ (UART1/UART2) を切り替えた後、COM4 で読めた (ESP32-S3 (QFN56) revision v0.2、Embedded PSRAM 8MB (AP_3v3)。自動で書き込みの待ちに入った)。
- 【決定】(利用者の指示「README にも書かないといけない」) 7B のスライドスイッチ (UART 選択。UART1/UART2) の事を README に書く。位置は、親の問い「読めた時の 7B のスライドスイッチは、UART1 と UART2 のどちらの位置でしたか？」への答え「1 にした」により UART1 (Waveshare の wiki・docs には位置ごとのつながりが書かれていない)。
- 【決定 (担当)】(利用者の答え「1 ア」) P4-4B は石の版ごとに 2 つ作る。ESP-IDF 5.5.7 の Kconfig (components\esp_hw_support\port\esp32p4\Kconfig.hw_support) で、v1.x 向けと v3.x 向けは CONFIG_ESP32P4_SELECTS_REV_LESS_V3 で分かれ、1 つのイメージで両方は作れない。
  - v1.x 向け: out\waveshare_p4_wifi6_touch_lcd_4b_v1\。board\waveshare_p4_wifi6_touch_lcd_4b\sdkconfig.defaults.v1 = SELECTS_REV_LESS_V3=y・REV_MIN_1 (v0.1。前と同じ)。出来たイメージの頭 (esptool image_info) は「Minimal chip revision v0.1・Maximal v1.99」。
  - v3.x 向け: out\waveshare_p4_wifi6_touch_lcd_4b_v3\。sdkconfig.defaults.v3 = SELECTS_REV_LESS_V3=n・REV_MIN_300 (v3.0)。5.5.7 の既定は v3.1 (REV_MIN_301) なので、v3.0 の石でも動くよう v3.0 にした (この時 5.5.7 は v3.0 の MSPI の回避 P4_REV3_MSPI_CRASH_AFTER_POWER_UP_WORKAROUND を入れる。Kconfig.p4_rev3_mspi_workaround)。イメージの頭は「Minimal v3.0・Maximal v3.99」。
  - 作り分けは CMake の -DBOARD_VARIANT=<名> で board\<機種>\sdkconfig.defaults.<名> を最後に読む形。HELLO の board はどちらも waveshare_p4_wifi6_touch_lcd_4b (機種のフォルダの名) のまま。
  - ほかの設定 (PSRAM 200MHz・ESP-Hosted の C6 など) は 2 つで同じ。v3.x 向けは実機が無く、ビルドのみ確認。
- 【決定 (担当)】(利用者「画面で WiFi / COM Wifi が繋がってるかわからないと」「com / Wifi 接続状態はアイコンと色で」) 画面の右上に、USB と WiFi の記号 (LVGL の組み込みの Montserrat の LV_SYMBOL_USB・LV_SYMBOL_WIFI。M PLUS 1p にはこの字が無いので Montserrat で出す。画面の短い辺が 480 以上は 28px、ほかは 14px) を、黒の半透明の地の上に並べて常に出す (計器パネル・ミニマップの上、「PC とつながっていません」の覆いの下)。色: USB は 緑 = USB で PC とつながっている (6 秒の間に正しい枠が来ている)・灰 = つながっていない。WiFi は 灰 = 未設定・赤 = アクセスポイントにつながっていない・橙 = PC の host:port へつなぎに行っている・青 = WiFi はつながっているが USB を使っているので TCP は使っていない・緑 = PC と WiFi でつながっている。0.5 秒ごとに更新 (変わった時だけ描き直す)。
- 【決定 (担当)】(4B で「ミニマップを待っていますのまま」の件) 原因 (ソースと計算で確かめた。実機では未確認): ESP32-P4 は ROM に JPEG の読み取り (TJpgDec) が無いので、esp_jpeg は部品の中の TJpgDec R0.03 (JD_FASTDECODE=1) を使う。esp_jpeg は作業の場所を渡さないと 3100 バイトしか取らないが、アプリの絵 (720×720、4:2:0、量子化の表 2・ハフマンの表 4) は jd_prepare が 3480 バイト要り、JDR_MEM1 で失敗していた (S3 の 3 機種は ROM の TJpgDec を使うので出る。7B で出ていた事と合う)。直し: esp_jpeg に 8 KB の作業の場所を渡す (TJpgDec R0.03 の表の数の上限からの見積もり 6016 バイトより大きい値)。
- 【決定 (担当)】(7B で「ちょくちょく切れてる」の件) 確かめた事: JPEG を UART の受けの糸の中でほどいていた。UART の割り込みは IRAM に無く (CONFIG_UART_ISR_IN_IRAM=n)、ESP-IDF の説明に「フラッシュの操作の間、割り込みが長く止まりデータを落とす事がある」とある。端末は CONFIG を受けるたびに NVS (フラッシュ) に書く。受けの枠の切り出しは、バイトを 1 つ落とすと、壊れた枠の長さ (絵なら数十 KB) の分だけ後の枠を中身として飲み込む。推測 (実機で未確認): これらでバイトを落とし、6 秒正しい枠が取れずに切れたと見なしていた。直し (待ち・閾値は足していない): (1) IMAGE の JPEG は写して、別の糸 (image) でほどく (ほどく間に次の絵が来たら、待っている絵を新しい物に替える)。(2) CONFIG_UART_ISR_IN_IRAM=y。(3) UART のドライバの知らせで受けの FIFO・輪のあふれ (UART_FIFO_OVF・UART_BUFFER_FULL) を見たら、受けた物を捨てて枠の頭から探し直す (ESP-IDF の uart_events の例と同じ扱い)。あふれ・CRC の誤りはデバッグの文に出る。
- 【決定 (担当)】(2027-01-02 のピンチ・フリック) 端末の側:
  - 切り替え: 画面の左上に、右上のつなぎのアイコンと同じ作り (Montserrat の記号。画面の短い辺が 480 以上は 28px、ほかは 14px。黒の 60% の地) のアイコンを常に出す。計器パネルの時は LV_SYMBOL_GPS (地図へ)、ミニマップの時は LV_SYMBOL_LIST (計器へ)。押して離すと切り替え、今までどおり INPUT `{mode}` を送る。【決定】(担当が足した物への利用者の答え「残してみて」) 押している間は地を 0x2a4a6a にする。押せる範囲は、アイコンの外へ字の高さの半分だけ広げた (小さい画面でも押せるように)。画面のほかの所を触っても切り替えない。
  - ミニマップの時だけ、画面全体の透明の面で指を受ける (計器パネルの時は、この面を隠す)。
  - 指の本数と 2 本の間の距離は、esp_lcd_touch の process_coordinates (esp_lvgl_port がタッチを読むたびに、向きの直しの前に呼ぶ) で取る。esp_lvgl_port は LVGL へ 1 本目の点しか渡さないため。距離の比は向きの直し (左右・上下の反転・入れ替え) で変わらない。
  - ピンチ: 指が 2 本以上の間、最初の距離を基準にし、基準の 2 倍以上で `{"zoom":-1}`、1/2 以下で `{"zoom":1}` を送り、基準を今の距離に取り直す (1 回のピンチで何段でも送る)。
  - フリック: 指が 1 本の間、タッチを読むたびに、前の点からの動き (画面の px に、絵を縮めて出している倍率 1・2・4・8 を掛けて絵の px にした物) を `{"pan":{"dx","dy"}}` で送る。動きが 0 の時は送らない。1 回のタッチの中でピンチをした時は、指を全部離すまでフリックを送らない (2 本→1 本の時の点の飛びを送らないため)。
  - 端末の絵は、次の絵が来るまでそのまま (端末の中ではずらさない)。INPUT は、つながっている口すべてへ送る (mode と同じ)。
  - 機種ごとの指の本数 (部品のソースで確かめた。CONFIG_ESP_LCD_TOUCH_MAX_POINTS は既定の 5 のまま): P4-4B と 7B の GT911 (esp_lcd_touch_gt911 1.2.1) は 5 本まで、CoreS3 の FT6336U (esp_lcd_touch_ft5x06 1.1.1) は部品が 5 本まで読む (FT6336U の石そのものは 2 本までと思うが未確認)、T-Display-S3 Touch の CST816S (esp_lcd_touch_cst816s 1.1.2) は部品が 1 本 (POINT_NUM_MAX 1) なのでピンチ無し・フリックだけ (利用者の指示「CST816Sはピンチ無し」と合う)。機種ごとに分ける作りは無く、2 本取れない部品では、ピンチの処理に入らないだけ。
  - 送る量 (見積もり・実機で未確認): フリックは esp_lvgl_port がタッチを読む間 (LVGL の indev の読みの周期 LV_DEF_REFR_PERIOD。sdkconfig で 33 ms。esp_lvgl_port は変えていない) ごとに 1 つ、1 つ 40 バイト前後 + 枠 11 バイトで、1 秒に 30 前後・2 KB 未満。端末から PC へ送る物はほかに HELLO・PONG・デバッグの文だけなので、あふれの心配は小さいと見ている。
- 【決定 (担当)】(2027-01-02 の車両・船舶と歩行の配置・操作の升) 端末の側:
  - 配置は CONFIG の layouts の ship と foot を持つ。CONFIG に layouts が来た時、無い方 (ship か foot) は既定の 2×4 の配置にする。layouts が来るまでは、どちらも既定の配置 (前の版の NVS に残った layout は使わない)。
  - 出す配置は INSTR の _screen ("foot" なら歩行、ほかと無い時は車両・船舶)。替わった時に計器パネルを作り直す。
  - 操作の升: まん中に label、その下に _act の t (空なら出さない) を出す (パネルの灯の名前と値の並び。字は名前の字の大きさ)。名前は折り返す。
  - 色 (移植元 wwwroot/instruments.html の灯の CSS と既定の色 THEME_DEFAULT から、パネルと同じ式 (mix・inkOn) で出した値): 灯 c = green #23b04b・yellow #e8a200・red #d8281e の地に、字は #0a0f0a (green・yellow) と #ffffff (red)。c が "" は消灯 (地 #222527→#141719、字 #626766、状態の文 #a3b0ac)。押せる灯の縁は 2px の #3df2a4。flash は 1 秒ごと、前の半分は灯・後の半分は消灯の色 (@keyframes flash の 50%、steps(1, end))。点滅の拍は、升ごとではなく画面で 1 つ。
  - _act に無い操作の升は中立のボタン (パネルの .abtn: 地 #50575c→#272d32、字 #eef4ef、縁 2px #22855a)。danger の升は字 #ffb3a8。【決定】(親の問い「危険な操作の升の縁: …黄一色のままでよいですか？」への利用者の答え「直す」) 縁はパネルと同じ 5px の黄と黒の縞 (repeating-linear-gradient(45deg, #f5c400 0 6px, #14140f 6px 12px))。【決定 (担当)】描き方: 17×17 px の縞の模様 (RGB565。x - y の周期 17px = 帯の周期 12.02px。1 画素を 4×4 に分けて黄の割合で混ぜる) を起動時に作り、升の地の敷き詰めの絵 (bg_image_tiled。升の角の丸みで切られる) にする。縁の内側 5px 内は LV_EVENT_DRAW_MAIN で地の色 (中立 #50575c→#272d32・灯の色) を塗る (CSS の padding-box。内側の角は 1px)。名前・状態の文は内側に置く (升の余白 6px)。模様は画面の升の左上から敷くので、縞の始まりの位置 (CSS は升の左下の角から数える) は升ごとに少しずれる。押している間は、パネルの body.danger-hold と同じく縞も含めて升の全部を #b62324 にする。幅は機種によらず 5px (升の幅・高さが 10px より大きければ内側が残る。内側が無くなる大きさでは縞だけを出す)。
  - 押した時: 押している間は升を 2px 下げる (パネルの :active)。danger でない升は、押して離した時 (LVGL の CLICKED。パネルの click) に INPUT `{"action":"<名前>"}` を送る。
  - danger の升 (移植元 instruments.html の makeActionButton の danger の所・StreamDeck の telemetry.ts): 押し始めた時の dangerHoldMs で数える。押している間は升の地を --danger #b62324・字を #fff にし、100 ms ごとに「<label> あと x.x 秒」を出す。dangerHoldMs たったら 1 回だけ送り「<label> 送りました」を出す。離したら名前と色を戻す (その前に離した時は送らず、デバッグの文に出す)。押している危険な操作は 1 つだけ。升の外へ指が出ても、離すまで押している (LV_OBJ_FLAG_PRESS_LOCK。パネルの setPointerCapture)。押している間に来た配置の変更・_screen の替わりは、離してから入れる (パネルの「押している最中は作り直さない。離したら作り直す」)。押している最中にミニマップへ切り替わったら、離した時と同じく送らずに終える。
  - dangerHoldMs は、0 より大きい数の時だけ使い、来ていなければ 3000 (パネルの setTheme と同じ)。
  - 【決定 (親)】長押しの操作 (holdable): 移植元のパネルと同じにする。パネルが holdMs を送るのと同じ条件・同じ測り方で、端末も押していた長さを INPUT `{"action":"<名前>","holdMs":<ミリ秒>}` で送る。端末が holdable を知るため、CONFIG の操作の升に `holdable:true` が来る。
    【決定 (担当)】(移植元 instruments.html の makeActionButton の holdable の所) 条件: 升が holdable で danger でなく、_act に無い時 (パネルで holdMs を送るのは操作のボタン (.abtn) の holdable だけ。灯のボタンは click で長さを付けない。danger が先)。名前は「<label> (長押し)」、縁は 1px の #3df2a4 (パネルの .abtn.hold は 1px の点線。端末は実線)。押した時 (pointerdown = PRESSED) から離した時 (pointerup = RELEASED) までのミリ秒 (esp_timer の µs を四捨五入) を、離した時に送る。押したまま升の外へ出ても押している (PRESS_LOCK = setPointerCapture)。PRESS_LOST (pointercancel) の時は送らない。
- 【決定 (親)】ESP-IDF は v5.5.7 (5.5 の系列の最新、2026-12-16) に更新する。D:\Espressif\frameworks\esp-idf-v5.5.7 に横に入れ、Python の環境は 5.5.1 と分ける (5.5.1 の環境を変えないため)。
- 【確定】(Espressif の「ESP32-P4 Chip Revision v3.x User Guide」) v3.x の石は ESP-IDF v5.5.3 以上か v6.0 以上が要る。v1.x と v3.x の石は同じファームウェアを使えない (CONFIG_ESP32P4_SELECTS_REV_LESS_V3。y = v1.x 向け、n = v3.x 向け。v5.5.7 の既定は n)。
- 【決定】(親の問い「P4 のファームウェアを、石の版ごとに 2 つ作りますか？ ア: 2 つ作る。タブで書く前に、esptool で石の版を読み、合う方を書く / イ: 2 つ作る。どちらを書くかは、タブで機種のように選んでもらう / ウ: v1.x 向けだけ作る」への答え「1 ア」) P4 は v1.x 向けと v3.x 向けの 2 つを作り、タブは書く前に石の版を読んで合う方を書く。【決定 (親)】サーバーの index.json の boards の鍵は waveshare_p4_wifi6_touch_lcd_4b_v1 と waveshare_p4_wifi6_touch_lcd_4b_v3 (タブの機種は 1 つのまま)。ESP-IDF 5.5.7 の道具の置き場所は D:\Espressif557 (5.5.1 と共有のファイルを書き換えないため)。

## 5. つなぎの形 (親の決めた形。担当はこの形で作る。変える必要があれば、作る前に親へ戻す)

### 5.1 アプリ ⇔ プラグイン (名前付きパイプ)

- 【決定 (親)】パイプの名前: `\\.\pipe\SCMultiTool.Control.<Windows のユーザー名>`。この PC の同じユーザーからだけ受ける。
- 【決定 (親)】1 行 1 つの JSON (UTF-8、改行で区切る)。
  - 頼み: `{"id":<数>,"op":"<名前>", ...}`。返事: `{"id":<同じ数>,"ok":true, ...}` か `{"id":<同じ数>,"ok":false,"error":"<訳>"}`。
  - 知らせ (アプリから): `{"event":"<名前>", ...}`。
- 【決定 (親)】op の一覧:
  - `hello` `{client:"streamdeck"|"smallterm"|…, version}` → `{app:"<アプリの版>", proto:1, dangerHoldMs}` (dangerHoldMs は親が足した。2027-01-02、利用者の答え「3秒ルールで」: 危険な操作 (自爆・緊急脱出・緊急離席・揮発性貨物の投棄) を送るまで押し続けるミリ秒。計器のパネルと同じ値 (InstrumentsThemeHub.DangerHoldSecondsOf。既定 3 秒))
  - `actions.list` → `{actions:[{name, label (日本語の名前), category, categoryLabel (日本語), holdable}]}` (テレメトリの一覧。届いていなければ空と `telemetry:false`)
  - (親が足した。2027-01-02) `actions.list` の各操作には、英語の名前 `labelEn` と、分類の英語の名前 `categoryLabelEn` も付ける (Stream Deck の英語の画面のため)。
  - `action.trigger` `{name, holdMs?}` → テレメトリの操作を押す (GameTelemetry.TriggerAsync と同じ)。返事は `{ok:true, sent:<送れたか>, result?:<ゲームの返事の訳>}` (計器の API の返事と同じ読み方)。
  - (親が足した。2027-01-02) `state` の知らせの `afk` は真偽の値 (AFK が動いているか)。
  - `afk.set` `{on}`、`overlay.set` `{which:"heading"|"surface"|"ore", on}`、`stream.set` `{on}`
  - `minimap.zoom` `{dir:1|-1}`、`location.capture`、`park.record`
  - (2027-01-03、利用者の指示「現在位置の自動取得は、ON OFF を計器パネル(アプリでも web でもStream Deck でも ESP32でも)で可能なようにしてください。」) `autocapture.set` `{on}` → ［マップ］タブの「QT・着陸・ゲーム開始のときに自動で現在位置を取る」(Config.MapAutoCapture) の入り切り。チェックを変えるのと同じ (設定・チェックの欄・設定のファイルへの保存)。計器のパネルの上の帯の［位置自動取得］と同じ処理 (InstrumentsOverlayHub の which:"autoCapture")。受け付けたら `ok:true`、変わったかは `state` の `autoCapture` で見る。
    - 【決定 (担当)】`state` の知らせに `autoCapture` (真偽の値。今の設定) を足す。アプリのチェックで変えた時も流れる。計器のパネルへの知らせ `{type:"overlays"}` にも `autoCapture` を足し、パネルからの操作は `{type:"overlayControl", which:"autoCapture", on}`。
    - 【決定 (担当)】Stream Deck は入り切りのボタン「位置自動取得」(`com.batake321.scmultitool.autocapture`。入 = 緑の絵)。小型端末は升の操作の名前 `app.autocapture` (「位置自動取得」。分類「アプリ」で、ゲームのテレメトリが無い時も一覧に出す)。押すと今の `autoCapture` の逆を `autocapture.set` で送り、灯は入 = 緑 (INSTR の `_act`)。
  - `subscribe` `{topics:["instruments","state"]}` → 以後 `{"event":"instruments", data:<計器の API の平らな JSON>}` (変わった時。間は最短 100 ms 程度【決定 (担当)】つながりごとに 100 ms ごとに値を見て、変わった時だけ送る。subscribe した時は今の値を 1 回送る。変わったかの見方は計器の API の WebSocket と同じ (server.fpsExact・person.radiation の細かい揺れだけでは送らない)) と `{"event":"state", overlays:{heading,surface,ore}, stream, afk, telemetry, dangerHoldMs, autoCapture}` (変わった時。dangerHoldMs は hello と同じ値で、設定を変えた時も流れる。autoCapture は 2027-01-03 に足した)
  - `minimap.render` `{w, h, format:"jpeg"|"png", quality?, panX?, panY?}` → `{format, data:<base64>}`。窓が出ていなくても描く。
    - (2027-01-02 のピンチ・フリック) `panX`・`panY` は整数 (絵の px)。地図の中身を右・下へずらす量で、無い・0 なら今までと同じ。窓のミニマップをマウスで右・下へ引いた時 (PanBy) と同じ意味 (星系図は平らにずらし、地表の地図は球を回す。QT の自動の合わせ・QT の後の見方を出している時は、窓と同じくそれを終えた見方でずらす)。【決定 (担当)】ずらしはその 1 枚の絵だけに使い、描いた後に絵の地図の見方を元に戻す (次の頼みの panX・panY は、ずらし無しの見方から数える)。窓・設定・［マップ］タブの見方は書き換えない。窓のミニマップはずらさない。
    - 【決定】(親の問い「ミニマップの絵を描く時に、窓のミニマップと共有している物 (SurfaceNav.MeNow・MapPanel.ComputeQt・同じ入力の答えの覚え) へ書き込む所をこのままにしますか？」への答え「このまま」) この 3 種類は窓のミニマップと共有のまま使う。窓・設定・［マップ］タブの見方は書き換えない (アプリの担当が直した)。
- 画面の部品に触る物は、アプリの UI のスレッドで呼ぶ。

### 5.2 小型端末のプラグイン ⇔ ESP32 (USB の COM と WiFi で同じ中身)

- 【決定 (親)】枠: `0xA5 0x5A` + 種類 (1 バイト) + 長さ (4 バイト、little endian) + 中身 + CRC32 (4 バイト、中身の)。
- 【決定 (親)】種類:
  - `0x01 HELLO` (端末→PC): JSON `{board, fw, w, h, touch:true}` 【決定 (親)】(2027-01-02 の端末ごとの設定の指示から) `id` (基の MAC、小文字の 16 進 12 桁) を足す: `{board, fw, w, h, touch:true, id}`
  - `0x02 CONFIG` (PC→端末): JSON `{mode:"instruments"|"minimap", layout:<計器パネルの配置>, font:"S"|"M"|"L"}`
  - `0x03 INSTR` (PC→端末): JSON (計器の API の平らな JSON)
  - `0x04 IMAGE` (PC→端末): JPEG (ミニマップ。端末の画面の大きさ)
  - `0x05 INPUT` (端末→PC): JSON `{mode:"instruments"|"minimap"}` など (画面のタッチで切り替えた時)
  - `0x06 WIFI` (PC→端末、USB の時だけ): JSON `{ssid, pass, host, port}` を端末が覚える
  - `0x07 PING` / `0x08 PONG`
- 【決定 (親)】WiFi: プラグインが PC で TCP を待ち受け、端末がつなぎに来る。PC の番地と待ち受けの番号は、USB でつないだ時に WIFI で端末に覚えさせる。【決定 (担当)】待ち受けの番号は 48135 (タブで変えられる。WIFI の port もこの番号)。全部の番地 (0.0.0.0) で待ち受ける (はじめは Windows のファイアウォールの許しを聞かれる事がある)。新しい端末がつないで来たら、前のつなぎを切ってそちらに替える。見つけ方の足し (UDP の知らせ) はしない。PC の番地が変わった時は、USB でつないで WIFI を送り直す。
- 【決定】(親の問い「WiFi の待ち受けに合言葉を足しますか？」への答え「足さない」) WiFi の待ち受けに合言葉は付けない。
- 【決定 (担当)】(2027-01-02 の作り直し) 待ち受けは 1 つのまま、何台でもつないでおける (上の「新しい端末がつないで来たら、前のつなぎを切ってそちらに替える」は、同じ id の端末の時だけにした)。WiFi で来た端末は HELLO の `id` で端末の設定に結びつける (3 節)。端末が USB の口に出すデバッグの文 (枠と枠の間のテキストの行) は、プラグインが枠の外のバイトから拾ってタブに出す (3 節の「端末のログ」)。
- 【決定 (担当)】(2027-01-02 のピンチ・フリック) プラグインの側: INPUT の zoom は minimap.zoom を呼ぶ。pan は端末ごとの panX・panY に足し込んで minimap.render の panX・panY で頼む。どちらも受けたら 1 秒を待たずに次の絵を頼む。詳しくは 3 節の「ミニマップの指の操作」。
- 【決定 (担当)】(2027-01-02 の車両・船舶と歩行・操作) プラグインの側: CONFIG は `{mode, layouts:{ship, foot}, font, dangerHoldMs}` (dangerHoldMs が届いていなければ 3000)。INSTR は端末ごとに `_screen`・`_act` を足す。INPUT `{action}` は action.trigger。詳しくは 3 節。
- 【決定 (担当)】(2027-01-02 の長押しの操作) プラグインの側: CONFIG の操作の升に、アプリの actions.list の holdable が true の操作だけ `holdable:true` を付ける (actions.list を取った時に覚える)。INPUT `{action, holdMs}` の holdMs (0〜4294967295 の整数。それ以外・無い時は付けない) があれば、action.trigger に `{name, holdMs}` で渡す (アプリの ControlApi.cs の action.trigger は holdMs を 0 以上の整数 (uint) で受ける)。
- 【決定 (担当)】USB の速さは 921600 (8N1・流れの制御なし)。COM を開く時は DTR・RTS を入れない (書き込みの回路で端末がリセットされないように)。
- 【決定 (担当)】ミニマップの絵: 前の絵を端末へ送り終えてから 1 秒おいて、次を頼む (minimap.render)。JPEG の質は 60。大きさは HELLO の w・h (まだ無ければ機種の表の w・h)。
- 【決定 (担当)】CRC32 は zlib の crc32 と同じ (多項式 0xEDB88320・初期値 0xFFFFFFFF・最後に反転。"123456789" で 0xCBF43926)。CRC32 も little endian。
- 【決定 (担当)】PING・PONG: PC は 2 秒ごとに PING を送り、端末は PONG を返す (端末からの PING には PC が PONG を返す)。6 秒、正しい枠が 1 つも届かなければ「端末の返事がありません」と出し、WiFi はつなぎを切る (端末がつなぎ直す)。USB は切らずに、返事の無い間は 2 秒ごとに読みかけを捨てて頭 (A5 5A) を探し直す (長さの壊れた枠で待ち続けないため)。USB の書き込みは 5 秒で時間切れにする。
- 【決定 (親)】(担当の【Todo】への答え) USB で HELLO を取り逃がさないため、端末は CONFIG を受けるまでの間、PING を受けるたびに PONG と一緒に HELLO も返す。CONFIG を受けた後は PONG だけ。計器パネルの配置の形は、上のプラグインの形にファームウェアを合わせる (ファームウェアの担当へ伝えた)。
- 【決定 (担当)】端末の側 (ファームウェア): USB は機種により USB-UART の口 (UART0) か、チップの USB (USB Serial/JTAG) の口 (両方ある機種は両方で受ける)。USB の口に PC がつながっていない間は 2 秒ごとに HELLO を出す。WiFi は WIFI で覚えた host:port (port が無ければ 48135) へ端末から TCP でつなぎ、つないだら HELLO を出す。つなげない時は 3 秒おきにつなぎ直す。USB の口に 6 秒の間に正しい枠が来ている間は TCP につながない (つないでいれば切る)。WIFI は TCP から来た物は受けない。覚えた物 (ssid・pass・host・port・最後の CONFIG) は NVS に残す。CRC32 は中身が空なら 0。受ける枠の長さの上限は 画面の幅×高さ×2 バイト (256 KB より小さければ 256 KB)。超える枠は捨てて頭を探し直す。
- 【決定 (担当)】HELLO の id は esp_efuse_mac_get_default の 6 バイトを `%02x` で 12 桁にした物 (起動時に 1 回読む)。
- 【決定 (担当)】(利用者「シリアルでデバッグ情報を出してないのも良くない」) 端末はデバッグの文 (ESP_LOG の INFO 以上。ESP-IDF の部品の文も含む) を、テキストの行として USB の口 (UART0 と USB Serial/JTAG。両方ある機種は両方、USB Serial/JTAG は PC が口を開いている時だけ) へ出す。WiFi (TCP) へは出さない。esp_log_set_vprintf で出し先を替え、枠を送るのと同じ口ごとの tx の鍵を取ってから書く (枠の途中に混ざらない。枠を書いている途中に同じ糸で出た文は、その口へは出さない)。文の中の 0x20〜0x7E・タブ・改行のほかのバイトは '?' にする (文に 0xA5 0x5A が出ない)。1 行 319 バイトまで。形は ESP-IDF の既定 (`I (時刻) 名: 文`)。出す主な文: 起動 (機種・fw・id・画面・タッチ・リセットの訳・空きメモリ・受ける枠の上限・USB の口・絵の場所 2 つと JPEG の作業の場所の確保の成否 (USB の口へ文を出し始めた後に出す))・口の active / inactive の替わり・CONFIG と IMAGE を受けた (大きさ)・JPEG の読み取り (get_image_info と decode の返り値 (esp_err の名)・大きさ・かかった ms)・LVGL へ出した・枠の CRC の誤り・長すぎて捨てた・メモリが無くて捨てた・UART の受けのあふれ・WiFi (設定を受けた・IP・切れた訳の番号)・TCP (つないだ・つなげない errno・切った)。WiFi のパスワードは出さない。ブートローダーの文は今までどおり出さない。

- 【決定】(親の問い「受ける枠の長さの上限 (画面の幅×高さ×2 バイト、256KB より小さければ 256KB) を残しますか？ 外しますか？」への答え「残す」) 端末の受ける枠の長さの上限は残す。

- 【決定 (親)】(上の「シリアルでデバッグ情報を出してないのも良くない」) 端末は、デバッグの文をテキストの行で、PC とつないでいる USB の口へ、枠と枠の間に出す (枠の途中には混ぜない。WiFi には出さない)。プラグインは、USB で受けた枠の外の文を、タブに端末ごとのログとして出す (COM はプラグインが開いているため)。

- 【決定】(上の答え) 端末のミニマップは、ピンチで縮尺、フリック (ドラッグ) でずらす。縮尺はアプリの minimap.zoom (窓のミニマップと同じ縮尺) を使う。計器パネルとミニマップの切り替えは、画面を触る事ではなく、画面左上のアイコンで行う。
- 【決定 (親)】INPUT に `{"zoom":1|-1}` (1 = 広く、-1 = 狭く。minimap.zoom の dir と同じ) と `{"pan":{"dx":<int>,"dy":<int>}}` (絵の px で指が動いた量。地図は指に付いて動く) を足す。ピンチの 1 段は、指の間の比が窓のミニマップの縮尺の 1 段の倍率に達した時 (新しい閾値は作らない)。1 段は指の間の比 2 倍 (窓の縮尺の表 1-2-5 の、隣の段の倍率のうち小さい方)。ずらしは端末ごとにプラグインが持ち (panX・panY を足し込む)、端末がミニマップに切り替わった時に 0 に戻す。minimap.render に任意の `panX`・`panY` (絵の px。地図の中身を右・下へずらす量) を足す。指の操作の後は、1 秒を待たずに次の絵を頼む。
- 【決定 (担当)】(2027-01-02 のピンチ・フリック) 端末の側: zoom は、2 本の指の間が基準の 2 倍以上で -1、1/2 以下で 1 を送り、基準を取り直す。pan の dx・dy は、前にタッチを読んだ時からの指の動き (画面の px × 絵を縮めて出している倍率) で、0 の時は送らない。INPUT は 1 つに 1 つの操作 (`{"zoom":..}` か `{"pan":{..}}` か `{"mode":..}`)。詳しくは 4 節。

- 【決定】(上の答え) 計器パネルの配置は、機種ごとに「車両・船舶」と「歩行」の 2 つ。自動で切り替える。升には値のほかにテレメトリの操作も置け、押すと送る。状態が分かる操作は、状態の表示を兼ねる。
- 【決定 (親)】移植元は計器のパネル (wwwroot/instruments.html): 画面の切り替えはパネルと同じ判定 (操縦席にいる時は車両・船舶、それ以外は歩行。パネルの handle の `receiving && (piloting === true || pilotSeat === true)`。地上車の運転席は piloting が false のため pilotSeat も見る。担当が移植元を読んで直した)。操作の状態は、パネルの灯の表 (LAMPS・POWER_LAMPS・SETTING_LAMPS・STATE_LAMPS の act と of、色 ANN_LAMP・DEP_LAMP) をそのまま移す。危険な 4 つは dangerHoldMs 押し続けた時だけ送る (パネルと同じ)。置く操作は、アプリの actions.list の機能ごとの分け方 (Stream Deck と同じ) からタブで選ぶ。
- 【決定 (親)】つなぎの形: CONFIG の `layout` を `layouts: {"ship": <配置>, "foot": <配置>}` に替え、`dangerHoldMs` を足す。升は値 `{key, x, y, w, h, label, unit}` か操作 `{action, x, y, w, h, label, danger?:true}`。INSTR に、プラグインが `_screen: "ship"|"foot"` と `_act: {<操作の名前>: {"c": "green"|"yellow"|"red"|"", "flash": bool, "t": "<状態の文>"}}` (状態の分かる操作だけ。値が届いていなければ c を "" 、t を "—") を足す。端末は押された操作を INPUT `{"action": "<名前>"}` で送る (危険な操作は端末で dangerHoldMs 押し続けた時だけ。押している間は残りの秒を出す)。プラグインは action.trigger {name} で送る。
- 【決定 (担当)】(2027-01-02 の車両・船舶と歩行の配置・操作の升) 端末の側: layouts に無い方は既定の配置。_screen は "foot" の時だけ歩行。_act の c が green・yellow・red のほか ("" を含む) は消灯。INPUT は `{"action":"<名前>"}`。長押しの操作 (CONFIG の升の `holdable:true`。danger でなく _act に無い時) は `{"action":"<名前>","holdMs":<ミリ秒>}` (押していた長さ。離した時に送る)。詳しくは 4 節。
- 【決定 (親)】(上の長押し) CONFIG の操作の升に `holdable:true` (長押しの操作の時) を足す: `{action, x, y, w, h, label, danger?:true, holdable?:true}`。INPUT に `{"action":"<名前>","holdMs":<ミリ秒>}` (長押しの操作。パネルと同じ条件・同じ測り方)。

### 5.3 ESP32 のアプリの中の分け方

- 【決定 (親)】`board/<機種>/` に、その機種の LCD・タッチ・バックライト・ピンの初期化だけを置き、共通の部分 (つなぎ・計器パネル・ミニマップ・LVGL の表示) は `board_init()` が返す `esp_lcd_panel_handle_t`・`esp_lcd_touch_handle_t` (と画面の大きさ) だけを使う。機種を足す時は `board/<機種>/` を 1 つ足し、ビルドの設定で選ぶ。
- 【決定 (担当)】LVGL の版・計器パネルの配置の形 (タブで変えられる JSON)。LVGL は 9.3.0 (esp_lvgl_port 2.8.0)。配置の形は 3 節のプラグインの形 `{cols, rows, cells:[{key, x, y, w, h, label, unit}]}` (親の決め直し)。cols×rows の升目 (各 16 まで) を画面に等分し、cells (64 まで) を置く。升目の外に出る分は升目の中に縮める。label と「値 unit」を出す (unit が % の時は詰める)。値は、無い・null は「--」、真偽は「入」「切」、数は小数 2 桁まで (末尾の 0 は省く)、数の並びは空白でつなぐ。字の大きさは、値の字の高さ = 画面の短い辺 × S 0.075・M 0.10・L 0.14、名前の字 = その 0.45 倍 (12 以上)。
- 【決定 (担当)】`board_t` には、panel・touch・大きさのほかに、LVGL へ画面をつなぐ方法 (bus: SPI/i80・RGB・MIPI-DSI、io、swap_bytes) と、PC とつなぐ USB の口 (link_uart・link_uart_tx・link_uart_rx・link_usb_serial_jtag) を足した (機種で違うため。共通の部分は機種のピンや IC を知らないまま)。機種はビルドの設定 `-DBOARD=<機種>` で選ぶ。同じ機種の作り分け (P4 の石の版) は `-DBOARD_VARIANT=<名>` (board\<機種>\sdkconfig.defaults.<名>)。部品の版の記録は機種ごとの dependencies.lock.<機種>。

## Todo

- 【Todo】cl-dns の担当のセッション (一覧に無い)。ファームウェアと esptool を置く口の形。
- 【Todo】手元に無い機種 (LILYGO・M5Stack) は実機で試せない。

## 変更履歴

- 2027-01-02: 作成 (利用者の指示の原文)。
- 2027-01-02: Stream Deck のプラグインは、できるなら HTTP などではなく直接の通信にする (利用者の追加の指示)。
- 2027-01-02: Stream Deck の公開の方法を調べる・操作を機能ごとに分ける (分け方は親の勧め)・タッチ付きだけ・Amazon の売れ筋を対応にしてファームウェアはサーバーから落とす・ESP32-S3-Touch-LCD-7B を対応・Discord の文に対応機種とリクエストの案内 (利用者の追加の指示)。
- 2027-01-02: 親の問い 5 つへの答えを入れ、つなぎの形 (名前付きパイプ・端末との枠) と ESP32 のアプリの分け方を決めた。状態を実装中にした。
- 2027-01-02: アプリ本体の担当が、知らせの間 (5.1 の subscribe。100 ms ごとに見て変わった時だけ送る) を決めた。
- 2027-01-02: 利用者の用意した機種は 2 つ (答え「2つでいい」)。対応は 4 機種。
- 2027-01-02: 小型端末のプラグインの担当が、3 節 (作り・機種の表・配置の形・タブ・設定・サーバーの上の置き方・書き込み) と 5.2 (待ち受けの番号・USB の速さ・ミニマップの間隔と質・CRC32・PING) を決めた。
- 2027-01-02: hello の返事と state の知らせに dangerHoldMs (危険な操作を押し続けるミリ秒) を足した (利用者の答え「3秒ルールで」。親の足し)。
- 2027-01-02: Stream Deck の担当が、危険な操作の押し続けの移し方を決めた。マルチアクションの中の扱いを Todo にした。
- 2027-01-02: 利用者の答え「1 足さない / 2 このまま」を入れた (WiFi の待ち受けの合言葉・ミニマップの絵の共有の書き込み)。
- 2027-01-02: ファームウェアの担当が、4 節 (作り・画面・ESP32-P4 の石の版)・5.2 (端末の側)・5.3 (LVGL の版・配置の形・board_t に足した物) を決めた。
- 2027-01-02: 利用者の答え「1 残す / 2 更新して。流していい」を入れた (枠の長さの上限・ESP-IDF の更新)。chip_id の結果を書いた。
- 2027-01-02: 利用者の P4 (COM5) の石の版 v1.3 を書いた。
- 2027-01-02: 利用者の「COM4 7B」を書いた。
- 2027-01-02: 7B の COM4 の結果、ESP-IDF v5.5.7 への更新、P4 の v1.x と v3.x の石の違いを書いた。
- 2027-01-02: 利用者の答え「1 ア」(P4 を石の版で 2 つに分け、タブで選ぶ) と、index.json の鍵を書いた。
- 2027-01-02: 小型端末のプラグインの担当が、ESP32-P4 の石の版でファームウェアを選ぶ作り (boards.json の firmwareByRevision・esptool v5 の chip-id の「Chip type:」の行から読む・読めなければ書かない) を 3 節に書いた。
- 2027-01-02: ファームウェアの担当が、ESP-IDF 5.5.7 でのビルドと、P4 の石の版 v1.x 向け・v3.x 向けの作り分け (4 節・5.3) を書いた。
- 2027-01-02: 7B の COM4 が読めなかった原因 (スライドスイッチ UART1/UART2。利用者が見つけた) と、読んだ結果を書いた。
- 2027-01-02: 利用者の指示「README にも書かないといけない」(7B のスライドスイッチ) を入れた。
- 2027-01-02: 7B のスライドスイッチの位置 (利用者の答え「1 にした」= UART1) を書いた。
- 2027-01-02: 利用者の指示「端末の機種で IF 悪い…com 指定での書き込みは分けないと」を入れ、端末ごとの設定・書き込みの欄の分け方・HELLO の id を決めた。
- 2027-01-02: 試しで、4B が計器パネルは出るがミニマップが「ミニマップを待っています」のまま (タブに赤い字は出ていない。利用者の報告)。【Todo】原因。
- 2027-01-02: 利用者の指示「シリアルでデバッグ情報を出してないのも良くない」を入れ、出し方を決めた。
- 2027-01-02: 利用者の指示「画面で WiFi / COM Wifi が繋がってるかわからないと」を入れた。
- 2027-01-02: 利用者の指示「com / Wifi 接続状態はアイコンと色で」を入れた。
- 2027-01-02: ファームウェアの担当が、HELLO の id・デバッグの文・つなぎのアイコン・4B のミニマップが出ない件の原因と直し・7B の切れの直し (4 節・5.2) を書いた。
- 2027-01-02: 小型端末のプラグインの担当が、端末ごとの設定と書き込みの欄を分けた作り直し (端末の追加・消す・WiFi の id の結びつけ・結びつかない端末の扱い・前の設定からの移し方・端末のログ 500 行) を 3 節と 5.2 に書いた。
- 2027-01-02: 端末のログの上限 (端末ごとに 500 行・改行の無い 1000 バイトで区切る。担当が決めた) を利用者に聞き、答え「それでいい」で決定。
- 2027-01-02: ピンチ・フリックと左上のアイコン (利用者の答え「1 一緒でよい / 2 左上にアイコン」) と、INPUT・minimap.render の足しを決めた。
- 2027-01-02: 利用者の指示「CST816Sはピンチ無し」を入れた (LILYGO T-Display-S3 Touch はピンチ無し、フリックだけ)。
- 2027-01-02: ピンチの 1 段を、指の間の比 2 倍に決めた (親。窓の縮尺の段は 1-2-5 で ×2 と ×2.5 が混じり、端末は今の段を知らないため、小さい方)。
- 2027-01-02: 小型端末のプラグインの担当が、端末のピンチ (INPUT zoom → minimap.zoom)・フリック (INPUT pan → 端末ごとの panX・panY を minimap.render へ)・指の操作の後は待たずに次の絵を頼む作りを 3 節と 5.2 に書いた。
- 2027-01-02: アプリの担当が、minimap.render の panX・panY (窓のマウスのずらしと同じ意味。その 1 枚だけずらす) を作り、5.1 に書いた。
- 2027-01-02: ファームウェアの担当が、端末のピンチ・フリック・左上の切り替えのアイコン・機種ごとの指の本数・送る量の見積もり (4 節・5.2) を書いた。
- 2027-01-02: 利用者の答え「計器パネルは車両船舶と歩行の2種類。自動切換え / 操作も入れて、状態がわかるものは状態表示を兼ねる感じで。」を入れ、移植元と CONFIG・INSTR・INPUT の足しを決めた。
- 2027-01-02: 利用者の答え「1 残してみて / 2 要らん書き方。そもそも書かなくていい / 3 作る」を入れた (左上のアイコンの押している間の色と押せる範囲の広げは残す。ファームウェアの README の「ビルドだけ確かめました」の行は消す。端末のテレメトリの操作を作る)。
- 2027-01-02: 利用者の指示「完成したら新しい 5.1.0 として出して」を入れた。サーバーの登録の道具 (server_common.ps1 の Send-ScmtPut) が置ける所は plugins/<Id>/<版> と feature-codes だけで、smallterm/ を置く口は無い (サーバーの担当のセッションに頼めていない)。
- 2027-01-02: 小型端末のプラグインの担当が、計器パネルの車両・船舶と歩行の 2 つの配置 (自動の切り替えの _screen)・升の操作 (タブで置く・INPUT action → action.trigger)・操作の状態 (_act。パネルの灯の表を移した)・CONFIG の layouts と dangerHoldMs を 3 節と 5.2 に書いた。
- 2027-01-02: ファームウェアの担当が、車両・船舶と歩行の 2 つの配置と操作の升 (色・点滅・危険な操作の押し続け) を作り、4 節・5.2 に書いた。利用者の答え「残してみて」で、左上のアイコンの押している間の色と押せる範囲の広げを決定にした。
- 2027-01-02: 画面の切り替えの判定を、移植元のパネルの実物 (piloting か pilotSeat) に合わせて書き直した。
- 2027-01-02: 小型端末のプラグインの担当が、長押しの操作 (CONFIG の holdable・INPUT の holdMs を action.trigger へ) を 5.2 に書いた。
- 2027-01-02: 利用者の答え「1 直す / 2 OK」を入れた (危険な操作の升の縁をパネルと同じ黄と黒の縞にする。試しの時のアプリの閉じ・開き直しは親が行ってよい)。長押しの操作は、パネルと同じく押していた長さ (holdMs) を送る (親が移植元に合わせて決めた)。
- 2027-01-02: 長押しの操作の holdMs (親の決め。パネルと同じ条件・測り方)・危険な操作の升の縞の縁 (利用者の答え「直す」) をファームウェアに入れ、4 節・5.2 に書いた。README の計器パネルの説明を今の作りに合わせた。
- 2027-01-02: 利用者の指示「5.1.0 出して」「WiFi のパスワードが毎回入れ直しなのは直して」を入れた。パスワードは DPAPI (CurrentUser) で暗号化して settings.json に覚える (親)。
- 2027-01-02: 利用者の指示「WiFi のパスワードが毎回入れ直しなのは直して」を入れ、小型端末のプラグインの担当が、パスワードを DPAPI で暗号化して覚え、タブを開いた時に欄へ入れる作りを 3 節に書いた。
- 2027-01-02: 区切りの検証の指摘を 2 つ直した。Stream Deck のボタンに VTOL の様子を出す (パネルの状態の灯 STATE_LAMPS の depLamp('vtol') と同じ。小型端末の Lamps.cs と同じ)。小型端末のプラグインで、アプリとのつなぎが切れた直後に頼んだ時の例外を、つながっていない時と同じ扱いにする (ミニマップの送りが止まらないように)。小型端末のプラグインは 1.0.1 で登録した。ファームウェア 1.0.0 と esptool 5.7.0 をサーバーに登録した。
- 2027-01-02: 利用者の指示「起動に ESP のつなぎを毎回やるのもどうにかしてほしい」を入れ、小型端末のプラグインが、［つなぐ］でつないだ端末を覚えて起動の時につなぐ (USB で開けない時は 3 秒おきにつなぎ直す) 作りを 3 節に書いた (1.0.2)。
- 2027-01-02: 利用者の指示「エージェントが作ってみて」「シールド・スタスタ・武器・LandingGear・VTOL なども」「アイコン欲しい」と答え「それで進めて」を入れ、Stream Deck のボタンの絵・プラグインのアイコンを描いた絵に差し替え、テレメトリのボタンが操作ごとの絵を出す作りを 2 節に書いた。
- 2027-01-02: 利用者の報告「船舶のると steam deck はじめ電源オフなのに上に緑のバーがついてる気がする」を受け、Stream Deck のテレメトリのボタンの電源・スラスター・シールドの様子を、警告の灯 (warn.pwr・thr・shld) からパネルの電源の灯と同じ ship.power (powerplants・engines・shieldGenerators。入 = 緑、切 = 消灯と灰色の絵) に変えた。利用者の答え「よい」で、ON だけ・OFF だけの操作 (42 個) にも切替と同じ様子を出す。Stream Deck のプラグイン 1.0.2。ビルドのみ確認、動作未検証。
- 2027-01-03: 利用者の報告「起動時やハンガーから出た後などではやはり電源が上に緑のバーの付いた入った状態になっている。乗ったときに一度電源を調べるのが良いが、テレメトリで出てこないなら仕様とする。」を受けて調べた。アプリのログでは、2027-01-02 23:08:09 に操縦席に着いた時、ゲームのテレメトリの電源 (VehiclePowerState の powerplants) が初めから「入」で来ていた。その 10 秒後に v_power_toggle を送っても「入」のままで、切り替わらなかった。公式 SDK の電源の値は 9 つの bool だけで、ほかに電源の入り切りを知らせる値は無い。このため、利用者の指示どおり仕様とする (Stream Deck はテレメトリの値をそのまま出す)。
- 2027-01-03: 利用者の指示「現在位置の自動取得は、ON OFF を計器パネル(アプリでも web でもStream Deck でも ESP32でも)で可能なようにしてください。」を入れ、操作の口の `autocapture.set` と `state` の `autoCapture`、計器のパネルの［自動位置］、Stream Deck のボタン (プラグイン 1.0.3)、小型端末の升 `app.autocapture` (プラグイン 1.0.3) を 5.1 に書いた。ビルドのみ確認、動作未検証。
- 2027-01-03: 親の問い「名前は、今のまま場所ごとに違ってよいですか？」(計器のパネルは［自動位置］、Stream Deck は「現在位置の自動取得の入り切り」、小型端末は「現在位置の自動取得」だった) への利用者の答え「同じにしろ。長すぎるのは良くない。位置自動取得がいい」を入れ、3 つの名前を「位置自動取得」にそろえた (計器のパネルの英語の画面は Auto location のまま)。その後の「差し替えでいい」「面倒だから新しい版でいい」で、アプリ 5.1.3・Stream Deck のプラグイン 1.0.4・小型端末のプラグイン 1.0.4 として出す。機能の中身は変えていない。
