# aikatsu-calendar

「アイカツ！」シリーズの最新情報（グッズ・イベント・配信・誕生日・周年など）をまとめる非公式ファンメイドカレンダーサイト。

- 2026-11-13以降、TikTok/Instagram等での楽曲チャートランクインのような「話題性・人気の実績」系の情報も収録対象（ユーザーの意向）。cat:"stream" を使う。

## 構成

- [aikatsu_calendar.html](aikatsu_calendar.html) — サイト本体。`// ITEMS:START` 〜 `// ITEMS:END` の間に `var ITEMS = [...]` として全イベント/商品データを直接埋め込んでいる（JSオブジェクトリテラル、キーは無引用符）。
- [data/items.json](data/items.json) — 同じデータの JSON 版（キーは引用符あり）。**両ファイルは独立した複製であり、自動同期されない。** 片方を編集したら必ずもう片方も同じ内容で更新すること。
- ページはビルドプロセスを持たない素の静的HTML。`items.json` を `fetch()` で読み込んではいない（コード内に埋め込み済みのため）。
- [usage.html](usage.html) — 使い方ページ（ハンバーガーメニューの「使い方」から開く）。カード画像・操作動画は `images/usage/` にあり、[tools/usage-capture/](tools/usage-capture/) のスクリプトで作り直す（手順は `cap-common.js` の先頭）。予定データの追加・更新では作り直す必要はない。画面の見た目や操作を変えたときだけ作り直す。スマホ用（縦長カード、`cards.html`）とPC用（横長カード、`cards-pc.html`、`CARD_SET=pc` で作る）の2組があり、usage.html はマウス操作の広い画面ではPC用を表示する。

## 「最終更新」表示（`<p id="lastUpdated">`）のルール

[aikatsu_calendar.html](aikatsu_calendar.html) 冒頭の `<p class="updated tnum" id="lastUpdated">` は、**日時のみ**を表示する（例: `最終更新: 2026年11月09日 19:11`）。末尾に「時点の情報」などの言葉も付けない。定期巡回チェック等で「新着情報なし」「どのサイトを確認したか」「接続エラーの詳細」などの調査メモを書き込むのは禁止。そうした調査過程の記録はユーザー向けの会話での報告に留め、サイト本体（ユーザーに見える箇所）には残さない。

## データエントリの形式

```
{id:"YYYYMMDD-NN", cat:"goods"|"event"|..., subcat:"gashapon"(任意), published:"YYYY-MM-DD"|null,
 addedAt:"YYYY-MM-DD", eventDate:"YYYY-MM-DD"|null, eventLabel:"...", title:"...", detail:"...",
 src:"...", url:"...", reservation:true(予約系のみ)}
```

- `id` は `追加日-連番`。同じ日に追加した項目は連番を振る。
- 予約商品は「予約開始」と「予約締切」で **2件のペア** を作るのが慣例（`published` は両方とも予約開始日で揃える。`eventDate` は開始/締切それぞれの日付）。
- ガシャポン関連は `subcat:"gashapon"` を付与する。
- **予約・グッズに限らず、開始日と終了日（締切日）の両方がある情報は必ず2件ペアで登録する**（POP UP SHOP等の開催期間、通販受付期間、サービス利用期間など）。`eventLabel` に「〜」で範囲をまとめて1件だけ登録するのは禁止。`title` は「〜開始」「〜終了」「〜締切」など、開始/終了のどちらかが名称から分かるようにする。`published` は両方とも同じ値（元の告知日）で揃える。

  例（NG → OK）:
  ```
  NG: {eventLabel:"7月17日(金)〜7月30日(木) 開催", title:"POP UP SHOP開催中", ...}
  OK: {eventLabel:"7月17日(金) 開催開始（〜7月30日）", title:"POP UP SHOP開催開始", ...}
      {eventLabel:"7月30日(木) 開催終了", title:"POP UP SHOP開催終了", ...}
  ```

## 情報源一覧

サイト側の公式情報源一覧は [aikatsu_calendar.html](aikatsu_calendar.html) 内 `<details class="foot-links">`（フッターの「リンクを表示する」）に集約されている。ここが正本（single source of truth）で、`data/items.json` 側には複製しない。新しい情報源（公式X・公式サイト等）を追加する際は、このフッターのリンク一覧に追記すること。1つ目の `.foot-group` が公式サイト、2つ目の `.foot-group` が公式Xアカウントの一覧。

- 2026-08-03 に **X @p_bandai（プレミアムバンダイ公式）** をXアカウント一覧に追加。プレミアムバンダイの予約商品情報の収集に利用する。
  - 未ログイン状態では直近5件程度のポストしか見えず、スクロールしても増えない（ログイン壁が出る）。検索機能（`x.com/search?...`）も未ログインでは使えない。そのため過去分の網羅的な取得はできず、**その時点のタイムライン上位数件を確認する運用**になる。個別ポストは `x.com/p_bandai/status/<id>` で直接開けば全文と画像が見える（プロフィールページのタイムラインでは「さらに表示」で本文が省略される）。
  - **p-bandai.jp の商品ページ（`p-bandai.jp/item/item-xxxxxxx/`）はボット検知（stclab botmanager）で弾かれ、ブラウザ・WebFetchどちらでもアクセス不可**（`restriction.p-bandai.jp` にリダイレクトされ `AccessDenied`）。回避策は取らない。p-bandai.jp の商品は基本的に https://www.aikatsu.net/portal/topics/ （アイカツ！ポータルのニュース記事）でも同時告知されており、そちらは通常通りアクセスできて商品名・価格・種類数・予約期間などの詳細が載っているので、そちらを情報源にする。
- 2026-09-14以降、**X @aikatsu_dcd（アイカツ！アンコール公式）のHP更新通知ポストから追加する場合**、`src`・`url` は投稿（X上のポスト）ではなく **公式サイト https://dcd.aikatsu.com/encore/** を指すようにする（`src:"アイカツ！アンコール公式サイト"`, `url:"https://dcd.aikatsu.com/encore/"`）。HP更新の実体は公式サイト側にあり、ポストはその告知に過ぎないため。

## 重複登録の防止（重要 — 定期巡回・手動追加の両方で必須）

2026-12〜2027-01に、定期巡回（自動更新）が既存項目と同じ告知を別のurl・別の表記で再登録する事故が多発した（例: 「酒落CAFE」と「洒落CAFE」の表記ゆれ、`.../category/GASHAPON_TOP_TAG/PRE_xxx.html` と `.../item/PRE_xxx.html` のurl違い、ニュースサイト経由の同一告知など。2027-01-01に16件を削除）。新しい項目を追加する前に、**候補1件ずつ必ず** `data/items.json` を検索して既存項目と突き合わせること。

- 次のいずれかに当てはまれば重複とみなし、新規項目を作らない:
  1. url が一致する。パスやクエリが違っても、JANコード・商品コード・記事ID（`topics.php?id=`、`news/NNN.php` 等）が同じなら一致とみなす。
  2. eventDate（または開始/終了日）が同じで、title・detail に同じ商品名・イベント名・コラボ先・会場名が含まれる。表記ゆれ（洒落/酒落、BOTEJYU/ぼてぢゅう、全角/半角、『』「」の有無、「予約開始」/「予約受付開始」、「開催」/「開催開始」など）は同一視する。
  3. 情報源（url・src）が違っても、同じ商品の同じ予約期間・発売日、同じイベントの同じ日付・会場を伝える告知である。情報源が違うだけでは新規扱いにしない。
- 確認方法: 特徴的なキーワード（商品名・イベント名・コラボ先・会場名の一部を2〜3種類、表記ゆれしそうな語は短い部分文字列で）とJANコード/商品コード/記事IDで `grep -n` し、ヒットした既存項目の eventDate・title・detail を見比べる。
- 重複だった場合: 新規項目は作らず、既存項目に無い有用な情報（価格・時刻・会場・賞品内容など）があれば既存項目の `detail` に追記するだけにする（id・title・eventDate・url・published は変えない）。`aikatsu_calendar.html` と `data/items.json` の両方を更新する。
- 開始/終了（予約開始/締切）のペアは、片方だけ既存でも重複とみなし、欠けている側だけを追加する。
- 同じ実行内で追加する項目同士も重複していないか確認する。
- commit 前に、今回追加した項目と同じ eventDate を持つ既存項目を一覧表示して最終確認する:
  ```
  python3 -c "import json;j=json.load(open('data/items.json'));d='YYYY-MM-DD';[print(n['id'],n['title'],'<->',o['id'],o['title']) for n in j if n.get('addedAt')==d for o in j if o is not n and o.get('eventDate') and o.get('eventDate')==n.get('eventDate')]"
  ```
- 判断に迷ったら追加しない（安全側）。新着0件でも問題ない。

## url フィールドの有効性確認ルール（重要 — リンク切れ再発防止）

2026-09-17に、スクリーンショット中で途中まで見えていたURL（`aikatsu.net/portal/stars10/`）を推測で補完して登録した結果、実際の正しいパスは `stars10th/` で404になる事故が発生した。再発防止のため、新規エントリの `url` を確定する際は以下を守る。

1. **URLを推測・手打ちで作らない。** ユーザーが貼った完全なURL、スクリーンショット内で最初から最後まで読み取れているURL、公式サイトのリンクを辿って実際に確認できたURLだけを、一字一句そのままコピーして使う。「おそらくこのパスだろう」で末尾（`stars10/` のようなスラッグ）を補完するのは禁止。
2. **セッションで外部URLへのアクセス手段（`WebFetch`、`mcp__Claude_Browser__*` 等）が使える場合は、追加前に実際にそのURLを開いて中身が存在することを確認する。** `EGRESS_BLOCKED` 等でアクセス手段が使えない場合（頻発する）は、その旨を認識した上で1.の「推測しない」原則をより厳格に守る。
   - 例外: p-bandai.jp の商品ページ（`p-bandai.jp/item/item-xxxxxxx/`）のようにボット検知で恒常的にアクセス不可と分かっているドメインは、アクセス失敗＝リンク切れと判断しない（上記「情報源一覧」の既存の記載に従う）。
3. **スクリーンショット内でURLが途中で切れている場合**（例: `aikatsu.net/portal/stars10…`）、末尾を補完しない。ユーザーに完全なURLを確認するか、同じ告知が載っている別の情報源（ポータルのトピックス一覧など）を辿って正しい完全URLを特定する。どちらもできない場合は、詳細ページへの直接リンクではなく、確実に存在すると確認できる上位ページ（例: ポータルのトップページ）を `url` に使う。
4. **リンク切れが判明した場合**、同じ告知から追加した他のentryも同じ誤ったURLを使っている可能性が高いので、`grep` で同一URLを使っている全entryを洗い出し、`aikatsu_calendar.html` と `data/items.json` の両方をまとめて修正する。

## ガシャポン情報収集の手順（重要 — 過去に情報漏れが発生した原因と対策）

アイカツ関連ガシャポンの情報源は2つ：

1. **https://gashapon.jp/products/result.php?free=アイカツ**（バンダイ公式ガシャポン検索、通常カプセル）
2. **https://parks2.bandainamco-am.co.jp/category/GASHAPON_TOP_TAG/?keyword=アイカツ&category_cd=GASHAPON_TOP_TAG**（ガシャポンオンライン、ナムコパークス）

### 過去に起きた見落としの原因

- **gashapon.jp**: 検索結果は「1ページ20件×3ページ」のように見えるが、実際は **49件全てが初回ロードのHTMLに含まれている**。ページネーションは表示/非表示をJSで切り替えているだけで、2ページ目以降の商品は `display:none` などで**非表示**になる。`WebFetch`（AIによる要約）や `get_page_text`（可視テキストのみ抽出）はどちらも**非表示要素を読み飛ばす**ため、1ページ目の20件しか拾えず、残り29件を見逃していた。
- **parks2.bandainamco-am.co.jp**: 全商品はDOM上で可視状態だったが、`WebFetch` の要約モデルが「その他22件」のように**リストを丸めて省略**し、個別の商品名・予約期間を落としていた。

### 今後の正しい取得方法

1. ブラウザツール（`mcp__Claude_Browser__*`）でページを開く。
2. `WebFetch` や `get_page_text` だけに頼らず、**`javascript_tool` でDOMから直接抽出**する。可視/不可視を問わず全件取得するには `document.querySelectorAll(...)` で対象リンクを全て取り、`offsetParent !== null` は無視して良い（非表示でも実データとして有効）。
   - gashapon.jp: `a[href*="detail.php?jan_code"]` で全商品リンク・JANコードが取れる。
   - parks2: `li.item-list-item` 単位で商品名・価格・発送月・SOLD OUT状態が取れる。
3. 既存の `data/items.json` に含まれるJANコード／商品コード（`grep -oE 'jan_code=[0-9]+|PRE_[0-9A-Z]+' data/items.json`）と突き合わせて、未収録の商品を洗い出す。
4. 新商品・未収録の予約情報が見つかったら、該当の detail ページ（`gashapon.jp/products/detail.php?jan_code=...` または `parks2.../PRE_xxx.html` / `ITEM_Axxx.html`）を個別に開いて発売時期・価格・種類数・説明文を取得する。
5. `aikatsu_calendar.html` の `ITEMS` 配列と `data/items.json` の**両方**に追記する（順序・件数が一致するか `grep -c '"id"' data/items.json` などで確認）。
6. 個別detailページを多数(10件以上)開く場合は、都度 `navigate` するより、同一オリジンの1ページを開いた状態で `javascript_tool` から `fetch('/products/detail.php?jan_code=...')` → `DOMParser` でパースする方が高速（`h1.pg-heading` がタイトル、`p.pg-detail__description` が説明文、`dl.pg-detailDefinition` の dt/dd が発売時期・価格・種類数・対象年齢）。ただし2019年より前の古い商品ページは `dl` に「発売時期」しか無く、価格・種類数は載っていない（検索結果一覧ページ側のバッジ表示から補う）。
7. 発売時期が「○月第N週」表記の場合、日曜始まり週（月初日を含む週を第1週とする）のMonday（月曜）をeventDateとして採用するのが既存データの慣例（例: 2026年1月第3週 → 2026-01-12）。「上旬/中旬/下旬」表記の場合は旬の初日（上旬=1日、中旬=11日、下旬=21日）をeventDateとして採用する。

### 収録範囲についての方針

2013〜2021年頃の旧世代ガシャポン（初代アイカツ！〜アイカツフレンズ！時代）も、ユーザーの意向により**全て収録済み**（2026-08-02に25件追加）。gashapon.jpの検索結果に出てくる商品は年代を問わず全件カレンダー化する方針。今後も同様に、検索結果でヒットする商品は年代の新旧を問わず追加してよい。
