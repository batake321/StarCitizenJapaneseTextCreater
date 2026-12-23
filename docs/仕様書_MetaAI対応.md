# 仕様書: Meta (meta.ai) の AI に対応する

- 作成日: 2026-12-23
- 状態: ビルド済み・動作未検証 (Meta の API は呼んでいない)
- 元にした資料: Meta Model API の公式の文書 (https://dev.meta.ai/docs/)。読んだページ: protocols/chat-completions.md・tool-calling・models.md・pricing-rate-limits・speech-to-text.md・media-understanding.md・api-reference/chat-completions/schemas・api-reference/models/schemas
- 印: 【決定】利用者の指示・利用者に伝えて異論の無かった事 / 【決定 (担当)】指示の範囲で担当が決めた細部 / 【Todo】まだ確かめていない事 / (親の案) 指示の原文に無い親の案

## 利用者の指示の原文
> 本体も KotobaKey も meta.ai に対応して。
> 私の meta.ai のキーは (鍵のファイルの場所。ここには書かない) にあるから、私の設定も使うように変えて

(利用者の設定の書き換えは親が行う。この仕様書には鍵・個人の設定の値は書かない。)

## 1. AI の設定の新しい種類「Meta」
- 【決定】本体の AI の設定に種類「Meta」を足す。今の Claude・Gemini・OpenAI・Ollama の動きは変えない。
- 【決定 (担当)】種類の欄の並びは Claude・Gemini・OpenAI・Meta・Ollama。
- 【決定】Meta は API Key の欄を出し、Base URL の欄は隠す (Claude・Gemini・OpenAI と同じ)。
- 【決定 (担当)】モデルの欄は一覧から選ぶ形 (Claude・Gemini・OpenAI と同じ)。起動時のモデルの確かめで一覧が取れなかった時の固定の一覧は Muse Spark 1.3・1.2・1.1、Muse Ember 1.1・1.0、Muse Wonder 1.0 (preview) (models.md のテキストを返すモデル。Spark 1.3 と Ember 1.1 が資料のおすすめ)。
- 【決定 (担当)】呼び先は https://api.meta.ai/v1、認証は「Authorization: Bearer <キー>」。
- 【決定 (担当)】スキル (道具を使うチャット) に対応する種類に入れる (SupportsSkills)。

## 2. 翻訳
- 【決定 (担当)】POST /v1/chat/completions (OpenAI と同じ形)。送る物は OpenAI の翻訳と同じ (model・max_completion_tokens 16384・temperature 0.2・system と user の文)。
- 【決定】stop・n・logprobs・logit_bias・frequency_penalty・presence_penalty・modalities・audio は送らない (資料で 400 か使えない)。reasoning_effort も送らない (none は 400。送らなければモデルの既定)。

## 3. チャット (道具を使うチャット・外部 AI への相談・検証・検索語の変換)
- 【決定 (担当)】チャット・相談・検証・検索語のカタカナの変換は、OpenAI と同じ作りの Meta 用の送り方で送る (temperature 0.7・max_completion_tokens 4096・道具を使う時は 5 回まで)。
- 【決定 (担当)】道具 (tools) は使える (資料 tool-calling: type function・function の name・description・parameters、返りの tool_calls の arguments は JSON の文字、finish_reason は tool_calls、返す時は tool_calls の付いた assistant の文を入れてから role tool と tool_call_id)。
- 【決定】tool_choice は資料で "auto" だけ (ほかは 400)。OpenAI の所の「1 回目は required・最後は none」は Meta には送れないので、道具を付ける時は毎回 "auto" を送る。
- 【Todo】このため Meta では、1 回目に道具を使わずに答えることがある。また最後 (5 回目) にも道具を呼んだ時は「[ツール呼び出し回数の上限に達しました]」になる (OpenAI は最後に none で止めている)。実際にどうなるかは未確認。
- 【Todo】max_completion_tokens は考える分 (reasoning) の量も含む (資料 schemas)。reasoning_effort を送らないので、モデルの既定 (資料: Spark は high、Wonder・Ember は max) で考える。4096 で返事の文が空になる事があるかは未確認。

## 4. 起動時のモデルの確かめ
- 【決定 (担当)】GET https://api.meta.ai/v1/models (返りは OpenAI と同じ { data: [ { id, created, ... } ] })。チャットに使える muse-wonder-・muse-spark-・muse-ember- の頭の物だけを一覧にし、作った日の新しい順に並べる。ログの名前は「Meta」。

## 5. 声の文字起こし (プラグイン用の口 /api/plugin/transcribe)
- 【決定 (担当)】Meta は POST https://api.meta.ai/v1/asr/transcribe を使う (チャットに input_audio で入れる形は使わない)。理由: 文字起こし専用の口で、返りが文字だけ (transcript)。本体に来る wav はプラグイン (KotobaKey・DiscordVoiceAI) が作る 1 チャンネル・16 ビット・16kHz で、この口の受ける形 (1 チャンネル・16 ビット PCM・16kHz か 24kHz) に合う。資料 media-understanding では Spark 1.3 の音声の理解は「まだ十分でない」とある。
- 【決定 (担当)】multipart/form-data の request (JSON: model muse-voice-transcribe-1.0・mode PUSH_TO_TALK・audioEncoding WAV・languageBias) と audio (wav)。
- 【決定 (担当)】languageBias は言語の名前で送る (資料の 25 の言語)。送られた言語 (省くと ja) の頭を名前に直す (ja → Japanese、en → English など)。表に無い言語の時は languageBias を省く (資料: 省くと自分で言語を見分ける)。
- 【決定 (担当)】音声認識に使える AI の一覧 (/api/plugin/transcribe/backends) に、キーのある Meta を入れる。モデルは muse-voice-transcribe-1.0。
- 【Todo】Meta のエラーの本文の形は資料に無い。{ "error": { "message" } } と { "message" } のどちらかを読み、読めなければ番号だけを返す。
- 【Todo】料金は資料で 1 時間 0.18 USD (pricing-rate-limits)。

## 6. プラグイン用の AI の一覧 (/api/backends)
- 【決定 (担当)】今の条件 (キーがあるか Ollama) のまま、キーのある Meta が入る。スキル対応 (SupportsSkills) は true。

## 7. 埋め込み (ベクトル検索)
- 【決定】Meta には埋め込みのモデルが無い (モデルの一覧に無い) ので、埋め込みの選び方 (Ollama → OpenAI → Gemini) に入れない。順は変えない。

## 8. 画面・案内の文
- 【決定】本体: AI が未設定の時の案内 (チャットの最初の文・送る時の知らせ) の「Claude / Gemini / Ollama」を「Claude / Gemini / Meta / Ollama」に。音声認識の口のエラーの文に Meta を足す。
- 【決定】KotobaKey: 音声認識に使える AI が無い時の文 (Talk.cs・op.js) を「OpenAI か Gemini か Meta の (API) キーを入れるか、Ollama を入れてください」に。声の送り先の説明 (op.js) を「OpenAI・Google(Gemini)・Meta・Ollama のどれかに」「料金は、OpenAI・Google・Meta の時は」に。

## Todo の一覧
- 実際に Meta の API に送って、翻訳・チャット・道具・相談・検証・検索語の変換・文字起こし・モデルの確かめが動くか (未試験)。
- 道具を使うチャットで tool_choice が auto だけの時の動き (1 回目・5 回目)。
- max_completion_tokens 4096 で返事が空にならないか (考える分を含むため)。
- 文字起こしのエラーの本文の形。
- README・マニュアル (docs の html)・プライバシーポリシー・Plugins/README.md の提供元の並びに Meta を足すか (この作業では変えていない)。

## 変更履歴
- 2026-12-23: 作成。本体に種類 Meta (翻訳・チャット・道具・相談・検証・検索語の変換・文字起こし・AI の設定の画面・起動時のモデルの確かめ・プラグイン用の一覧)、KotobaKey の文に Meta を足した。本体と KotobaKey のビルドは通った (動作未検証)。
