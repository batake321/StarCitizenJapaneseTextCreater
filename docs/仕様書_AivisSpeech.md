# 仕様書: 声に AivisSpeech も選べるようにする

- 作成: 2026-12-21
- 状態: ビルド済み・動作未検証
- 印: 【決定】利用者の指示 / 【担当が決める】実装の担当が決める細部 / 【決定 (担当)】担当が決めた細部 / 【Todo】まだ確かめていない事 / (親の案) 指示の原文に無い親の案

## 利用者の指示の原文

> AivisSpeech は、アプリ本体でも選べるようにしてほしい

(KotobaKey の説明書に「VOICEVOX や AivisSpeech(どちらも無料)を自分で入れて起動しておくと、その声も選べます」とある事を、親が伝えた後の指示。)

読み方（こう読んで進めています）: アプリ本体の声 (今 VOICEVOX を選べる所) で、AivisSpeech の声も選べるようにする。

## 仕様
- 【決定】アプリ本体で、声に AivisSpeech を選べる。
- 【担当が決める】今の VOICEVOX の設定・声の選び方にどう並べるか、AivisSpeech とのつなぎ方 (公式の資料で確かめてから)。

## 確かめた事 (公式の資料)
- AivisSpeech Engine の既定のポートは 10101 (README「デフォルトではポート番号 10101 で動作します」、engine_manifest.json の port も 10101)。
  - https://github.com/Aivis-Project/AivisSpeech-Engine
  - https://raw.githubusercontent.com/Aivis-Project/AivisSpeech-Engine/master/engine_manifest.json
- HTTP API は「概ね VOICEVOX ENGINE の HTTP API と互換性があります」(README)。違いは、話者のスタイル ID の作り方 (32 ビットの符号付き整数。話者の UUID の MD5 の下位 27 ビット + 5 ビットのスタイル番号)、歌・モーフィング・cancellable/streaming/frame の合成が使えない (501)、intonationScale の意味が「感情表現の強さ」、tempoDynamicsScale が足されている、pitchScale を 0.0 から変えると音質が落ちることがある、pauseLength 等は無視、など (README)。
- アプリが使う 3 つ (GET /speakers・POST /audio_query?text=&speaker=・POST /synthesis?speaker= に AudioQuery の JSON) は同じ形。/speakers の応答は name・speaker_uuid・styles[] (id・name・type="talk")、audio_query の応答に speedScale がある、/synthesis は audio/wav を返す (公式のリポジトリの試験の記録とルーター)。
  - https://github.com/Aivis-Project/AivisSpeech-Engine/blob/master/test/e2e/single_api/speaker/__snapshots__/test_speakers/test_get_speakers_200.json (話者 ID の例: 888753760、1878365376)
  - https://github.com/Aivis-Project/AivisSpeech-Engine/blob/master/test/e2e/single_api/tts_pipeline/__snapshots__/test_audio_query/test_post_audio_query_200.json
  - https://github.com/Aivis-Project/AivisSpeech-Engine/blob/master/voicevox_engine/app/routers/tts_pipeline.py
  - engine_manifest.json の supported_features で adjust_speed_scale が true (全体の話速の調整ができる)。
- 利用の決まり: エンジン本体は LGPL-3.0。作った音声は「少なくともソフトウェア本体はクレジット表記不要」、ただし声のモデルのライセンスによる (ACML・ACML-NC・CC0 のモデルは表記の義務なし) (README)。アプリはエンジンを同梱せず、利用者が入れて起動したエンジンに HTTP でつなぐだけ。
- API の説明のページ: https://aivis-project.github.io/AivisSpeech-Engine/api/ (中身はページの読み込みで出す形で、取り出しでは読めなかった。上のソースで確かめた)。

## 決めた細部
- 【決定 (担当)】設定タブの「Web チャットサーバー」の欄に「AivisSpeech URL:」を VoiceVox URL の下に足す (既定は http://localhost:10101。VoiceVox URL の既定の書き方にそろえた)。
- 【決定 (担当)】VOICEVOX と AivisSpeech の声を同じ選択肢に並べる (VOICEVOX が先、AivisSpeech は名前の頭に「AivisSpeech: 」を付けて後ろ)。どちらかに切り替える設定は作らない (声ごとにソフトを覚える)。
  - 「ゲームログの音」の既定の声・表の行の声: ［一覧を取得］と設定タブを開いた時に、VOICEVOX と AivisSpeech (URL の欄が空でなければ) の両方の一覧を取る。取れなかった方の理由は下の行に出す。メッセージボックスは今までどおり VOICEVOX の一覧が取れなかった時だけ。一覧に無い保存済みの AivisSpeech の声は「AivisSpeech 話者 ID n」と出す。
  - Web チャットの声: 設定タブの「VoiceVox 話者ID」の欄の前にソフトの選択 (VOICEVOX / AivisSpeech) を足す。AivisSpeech の話者 ID は 10 桁になるので欄を 60 から 100 に広げた。ブラウザのページの歯車の「VoiceVox 話者」の選択にも両方の声を並べる。
- 【決定 (担当)】読み上げの処理 (audio_query → speedScale を書き換え → synthesis、wav の覚え、5 秒の待ち、読めない時の音のファイル) は VOICEVOX と同じものを使い、URL だけ声のソフトのものにする。速度 (VoiceVox 速度) と読みの言いかえ (VoiceVox 読みの言いかえ・船の名前の読み) も AivisSpeech の声に当てる。
- 【決定 (担当)】Web チャットは AivisSpeech 用の中継 (/api/aivisspeech/…) をアプリに足し、AivisSpeech の声の時はそちらを通す (VOICEVOX の中継 /api/voicevox/… は今までどおり)。
- 【決定 (担当)】前の版の設定との互換: 新しい鍵 (AivisSpeechUrl・VoiceVoxSpeakerEngine・GameLogVoiceSpeakerEngine・場面の SpeakerEngine) が無い設定は全部 VOICEVOX として読む。話者 ID は今までの数のまま。場面の SpeakerEngine は AivisSpeech の声の時だけ書く。
- 【決定 (担当)】記録・試聴のエラーの「VOICEVOX で読み上げられませんでした」は、AivisSpeech の声の時だけ「AivisSpeech で…」にする (VOICEVOX の声の時の文は今までと同じ)。
- 画面の「VOICEVOX で読み上げる（…）」「VoiceVox 速度」などの言葉は変えていない (指示に無いため)。

## Todo
- 実際の AivisSpeech Engine での読み上げ・一覧の取得は未確認 (ビルドのみ)。
- 5 秒の待ち (GameLogVoiceVox.Timeout) で AivisSpeech が間に合うかは未確認 (VOICEVOX と同じ値のまま)。

## 変更履歴
- 2026-12-21: 作成 (指示の原文、読み方、仕様、Todo)。
- 2026-12-21: AivisSpeech の公式の資料を確かめ、声の選択肢に AivisSpeech を足した (確かめた事・決めた細部を追記)。ビルド済み・動作未検証。
