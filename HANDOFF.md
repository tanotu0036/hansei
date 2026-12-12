# 行事の反省＋デイリー作成アプリ 引き継ぎ資料（Claude Code用）

## 概要
保育園4園（西新・原・たの津・ちくし野）の職員向け社内ツール。
- 行事ごとの「反省」入力・一時保存・取りまとめ
- 行事計画書「デイリー」の作成（園内/園外、シンプル型/詳細型）とPDF印刷

構成: GitHub Pages（単一HTML）＋ Google Apps Script ＋ スプレッドシート。フレームワークなし（バニラJS）。

## リソース
- リポジトリ: `tanotu0036/hansei`（`hansei.html` ＋ README.md）
- 公開URL: https://tanotu0036.github.io/hansei/hansei.html
- GAS URL（最新）: `https://script.google.com/macros/s/AKfycbxH_VruVHWzooLBfsHHZ8k7ismgKEU_Bi4wcpKPhNYdSWxaWHLrpM3uBC3c5ToD3xufcw/exec`
- GASコード: `gas_code.gs`（このフォルダ。デプロイ済みと同一）
- 認証: 固定パスワード （hansei.html内の PW 定数を参照）（全APIに `pw` パラメータ）

## データ保存先
| 場所 | キー/シート | 内容 |
|---|---|---|
| スプレッドシート | `{園}_{年度}`（例: `西新_2026年度`） | 反省。列: タイムスタンプ/行事名/記入者/反省内容/ステータス（提出 or 一時保存） |
| スプレッドシート | `daily_{園}` | デイリー。列: 行事名/年度/ヘッダーJSON/行データJSON/更新日時 |
| ScriptProperties | `members_{園}` | メンバー `[{name,type:'class'|'person'}]` |
| ScriptProperties | `events_{園}_{年度}` | 行事 `[{name,classes:[...]}]` |

## GAS API（すべて GET、`pw`・`garden`・`year` 必須。members系は year不要）
getMembers / saveMembers / read / write / update / delete / getEvents / saveEvents / saveDaily / getDaily / getDailyList / deleteDaily

注意: `getDaily` と `deleteDaily` は `event` と `year` で検索する。`getDailyList` は全年度分を返す（過去コピー用）。

## デイリーのデータ形式
```
header: { type:'simple'|'detail', cols:[追加列名...], venueType:'indoor'|'outdoor',
          title, date, charge(行事担当者名), place, targetClass, cost(複数行), prepare, actualCost,
          outdoorPlace, outdoorAddress, outdoorTel, outdoorContact(行き先の担当者名), outdoorNote }
rows: [{ time, content, note, extra:[追加列ごとの値], isBlank }]
```

## 画面構成
ログイン（園＋年度）→ ホーム（タブ3つ: デイリー / 反省入力 / 取りまとめ）
- 反省入力: 行事タップ→記入者チップ選択（クラス/個人）→提出 or 一時保存
- 取りまとめ: 提出状況・フィルタ・まとめてコピー・デイリーに反映
- デイリー: 行事一覧（作成済み/未作成バッジ）→一覧画面→編集/プレビュー/削除/過去コピー
- メンバー設定、行事の追加/編集/並び替え
- デザイン: C.D. NOTEBOOK風（濃紺 #1e3a5f × クリーム #f5edd6 × 金 #c9b876）。ログインは全面濃紺＋金枠、他画面はヘッダーのみ濃紺。

## 反省入力の仕様（重要）
- 一時保存は「記入者の組み合わせが完全一致」するときだけ読み込む。
- 一時保存または提出済みの記入者を選ぶと、他チップはロック（グレーアウト）。「記入者追加」ボタンでロック解除。
- ロック中のチップをタップ → 「記入者が一時保存時の組合せと異なります」。
- 一時保存は既存行を `update` で上書き（新規行を増やさない）。
- ドット: 緑=提出済み / 黄=一時保存 / グレー=未提出。

## ハマりどころ（過去に踏んだもの）
- GASデプロイは「既存デプロイの編集→新バージョン」でURLを維持（新規作成するとURLが変わる）。
- `innerHTML` で作ったボタンに後から `querySelector` でリスナー付けが効かないことがあった → `createElement` で作る。
- 行事タップは touch に加えて `click` も登録しないとPCで反応しない。
- グローバル `touchend` は、ドラッグ用クローンが存在するときだけ処理する。
- `display:contents` はiOSでレイアウト崩れ → `block/none` を使う。
- `confirm()` 文字列内に生の改行を入れると構文エラー（`\n` をエスケープ）。
- ドラムロールの選択ラインは疑似要素ではなく独立したDOM要素にする。
- ホーム画面追加アイコンはキャッシュが強い。metaのno-cacheは入れてあるが、更新が反映されないときはアイコン再追加。
- 配信は Date オブジェクトを返さず文字列化する（GAS→フロント）。

## 未対応・次の候補
1. ドラムロール時間ピッカーの調整（直前に修正したが未確認: 選択ライン固定、スムーズさ）
2. スマホでのデイリー編集画面のレイアウト確認（園外行事の入力欄が崩れていた→flex縦積みに修正済み、実機確認待ち）
3. デイリー列のリサイズ（備考列が独立して動くか未確認）・行高さ調整・列ドラッグ移動の実機確認
4. タッチ操作での列リサイズ（現状マウスのみ）
5. デイリー内の画像挿入／タイムライン内の表（優先度低。A4印刷との相性に注意）
6. 時間入力の統一（全時間入力欄をドラムロールに）
7. 「デイリーに反映」ボタン: 現状は既存デイリーをそのまま再保存するだけ。反省はプレビュー時に取りまとめから自動連携する設計なので、ボタンの意味づけを見直す
8. AI要約ボタン（取りまとめ）: GAS経由でClaude APIを呼ぶ案。APIキーはScriptPropertiesに保存しHTMLに書かない
9. 利用マニュアル（`hansei_manual.pptx`、14枚）にデイリー機能の最新仕様を追記
10. `saveDaily` の `mc`（司会者）残骸は削除済みのはず。念のため grep で確認

## 作業の進め方（ユーザーの好み）
- 日本語UI・日本語で会話。説明より修正を優先。
- スマホ（特にiPhone Safari）で動くことが最重要。PCは700px程度でブレークポイント。
- 本番で試して、スクリーンショット/コンソールエラーを送ってくる。
- 修正のたびにバージョン番号を出せると良い（他アプリでは表示している）。
- 現在はHTML全文を貼り付けてGitHubに更新している。Code移行後は直接コミットでOK。
