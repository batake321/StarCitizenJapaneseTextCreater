# StarCitizenMultiTool プラグインの仕様

StarCitizenMultiTool (Star Citizen の Windows 用の補助アプリ。以下「アプリ」) のプラグインを作るための仕様です。このファイル 1 つを AI に渡せば作れるように書いてあります。

- プラグインは、アプリとは別のプロセスで動く Windows の exe です。作る言葉は問いません。
- 設定タブの「プラグイン」で［有効］にすると、アプリが exe を起動します。
- アプリの機能とゲームの値は、アプリの Web サーバーの口 (HTTP と WebSocket。この PC の `localhost`) から使います。

プラグインも解除コードを利用可能です。詳細は Discord でお問い合わせください。（連絡先を知ってる方限定）

| 使える物 | アプリの版 |
|---|---|
| `plugin.json`・環境変数・下の「API」 | v5.0.9 から |
| ［有効］［無効］とアプリと一緒の起動、音声認識の口、読み上げの入切の口、契約・放射線の値 | v5.0.10 から |
| アプリに足すタブ、Whisper の共通の設定 | v5.0.11 から |
| MCP のサーバー (`/mcp`)、プラグインの会話の `mcp`・`operate`、ほかのプラグインの口への取り次ぎ (`/api/plugins/`) | v5.0.16 から |

## AI への頼み方

このファイルを AI に渡して、次のように頼みます。`<…>` を書き換えてください。

```
渡したファイルは、StarCitizenMultiTool のプラグインの仕様です。この仕様のとおりに、次のプラグインを作ってください。

- 名前: <プラグインの名前>
- する事: <例: 水素燃料が 20% を切ったら、声で知らせる>
- 画面: <アプリのタブに出す / 自分の窓を出す / 画面は無し>

決まり:
- C# (.NET 10、net10.0-windows) で、「見本」のプロジェクトを元に作る。
- 仕様に書いていない口・欄・動きを、あると決めて書かない。
- 仕様の「守る事」を全部守る。
- 終わったら、ビルドのしかた、Plugins のフォルダに置く物、試し方を書く。
```

AI が作った物は、「試し方」の順に確かめます。直す時は、出た文や様子をそのまま AI に見せます。

## 守る事

1. フォルダの直下に `plugin.json` を置き、`exe` を相対パスで書く。
2. つなぎ先は環境変数 `SCMT_API_URL`・`SCMT_WS_URL` から取る。ポートを決め打ちにしない。
3. アプリの Web サーバーが止まっていても落ちない。間を空けてつなぎ直す。
4. 値は `null` の事がある。ゲームが動いていない・船に乗っていない時も落ちない。
5. 設定とデータは、プラグインのフォルダでなく `%LOCALAPPDATA%\StarCitizenJapaneseTextCreater\PluginData\<名前>\` に置く。
6. AI に答えさせる時は `/api/plugin/chat` を使う (`/api/chat` は、アプリのチャットと会話が混ざる)。
7. ゲームへの操作は、人がボタンを押した時に 1 回だけ送る。
8. 窓の無い exe は、`/stop` で終わり、`SCMT_APP_PID` のプロセスが終わったら自分も終わる。
9. タブのページ・設定の画面とその口は、`SCMT_TAB_KEY` の合わない要求を断る。
10. API のキーなどの秘密は、プラグインのフォルダに書かず、画面やログに出さない。

## 見本 (船の速度をタブに出す)

外の部品を使わない、C# の 3 つのファイルです。アプリには .NET 10 Desktop Runtime が要るので、使う人の PC にはもう入っています。作る人の PC には .NET 10 SDK が要ります。

`plugin.json`

```json
{
  "name": "速度の見本",
  "version": "1.0.0",
  "author": "作者",
  "description": "船の速度をタブに出します。",
  "exe": "MyPlugin.exe",
  "tab": "速度の見本"
}
```

`MyPlugin.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <Version>1.0.0</Version>
  </PropertyGroup>
  <ItemGroup>
    <None Include="plugin.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>
</Project>
```

`Program.cs`

```csharp
using System.Diagnostics;
using System.Net;
using System.Text;
using System.Text.Json;

// アプリが渡すつなぎ先
string Env(string name) => Environment.GetEnvironmentVariable(name) ?? "";
var api = Env("SCMT_API_URL") is { Length: > 0 } url ? url : "http://localhost:8099";
var (port, key) = (Env("SCMT_TAB_PORT"), Env("SCMT_TAB_KEY"));
if (port == "" || key == "") return;     // アプリから起動していない

var stop = new CancellationTokenSource();
var text = "まだ値がありません";

// 1. アプリの API から、計器の値を 0.5 秒ごとに読む
_ = Task.Run(async () =>
{
    using var http = new HttpClient();
    while (true)
    {
        try
        {
            using var doc = JsonDocument.Parse(await http.GetStringAsync(api + "/api/instruments"));
            var ship = doc.RootElement.GetProperty("ship");     // 船に乗っていなければ null
            text = ship.ValueKind == JsonValueKind.Object && ship.GetProperty("speed").ValueKind == JsonValueKind.Number
                ? $"{ship.GetProperty("name").GetString()}: {ship.GetProperty("speed").GetInt32()} m/s" : "船に乗っていません";
        }
        catch (Exception) { text = "アプリの Web チャットサーバーにつながりません"; }
        await Task.Delay(500);
    }
});

// 2. アプリが落ちたら、自分も終わる
if (int.TryParse(Env("SCMT_APP_PID"), out var pid))
    _ = Task.Run(async () =>
    {
        try { await Process.GetProcessById(pid).WaitForExitAsync(); } catch (ArgumentException) { }
        stop.Cancel();
    });

// 3. タブに出すページと、止める口
const string Page = """
    <!DOCTYPE html><html lang="ja"><meta charset="utf-8">
    <style>:root{color-scheme:light dark} body{font:24px "Yu Gothic UI",sans-serif;padding:20px}</style>
    <div id="text"></div>
    <script>
    const key = new URLSearchParams(location.search).get('key');
    setInterval(async () => {
      const r = await fetch('/text', { headers: { 'X-Key': key } });
      document.getElementById('text').textContent = await r.text();
    }, 500);
    </script></html>
    """;
using var listener = new HttpListener { Prefixes = { $"http://localhost:{port}/" } };
listener.Start();
stop.Token.Register(listener.Stop);
while (!stop.IsCancellationRequested)
{
    HttpListenerContext c;
    try { c = await listener.GetContextAsync(); } catch (Exception) { break; }
    var (path, res) = (c.Request.Url!.AbsolutePath, c.Response);
    bool page = path == "/" && c.Request.QueryString["key"] == key, allowed = c.Request.Headers["X-Key"] == key;
    if (!page && !allowed) res.StatusCode = 403;
    else
    {
        res.ContentType = (page ? "text/html" : "text/plain") + "; charset=utf-8";
        res.OutputStream.Write(Encoding.UTF8.GetBytes(page ? Page : path == "/text" ? text : ""));
    }
    res.Close();
    if (allowed && path == "/stop") stop.Cancel();
}
```

ビルドは `dotnet build -c Release`。`bin\Release\net10.0-windows\` の中身が、プラグインのフォルダに置く物です。
自分の窓を出す時は、csproj に `<UseWPF>true</UseWPF>` か `<UseWindowsForms>true</UseWindowsForms>` を足し、`plugin.json` の `tab` を消します。

## 試し方

1. アプリの設定タブの「Web チャットサーバー」で［サーバー起動］を押します。
2. 「プラグイン」の［フォルダを開く］で開いた所に、フォルダを 1 つ作り、ビルドした中身を置きます。
3. ［読み直す］を押し、［有効］を押します。`tab` があれば、アプリにタブが増えます。
4. ゲームの値を使う物は、ゲームの中で見ます。設定タブの「ゲームのテレメトリ」を［ON］にしておきます。
5. 値は、ブラウザで `http://localhost:8099/api/instruments` を開いても見られます (`8099` は設定の HTTP ポート)。
6. ［無効］を押すと止まるか、アプリを閉じると一緒に止まるかを見ます。
7. 直した物を入れ替える時は、［無効］を押して止めてから、中身を置き換えます。

## 置き場所

```
%LOCALAPPDATA%\StarCitizenJapaneseTextCreater\Plugins\<プラグインのフォルダ名>\
    plugin.json
    (起動する exe と、それが使うファイル)
```

- アプリの設定タブの「プラグイン」の［フォルダを開く］で `Plugins` のフォルダが開きます (無ければアプリが作ります)。
- その下に、プラグインごとにフォルダを 1 つ作って中身を置きます。フォルダ名がプラグインを見分ける名前になります。
- 一覧から［ダウンロード］した物も、ここに入ります。手で置いた物も、［読み直す］か設定タブを開き直すと一覧に出て、有効・無効と削除ができます。
- 新しい版への入れ替えと［削除］では、このフォルダが丸ごと入れ替わる・消えます。設定やデータは、プラグインのフォルダの外 (`%LOCALAPPDATA%\StarCitizenJapaneseTextCreater\PluginData\<名前>\` など) に置いてください。アプリはそこに触れません。

## plugin.json

UTF-8 の JSON です。`//` のコメントと、最後の `,` は書いてあっても読めます。欄の名前の大文字・小文字は問いません。

```json
{
  "name": "表示する名前",
  "version": "1.0.0",
  "author": "作者",
  "description": "一覧に出す説明",
  "exe": "bin\\MyPlugin.exe",
  "args": ["--api", "{apiUrl}"],
  "tab": "タブの名前",
  "settings": "/settings",
  "open": true
}
```

| 欄 | 要るか | 中身 |
|---|---|---|
| `name` | 任意 | 一覧に出す名前。無ければフォルダ名を出します |
| `version` | 任意 | 版。一覧に出し、新しい版が出たかを比べます。`1.2`〜`1.2.3.4` の数字だけで書いてください |
| `author` | 任意 | 作者。一覧に出します |
| `description` | 任意 | 説明。一覧の名前の下に出します |
| `exe` | 必須 | 起動する exe。プラグインのフォルダからの相対パスで書きます。`C:\...` のような書き方と、フォルダの外 (`..\`) は使えません |
| `args` | 任意 | 起動の引数。文字列の配列で、1 つが引数 1 つです (空白を含んでもそのまま 1 つで渡ります)。下の置き換えができます |
| `tab` | 任意 | アプリに足すタブの名前 (v5.0.11 から)。下の「タブ」 |
| `settings` | 任意 | 設定の画面のパス (v5.0.13 から)。`/` で始めます。下の「設定のタブ」 |
| `open` | 任意 | `true` なら、設定のタブの［開く］で `POST /open` を送ります (v5.0.13 から)。下の「設定のタブ」 |

`plugin.json` が無い・読めない・`exe` が無いときは、一覧にその訳を出し、［有効］を押せなくします。

## 有効と無効 (起動と停止)

- ［有効］を押すと、すぐ `exe` を起動し、次からはアプリの起動と一緒に起動します (［自動起動］の Web サーバーが動いた後)。ダウンロードした直後は無効です。
  作業フォルダはプラグインのフォルダです。
  コンソールの exe はコンソールの窓が出ます (アプリは窓を隠しません。標準出力も読みません)。
- 1 つのプラグインは同時に 1 つだけ起動します。同じ exe がアプリの外で起動されて動いているときは「動いています (アプリの外で起動)」と出し、有効にしても起動しません。
- ［無効］を押すと止めて、次からは起動しません。止めるのはアプリが起動した物だけで、窓があれば閉じるように頼み、3 秒で終わらなければ、プロセスとその子のプロセスを終わらせます。
  窓の無い exe は、すぐに終わらせます。終わる前に片付けが要るときは、窓を閉じられた時に片付けるように作ってください。
- アプリを閉じるときは、アプリが起動したプラグインを同じやり方で止めます (5 秒まで待ちます)。アプリの外で起動した物は止めません。
- プラグインが自分で終わったときは、一覧が「有効・止まっています」になります。もう 1 度動かすには、［無効］［有効］の順に押します (次のアプリの起動でも動きます)。

## タブ (v5.0.11 から)

`plugin.json` に `tab` を書くと、有効な間、アプリにその名前のタブが出ます。タブの中身は、プラグインが出すページです。

- アプリは、起動するたびに空いているポートと鍵を決めて、環境変数 `SCMT_TAB_PORT`・`SCMT_TAB_KEY` で渡します。`tab` の無いプラグインには渡しません。
- プラグインは `http://localhost:<ポート>/` で受け、アプリは `http://localhost:<ポート>/?key=<鍵>` を開きます。ページがまだ出せない間、アプリは 0.5 秒ごとに開き直します。
- 鍵の合わない要求は断ってください (ほかのプログラムやブラウザのページから使われないように)。ページの中からの要求には、ヘッダーなどで鍵を付けます。
- 止める時、アプリはまず `POST http://localhost:<ポート>/stop` を、ヘッダー `X-Key: <鍵>` を付けて送ります。3 秒以内に自分で終わってください。終わらなければ、ほかのプラグインと同じやり方で終わらせます。窓の無い exe でも、これで片付けができます。
- 窓の無い exe は、アプリが落ちて `/stop` が来ないと残り続けます。`SCMT_APP_PID` のプロセスの終わりを待って、自分で終わってください。
- タブは WebView2 です。明るい・暗いは `prefers-color-scheme` でアプリに合います。ほかのサイトへは移れません。新しい窓で開く `https://` のリンクは、既定のブラウザで開きます。
- タブの見出しの × で、タブを閉じられます (v5.0.13 から)。閉じてもプラグインは止まりません。設定のタブの［開く］、プラグインの［無効］［有効］、またはアプリの起動し直しで、また出ます。

## 設定のタブ (v5.0.13 から)

プラグインの設定の画面は、アプリの設定のタブとして出します。

- `plugin.json` に `settings` (設定の画面のパス。例 `/settings`) を書くと、プラグインの一覧に［設定］が出ます。プラグインがアプリから起動されて動いている間だけ押せます。
- ［設定］を押すと、アプリに「<名前> の設定」のタブが足され、`http://localhost:<ポート>/settings?key=<鍵>` を出します。ポートと鍵は、上の「タブ」と同じ `SCMT_TAB_PORT`・`SCMT_TAB_KEY` です (`tab` が無くても、`settings` か `open` があれば渡します)。
- 設定のタブも、見出しの × で閉じられます。プラグインを無効にすると消えます。
- 設定のタブの上には［開く］があります。
  - `tab` のあるプラグインは、閉じたタブをまた出して、そのタブに移ります。
  - `open` が `true` のプラグインは、`POST http://localhost:<ポート>/open` を、ヘッダー `X-Key: <鍵>` を付けて送ります。プラグインは自分の主な画面 (窓) を出して、前に出してください。出せたら 200 を返します。アプリは、送る前にプラグインのプロセスが窓を前に出せるように許します。
  - `tab` と `open` の両方がある時は、`tab` のほうを使います。
  - どちらも無いプラグインは、［開く］を押せません。
- 設定の画面は、そのページの中で保存してください (アプリは保存のボタンを出しません)。設定の値は、決まりの 5 の場所に置きます。
- 設定の画面にも、API のキーやトークンを送らないでください。保存してあるかだけを出し、書いた時だけ変えます。
- `settings` は `/` で始まり、`//` で始まらず、`?`・`#`・`\`・空白を含まない物だけ使えます。違う時は［設定］を出しません。

## Whisper の設定 (共通)

PC の中の音声認識 (Whisper) のモデルは、アプリの設定タブの「プラグイン」と、プラグインで同じ設定を使います。どこで変えても全部に効きます。

- 設定は `%LOCALAPPDATA%\StarCitizenJapaneseTextCreater\PluginData\Whisper\settings.json` です。使う時に毎回読んでください。

  ```json
  { "Model": "small-q5_1" }
  ```

  ファイルが無い時は `small-q5_1` です。`Model` は `base`・`small-q5_1`・`small`・`medium-q5_0`・`large-v3-turbo-q5_0` のどれかです。
- 書く時は、同じフォルダの別の名前のファイルに書いてから、名前を変えて置き換えます。
- モデルは、隣の `models\ggml-<Model>.bin` です。whisper.cpp の ggml の形で、[ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) の同じ名前のファイルです。
- モデルが無ければ、プラグインがダウンロードします。`<ファイル名>.part` を排他で開いて書き、終わったら名前を変えます。開けない時は、ほかのプラグインがダウンロードしているので待ちます。

## つなぎ先の受け取り方

起動するときに、次の環境変数を付けます。

| 環境変数 | 中身 | 例 |
|---|---|---|
| `SCMT_API_URL` | アプリの Web サーバー (http)。この PC から使う形 | `http://localhost:8099` |
| `SCMT_WS_URL` | WebSocket | `ws://localhost:8099/ws` |
| `SCMT_HTTP_PORT` | 設定の HTTP ポート | `8099` |
| `SCMT_HTTPS_PORT` | HTTPS のポート (動いていれば動いているポート、無ければ設定の値) | `8100` |
| `SCMT_WEB_SERVER_RUNNING` | 起動した時に Web サーバーが動いていたら `1`、止まっていたら `0` | `1` |
| `SCMT_APP_VERSION` | アプリの版 | `5.0.8` |
| `SCMT_PLUGIN_DIR` | プラグインのフォルダ | `C:\Users\...\Plugins\MyPlugin` |
| `SCMT_TAB_PORT`・`SCMT_TAB_KEY` | タブ・設定の画面を出すポートと鍵 (`plugin.json` に `tab`・`settings`・`open` のどれかがある時だけ) | `51234`・英数字 |
| `SCMT_APP_PID` | アプリのプロセスの番号 (同じく、`tab`・`settings`・`open` のどれかがある時だけ) | `12345` |

`args` の中の次の文字は、起動するときに置き換えます。

| 書く文字 | 置き換わる中身 |
|---|---|
| `{apiUrl}` | `SCMT_API_URL` と同じ |
| `{wsUrl}` | `SCMT_WS_URL` と同じ |
| `{httpPort}` | `SCMT_HTTP_PORT` と同じ |
| `{httpsPort}` | `SCMT_HTTPS_PORT` と同じ |
| `{pluginDir}` | `SCMT_PLUGIN_DIR` と同じ |

- Web サーバーは、アプリの設定タブの「Web チャットサーバー」の［サーバー起動］(か［自動起動］) で動きます。
  プラグインの起動では Web サーバーを起動しません。`SCMT_WEB_SERVER_RUNNING` が `0` のときや、つながらないときは、少し待ってからつなぎ直してください。
- ホスト名は `localhost` のまま使ってください。`/api/my/` で始まる個人のデータは、この PC から、Host が `localhost`・`127.0.0.1`・`[::1]` のときだけ返ります。

## API (アプリの Web サーバーの口)

プラグイン用に足した口は、会話を分けたチャットの口 (下の「AI (プラグイン用のチャットの口。会話を分ける)」)・音声認識の口 (「音声認識 (プラグイン用)」)・本体の読み上げの入切の口 (「本体の読み上げの入切」)・MCP のサーバー (「MCP のサーバー」)・ほかのプラグインの口への取り次ぎ (「ほかのプラグインの口へ取り次ぐ」) です。ほかは今ある口をそのまま使います。下の `{API}` は `SCMT_API_URL` です。

### AI

- `GET {API}/api/backends` — 使える AI の一覧と声の設定。
  ```json
  { "backends": [ { "Name": "...", "Model": "...", "Type": "Claude", "SupportsSkills": false } ],
    "voicevoxSpeakerId": 1, "voicevoxSpeedScale": 1.0, "voicevoxSpeakerEngine": "" }
  ```
  `backends` は、アプリの AI の設定のうち、API キーがある物と Ollama です。
  `voicevoxSpeakerEngine` は `""` (VOICEVOX) か `"AivisSpeech"` です。
- `POST {API}/api/chat` — 本文 `{ "message": "質問" }`、返り `{ "response": "答え" }`。
  AI は、アプリの［チャット］タブで選んでいる物を使います。
- WebSocket (`SCMT_WS_URL`) で `{ "type": "chat", "text": "質問", "backend": { "name": "...", "model": "..." } }` を送ると、
  `backend` に `/api/backends` の `Name`・`Model` で選んだ AI で答えます (アプリの AI の設定に無い組み合わせはエラーの文が返ります)。
  答えは `{ "type": "message", "text": "...", "isUser": false }` で届きます。
  `consult` (配列)・`verify`・`skills` も送れます (下の `POST {API}/api/plugin/chat` と同じ形)。

AI の口について知っておくこと:
- `/api/chat` と WebSocket の `chat` は、アプリの［チャット］タブ・Web チャットと同じ会話の履歴を使います。
  質問と答えは［チャット］タブと、開いている WebSocket の全員 (Web チャットの画面やほかのプラグイン) に流れます。
- WebSocket の答えには、どの質問への答えかを示す番号はありません。届いた順に受け取ります。
- WebSocket では、ほかに `{ "type": "typing", "status": "..." }` (考え中の表示。空の文字で終わり) と `{ "type": "clear" }` (履歴の消去) が届きます。
  `{ "type": "clear" }` を送ると履歴を消します。

### AI (プラグイン用のチャットの口。会話を分ける)

上の `/api/chat` と WebSocket の `chat` は、［チャット］タブ・Web チャットと会話が混ざります
(プラグインの質問と答えが［チャット］タブと Web チャットの画面に出て、履歴も同じになります)。
**プラグインが AI に答えさせるときは、こちらの口を使ってください。**

- 会話は、プラグインが付ける会話の名前 (`conversation`。Discord のチャンネルごとなど) ごとに分けて、アプリが持ちます。
  ［チャット］タブ・Web チャットの履歴には入りません。
- 質問と答えは、WebSocket にも［チャット］タブにも流れません (考え中の表示も出ません)。答えは、その HTTP の要求の応答でだけ返ります。
- この PC からだけ使えます: 要求元がこの PC で、Host が `localhost`・`127.0.0.1`・`[::1]` のときだけ受けます (ほかは 403)。
  `SCMT_API_URL` (`http://localhost:<ポート>`) をそのまま使ってください。
- `Origin` のヘッダーが付いた要求 (ブラウザのページから) は断ります (403)。プラグインは `Origin` を付けずに送ってください (ブラウザから知らないうちに AI が呼ばれ、キーの料金がかからないように)。

#### 質問する

`POST {API}/api/plugin/chat`、本文は UTF-8 の JSON (1 MB まで):

```json
{
  "conversation": "discord:123456789",
  "message": "質問",
  "backend": { "name": "...", "model": "..." },
  "consult": [ { "name": "...", "model": "..." } ],
  "verify": { "name": "...", "model": "..." },
  "skills": true,
  "mcp": true,
  "operate": false
}
```

| 欄 | 要るか | 中身 |
|---|---|---|
| `conversation` | 必須 | 会話の名前 (200 文字まで)。同じ名前の問いは同じ会話の続きになります。大文字・小文字も区別します |
| `message` | 必須 | 質問の文。話した人の名前を入れたいときは、プラグインが文に入れてください |
| `backend` | 任意 | 答える AI。`/api/backends` の `Name`・`Model`。省くと、アプリの［チャット］タブで選んでいる AI |
| `consult` | 任意 | 答えのあとに相談する外部の AI (配列)。書いた物だけ使います (［チャット］タブのチェックは使いません) |
| `verify` | 任意 | 検証の AI。書いたときだけ、Web チャットと同じ条件 (質問に「検証」がある・答えが足りない) で検証します |
| `skills` | 任意 | ゲームのデータを調べる道具を使うか。省くと AI が対応していれば使います (`false` で使わない) |
| `mcp` | 任意 (v5.0.16 から) | `true` の時、AI に渡す道具を、アプリの MCP のサーバー (下の「MCP のサーバー」) の `tools/list` から取り、AI が道具を使ったら `tools/call` で呼びます。道具を使うかは `skills` のとおりで、使わない時は取りません。省く・`false` の時は今までどおりです |
| `operate` | 任意 (v5.0.16 から) | `mcp` が `true` の時だけ効きます。`true` の時、ゲームへ操作を送る道具 (`send_game_action`) も AI に渡します。省く・`false` の時は、ゲームの値と操作の一覧の道具 (`get_game_status`・`list_game_actions`) だけです |

返り (200):

```json
{ "conversation": "discord:123456789", "response": "答え", "backend": { "name": "...", "model": "..." } }
```

`backend` は答えた AI です。エラーは `{ "error": "..." }` と次の状態の番号で返ります:
400 (本文の誤り・`backend`/`consult`/`verify` がアプリの AI の設定に無い)、403 (この PC の localhost からでない)、
405 (POST でない)、413 (本文が 1 MB を超える)、502 (AI の呼び出しのエラー。`mcp` が `true` で MCP のサーバーから道具を取れない時も)、503 (AI が選ばれていない・アプリの準備ができていない)。

- **`operate` は、プレイヤー本人の発言 (本人が話した・書いた頼み) を `message` に入れた時だけ付けてください。** ほかの人の発言・プラグインが自分で作った文・ゲームの値を見て作った文には付けません。
  ゲームのテレメトリの決まりで、プレイヤーに頼まれた操作は送り、頼まれていない操作を勝手に送りません。値に反応して自動で送ること、ゲームの自動化・有利になる使い方は禁止です。

- AI の答えには時間がかかります (相談・検証を付けるとさらに)。HTTP のクライアントの待ち時間は長め (数分) にしてください。
- 同じ会話への問いは、来た順に 1 つずつ答えます (前の問いの答えが出てから、それを含めて次を AI へ送ります)。違う会話は同時に答えます。
- 会話ごとに持つのは新しい方から 40 件 (質問と答えで 20 往復) です。会話は 100 個まで持ち、超えると、いちばん長く使っていない会話を消します。
- 履歴はアプリのメモリにだけ持ちます。アプリを閉じると消えます。エラーになった問いは履歴に入りません。
- 検証の結果をナレッジに自動で保存することはしません。売り場・価格の取り直しと答え直しもしません (Web チャットとの違い)。
- 「覚えて」の道具 (ナレッジへの保存) は AI に渡しません。プラグインの会話の中身がアプリのナレッジや［チャット］タブの答え待ちに混ざらないようにするためです。
- 「忘れて」の道具 (ナレッジの削除) も AI に渡しません。プラグインの会話からアプリのナレッジが変わらないようにするためです。

#### 会話を消す

`POST {API}/api/plugin/chat/clear`、本文 `{ "conversation": "discord:123456789" }` → `{ "conversation": "...", "cleared": true }`
(その会話が無かったときは `false`)。答えている最中に消すと、その答えは返りますが、履歴には入りません。

### MCP のサーバー (v5.0.16 から)

アプリの道具を、MCP (Model Context Protocol) で使える口です。プラグインのほか、この PC の MCP のクライアント (AI のアプリ) からも使えます。

- 口: `POST {API}/mcp` (`http://localhost:<HTTP ポート>/mcp`)。Streamable HTTP です。
- MCP の版は `2026-07-28` と `2025-11-25` の両方に、同じ口で答えます。
  - `2026-07-28`: 要求ごとに `_meta` (`io.modelcontextprotocol/protocolVersion`・`io.modelcontextprotocol/clientCapabilities`) とヘッダー (`MCP-Protocol-Version`・`Mcp-Method`、`tools/call` は `Mcp-Name`) を付けます。使える method は `server/discover`・`tools/list`・`tools/call` です。ほかの method は 404 (`-32601`) です。
  - `2025-11-25`: `initialize` で始めます。`notifications/initialized` (202)・`ping`・`tools/list`・`tools/call` が使えます。`initialize` の後の要求には `MCP-Protocol-Version: 2025-11-25` を付けます。
- セッション ID (`MCP-Session-Id`) は作りません。返りは、いつも 1 つの JSON (`application/json`) です。`GET`・`DELETE` は 405 です。
- この PC からだけ使えます (要求元がこの PC で、Host が `localhost`・`127.0.0.1`・`[::1]` のときだけ。ほかは 403)。`Origin` が付いていて、`localhost`・`127.0.0.1`・`[::1]` のページでない時は 403 です。認証はありません。
- `tools/list` は全部を 1 回で返します (`nextCursor` はありません)。`ttlMs` は 300000 (5 分)、`cacheScope` は `public` です。
- 道具の中の失敗 (引数の誤り・データの取得の失敗・時間切れ) は、`isError: true` の結果で返ります。無い道具は JSON-RPC のエラー `-32602` です。
- `tools/call` は、過ぎた 60 秒の間に 60 回までです (`/mcp` に来る全部の呼び出しで数えます。`/api/plugin/chat` の `mcp` の分も入ります)。
  超えた時は、道具を実行せずに、`isError: true` の結果 (文は「道具の呼び出しが多すぎます (1 分に 60 回まで)。少し待ってから使ってください。」) を返します。`tools/list` などほかの method は数えません。

道具 (`tools/list` の順):

| 道具 | 中身 |
|---|---|
| `lookup` | 船・武器・装備・アイテムの名前から、詳細・買える場所・価格をまとめて返す |
| `compare_items` | 種類全体の比較 (一番強い・おすすめ・一覧など) |
| `search_commodity` | 商品・資源の買える場所・売れる場所と価格 |
| `search_trade_routes` | 交易ルートの検索 (予算・積載量・星系で絞る) |
| `search_mission` | ミッション・契約の検索 |
| `search_wiki` | Wiki のページの中身 |
| `search_keybind` | キーバインドの検索 |
| `search_location` | ステーション・都市・拠点の施設 |
| `get_game_status` | ゲームの今の値 (`GET {API}/api/instruments` と同じ JSON。下の「計器の API」) |
| `list_game_actions` | 送れる操作の一覧 (`GET {API}/api/instruments/actions` と同じ JSON。引数 `category` で絞る) |
| `send_game_action` | 操作を 1 つ送る (`POST {API}/api/instruments/action` と同じ処理。引数は同じ本文の `name`・`holdMs`・`action`・`start`・`standUp`。`start` の `true`・`false` で AFK (アプリの放置対策) を始める・止める。`standUp` の `true` で席を立つ (ゲームの窓を前に出して Y を長押しし、元の窓に戻す。返りは `{"type":"standUpResult","sent":…,"message":…}`)。返りも同じ JSON で、`sent`・`message` (AFK は `accepted`) を見ます)。`start` の `true` だけを送った時、テレメトリで席に座っていれば、AFK を始めずに `accepted: false` と、プレイヤーへの問い (`message`。「座っているので実行しても動けません。一度立ってから実行しますか？」) を返します。`start` と `standUp` を両方 `true` にすると、席を立ってから AFK を始めます (返りは `standUpAndAfkResult`。`standUp` と `afk` にそれぞれの返り。立てなかった時は AFK を始めません)。送れなかった時 (`sent`・`accepted` が `false`、`error`、引数の誤り) は、返りに理由をプレイヤーに伝える文 (`note`) が入ります |

- 引数の形 (`inputSchema`) と説明は `tools/list` で見てください。
- `lookup` から `search_location` までは、アプリの［チャット］タブの AI が使う道具と同じです (「覚えて」「忘れて」の道具は出しません)。
- **`send_game_action` では、プレイヤーに頼まれた操作は送り、頼まれていない操作を勝手に送らないでください。** AI が自分の判断で送ること、ゲームの値を見て自動で送ることは禁止です (ゲームのテレメトリの決まり)。
  `/api/plugin/chat` では、`mcp` と `operate` が `true` の時だけ AI に渡します。

例 (`2026-07-28` の `tools/call`):

```http
POST /mcp HTTP/1.1
Host: localhost:8099
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: lookup

{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup","arguments":{"query":"Arrow"},
 "_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientInfo":{"name":"MyPlugin","version":"1.0.0"},"io.modelcontextprotocol/clientCapabilities":{}}}}
```

返り:

```json
{"jsonrpc":"2.0","id":1,"result":{"resultType":"complete","content":[{"type":"text","text":"…"}],"isError":false,"_meta":{"io.modelcontextprotocol/serverInfo":{"name":"StarCitizenMultiTool","version":"5.0.16"}}}}
```

### ほかのプラグインの口へ取り次ぐ (v5.0.16 から)

ほかのプラグインの口を、`SCMT_API_URL` だけで使うための口です。

- `{API}/api/plugins/<フォルダ名>/<残り>` に送ると、アプリが、そのプラグインの口 (`SCMT_TAB_PORT`) の `/api/<残り>` へ、ヘッダー `X-Key: <SCMT_TAB_KEY>` を付けて送り、返りをそのまま返します。
  例: `GET {API}/api/plugins/MyPlugin/status?x=1` → そのプラグインの `GET http://localhost:<ポート>/api/status?x=1`。
- メソッド・クエリ・`Content-Type`・本文をそのまま送り、返りの状態の番号・`Content-Type`・本文をそのまま返します。
- 受ける条件は上のチャットの口と同じです (この PC の `localhost` からだけ・`Origin` 付きは 403)。
- 送る本文は 1 MB までです (超えると 413)。答えは 10 分まで待ちます。
- エラー (`{ "error": "..." }`): 400 (フォルダ名が無い・`<残り>` に `.`・`..` の段や `\` がある)、403、413、502 (プラグインが答えない)、503 (そのプラグインがアプリから起動されて動いていない・`tab`・`settings`・`open` が無く口が無い)。
- 口を出す側のプラグインは、`/api/` で始まるパスで受け、上の「タブ」と同じく `X-Key` の合わない要求を断ってください。

### 音声認識 (プラグイン用)

wav を送ると、アプリの AI の設定 (API キーがある OpenAI・Gemini・Meta と、Ollama) で文字にして返します。OpenAI・Gemini・Meta の時は、音声は OpenAI か Google か Meta に送られ、キーの料金がかかります。Meta (v5.0.19) は `https://api.meta.ai/v1/asr/transcribe` に送り、`muse-voice-transcribe-1.0` で文字にします。Ollama の時は、その設定の Base URL (空なら `http://localhost:11434`) の Ollama に送り、その設定の Model で文字にします。
受ける条件は上のチャットの口と同じです (この PC の `localhost` からだけ・`Origin` 付きは 403・エラーは `{ "error": "..." }`)。

プラグイン側にもキーを持つときは、プラグインの機能にはプラグイン側のキーを使います。その時はこの口を通さず、プラグインから直接 AI の API へ送ってください (この口はアプリの側のキーだけを使います)。

#### 使える AI の一覧

`GET {API}/api/plugin/transcribe/backends` →

```json
{ "backends": [ { "name": "OpenAI", "type": "OpenAI", "model": "gpt-transcribe" },
                { "name": "Gemini", "type": "Gemini", "model": "gemini-transcribe-1" },
                { "name": "Meta", "type": "Meta", "model": "muse-voice-transcribe-1.0" },
                { "name": "Ollama", "type": "Ollama", "model": "gemma4:e2b" } ] }
```

- アプリの AI の設定のうち、種類が OpenAI・Gemini・Meta で API キーがある物と、種類が Ollama の物です (チャットで選べる AI と同じ条件。キーは返しません)。無ければ空の配列です。
- `name` は設定の Name です。同じ Name が 2 つあるときは、先にある物だけです。
- `model` は、`model` を省いたときに使う音声認識のモデルです。OpenAI・Gemini・Meta は、設定の Model (チャットと翻訳のモデル) とは別の物です。Ollama は、その設定の Model です。

#### 文字にする

`POST {API}/api/plugin/transcribe?backend=OpenAI&language=ja`、本文は wav のバイト (`Content-Type: audio/wav`。25 MB まで)。

| クエリ | 要るか | 中身 |
|---|---|---|
| `backend` | 必須 | AI の設定の Name (上の一覧の `name`) |
| `model` | 任意 | 音声認識のモデルの名前。省くと上の一覧の `model`。書いた名前はそのまま AI へ送ります |
| `language` | 任意 | 話している言葉。省くと `ja` |

返り (200):

```json
{ "text": "こんにちは", "backend": "OpenAI", "model": "gpt-transcribe" }
```

- `text` は前後の空白を除いた文字です。言葉が聞き取れなかったときは空の文字になることがあります。
- エラー: 400 (`backend` が無い・使える設定に無い、本文が wav でない)、403、405 (POST でない)、413 (25 MB を超える)、502 (AI の呼び出しのエラー。相手の状態の番号と文が入ります)。
- `language` は、OpenAI・Ollama へは書いた文字のまま送ります (`ja`・`en` など)。Gemini へは `ja` を `ja-JP`、`en` を `en-US` に直し、ほかは書いた文字のまま送ります (Gemini の表の形、例 `ko-KR` で書いてください)。Meta へは、頭の言語の符号 (`ja-JP` なら `ja`) を言語の名前に直して送ります (`ja` → `Japanese`、`en` → `English` など。Meta の資料の 25 の言語)。言語の名前 (`Japanese` など) で書いても送ります。表に無い言語の時は言語を送らず、Meta が自分で見分けます。
- Ollama は、音声を受けられるモデルでないと、Ollama のエラー (400) が 502 で返ります。
- Meta は、wav が 1 チャンネル・16 ビット PCM・16kHz か 24kHz であることを求めます (Meta の資料)。Meta の API は、dev.meta.ai で支払いの設定が要ります。Meta の文字起こしは未試験です。
- OpenAI の前からのモデル (`whisper-1`・`gpt-4o-transcribe`・`gpt-4o-mini-transcribe`) は、OpenAI の文書では 2027-02-26 に終わります。

### 本体の読み上げの入切

プラグインが、本体 (アプリの［ゲームログ］の読み上げ) と同じ事を 2 回読まないようにするための、読み取りだけの口です。条件は上のチャットの口と同じです。

`GET {API}/api/plugin/voice` →

```json
{ "enabled": true,
  "scenes": [ { "key": "到着", "label": "到着", "enabled": true },
              { "key": "喉の渇き50", "label": "喉の渇き 50% 以下（テレメトリ）", "enabled": true } ] }
```

- 一番上の `enabled` は、読み上げ全体の入切です。`scenes` は、設定タブの読み上げの表の場面の全部で、それぞれの「読む」の入切です。
- **本体がその場面を読むのは、一番上の `enabled` と、場面の `enabled` の両方が `true` のときです。** 読み上げ全体が切のときも、場面の `enabled` は表の「読む」のまま返します。
- 場面は `key` で見分けてください (`label` は画面に出す名前で、変わることがあります)。
- 設定が変わっても知らせは流れません。読む前に、または間を空けて取り直してください。
- 返すのは設定です。VOICEVOX・AivisSpeech が動いていなくて実際には読めない時も、入なら `true` です。精錬の通知は場面の表に無いので入りません。
- v5.0.13 から、場面に `text` (今読む文。文を書いていない場面は、決まった文がそのまま入ります) と `default_text` (決まった文) も入ります。

#### 本体の読み上げの設定を変える (v5.0.13 から)

プラグインの設定の画面から、本体の読み上げの設定を変えるための口です。変えた値は本体の設定に保存され、本体の［ゲームログ］の読み上げの表にもすぐ出ます。条件は上のチャットの口と同じです。

`POST {API}/api/plugin/voice`、本文 (JSON):

```json
{ "enabled": true,
  "scenes": [ { "key": "到着", "enabled": false },
              { "key": "喉の渇き50", "text": "水を飲んでください" } ] }
```

- どの欄も省けます。書いた欄だけ変えます。`enabled` は読み上げ全体、`scenes` は場面ごと (`key` は GET の `key`) です。
- `text` を空にすると、決まった文 (`default_text`) に戻ります。300 文字まで。`scenes` は 100 個まで。
- 返りは GET と同じ形 (変えた後の設定) です。
- エラー: 400 (本文が JSON でない・知らない `key`・形が違う)、403、409 (本体が受け付けない時。アプリを閉じている途中など)、503 (本体の画面の用意がまだの時)。
- 場面の声 (話者) は変えません。

### 本体の読み上げを、プラグインの声で読む

本体が読み上げる文 (［ゲームログ］の読み上げの全部の場面と精錬の通知) を、本体の代わりにプラグインの声で読むための口です。条件は上のチャットの口と同じです。

`GET {API}/api/plugin/voice/next?wait=<秒 1〜25。省略時 10>` →

```json
{ "items": [ { "text": "到着しました", "scene": "到着" } ] }
```

- 本体が読む文が来るまで、`wait` の秒だけ待って返します。来なければ `items` は空です。返ったら、すぐにまた呼んでください。
- **プラグインがこの口で待っている間と、返ってから 5 秒の間は、本体は自分で鳴らさずに、文をこの口へ回します。** 呼ぶのをやめて 5 秒たつと、本体が自分で読みます。読まない時 (声を切っている時など) は呼ばないでください。
- 受け取られずにたまった文は 3 つまでで、超えると古い物から捨てます。回されてから 15 秒を過ぎた文は返しません。
- `scene` は読み上げの場面の表示名です (精錬の通知は「精錬」)。外のアプリへの読み上げ (設定の出力先) は、この口とは別に今までどおり呼ばれます。出力先が「外のアプリだけ」の時は、この口には来ません。
- 本体の読み上げを入にした場面の文だけが来ます (入切は上の口のとおり)。

### 声 (VOICEVOX・AivisSpeech)

アプリの設定の VOICEVOX・AivisSpeech の URL へ中継します (VOICEVOX と同じ形の API)。
Web チャットの画面と同じく、次の 2 回で wav が取れます。

1. `POST {API}/api/voicevox/audio_query?text=<文>&speaker=<話者 ID>` → 返りの JSON (必要なら `speedScale` を `/api/backends` の `voicevoxSpeedScale` に替える)
2. `POST {API}/api/voicevox/synthesis?speaker=<話者 ID>`、本文に 1. の JSON (`Content-Type: application/json`) → wav

AivisSpeech は `/api/voicevox/` を `/api/aivisspeech/` に替えます。どちらを使うかは `/api/backends` の `voicevoxSpeakerEngine` で決まります。
`audio_query` の `text` には、アプリの設定の「読みの言いかえ」が当たります。
話者の一覧は `GET {API}/api/voicevox/speakers`・`GET {API}/api/aivisspeech/speakers` です。

#### 本体の声を変える (v5.0.27 から)

プラグインの画面から、本体の声 (`/api/backends` の `voicevoxSpeakerId`・`voicevoxSpeakerEngine`) を変えるための口です。変えた声は本体の設定に保存され、本体の設定タブの「VoiceVox 話者ID」の欄にもすぐ出ます。条件は上のチャットの口と同じです。

`POST {API}/api/plugin/voice/speaker`、本文 (JSON。1 MB まで):

```json
{ "speakerId": 3, "engine": "" }
```

- `speakerId` は話者 ID (整数。要ります)。上の話者の一覧の `styles` の `id` です。一覧にある番号かは確かめません。
- `engine` は `""` (VOICEVOX) か `"AivisSpeech"` です。省くか `null` のときは VOICEVOX です。
- 返り (200) は、変えた後の声 `{ "speakerId": 3, "engine": "" }` です。
- エラー: 400 (本文が JSON でない・`speakerId` が無い・`engine` が違う)、403、405 (POST でない)、413 (1 MB を超える)、409 (本体が受け付けない時。アプリを閉じている途中など)、503 (本体の画面の用意がまだの時)。
- 速度 (`voicevoxSpeedScale`) と、［ゲームログ］の読み上げの声 (既定の声・場面ごとの声) は変えません。

#### 本体の声の速度を変える (v5.0.28 から)

プラグインの画面から、本体の声の速度 (`/api/backends` の `voicevoxSpeedScale`) を変えるための口です。変えた速度は本体の設定に保存され、本体の設定タブの「VoiceVox 速度」のスライダーにもすぐ出ます。条件は上のチャットの口と同じです。

`POST {API}/api/plugin/voice/speed`、本文 (JSON。1 MB まで):

```json
{ "speedScale": 1.2 }
```

- `speedScale` は速度 (数。要ります)。0.1 きざみに丸め、0.5〜2.0 の外は断ります (設定タブのスライダーと同じ範囲)。
- 返り (200) は、変えた後の速度 `{ "speedScale": 1.2 }` です。
- エラー: 400 (本文が JSON でない・`speedScale` が無い・範囲の外)、403、405 (POST でない)、413 (1 MB を超える)、409 (本体が受け付けない時。アプリを閉じている途中など)、503 (本体の画面の用意がまだの時)。

### ゲームのデータ・個人のデータ (読み取りだけ)

すべて GET です。DB には書き込みません。

- 返りは JSON です。一覧は `{ "total": 全体の件数, "count": 返した件数, "items": [ … ] }`、詳細は `{ "record", "name", "text" }`。`format=html` で HTML になります。
- 一覧には `limit` (1 以上) と `offset` (0 以上) を付けられます。付けなければ全件です。
- 項目の名前は、アプリの中のデータの項目名のままです。作る時は、実際に呼んで返りを見て決めてください。
- エラーは `{ "error": "…" }`: 400 (引数の誤り)、403 (個人のデータをこの PC 以外から)、404 (見つからない)、405 (GET 以外)、503 (データがまだ無い。交易は、アプリの交易タブで価格を読み込んだ後に使えます)。

| パス | 中身 | 応答の形 | 主な引数 |
|---|---|---|---|
| `/api` | API の一覧 | 一覧 (`path`・`description`・`parameters`・`personal`) と `formats` | |
| `/api/search` | 詳細タブの検索 (星系・場所・お店・資源・品目) | 一覧 (`total` は見つかった候補の数) | `q` 名前、`limit` 品目の候補の最大件数 (1〜1000。既定 40) |
| `/api/detail` | 詳細タブの詳細 (品目・資源・お店・場所・星系) | 詳細 | `record` (必須) |
| `/api/ships` `/api/ship-weapons` `/api/ship-gear` | 詳細タブの分類「船舶」「船舶武器」「船舶装備」 | 一覧 | `kind` 種類、`size` サイズ (`3` か `S3`)、`name` 名前の一部 |
| `/api/personal-weapons` `/api/personal-gear` `/api/ores` | 詳細タブの分類「個人武器」「個人装備」「鉱石」 | 一覧 | `kind`、`name` |
| `/api/shops` `/api/stations` `/api/systems` | 詳細タブの分類「お店」「ステーション」「星系」 | 一覧 | `kind`、`name` |
| `/api/trade/commodities` `/api/trade/terminals` | 交易のコモディティ・端末 | 一覧 | |
| `/api/trade/prices` | 端末で買える物・売れる物 | `{ "terminal", "buy": 一覧, "sell": 一覧 }` (`limit`・`offset` はそれぞれに) | `terminal` 端末名 (必須) |
| `/api/trade/routes` | 交易ルートの検索 | 一覧 (`CommodityDisplayName` は画面と同じ「日本語 (英語)」) | `budget` 予算 (画面と同じ書き方: `1000000`・`1M`・`500k`・`3.5m`)・`scu` 積載量 (必須)、`buySystem` `sellSystem` (既定 全て)、`excludeOutposts` `loadingDockOnly` `excludeLowStock` (true/false)、`commodities` (カンマ区切り)、`top` (既定 20) |
| `/api/missions/categories` | 契約の分類 | 一覧 | |
| `/api/missions` | 契約の一覧 | 一覧 (`RawJson` は `raw=1` のときだけ) | `category` か `q` のどちらか一方 (`q` が空なら全部)、`raw` |
| `/api/missions/detail` | 契約の詳細と納品物 (Wikelo の契約) | 詳細と `deliverables` (`item`・`sources` 入手場所の文) | `record` (必須) |
| `/api/blueprints` | ブループリント | `record` 無し: 一覧 (BP タブの表の行)。`record` 付き: `{ "record", "total", "count", "items": [{ "item", "stockText", "haves" }], "text" }` (`text` は詳細タブの【ブループリント】の節)。品目が無ければ 404 | `record` できる品の record 名 (省略可) |
| `/api/starmap` | 星図の星系・場所 | 一覧 | |
| `/api/my/ships` | 所持船 | 一覧 | |
| `/api/my/components` `/api/my/gear` | 所持コンポーネント・所持している個人装備 | 一覧 (同じ品の行は画面と同じく 1 行にまとめた形) | |
| `/api/my/blueprints` | 所持している BP | 一覧 (`Uuid` と BP の名前 `Name`) | |
| `/api/my/hangar/pledges` `/api/my/hangar/ships` `/api/my/hangar/ccus` | Hangar の pledge・保有船・CCU | 一覧 | |
| `/api/my/loadout` | 保有船の今の装備と付け替えの候補 (装備タブの表と同じ) | 一覧 (行に `Candidates` 候補・`SelectedChoice` 今の選択) と `ship`・`name`・`record` | `ship` 保有船の InstanceKey (`/api/my/hangar/ships` の値) か `my\|所持船の Id` (必須) |
| `/api/my/gamelog` | ゲームログの残してある行 | 一覧と `broken` (読めなかった行の数) | |
| `/api/my/mining` `/api/my/ore-stock` `/api/my/commodity-trades` | 採掘の記録・鉱石の在庫・商品売買の記録 | 一覧 | |

例: `GET {API}/api/search?q=Arrow`、`GET {API}/api/ship-weapons?size=S3&limit=20`、`GET {API}/api/trade/routes?budget=1M&scu=96&buySystem=Stanton`

### テレメトリ (計器の値)

WebSocket に、ゲームのテレメトリの計器の値が変わるたびに `{ "type": "telemetry", ... }` が届きます。
`{ "type": "instrumentsHello" }` を送ると、最新の値を送り直します。
ほかにも計器のページ向けの知らせが届きます。知らない `type` は読み飛ばしてください。

計器の値だけを使う時は、下の「計器の API」の方が小さくて簡単です。

### 操作の口 (名前付きパイプ・POST /api/control) (v5.1.0 から)

Stream Deck のプラグインなどから、アプリを操作し、計器の値・様子を受ける口です。入り方は 2 つあり、中身 (頼みと返事の JSON) は同じです。

| 入り方 | 使える物 |
|---|---|
| 名前付きパイプ `\\.\pipe\SCMultiTool.Control.<Windows のユーザー名>` | 下の op の全部 |
| `POST {API}/api/control` | `subscribe` と `minimap.render` のほかの全部 |

- パイプの `<Windows のユーザー名>` は、アプリが .NET の `Environment.UserName` で作る名前です。
- パイプは、この PC の同じ Windows のユーザーからだけつなげます。同時に複数つなげます。アプリの起動で開き、アプリを閉じると切れます (Web サーバーを起動していなくても使えます)。切れたら、数秒おいてつなぎ直してください。
- `/api/control` は計器の API と同じく、同じ LAN の機器からも受けます。認証はありません。

#### 頼みと返事の形

パイプは 1 行に 1 つの JSON (UTF-8、改行 `\n` で区切る) です。`/api/control` は本文に JSON を 1 つ送ります。

| 種類 | 形 |
|---|---|
| 頼み | `{"id":1,"op":"名前", ...}` |
| 返事 (できた) | `{"id":1,"ok":true, ...}` |
| 返事 (できなかった) | `{"id":1,"ok":false,"error":"訳"}` |
| 知らせ (パイプだけ。`subscribe` の後) | `{"event":"名前", ...}` |

- 返事の `id` は、頼みの `id` と同じ数です (`/api/control` では `id` を省けます)。
- パイプの頼みは前の返事を待たずに処理するので、返事は頼んだ順とは限りません。`id` で見分けてください。返事には `id`、知らせには `event` があります。
- JSON でない・`op` が無い・知らない `op`・引数の誤りは `ok: false` です。`/api/control` の HTTP の状態は、この時 400、処理できなかった時 500、ほかは 200 です (`ok` が `false` の時も 200。訳は `error`)。

#### op の一覧

| op | 頼み | 返事 (`ok` のほか) | 同じ処理 |
|---|---|---|---|
| `hello` | `{"client":"streamdeck","version":"1.0.0"}` | `{"app":"5.1.0","proto":1,"dangerHoldMs":3000}` | (アプリのログに、つないだ相手を出します) |
| `actions.list` | | `{"telemetry":true,"actions":[{"name":"v_lights","label":"ライト","labelEn":"Lights","category":"lights_controller","categoryLabel":"ライト","categoryLabelEn":"Lights","holdable":false}]}` | 計器の API の `GET /api/instruments/actions` と同じ一覧 |
| `action.trigger` | `{"name":"v_lights"}`・`{"name":"v_ifcs_toggle_esp","holdMs":800}` | `{"sent":true,"result":"OK"}` | 計器のパネルの操作のボタン |
| `afk.set` | `{"on":true}` | | 計器のパネルの AFK のボタン |
| `overlay.set` | `{"which":"heading","on":false}` | | 計器のパネルのオーバーレイの［方位］(`heading`)・［地図］(`surface`)・［鉱石］(`ore`) |
| `stream.set` | `{"on":true}` | | 計器のパネルの［配信］ |
| `autocapture.set` | `{"on":false}` | | 計器のパネルの［位置自動取得］(［マップ］タブの「QT・着陸・ゲーム開始のときに自動で現在位置を取る」の入り切り。v5.1.2 から) |
| `minimap.zoom` | `{"dir":1}` | | 地図のオーバーレイの縮尺のキー (`1` = 広く、`-1` = 狭く) |
| `location.capture` | | | 現在位置のキー (ゲームに `/showlocation` を送って座標を取る) |
| `park.record` | | | 船を止めた位置のキー (設定タブの「船を止めた位置を覚える時」が「A: キーを押した時」の時だけ。ほかの時は `ok: false`) |
| `subscribe` | `{"topics":["instruments","state"]}` | `{"topics":["instruments","state"]}` | (パイプだけ。下の「知らせ」) |
| `minimap.render` | `{"w":320,"h":240,"format":"jpeg","quality":80,"panX":0,"panY":0}` | `{"format":"jpeg","data":"(base64)"}` | (パイプだけ。下の「ミニマップの絵」) |

- `actions.list`: ゲームのテレメトリから操作の一覧が届いていない間は、`telemetry` が `false` で `actions` が空です。`label`・`labelEn` は計器のパネルのボタンの名前 (日本語・英語。英語の名前が無い操作は `name` のまま)、`categoryLabel`・`categoryLabelEn` は計器のパネルの分類の名前 (日本語・英語。知らない分類は `category` のまま) です。
- `action.trigger`: `sent` が `true` ならゲームが受けました。受けなかった時も `ok` は `true` で、`sent` が `false`、訳が `result` に入ります (`ok` が `false` になるのは、頼みの形が悪い時だけです)。`result` はゲームの返事の訳 (計器の API の返りの `message` と同じ文) です。`holdMs` は長押しのできる操作 (`holdable` が `true`) だけに付けます。ゲームの返事を待つので、返事まで最大 5 秒ほどかかります。送った結果は、開いている計器のパネルにも、パネルのボタンを押した時と同じに出ます。
- 計器の API と同じく、自爆などの危険な操作の押し続けは見ません (届いたらすぐ送ります)。押し続けを見るなら、プラグインの側で見てから送ってください。
  計器のパネルは、自爆 (`v_self_destruct`)・緊急脱出 (`v_eject`)・緊急離席 (`v_emergency_exit`)・揮発性貨物の投棄 (`v_jettison_volatile_cargo`) を、`dangerHoldMs` (ミリ秒) 押し続けた時だけ送ります。`dangerHoldMs` は `hello` の返事と `state` の知らせに入ります (アプリの［カスタマイズ］の秒数。既定 3000)。
- `afk.set`・`overlay.set`・`stream.set`・`autocapture.set` は、受け付けたら `ok: true` を返します。変わったかは `state` の知らせで見ます。
- `location.capture`・`park.record` は、キーと同じ処理が終わってから返事をします。座標が取れたかは返事に入りません。現在位置を取っている途中に頼んだ時は、キーと同じく何もしません。

#### 知らせ (subscribe。パイプだけ)

`subscribe` で選んだ物を、変わった時に送ります。アプリは 100 ms ごとに値を見ます。`subscribe` した時は、今の値を 1 回送ります。
もう一度 `subscribe` すると選び直しになります (`"topics":[]` で止めます)。

```json
{"event":"instruments","data":{"v":1,"receiving":true, ...}}
{"event":"state","overlays":{"heading":true,"surface":false,"ore":true},"stream":false,"afk":false,"telemetry":true,"dangerHoldMs":3000,"autoCapture":true}
```

- `instruments` の `data` は、計器の API の `GET /api/instruments` と同じ JSON です。変わったかの見方は計器の API の WebSocket と同じです (`server.fpsExact`・`person.radiation` の細かい揺れだけでは送りません)。
- `state` の `overlays` はオーバーレイの入り切り、`stream` は配信の窓、`afk` は放置対策が動いているか、`telemetry` はテレメトリの操作の一覧が届いているか (`actions.list` の `telemetry` と同じ) です。`telemetry` が `true` になったら `actions.list` を読み直してください。`dangerHoldMs` は危険な操作を送るまで押し続けるミリ秒で、アプリで秒数を変えた時も届きます。`autoCapture` は［マップ］タブの「QT・着陸・ゲーム開始のときに自動で現在位置を取る」の入り切りで、アプリのチェックで変えた時も届きます (v5.1.2 から)。

#### ミニマップの絵 (minimap.render。パイプだけ)

地図のオーバーレイ (ミニマップ) と同じ物を、`w` × `h` px で描いて返します。ミニマップの窓を出していなくても描きます。

- `format` は `jpeg` か `png` (省くと `jpeg`)。`quality` は JPEG の質 (1〜100。省くと .NET の JpegBitmapEncoder の既定のまま)。
- 縮尺は、ミニマップと同じ設定の縮尺です (`minimap.zoom` で変わります)。ミニマップの窓でずらした・回した向きは絵に入りません (絵はいつも自分が真ん中)。
- `panX`・`panY` (整数。省くと `0`) は、地図の中身を右・下へずらす量 (絵の px) です。ミニマップの窓をマウスで右・下へ引いた時と同じ動きです (星系図はずらし、地表の地図は球を回します)。ずらすのはその 1 枚の絵だけで、ミニマップの窓はずらしません。次の頼みでは、ずらし無しの地図から数えます (ずらし続けるなら、プラグインの側で足し込んだ量を毎回付けてください)。
- 地の色はミニマップと同じですが、透けません (黒の上に描きます)。
- 絵を描いても、ミニマップの窓の様子は変えません。そのため、近くのステーションの見方は、ミニマップの窓が始めた時だけ絵にも出ます (窓を出していない時は出ません)。
- 字の大きさはミニマップの窓と同じです。小さな絵では字が大きく見えます。

#### つなぎ方の例 (Node.js)

```js
const net = require('net');
const sock = net.connect('\\\\.\\pipe\\SCMultiTool.Control.' + userName);   // userName: Windows のユーザー名
let buf = '';
sock.on('data', d => {
  buf += d.toString('utf8');
  let i;
  while ((i = buf.indexOf('\n')) >= 0) {
    const msg = JSON.parse(buf.slice(0, i)); buf = buf.slice(i + 1);
    if (msg.event) { /* 知らせ */ } else { /* msg.id の返事 */ }
  }
});
sock.write(JSON.stringify({ id: 1, op: 'hello', client: 'myplugin', version: '1.0.0' }) + '\n');
sock.write(JSON.stringify({ id: 2, op: 'subscribe', topics: ['state'] }) + '\n');
```

`/api/control` の例: `POST {API}/api/control`、本文 `{"op":"action.trigger","name":"v_lights"}`。

## 計器の API

計器のパネルの値を読み、パネルのボタンと同じ操作を送る口です。ESP32 などの、同じ LAN の機器からも使えます (その時は `localhost` を PC の IP アドレスに替えます)。
値は、ゲームのテレメトリを受け取れている時だけ入ります。

### 口の一覧

| 口 | 中身 |
|---|---|
| `GET {API}/api/instruments` | 今の値をまとめて 1 つの JSON で返す |
| `GET {API}/api/instruments/actions` | 送れる操作の一覧 (`?category=分類` で絞る) |
| `POST {API}/api/instruments/action` | 操作を 1 つ送る |
| WebSocket `ws://localhost:<HTTP ポート>/api/instruments/ws` | 今の値を、変わった時だけ流す。操作も送れる |

- 返りはどれも `application/json; charset=utf-8` (UTF-8。日本語は `\uXXXX` にしません)。
- 認証はありません (今の Web サーバーの口と同じ)。
- エラーは `{"error":"…"}` と HTTP の状態 (400 = 中身が違う、405 = GET と POST の取り違え)。

### つなぐ間隔の目安

- 値を読むだけなら、`GET /api/instruments` を **250〜1000 ms ごと** に読むのがいちばん簡単です。1 回の返りは、船の欄が全部入った試しの値で 1.7 KB ほど、受け取れていない時は 200 バイトほどです。
- すぐに追いたい (警告の灯をすばやく光らせるなど) なら WebSocket を使います。アプリは `ms` (既定 250 ms) ごとに値を見て、変わった時だけ 1 つ送ります。
  `ws://…/api/instruments/ws?ms=100` のように 50〜10000 の間で変えられます (範囲の外は 50 か 10000 にします)。
  飛んでいる間は速度などが毎回変わるので、ほぼ `ms` ごとに届きます。止まっていて値が変わらなければ何も届きません。
- 操作は、ボタンを押した時に 1 回だけ送ってください。ゲームの側で、短い間に送りすぎると断られます (`RATE_LIMITED`)。
- アプリが止まった・Web サーバーを止めた時は切れます。数秒おいてつなぎ直してください (計器のページは 3 秒おいてつなぎ直しています)。

### GET /api/instruments の返り

```json
{
  "v": 1,
  "receiving": true,
  "vehicle": true,
  "piloting": true,
  "pilotSeat": true,
  "ship": {
    "name": "Cutlass Black", "className": "DRAK_Cutlass_Black",
    "speed": 123, "heading": 270, "altitude": 1235, "radarAltitude": 12.3, "verticalSpeed": -1.3,
    "hydrogenFuel": 88, "quantumFuel": 100,
    "shield": 100, "shieldFaces": [100, 50, 25, 100], "hull": 97,
    "boost": 20, "boostOutput": 50, "boostActive": true, "boostLow": true,
    "landed": false, "gear": 3, "vtol": 1, "transform": null,
    "doorOpen": 2, "doorLock": 1, "lights": true,
    "mode": "SCM", "modeReady": true,
    "gimbalsLocked": true, "decoys": 12, "noise": null,
    "g": 1.3, "gMax": 4,
    "warn": { "pwr": 1, "wpn": 1, "thr": 3, "shld": 6, "cool": 2, "qdrv": 1, "radr": 1, "prox": 0, "hit": 5, "misl": 4 },
    "power": { "powerplants": true, "engines": true, "weapons": false, "coolers": true, "lifeSupport": true,
               "gravity": true, "sensors": true, "shieldGenerators": true, "shieldEmitters": true },
    "flight": { "coupled": 2, "esp": 1, "gSafe": 0, "gravityCompensation": 2, "speedLimiter": 2, "proximityAssist": 0,
                "proximityAssistLanding": 0, "stability": 2, "core": 2, "windCompensation": 0, "commandBehaviour": 0,
                "cruiseMode": 0, "spacebreakEnablesBoost": 2, "advancedHudScm": 2, "advancedHudNav": 0,
                "advancedHudLabels": 2, "coursePrediction": 0, "gSafeDisabledByBoost": 0, "lightAmplification": 2 },
    "inQt": true,
    "qt": { "state": 4, "spool": 100, "calibration": 50, "remainingSec": 13, "remainingM": 123456789 },
    "qtDestination": "Levski",
    "jumping": false, "jumpRoute": null
  },
  "person": {
    "health": 80, "oxygen": 25, "hunger": null, "thirst": null,
    "bodyTemp": 36.7, "heartRate": 72, "gravity": 1, "pressure": 0.98, "outsideTemp": 21.6, "breathable": true, "radiation": 0
  },
  "place": { "system": "Nyx", "body": "Delamar", "location": "Levski", "jurisdiction": null, "armistice": true },
  "contract": { "id": "01234567-89ab-cdef-0123-456789abcdef", "title": "荷物の配達", "giver": "Covalex Shipping", "objective": "荷物を届ける 3/5",
                "objectivesCompleted": 1, "objectivesTotal": 3, "endsAtUnixMs": 1798000000000 },
  "server": { "name": "EU:euw1b", "fps": 30, "fpsExact": 29.87 },
  "afk": { "running": true, "sending": false, "remainingSec": 62 }
}
```

(値は形を見せるための例です)

#### 値が無い時

- 欄そのものはいつも出します。値が無い時は `null` です (ArduinoJson なら `doc["ship"]["speed"].isNull()`)。
- `receiving` が `false` (ゲームのテレメトリを受け取れていない) の時は、`ship`・`person`・`place`・`contract` が `null`。
- 乗り物が無い (`vehicle` が `false`) 時は `ship` が `null`。
- `server.name` は受け取れていない時も入ります (Game.log から)。`afk` は、アプリの放置対策の様子がまだ無ければ `null`。
- 割合 (%) は 0〜100 の整数に丸めます。ふつうは 0〜100 ですが、ゲームの値のまま丸めるだけで、0〜100 に切り詰めはしません。

#### 全体

| 欄 | 型 | 中身 |
|---|---|---|
| `v` | 数 | この形の版 (今は 1。欄の形を変えたら上げます) |
| `receiving` | 真偽 | ゲームのテレメトリを受け取れている |
| `vehicle` | 真偽 | 乗り物の値がある |
| `piloting` | 真偽 | 操縦席 (砲座なども) にいる。計器のパネルはこれか `pilotSeat` が `true` の時に「船」の画面、ほかは「人物」の画面にします |
| `pilotSeat` | 真偽 | 自分の役割が操縦 (v5.0.14 から)。地上車 (MTC など) は、運転席でもゲームが乗り物の値を送らず `piloting` が `false` のままなので、こちらで見分けます。乗り物の値 (`ship`) は `null` のままです |

仲間の船に乗っていて船の仲間と共有している時は、計器のパネルと同じく、操縦している人の船の値になります。

#### ship (船)

| 欄 | 単位・型 | 中身 |
|---|---|---|
| `name` | 文字 | 船の表示名 |
| `className` | 文字 | 船のクラス名 |
| `speed` | m/s (整数) | 速度 |
| `heading` | 度 (整数 0〜359) | 方位 |
| `altitude` | m (整数) | 高度 (惑星の近くでなければ `null`) |
| `radarAltitude` | m (小数 1 桁) | レーダー高度 |
| `verticalSpeed` | m/s (小数 1 桁) | 昇降速度 (上がる時が +) |
| `hydrogenFuel` | % | 水素燃料 |
| `quantumFuel` | % | 量子燃料 |
| `shield` | % | シールド (全体) |
| `shieldFaces` | % の配列 | シールドの面。届いた数だけ: 1 つ = 全周、2 つ = 前・後、4 つ = 前・後・左・右。無ければ `null` |
| `hull` | % | 船体 |
| `boost` | % | ブースターの残り |
| `boostOutput` | % | ブースターの出力 |
| `boostActive` | 真偽 | ブースター使用中 |
| `boostLow` | 真偽 | ブースターの残りわずか |
| `landed` | 真偽 | 着陸している |
| `gear` | 番号 | ランディングギア: 1 格納・2 展開中・3 展開・4 格納中 |
| `vtol` | 番号 | VTOL (番号は gear と同じ)。計器のパネルは、この値が VTOL のモードと合わない (Pisces でずっと 3) ので VTOL の状態を出していません |
| `transform` | 番号 | 変形 (番号は gear と同じ) |
| `doorOpen` | 番号 | ドア: 1 開・2 閉 |
| `doorLock` | 番号 | ドア: 1 解錠・2 施錠 |
| `lights` | 真偽 | ライト。テレメトリは消灯の時に何も送らないので、アプリが点灯を一度も受けていない船は `null` |
| `mode` | 文字 | `"NAV"`・`"SCM"`・`"STEALTH"` (分からなければ `null`) |
| `modeReady` | 真偽 | モードの切り替えが終わっている (`false` = 切り替え中。パネルは黄の点滅) |
| `gimbalsLocked` | 真偽 | ジンバル固定 |
| `decoys`・`noise` | 数 | 対抗手段 (デコイ・ノイズ) の数 |
| `g`・`gMax` | G (小数 1 桁) | 今の G と、これまでの最大 |
| `warn` | 下の表 | 警告の灯 10 個 |
| `power` | 真偽 9 つ | 電源の入切 (動力・推進・武器・冷却・生命維持・重力・センサー・シールド発生・シールド放射) |
| `flight` | 灯の段 | 飛行の設定 (下の表) |
| `inQt` | 真偽 | 量子トラベル (QT) 中 |
| `qt.state` | 番号 | QT の状態: 1 OFF・2 待機・3 準備中 (スプール・キャリブレーション)・4 QT 中・5 クールダウン |
| `qt.spool`・`qt.calibration` | % | スプール・キャリブレーション |
| `qt.remainingSec` | 秒 (整数) | QT の残り時間 (QT 中だけ) |
| `qt.remainingM` | m (整数) | QT の残り距離 (QT 中だけ) |
| `qtDestination` | 文字 | QT の目的地 |
| `jumping` | 真偽 | ジャンプ中 |
| `jumpRoute` | 文字 | ジャンプの行き先 (「A - B」) |

計器のパネルは、QT 中のランディングギアを「格納」と同じ見た目で出しています (`gear` はゲームの値のまま返します)。

##### warn (警告の灯) の番号と、計器のパネルの灯の色

| 番号 | 意味 | パネルの灯 |
|---|---|---|
| 0 | 分からない | 消灯 |
| 1 | 正常 (NOMINAL) | 緑 |
| 2 | 切 (OFF) | 消灯 |
| 3 | 軽い警告・点滅 | 黄の点滅 |
| 4 | 軽い警告 | 黄 |
| 5 | 重い警告・点滅 | 赤の点滅 |
| 6 | 重い警告 | 赤 |

欄: `pwr` 電源・`wpn` 武器・`thr` スラスター・`shld` シールド・`cool` 冷却・`qdrv` 量子ドライブ・`radr` レーダー・`prox` 近接・`hit` 被弾・`misl` ミサイル (パネルの名前はゲームと同じ略号 PWR・WPN・THR・SHLD・COOL・QDRV・RADR・PROX・HIT・MISL)。

##### flight (飛行の設定) の灯の段

| 値 | パネルの灯 |
|---|---|
| 2 | 緑 (入れていて働いている、または入) |
| 1 | 黄 (入れているが今は働いていない) |
| 0 | 消灯 |

欄: `coupled` CPLD・`esp` ESP・`gSafe` G-SAFE・`gravityCompensation` 重力補正・`speedLimiter` 速度制限・`proximityAssist` 近接アシスト・`proximityAssistLanding` 着陸アシスト・`stability` 安定・`core` IFCS・`windCompensation` 風の補正・`commandBehaviour` コマンド・`cruiseMode` クルーズ・`spacebreakEnablesBoost` SB でブースト・`advancedHudScm` 詳細 HUD (SCM)・`advancedHudNav` 詳細 HUD (NAV)・`advancedHudLabels` HUD ラベル・`coursePrediction` 進路予測・`gSafeDisabledByBoost` ブーストで G-SAFE 切・`lightAmplification` 光増幅。
`spacebreakEnablesBoost` から後の欄は入切だけなので、2 (入) か 0 (切) です。

#### person (人物)

| 欄 | 単位・型 | 中身 |
|---|---|---|
| `health`・`oxygen`・`hunger`・`thirst` | % | 体力・酸素・空腹・喉の渇き (今の値 ÷ 最大。最大が無ければ `null`) |
| `bodyTemp` | 小数 1 桁 | 体温 (ゲームの値のまま。パネルも単位を付けていません) |
| `heartRate` | 整数 | 心拍 |
| `gravity` | 小数 2 桁 | 重力 |
| `pressure` | 小数 2 桁 | 気圧 |
| `outsideTemp` | 小数 1 桁 | 外の気温 |
| `breathable` | 真偽 | 呼吸できる空気 |
| `radiation` | 小数 | 周りの放射線 (ゲームの `ambient_radiation_rate` のまま。丸めません)。まわりの環境の値が無ければ `null` |

#### contract (追跡中の契約)

mobiGlas で追跡している契約です。追跡していなければ `null` です。仲間の船に乗っている時も、自分の契約です。

| 欄 | 型 | 中身 |
|---|---|---|
| `id` | 文字 | 契約の定義の番号 (同じ契約なら、受け直しても同じ)。無ければ `null` |
| `title` | 文字 | 契約の題 |
| `giver` | 文字 | 依頼主の名前。無ければ `null` |
| `objective` | 文字 | 今の目標の文 (画面の目標の一覧のいちばん上)。出ている目標が無ければ `null` |
| `objectivesCompleted` | 整数 | 見えている目標のうち、終わった数 |
| `objectivesTotal` | 整数 | 見えている目標の数 (進行中と終わった物) |
| `endsAtUnixMs` | 整数 | 期限 (UTC の UNIX 時刻のミリ秒)。期限の無い契約は `null` |

- 文字はゲームの表示の言語のままです。
- `endsAtUnixMs` は 32 ビットの整数に入りません (ArduinoJson なら `long long` で読んでください)。残りの時間は、機器の側で今の時刻との差を取ってください。
- 契約を追跡し始めた直後は、詳しい中身がまだ届いていないことがあります。その間は文字と期限が `null`、数が 0 です。契約の中身が変わった時も、新しい中身が届くまでは前の中身です。

#### place (場所)・server・afk

| 欄 | 中身 |
|---|---|
| `place.system`・`body`・`location` | 星系・星・場所 (表示名。無ければゲームの内部名) |
| `place.jurisdiction` | 管轄区域 |
| `place.armistice` | 休戦ゾーンの中 |
| `server.name` | 入っているサーバー (例 `AUS:apse2a`) |
| `server.fps` | サーバー FPS (整数) |
| `server.fpsExact` | 丸める前のサーバー FPS (小数)。無ければ `null` |
| `afk.running` | アプリの放置対策 (AFK) が動いている。パネルは動いている間、AFK のタイルを黄色にします |
| `afk.sending` | 今キーを送っている |
| `afk.remainingSec` | 次に送るまでの秒 (切り上げ。動いていなければ `null`) |

計器のパネルの「交戦ログ」はこの API には入れていません。

### 操作を送る

#### POST /api/instruments/action

本文は JSON で、計器のページがアプリの WebSocket へ送る知らせと同じ形です。`type` は省けます (欄から決めます)。

| 送る物 | 本文 | パネルのどのボタンか |
|---|---|---|
| 操作 1 つ | `{"name":"v_lights"}` | 操作のボタン・灯のボタン (警告・電源・状態・飛行の設定)・左の欄から置いたボタン |
| 長押しの操作 | `{"name":"v_ifcs_toggle_esp","holdMs":800}` | 長押しのできる操作 (一覧の `holdable` が `true`)。`holdMs` は押していた長さ (ms)。パネルは離した時に押していた長さで送ります |
| ランディングギア | `{"action":"landingGear"}` | ランディングギアのタイルの［出し入れ］ |
| VTOL | `{"action":"vtol"}` | VTOL のタイルの［VTOL 切替］ |
| AFK を始める・止める | `{"start":true}`・`{"start":false}` | AFK のタイルのボタン |
| 席を立つ | `{"standUp":true}` | (パネルにボタンはありません。v5.0.17) ゲームの窓を前に出して Y を長押しし、元の前面の窓に戻します |

本文が空の時は URL の引数から読みます (同じ名前): `POST {API}/api/instruments/action?name=v_lights`、`?name=v_ifcs_toggle_esp&holdMs=800`、`?action=landingGear`、`?start=true`。
ESP32 の HTTPClient なら `http.POST("")` で送れます。

返り (HTTP 200):

```json
{"type":"triggerActionResult","name":"v_lights","sent":true,"message":"OK","messageEn":"OK"}
{"type":"gameActionResult","action":"landingGear","sent":false,"message":"ランディングギア: 送れません (つながっていません)","messageEn":"Landing Gear: cannot send (not connected)"}
{"type":"afkControlResult","start":true,"accepted":true}
{"type":"standUpResult","sent":true,"message":"席を立つ: Y の長押し (1500 ms) を送りました","messageEn":"Stand up: sent Y hold (1500 ms)"}
```

- `sent` が `true` ならゲームが受けました。`false` の時の訳は `message` (日本語)・`messageEn` (英語)。ゲームの返事を待つので、返りまで最大 5 秒ほどかかります。
- ゲームが断った時の主な文: 知らない操作 (`UNKNOWN_ACTION`)・今はその操作の割り当てが効いていない (`MAP_INACTIVE`)・送りすぎ (`RATE_LIMITED`)・長押しできない操作 (`HOLD_NOT_ALLOWED`)・送れない操作 (`FILTERED`)。
- AFK は `accepted` が `true` なら受け付けました (アプリの［ゲームログ］の放置対策を始める・止める)。始まったか・止まったかは `GET /api/instruments` の `afk.running` で見ます。
- 送った結果は、開いている計器のパネルにも、パネルのボタンを押した時と同じに出ます。

##### 計器のパネルのボタンの操作の名前 (よく使う物)

| パネルの灯・ボタン | 操作の名前 |
|---|---|
| ランディングギア (GEAR) | `v_toggle_landing_system` (`{"action":"landingGear"}` と同じ操作) |
| VTOL | `v_vtol_toggle` (`{"action":"vtol"}` と同じ操作) |
| PWR・WPN・THR・SHLD | `v_power_toggle`・`v_power_toggle_weapons`・`v_power_toggle_thrusters`・`v_power_toggle_shields` |
| ジンバル固定 | `v_weapon_gimbals_state_toggle` |
| ドア | `v_toggle_all_doors` |
| ライト | `v_lights` |
| モード (NAV/SCM) | `v_master_mode_cycle` |
| 変形 | `v_transform_cycle` |
| CPLD・ESP・G-SAFE | `v_ifcs_vector_decoupling_toggle`・`v_ifcs_toggle_esp`・`v_ifcs_toggle_gforce_safety` |
| 重力補正・速度制限・近接アシスト | `v_ifcs_gravity_compensation_toggle`・`v_ifcs_speed_limiter_toggle`・`v_ifcs_proximity_assist_toggle` |
| 安定・IFCS・風の補正 | `v_ifcs_stability_toggle`・`v_ifcs_core_toggle`・`v_ifcs_wind_compensation_toggle` |
| コマンド・クルーズ・光増幅 | `v_ifcs_command_toggle`・`v_ifcs_throttle_swap_mode`・`v_light_amplification_toggle` |
| ハンガー要請 | `v_atc_request` (船の仲間と共有している時は、パネルと同じく仲間へも知らせます) |

ほかの操作は `GET /api/instruments/actions` の一覧にあります。一覧に無い操作は、ゲームが受けません。

計器のパネルでは、自爆 (`v_self_destruct`)・緊急脱出 (`v_eject`)・緊急離席 (`v_emergency_exit`)・揮発性貨物の投棄 (`v_jettison_volatile_cargo`) は、決めた秒数 (既定 3 秒) 押し続けた時だけ送ります。
API はその押し続けを見ません (届いたらすぐ送ります)。パネルと同じにするなら、機器の側で押し続けを見てから送ってください。

#### GET /api/instruments/actions

今つながっているゲームから取った、送れる操作の一覧です。ゲームのテレメトリにつながっていない間は空です (`available` が `false`)。
全部で 191 個 (2026-12-20 の LIVE 5.0) あり大きいので、小さな機器は `?category=spaceship_power` のように分類で絞ってください。

```json
{"v":1,"available":true,"count":1,"items":[{"name":"v_lights","category":"lights_controller","holdable":false,"label":"ライト","labelEn":"Lights"}]}
```

| 欄 | 中身 |
|---|---|
| `name` | 操作の名前 (送る時に使う) |
| `category` | 分類 (`lights_controller`・`spaceship_general`・`spaceship_movement`・`spaceship_power`・`spaceship_quantum`・`spaceship_weapons` など。ゲームの値) |
| `holdable` | 長押しできる (`holdMs` を付けて送れる) |
| `label`・`labelEn` | パネルのボタンに出す名前 (日本語・英語) |

### WebSocket /api/instruments/ws

- つなぐと、すぐに今の値 (`GET /api/instruments` と同じ JSON) が 1 つ届き、その後は値が変わった時だけ届きます (`ms` ごとに見ます)。
- `server.fpsExact` と `person.radiation` の細かい揺れだけでは届きません。`fpsExact` は整数の `fps` が変わった時、`radiation` は小数 2 桁に丸めた値か、0 かどうかが変わった時に届きます
  (ほかの値が変わって届く時は、どちらもその時の値が入ります)。揺れも追いたい時は `GET /api/instruments` を読んでください。
- 操作は、`POST /api/instruments/action` の本文と同じ JSON をテキストで送ります。返事 (`triggerActionResult` など) は、送った WebSocket にだけ届きます。
  読めない知らせには `{"error":"…"}` が届きます。値の知らせには `v` があり、返事には `type` か `error` があるので、それで見分けます。
- 計器のページの WebSocket (`/`) とは別です。チャットなどの知らせは流れません。

ふつうの WebSocket (RFC 6455) のテキストの知らせです。ESP32 の側のライブラリは問いません。
