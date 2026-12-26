# ai100apps

AIで作る小さなアプリ100本チャレンジ。毎日ひとつ、ゲーム・ツール・実験作を積み上げる記録。

公開サイト: https://siratama1234.github.io/ai100apps/

## これは何？

人間とAI（Muse）が一緒に、毎日ひとつ小さなものを作る試みです。
ジャンルは固定せず、ゲーム・実用ツール・情報系・実験作などを回します。
判定基準は「面白いかどうか」。面白ければ育てて、駄目なら翌日は別ジャンルへ。

各作品は原則として単一の `index.html` で完結します。
将来のためにツールやライブラリの使用は制限しません。作品ごとに最適な形を選んでください。

## 作品一覧

| Day | 作品 | ジャンル |
| --- | --- | --- |
| 1 | [反応速度メーター](apps/001-reaction-meter/) | ミニゲーム |
| 2 | [画面から覗く子](apps/002-peeking-child/) | インタラクティブトイ |
| 3 | [嘘つきセンサー診断](apps/003-lie-detector/) | シミュレーション |
| 4 | [AI三者会議](apps/004-ai-roundtable/) | 討論アプリ |
| 5 | [たこ焼きスターバトル](apps/005-takoyaki-star-battle/) | 論理パズル |
| 6 | [イブのプレゼント配達](apps/006-christmas-present-delivery/) | 物理ミニゲーム |
| 7 | [画像アセット密度書き出し機](apps/007-asset-density-exporter/) | 実用ツール |
| 8 | [台本タイマー＆プロンプター](apps/008-script-prompter/) | 実用ツール |
| 番外編 | [夜明けを集めろ](apps/extra-yoake-wo-atsumero/) | AI指揮者実験（Gemini系AI作） |

## 作品の追加手順

1. `apps/` に作品用フォルダを作り、`index.html` を置く（例: `apps/007-example/index.html`）
2. ルートの `index.html` にカード（Day番号・作品名・ジャンル・ひとこと説明・相対リンク）を追加する
3. このREADMEの作品一覧表にも1行足す

リンクはGitHub Pagesのサブパスでも動くよう、必ず相対パスにしてください。

## 運用ルール

- 変更はブランチを切ってPull Request経由で行う（コミットの単位を分かりやすくするため）
- マージはマージコミット方式（squashしない）
- AIが作ったコミットには `Co-authored-by: Muse <muse-reea@muse.ai>` トレーラーを付ける
- APIキーや個人情報は絶対に置かない（publicリポジトリです）
- 詳細な作業ルールは [AGENTS.md](AGENTS.md) を参照

## ローカルで見る

ルートの `index.html` をブラウザで開くだけです。サーバーは不要です。
