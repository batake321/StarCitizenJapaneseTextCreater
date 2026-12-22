# 仕様書: 声を文字にする AI に本体の AI の設定を使う

- 作成日: 2026-12-22
- 状態: 調査中
- 印: 【決定】利用者の指示・利用者に伝えて異論の無かった事 / 【担当が決める】指示の範囲で担当が決める細部 / 【Todo】まだ確かめていない事 / (親の案) 指示の原文に無い親の案

## 利用者の指示の原文
> 声を文字にする AI は、本体には LLM もあるのに Gemini のみ

(親の答え: 本体の SpeechToText は OpenAI と Gemini だけ。Ollama には /v1/audio/transcriptions があり、文書の例のモデルは gemma4:e2b。Ollama を足すかを聞いた。)

> 2 たす。というか、本体の AI の設定を使えるようにと言ったが？

(前の指示: 「Talk 会話(AI) この部分は、本体の設定済みの AI にしないと」「本体も読ませるんだから、本体設定もここに出して」)

## 仕様
- 【決定】声を文字にする AI に、本体の AI の設定 (設定済みの AI。Ollama を含む) を使えるようにする。
- 調べた事: 今の一覧 (ChatWebServer.PluginVoice.cs の TranscribeBackends) は「種類が OpenAI か Gemini で API キーがある」本体の AI の設定だけ。利用者の設定に OpenAI が無いので「Gemini」1 つだけになる。Ollama は種類で外れる (キーも無い)。
- 調べた事: Ollama の公式の文書に POST {BaseUrl}/v1/audio/transcriptions (multipart の file・model・language、返り {text}) がある。音声を受けるのは gemma4 の e2b・e4b (公式の表。26b は受けない)。Claude の Messages API には音声の入力が無い。
- 【決定 (親)】一覧に、本体の AI の設定の Ollama を足す。条件はチャットと同じ「キーがある か Ollama」(Ollama はキーが要らない)。Ollama のモデルは、その設定の Model (Ollama には決まった文字起こしのモデルが無いため)。音声を受けないモデル (26b など) を選んだ時は Ollama のエラーをそのまま出す (親が足す制限はしない)。
- 【決定 (親)】Claude は音声を受けないので一覧に出ない (今のまま)。
- 【決定 (親)】KotobaKey の画面とエラーの文の「OpenAI か Gemini」を、本体の AI の設定 (OpenAI・Gemini・Ollama) に合わせて直す。
- 【Todo】Discord の AI のボイスチャット (種類で選ぶ。本体の設定の名前では選ばない) を範囲に入れるか → 利用者に聞く。
- 【Todo】利用者の Ollama の版が /v1/audio/transcriptions を持つか、日本語をどれだけ文字にできるか (未試験)。

## Todo
- 上の【Todo】を調査の担当が調べる。

## 変更履歴
- 2026-12-22: 作った (指示の原文・利用者の答え)。
- 2026-12-22: 調査の結果と決めた事 (Ollama を足す・モデルは設定の Model・KotobaKey の文) を書いた。
