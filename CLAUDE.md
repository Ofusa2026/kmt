# KMT業務管理システム — 開発ガイド

⚠️ **このファイルは公開リポジトリにコミットされます。トークン・パスワード・個人情報は絶対に書かないこと。**

## 1. このリポジトリについて

- アプリ本体は `kmt.html` の**1ファイルのみ**（約18,000行 / HTML + JS + CSS 埋め込み、ビルド不要）
- 外国人材（特定技能）の就労管理システム。所属機関・人材・求人・候補者・売上・チャット等を管理
- バックエンド: Supabase（project_id `oyblvyocvdnhcxeeokuw`）。接続キーは `kmt.html` 内の `SB_KEY`（publishableキー）
- `sales.html` は旧・売上単体ページ（現在はメンテ対象外）

## 2. 作業ルール

- **コードを編集する前に、必ず該当箇所を Read してから Edit する。** 1ファイルが巨大なので、当てずっぽうの置換は事故になる
- **push はユーザーが明示的に「プッシュ」と言ったときだけ。** 通常は実装 → 構文チェック → 動作確認 → 差分／ファイルを見せて確認してもらう
- ユーザーはカジュアルな日本語。回答は簡潔に。技術的な判断理由は短く添える
- 仕様が曖昧なときは実装前に確認する（特に「どこまで適用するか」の範囲）
- 🌐 **本番は GitHub Pages（main に push すると「pages build and deployment」が走る）**。
  ⚠️ GitHub 側の空き待ちで反映が止まると、リロードしても前のバージョンのまま（2026/10/08 に実際に止まった）。
  こちらの環境からは止まった実行の取り消し・Pages の再ビルドはできない＝ main にもう一度 push すると新しく走る

## 3. バージョン表記は毎回3箇所を更新

新しい変更を入れたら必ず全部そろえる。

1. 7行目付近 `<!-- KMT_VERSION ver.YYYYMMDD.N -->`
2. `logo-ver` の表示テキスト（370行付近）
3. `WHATS_NEW` 配列の**先頭**に新エントリを追加
   ```js
   { version:'ver.20260805.29', date:'2026-08-05', notify:true, screens:['companies'], items:[
     'ユーザー向けの変更点を日本語で。何がどう変わるかを具体的に',
   ]},
   ```

`WHATS_NEW` はアプリ内「アップデート履歴」に出る＝**社内ユーザーが読む文章**。技術用語ではなく操作ベースで書く。

🎨 **デザイン（色・文字の大きさなど見た目だけ）の変更は通知しない＝ `WHATS_NEW` にエントリを足さない**（そう頼まれた）。バージョンの1・2（7行目と `logo-ver`）だけ上げる

📊 **マイページ【評価制度】の中身の変更も通知しない＝ `WHATS_NEW` にエントリを足さない**（そう頼まれた。2026/12/30 に ver.20261230.1〜.4 の評価制度のお知らせも外した）

### 🆕 画面ごとのアップデート表示（`screens`）

エントリに **`screens` を書くと、その画面の一番上のバナーにも出る**（＝アップデート履歴とは別に、
その画面を開いた人にだけ見せる）。書き方は3つで、**新しいエントリには必ずどれかを付ける**。

| 書き方 | 意味 |
|---|---|
| `screens:['companies','jobs']` | その画面に出す（キーは `SCREENS` のキー） |
| `screens:'all'` | 全画面に出す（画面をまたぐ変更） |
| `screens:[]` | どの画面にも出さない（アップデート履歴だけ） |
| 省略 | 本文のキーワードから推測する（**`UPDATE_SCREEN_KEYS` の1箇所**）。過去のエントリ用 |

- 項目ごとに画面を変えたいときは `items` に `{ t:'文章', s:['jobs'] }` と書ける（文字列のままでもよい）
- **どの画面の話かを決めるのは `_updScreensOf()` / `_updHitsScreen()` の1箇所だけ**
- キーが別のキーの一部になっているとき（`チャット` ⊂ `求人チャット`）は**長いほうだけ**を採る
- 未読は `localStorage`（`kmt_screen_upd_seen_<user_id>`）に画面ごとのバージョンで持つ。
  その画面をまだ開いたことがない人の基準は **`_updBaseVersion()` の1箇所**で、
  はじめてこの機能に触れたときの `kmt_last_seen_version` を `_base` として**1回だけ覚えて固定する**
  （これが無いと、はじめて開いた人のメニューが全部いきなり赤くなる）
  - ⚠️ **`kmt_last_seen_version` を毎回そのまま見てはいけない。**
    あのキーは**ログイン時のお知らせ（トースト）を閉じた瞬間に最新へ進む**ので、
    画面を1つも開いていなくても全部が既読になり、**サイドバーの赤が一斉に消える**（実際に消えた）
- 表示は3つ＝ 画面上部のバナー（`renderScreenUpdateBar`）／サイドバーの赤い●だけ
  （⚠️ **項目の文字は赤くしない**＝ 赤い文字がたくさん並んで見づらいと言われた。`.nav-item.nav-upd` に色を付けないこと）
  （`updateScreenUpdateBadges`。**画面キーは `nav-item` の onclick から取る**ので項目を二重に持たない）／
  既読にするのは `markScreenUpdatesSeen()`
- **`showScreen` では「バナーを描く → 既読にする → バッジを更新」の順を変えないこと**
  （先に既読にすると新着の件数が0になる）
- 🔽 **どの画面も、新着があっても最初はたたんだ状態で出す**（見出しの「新着 ◯件」だけ。
  押すと開く）。**開くかどうかは `_updBarStartOpen()` の1箇所だけ**（常に false を返す）。
  ⚠️ 最初から開くと下のアラートが押し下げられて集中できない（実際に言われた）。
  以前は `UPDATE_BAR_MIN_SCREENS` で画面を選んでたたんでいたが（外国人材だけ）、全画面たたむことにした
- 新着があるときは**新着ぶんだけ**を開いて出す。過去ぶんは［これまでのアップデート］で開く
  （全部開くと画面が押し下げられる）

## 4. 構文チェック（納品・コミット前に必ず）

最大の `<script>` ブロックを抜き出して `node --check` にかける。

```bash
cd <リポジトリ> && python3 -c "
import re
b=max(re.findall(r'<script[^>]*>(.*?)</script>', open('kmt.html',encoding='utf-8').read(), re.S),key=len)
open('/tmp/_chk.js','w',encoding='utf-8').write(b)" && node --check /tmp/_chk.js
```

## 5. Playwright での動作確認

UI変更やロジック変更のときは実際に描画して確かめる。

- ログインをスキップ: `addInitScript` で
  `localStorage.setItem('kmt_current_user', JSON.stringify({id,name,role}))`
- DBは `window.sbFetch` をスタブに差し替えるのが確実
  （モジュールスコープの `let`（`allWorkers` 等）は `window.x=` では書き換わらない。
  `page.evaluate` 内で直接代入するか、`sbFetch` をモックする）
- 画面の初期化（`showScreen(...)`）が `allSales` 等を上書きするので、
  **テストデータの流し込みは初期化の後**に行う
- UI変更はスクリーンショットを撮ってユーザーに見せると早い

## 6. Supabase

### ⚠️ 1回のGETは1000件まで（`sbFetch` が自動でページ送りする）

- Supabase（PostgREST）は**1回のGETで既定1000件までしか返さない**。
  そのまま取ると**並び順のうしろがまるごと消える**
  （人材が1004名になったとき、氏名順の最後の4名が一覧に出てこなくなった。実際に起きた。
   「登録されていない」と思われて、同じ人材が3件登録された）
- **ページ送りは `sbFetch` の1箇所で自動でやる**（`SB_PAGE`=1000 ／ `SB_PAGE_GUARD`=60ページ）。
  1ページが1000件未満になったら終わりなので、**ふつうの表は今までどおり1回のGETで終わる**
  - 自分で `limit` / `offset` を書いている呼び出しと、件数つき（`opts.count`）はそのまま通す
  - **新しく一覧を足すときも、`limit` を書かなければ自動で全件**取れる
  - ⚠️ **`&limit=1` を付けた「1件だけ引く」呼び出しはそのまま**（ページ送りに入らない）
- `_fetchAllSchedules()` の自前のループはやめて、`sbFetch` に任せている（実装を2つ持たない）
- 🔢 **ページ送りで `order=` を書いていない表は、並び順が決まらないので行が抜ける・重なる**
  （Postgres は書き替えた行を後ろへ置き直すので、ページのあいだに更新があると offset がずれる）。
  **自動で付ける並び順は `SB_PAGE_ORDER`（表 → 一意の列）の1箇所だけ**（呼ぶ側が `order=` を書いていればそのまま）
  - > ⚠️ **過去の事故**: `chat_read_at`（自分の既読の記録）が1人1000件を超えた人だけ、
    > 開くたびに一部の既読が読めず、**読んだチャットが未読に戻る**のが 2026/10/02 から続いていた（サンデー 1046件）。
    > 既読を付けるたびに行が書き替わるので、毎回ちがうチャットが抜けていた
  - **1000件を超えうる表を `order=` なしで読むときは、`SB_PAGE_ORDER` に一意の列を足すこと**

### ⚡ 重くしないためのきまり（2026/11/25 に「全体が重い」を調べて直した）

- > ⚠️ **過去の事故**: ①チャットの未読を数えるたびに全メッセージ（1万2千件・7MB・1000件ずつ13回の通信）を読んでいた（呼ぶ場所が13か所）
  > ②署名リンク（`reg_sign_links?select=*`）で全員ぶんの署名の画像（様式4＝20MB・様式7＝16MB）を一覧のたび・リンク発行のたびに読んでいた
  > ③操作ログ（`audit_log`）が1GB＝ 140万件のうち123万件が在席（`user_presence`）の60秒ごとの記録・10万件がチャットの既読（`chat_read_at`）だった
  > ④要望リスト（0.6MB）を全員が2分ごとに全件読んでいた
- 💬 **チャットの未読は DB の `chat_unread_summary(p_user_id, p_user_name, p_since)` の1回だけ**（読むのは `_chatUnreadFetch()` の1箇所）。
  返り＝ `{now, counts:{ルームid:未読の数}, rows:[{r, f:自分あてのメンションか, t:本文の「@…」だけ, p:自分の投稿への返信か, n:件数}], recent:[直近10分に届いた未読＝通知用]}`
  - ⚠️ **🔴🔵🟡 の分け方は今までどおり JS の未読集計の1箇所**（DB は材料を小さくして返すだけ）。名前の当たり方は DB の `_kmt_name_hit()`＝ `isMentionForMe()` と同じきまり（**片方を変えたら両方**）
  - DB の関数が使えないときは `_chatUnreadLegacy()`（今までの全件読み）が同じ形を作る＝ 画面は止まらない
  - `loadChatUnread()` は続けて何回呼ばれても読むのは1回ずつ（`_chatUnreadRun` / `_chatUnreadAgain`。中身は `_loadChatUnreadBody()`）
  - `created_at` は送った人のパソコンの時計なので、通知用の `recent` は10分さかのぼって返す（二重に鳴らさないのは今までどおり `_notifSeen`）
- ✍️ **署名リンクの一覧は画像なしで読む＝ `REG_SIGN_LIST_COLS` の1箇所**（`signature` を入れない）。署名ずみかは **`_regSigHas(l)`**（`signed_at`）で見る
  - 画像は要るときだけ **`_regSigEnsure(ids)`**（40件ずつ・`_regSigCache`）。一覧の小さい画像は `_regSigImgHtml()` が置き場（`data-sigid`）だけ出し、画面に入ったぶんを `_regSigHydrate()`（IntersectionObserver）がまとめて読む
  - 書類に載せるときは `_regSigForDoc(no, id)` を待ってから `_regDocData()`（`regDocPreview` / `openRegDocExport`）。⚠️ **`l.signature` を「署名ずみか」の判定に使わない**（一覧では入っていない）
  - ⚠️ **画像・大きい jsonb を持つ表を `select=*` で一覧に読まない**（候補者のリンク発行履歴も `CAND_LINK_LOG_SELECT`＝ `answers` / `draft` なし）
- 📝 **要望リストの2分ごとの読み直しは `_srPoll()`**＝ DB の `system_requests_sig()`（全行の印）が前回と同じなら読まない／タブを見ていないあいだ（`document.hidden`）は読まない
- 🧾 **操作ログに在席・既読を残さない**＝ `trg_audit_user_presence` は**状態（status）が変わったときだけ**、`trg_audit_chat_read_at` は外した。
  ⚠️ **60秒ごとに書く表・押すたびに書く表に `audit_trigger_func` を付けない**（月報の支援人数は `audit_log` の `workers` の行だけを見るので影響なし）
- 🗂 2026/11/25 に足した index＝ `chat_messages(chat_room_id, created_at desc)` / `chat_messages(created_at)` / `reg_sign_links(task_no, created_at desc)` / `reg_sign_links(task_no, worker_id)` /
- 🗂 2026/12/25 に足した index＝ `idx_audit_log_workers_status`（audit_log の `table_name='workers' and changed_fields->'status' is not null` だけ・32kB）＝ 月報・実績／評価制度の在職ステータスの記録（`_mrLoadSrc`）が3秒を超えて落ちていた。⚠️ **audit_log に index を足すときは `create index concurrently`**（書き込みを止めない）
  `workers(company_id)` / `chat_rooms(worker_id)` / `company_meetings(company_id)` / `sales_forecast(company_id)`

#### 🗄 データ管理（⚙️ 設定のいちばん下・管理者だけ ／ 画面キー `SYS_DATA_KEY`＝`sys_data`）

- 下の2つ（🩺 システムの状態 ／ 🗄 操作ログの控え）を**1つの画面**にまとめたもの＝ `buildSysDataScreen()` / `loadSysData()`。左メニューの項目 `#navSysData` は `_refreshTrashNav()` が管理者だけに出す
- **入れ物（`#sysHealthBody` / `#auditArchiveBody`）はこの画面の1組だけ**（モーダルは使わない）。🔔のチップ・カードのボタン（`openSysHealth()` / `openAuditArchive()`）は
  **`_sysDataGo(sel)` の1箇所**を通ってこの画面へ移る（操作ログの控えは `#sysDataArchive` まで動かす）
- アップデートの帯は出さない（`UPDATE_NO_BANNER_SCREENS`）。`WHATS_NEW` にも中身を書かない（管理者向け）
- 🛡 **③ セキュリティ対策のまとめ（`#sysDataSec`）＝ 中身は `SEC_SUMMARY`（1件＝ 見出し・入れた日・何が変わったか・図・ユーザーがすること・管理者が気をつけること）と `SEC_TODO`（まだ残っていること）の1箇所だけ**。図は画像を埋めず `_secFlowSvg()` が箱と矢印で描く（色は `SEC_FLOW_COLOR`）。⚠️ **セキュリティの対策を足したら、ここにも1件足すこと**

#### 🩺 システムの状態（管理者だけ ／ 上の🔔の `#sysHealthAlerts`）

- 数字は DB の **`kmt_system_health(p_user_id)`**（管理者でなければ `ADMIN_NG`）＝ DBの大きさ・容量（`cap_bytes` / `cap_warn_pct`）・大きい表の上から12・操作ログの件数・チャットの件数・RLS が無効の表の数。読むのは `loadSysHealth()`（起動の8秒あと・管理者だけ）
  - ⚠️ **この関数の中で audit_log を数えない**（公開キーは1回の通信が3秒まで。全件を数えると落ちて、アラートそのものが出なくなる）
- **何を知らせるかは `SYS_HEALTH_RULES` の1箇所だけ**（`when` 出す条件／`sig` 状態の印＝これが変わるとまた知らせる／`lv`＝`sec` セキュリティ・`warn` 改善／`act` カードのボタン）。しきいは `SYS_HEALTH_*`
- ［確認しました］＝ `sysHealthAck()` → `app_settings.sys_health_ack`（`{キー:{sig, at, by}}`）＝ 同じ状態のあいだは🔔に出さない（`openSysHealth()` の画面には残る）
- ⚠️ アップデート履歴（`WHATS_NEW`）には中身を書かない（管理者向け）
- 🔓 **いちばん大きいセキュリティの注意＝ ほぼ全部の表で RLS が無効**（公開キーでだれでも読み書きできる。新テーブルもそう作るきまり）。本当に直すには Supabase Auth でのログイン＋RLS＝ 大きな作り替え（まだやっていない）

#### 🗄 操作ログの控え（管理者だけ ／ `openAuditArchive()`）＝ **操作ログは消さない。消せるのは控えをドライブに入れた月だけ**

- 2026/11/25 に頼まれた形＝ ①容量が近づいたら管理者の🔔に出る（`SYS_HEALTH_RULES` の `db_cap`）→ ②月ごとに出力（CSV・gzip）してドライブに保存 → ③控えが入った月だけ削除
  - **容量（契約＝Proプランの 8GB）と知らせはじめる割合（80%）は DB の `kmt_db_cap_bytes()` / `kmt_db_cap_warn_pct()` の1箇所だけ**（プランを変えたらここを直す。画面は `kmt_system_health` / `audit_archive_plan` の返りを見るだけ）
- 🛡 **守っているのは DB。画面のボタンの出し入れは見た目だけ**
  - `audit_log` には削除・TRUNCATE を止めるトリガー（`trg_audit_log_guard_del` / `trg_audit_log_guard_trunc` → `_audit_log_guard()`）＝ **消せるのは `audit_archive_purge()` だけ**（MCP・SQL から直に DELETE しても `AUDIT_GUARD` で止まる）
  - 記録は `audit_archive_months`（月＝id の範囲・状態 exporting → saved → purging → purged）と `audit_archive_files`（ドライブのファイル1つ＝1行）。
    **どちらも RLS 有効・ポリシーなし＝公開キーから直接は読み書きできない**（控えの記録を外から書き足せないように）。読み書きは下の関数だけ（どれも管理者でなければ `ADMIN_NG`）
  | 関数 | すること |
  |---|---|
  | `audit_archive_plan(p_user_id)` | 月ごとの状況（月の区切り＝その月のはじめの行の id ＝ `_kmt_audit_bid()`。件数は id の幅＝めやす）・容量・夜の VACUUM の結果 |
  | `audit_archive_begin(p_user_id, p_ym)` | 出力をはじめる（今月は `MONTH_NG`。前の出力の記録は捨てて `run_id` を振り直す） |
  | `audit_archive_rows(…, p_after, p_limit)` | 出力する行（id の順に少しずつ） |
  | `audit_archive_add(…)` | ドライブに入れたファイル1つを記録。**DB が id の範囲の件数を数え直し、合わなければ `COUNT_NG`**／範囲がつながっていなければ `RANGE_NG`／ドライブのURLでなければ `URL_NG` |
  | `audit_archive_finish(…)` | もれがあれば `COVER_NG`。通れば `saved` |
  | `audit_archive_purge(…, p_limit)` | `saved` の月だけ（無ければ `NOT_SAVED`）・**容量が近づいているときだけ**（余裕があれば `CAP_OK`）・少しずつ消す。終わると夜 3:10（JST）の `VACUUM (FULL) public.audit_log` を pg_cron に1回だけ予約（`kmt_audit_vacuum`。うまくいったら次に `plan` を読んだとき予約を外す） |
- 画面は ⚙️ 設定 → データ管理 の ②（`loadAuditArchive()` / `renderAuditArchive()`。`db_cap` のカードのボタン＝ `openAuditArchive()` もここへ移る）。出力・削除の途中でブラウザを閉じようとすると止める（beforeunload）。状態は **`_aa` の1つ**、言い方は `AA_STATUS`、エラーの言い換えは `AA_ERR`
  - ① `auditArchiveExport(ym)`＝ `AA_FETCH_ROWS` 件ずつ読む → `AA_PART_ROWS` 件（か `AA_PART_CHARS`）ごとに1ファイル（列は `AA_COLS`・`_aaCsvLine()`・gzip は `_aaFile()`）→
    領収書と同じ `_uploadReceiptToDrive()` でドライブへ → `audit_archive_add`。**途中で落ちたらその月は「控えなし」のまま**（もう一度押す。ドライブに途中のファイルが残っても問題なし）
  - ② `auditArchivePurge(ym)`＝ 2回たずねてから `AA_PURGE_ROWS` 件ずつ。途中で止まったら［削除のつづき］
  - 保存先のフォルダーは `app_settings.audit_archive_drive_url`（この画面で決める。`RECEIPT_GAS_ACCOUNT` を編集者に・共有は［制限付き］）
  - ⚠️ **公開キーは1回の通信が3秒まで**＝ 月ごとの件数を `count(*)` で数えない（140万件で5秒かかった）／行も削除も小分け（落ちたら件数を半分にして続ける）
  - ⚠️ ドライブ連携（GAS）に gzip を入れるのは、こちらの環境からは試せていない（DB 側の流れは実データで試して取り消した・画面は GAS をまねて確かめた）

### 🗑 論理削除（`is_deleted`）も `sbFetch` が自動で除く

- ⚠️ 取得口ごとに `is_deleted=not.eq.true` を書いて回っていたので、
  **書き忘れた画面にだけ削除ずみが出続けていた**
  （所属機関の【人材】タブに、消したはずの人材が何度消しても出ていた。実際に起きた）
- **除くのは `sbFetch` の中の `_sbHideDeleted()` の1箇所だけ**。GET のときに
  `is_deleted=not.eq.true` を自動で付ける
- **対象の表は `SB_SOFT_DELETE_TABLES` の1箇所だけ**（DBに `is_deleted` 列がある表）。
  **列を足したら必ずここにも足すこと**
  ```sql
  select table_name from information_schema.columns
  where column_name='is_deleted' and table_schema='public';
  ```
- **自分で `is_deleted` を書いた呼び出しはそのまま通す**＝
  削除ずみを見たい画面は `is_deleted=eq.true` と書けばよい
- 呼ぶ側に `is_deleted=not.eq.true` が残っていても二重に付かない（そのまま動く）

### 🗑 ゴミ箱（⚙️ 設定 → 🗑 ゴミ箱 ／ 画面キー `trash`）

- 論理削除したものはここに入る。**開けるのも・復元も・完全に削除するのも管理者だけ**
  （サイドバーの項目は `_refreshTrashNav()` が出し入れし、画面は `renderTrash()` の先頭で見る。
  操作は `requireAdmin()` を通す）
- **出す表と1件の見せ方は `TRASH_TABLES` の1箇所だけ**（`name`＝主な名前の列／`sub`＝下の小さい文字）。
  ⚠️ **`SB_SOFT_DELETE_TABLES` と必ずそろえること**（`is_deleted` を足したら両方に足す）
- **保管日数は `TRASH_KEEP_DAYS`(90＝3か月) の1箇所だけ**。
  期限かどうかは **`_trashDaysLeft()` / `_trashExpired()` の1箇所**
  - ⚠️ **`deleted_at` が入っていないものは期限切れにしない**（いつ消したか分からないため、
    「保管期限なし」と出して残す）
- 操作は3つ＝ `restoreTrash()`（↩ 復元。`is_deleted`・`deleted_at`・`deleted_by` を消す）／
  `purgeTrash()`（🗑 行ごと DELETE）／`purgeExpiredTrash()`（🧹 期限切れをまとめて）。
  **完全削除は必ず `_confirmDeleteTwice()` で2回たずねる**（もう戻せないため）
- ⚠️ 取得は `is_deleted=eq.true` と**自分で書く**ので、`sbFetch` の自動除外は掛からない
- ⚠️ **`name` / `sub` に書いた列が1つでも表に無いと、その表だけ 400 でゴミ箱に何も出ない**（2026/12/25 に 求人案件・MTG議事録・記録簿・決定報告の控え の4つが出ていなかった）。列を書いたら `information_schema.columns` で確かめる
- ⚠️ 削除するときは **`deleted_at` / `deleted_by` も必ず書くこと**（書かないとゴミ箱で
  「いつ・だれが」が出ず、保管期限も効かない）

- スキーマ変更・データ確認は Supabase MCP（`execute_sql`）または管理画面から
- 🔒 **新テーブル・新関数は自動では公開されない**（2026/12/25 に default privileges を変えた＝ postgres が作るものは anon に権限が付かない）
  - ⚠️ **`DISABLE ROW LEVEL SECURITY` ＋ `GRANT ALL TO anon` はもう使わない**（前のきまり。公開キーだけでだれでも読み書き・削除できてしまう）
  - 新テーブルは **`ENABLE ROW LEVEL SECURITY`・ポリシーなし**で作り、読み書きは SECURITY DEFINER の関数（`SET search_path` を必ず書く）を通す。
    🔧 **ふつうの関数・トリガー関数にも `SET search_path = public, extensions, pg_temp` を書く**（2026/12/27 に public の関数28個をこれでそろえた＝ 未固定は0）
    画面から直接読む必要がある表だけ、必要な権限（たいてい SELECT だけ）を anon に個別に `GRANT` する（INSERT / UPDATE / DELETE / TRUNCATE は付けない）
  - 画面から呼ぶ関数は `GRANT EXECUTE ON FUNCTION … TO anon` を個別に書く（書かないと画面から呼べない）。管理者の操作は管理者＋暗証番号（`_kmt_pin_ok()`）を関数の中で確かめる
- ⚠️ **upsert（`Prefer: resolution=merge-duplicates`）は `on_conflict` が要る。**
  PostgREST は書かないと**主キー**で重複を見るので、「主キーとは別の一意制約」があるテーブルは
  `duplicate key value violates unique constraint …` で**保存がまるごと落ちる**
  （更新決定チェックとアナウンスの確認状況で実際に落ちた）
  - **テーブル → 一意のキー を書くのは `SB_UPSERT_KEYS` の1箇所だけ**。`sbFetch` が自動で付けるので、
    呼ぶ側は今までどおりでよい（すでに `?on_conflict=` を書いてあるものは二重に付けない）
  - **主キーとは別の一意制約を付けたら、必ず `SB_UPSERT_KEYS` にも足すこと**
    （主キーがそのまま一意のテーブル＝`app_settings.key` などは書かなくてよい）
- アプリ→Supabase はブラウザから通るので、大量データの初期投入は
  「アプリ埋め込みシード＋初回アクセス時に自動投入」方式が使える（`JOB_PROGRESS_SEED` が実例）
- 更新者は各テーブルの `updated_by` に記録する（`_curUserName()` を使う）

## 7. 主要な仕組み

### 👤 担当の名前は「姓　名」のフルネームにそろえる

- **そろえるのは `staffFullName()` / `staffFullList()` の1箇所だけ**＝ 名字だけ（「蛭田」）→ 名簿の名前（「蛭田　裕紀」）。名字が**ほかの有効なユーザーと重ならないときだけ**直す。区切り（「, 」「／」）はそのまま
  - 名簿は `_staffDir`（起動時に `loadStaffDir()`）→ 無ければ `allUsers`
- **書き込むときに `_sbFetchOne` が POST / PATCH の本文を通す＝ 担当の列は `SB_STAFF_COLS` の1箇所だけ**（担当の列を足したらここにも足す。created_by / updated_by などの記録の列は入れない）
- 選択肢の名簿は `kmtStaffRoster()`（`KMT_STAFF_ROSTER_BASE` をフルネームに直したもの）。`CV_CHECK_STAFF_FIXED` / `S117_HANDLER_TOP` も出すときに `staffFullName()` を通す
- > ⚠️ **過去の事故**（2026/12/02）: 担当欄が名字だけだったので「@蛭田」と送られて🔴自分あてにならず、選択肢に「蛭田」と「蛭田　裕紀」が2つ並んでいた。
  > 同じ日に DB の担当の列（41列）を全部フルネームにした＝ 2,238件（控えは `staff_fullname_backup_20261202`。DB の同じきまりは `_kmt_staff_full_list()`）

- 📣 **`mentions`（chat_messages / team_chat_messages）の名前も名簿の名前にそろえる＝ `mentionFullName()` / `mentionFullList()` の1箇所だけ**（名字だけ・「さん」付き・空白なし → 「姓　名」。1人に決まらないものはそのまま）。
  書くときに `_sbFetchOne` が通す（表は `SB_MENTION_TABLES`）／`expandMentions()` の個人名もここを通す／自動で送る依頼・お願いの本文の `@名前` も通す。
  DB にも同じきまりのトリガー `trg_kmt_mentions_full`（`_kmt_mentions_full()`）＝ 大房側・GAS から直接入る発言もそろう
  - > ⚠️ **過去の事故**（2026/12/02）: `extractMentions()` が `@神出　紘陽` を空白で切って「神出」だけを入れていた（5,029件。同じ日にそろえた。控えは `mentions_fullname_backup_20261202`）

### 🏢 担当（メイン／サブ）を所属機関から引く

- **引くのは `coOfRow(row)` の1箇所だけ**（人材の行でも予定の行でも同じ）
- ⚠️ 人材や予定は `companies(id,name)` のような**名前だけの embed** を持っていることがある。
  `row.companies || allCompanies.find(...)` と書くと**名前だけの embed が勝ってしまい、
  `main_staff` / `sub_staff` が無いので担当がだれにも当たらない**（実際に当たらなかった）。
  `coOfRow()` は担当の列（`CO_STAFF_COLS`）が入っている embed だけを使い、
  無ければ `allCompanies` から引き直す
- ⚠️ **`allCompanies` は起動直後はまだ空**のことがある。担当で数えるお知らせは
  `ensureCompaniesLoaded()` / `ensureAlertWorkersLoaded()` を待ってから数え、
  **あとから届いたときも数え直す**（数え直さないと 0件 のまま出なくなる）

### 手動保存と未保存リマインド

- レジストリ `_manualSave`（modalId → `{dirty, prefix, save, metaSlot, label}`）
- `bindDirtyTracking(modalId)` … 入力を監視して dirty を立てる
- `promptSaveModal(modalId, afterFn)` … 「保存しますか？」の共通ダイアログ
- `closeGenModal` / `showScreen` の両方が `_manualSave` を見るので、
  ✕ボタン・オーバーレイ・［閉じる］・画面移動のどれでもリマインドが出る
- 外国人材・所属機関・履歴書はスナップショット比較で dirty 判定
  （`_snapshotDirty()` / `_resumeFormDirty()`）＝実際に値が変わったときだけ出る
- 保存ボタンの隣に `renderSaveMeta(slotId, updated_at, updated_by)` で
  「✓ 最終更新 日時（ユーザー名）」を表示。編集中は `markSaveMetaDirty()`
- 💾 **保存できたらモーダルを自動で閉じる（閉じることで「保存できた」と分かる）。保存に失敗したときだけ開いたまま**（2026/11/24 に頼まれて変えた。前は「保存しても閉じない」だった）。
  **閉じるのは `closeModalAfterSave(modalId, closeFn)` の1箇所だけ**＝ ✕ と同じ閉じ方（そのモーダルの後片づけを通す）。
  保存の最後の `afterManualSave(modalId)` がこれを呼ぶ（最終更新を出してから閉じる）。`afterManualSave(id, {keepOpen:true})` で閉じない
  - `_manualSave` を使わない保存（支援担当者の履歴書・議事録・提携先・申請記録・更新決定チェック・面談日のまとめ入力・広告・アナウンスの確認 など）は、保存の最後で `closeModalAfterSave()` を直接呼ぶ。
    ⚠️ **新しく保存ボタンを作るときも、成功したところで必ず呼ぶこと**（失敗の catch では呼ばない）
  - 🚪 **開いたままにする例外は `SAVE_KEEP_OPEN` の1箇所だけ**＝ 履歴書作成（画面）／外国人材で在職ステータスのお願い（💬 チャットに送る）が出ているとき／
    支援スケジュールで 📅 Googleカレンダーのリンク・✍️ 電子サインのお願いを出すとき
  - 候補者の［💾 保存］は `saveCandidateAll()`＝ 2タブとも保存できたときだけ閉じる（`_cndSavingAll` のあいだは途中で閉じない）
  - 新規で作れるフォームの「作った id を覚える」（`_schedSavedId` / `_myTaskSavedId` / `_introDecSavedId` など）は、開いたままにする例外のときのために残してある
  - 画面の中の保存（月報・社内書類生成・随時届出の書類・年間カレンダーなど）とタブの中の一部だけの保存（求人の［よくある質問を保存］）は閉じない
- 求人進捗（`jobProgModal`）は【情報】(`jpf_`) と【求人票】(`jsf_`) の2タブぶんを見る。
  **どちらを保存するかは `_jpSaveOpenTab()` の1箇所**（開いていないタブを空で上書きしないため）
- 削除直後など、チェックを飛ばして閉じたいときは `forceCloseModal(id)`

### 自動保存のモーダル

`_AUTOSAVE_MAP` を参照。expense / partner / fee / user / sending / aiKn / intro は自動保存
（入力1.5秒後に保存、右下に「✅保存済」）。`null` のものは手動保存。

### チャット

#### ルームの取得は2系統に分かれている（絶対に1本化しない）

チャットは画面が2つあり、**取得も完全に別々**にしてある。片方が失敗しても
もう片方が巻き添えで消えないようにするため。

| 系統 | 出る画面 | 対象ルーム | embed |
|---|---|---|---|
| `general` | 💬 チャット | `worker_id` か `company_id` を持つ | `workers(...)` / `companies(...)` |
| `job` | 💬 求人チャット | 上記以外（`job_src_row` / `candidate_id`） | `candidates(...)` |

- 定義は **`CHAT_FETCH_GROUPS` の1箇所だけ**。取得する列を足す・変えるときはここを直す
- `_fetchChatRooms(key)` が ①詳細つき → ②embedなし → ③絞り込みもembedも無しの最小
  の順に読み直す。**どこかが失敗しても一覧が空になることはない**
- 取得に失敗した系統は `_chatFetchDegraded` に入り、`_chatDegradedNotice()` が
  一覧の上に⚠️の注意書きを出す（黙って壊れないように）
- 2系統の結果は `_mergeChatRoomRows()` で `chatRooms` 1本にまとめる。
  以降の処理（未読集計・絞り込み・表示）は今まで通り `chatRooms` を見る

> ⚠️ **過去の事故**: ver.20260814.143 で `candidates(...)` に存在しない列名
> （`jp_level`／正しくは `jp_language_level`）を書いたところ、chat_rooms の取得が
> まるごと400エラーになり、**チャットが1件も出なくなった**。
> `node --check` は列名の間違いを検出できないので、
> **embed に列を足したら必ず Supabase MCP の `execute_sql` で
> `information_schema.columns` を引いて実在を確かめること。**
>
> ```sql
> select column_name from information_schema.columns
> where table_name='candidates' and column_name in ('足したい列名');
> ```

#### 💬 求人チャットの絞り込み・凡例（💬 チャットとは別の入れ物）

- メンションの状態と合計は **`_jobChatMentionOnly` / `_jobChatMentionKind` /
  `_jobMentionDirectTotal` ほかの専用の変数**で持つ。
  **💬 チャット（人材・企業）の `_chatMentionKind` / `_mentionDirectTotal` には絶対にさわらない**
  （共用にすると、片方で絞ったときにもう片方まで絞られる）
- 合計を作るのは未読集計の中の `_sumJobOnly()`（求人ぶんだけを足す）。
  凡例は `updateJobMentionLegend()`、絞り込みは `setJobChatMentionKind()` / `setJobChatMentionFilter()`
- 並びは **📌ピン → 未読の多い順 → 最終更新の新しい順**
- 📌 **左メニューの「💬 チャット」のすぐ下に、求人チャットのショートカットを1行出す**
  （`#jobChatShortcut`。押すと `showScreen('job_chat')`）
  - **出すかどうかを決めるのは `updateJobChatShortcut()` の1箇所だけ**＝
    🔴自分あて（`_jobMentionDirectTotal`）＋ 🟡所属チームあて（`_jobMentionGroupTotal`）が1件でもあるとき
  - ⚠️ **🔵全体あて（@全員）だけのときは出さない**（毎日出ると、自分の番のときに気づけない）
  - ⚠️ **件数は数え直さない**＝ 上の2つの変数をそのまま見るので、
    💬 求人チャットの凡例・ナビのバッジと**必ず同じ数**になる
  - ⚠️ **やりとりの本体は 💬 求人チャットの画面のまま**（ショートカットに一覧を持たせない）
- ピンのボタンは `toggleChatRoomPin()` を共用する。**そのあと描き直すのは開いている一覧だけ**
  （`#chatRoomList` があれば `renderChatRooms`、`#jobChatList` があれば `renderJobChatList`）

- 🔍 **💬 チャットの検索（`#chatRoomSearch` → `chatSearch()`）**
  - 企業カードは**企業名で当たったものを先頭**（`coHit`）→ 人材名だけで当たったもの。判定は **`_chatCoHit()` の1箇所**、くらべ方は `_chatNorm()`（全角半角・大文字小文字・空白を無視）。検索中は一覧に「🏢 企業名で一致」「👤 人材名で一致」の見出しが入る
  - 👤 **人材名・管理番号で当たったものは企業カードではなく人材チャットの行をそのまま出す**（`_chatWorkerHits()` の1箇所。行は `buildChatRoomRow(r, …, false, true)`＝4つめの引数で企業名を1行足す）。検索中はピン留めのまとめ（`_prependPinnedRoomSection`）を出さない
  - 企業の中を開いていても（`_selectedGroupId`）、打てば `chatSearch()` が外して全体から探す
  - メッセージ内の検索結果（`#chatSearchResults`）は**企業カードの一覧の下**。最初はたたむ（`_chatMsgResOpen`。検索を消すと戻る）、開くと高さ `CHAT_MSG_RES_MAX_H` までで中だけスクロール。⚠️ 検索欄の下に戻さない（企業カードが下に押し出される）
- **KMTドライブのリンク**: そのチャットの「元の欄」に書き戻す。人材＝`workers.drive_url_kmt`／
  求人＝`job_progress.drive_url_kmt`（求人進捗 情報タブ）／候補者＝`candidates.drive_url_kmt`（候補者情報タブ）。
  **どこに書くかは `_chatDriveTarget()` の1箇所だけ。** こうしておくと、画面の欄とチャットの
  「📁 KMT」ボタンが必ず同じものを指す（片方だけズレない）。
  大房側ドライブは人材チャット・企業チャットだけ（求人・候補者はKMT側のみ）
- **メンション**: `chat_messages.mentions`（jsonb の名前配列）。`isMentionForMe()` が部分一致で判定し、
  一覧の @バッジ・「@メンション」絞り込み・ブラウザ通知に使われる。
  返信（↩インライン／🧵スレッド）は `_withReplyMention()` で相手の名前を mentions に自動追加する（自分宛は除外）
  - **@全員 / @all / @everyone の判定は `isMentionToAll(content)` の1箇所だけ。**
    送信時は全員の名前に展開して `mentions` に入れるが、**大房側から直接入るメッセージは
    `mentions` が空のまま届く**ので、本文からも見る（これが無いと @全員 が拾えない）
  - 🔴自分あて（`mentionDirect`）／🔵全体あて（`mentionAll`）／🟡所属チームあて（`mentionGroup`）
    の分け方は **未読集計の1箇所だけ**。合計は
    `_mentionDirectTotal` / `_mentionAllTotal` / `_mentionGroupTotal`
    - ⚠️ **見る順番がそのまま優先順位。入れ替えないこと**
      ① 本文に @自分の名前（`_mentionNamedInText()`）→ 🔴自分あて
      ② @全員（`isMentionToAll()`）→ 🔵全体あて
      ③ 自分の投稿への↩返信 → 🔴自分あて
      ④ それ以外（@チーム名の展開）→ 🟡所属チームあて
    - ⚠️ **③を②より先に見てはいけない。** 本文が「@全員」だけの投稿でも、
      それがだれかの投稿への返信だとその人に🔴が付き、
      **本文には @全員 しか無いのに自分あて**になる（実際にそう見えて指摘された）
    - 📛 **①の「自分の名前」は `_myMentionAliases()` の1箇所だけ**＝ フルネーム ＋ 名字だけ（「蛭田　裕紀」→「蛭田」）。名字は**ほかの有効なユーザーと重ならないときだけ**使う
      - > ⚠️ **過去の事故**（2026/12/02）: フルネームで始まっているかしか見ていなかったので、「@蛭田」が🟡所属チームあてになり本人が気づけなかった（「姓　名」の人ぜんぶが同じ。未読で残っていたのは 大房11・蛭田2・高村1件）
      - 本文で名指しされていれば `mentions` が空でも🔴に数える（未読集計・ブラウザ通知とも）
  - 📛 **本文から「@…」を取り出すのは `mentionTokens()` の1箇所だけ**。
    1つの `@` につき `{ head, full }` の2つを返す
    - `head` … 空白の手前まで（「@全員 よろしく」→ `全員`）＝**合言葉（全員/all…）はこっち**
    - `full` … 区切り記号の手前まで（空白は残して、くらべるときに落とす）＝**名前はこっち**
    - ⚠️ 空白で切るだけだと **「@神出　紘陽」のような全角スペース入りの名前が切れる**
    - ⚠️ 逆に空白を無視して全部つなぐと **「@全員、○○さんの件」の文中の名前を拾ってしまう**。
      だから2つに分けてあり、名前は**必ず「@のすぐ後ろが自分の名前で始まる」**ことだけを見る
    - ⚠️ 次の `@` の手前で必ず切る（1行に2つ書かれても両方拾えるように）
  - 🎨 **メンションの地・左の線・@バッジと未読の数の色は `CHAT_MENTION_STYLE`（direct／all／group）と `CHAT_UNREAD_BG` の1箇所だけ**（どれも落ち着いたグラデーション。全体あて＝青白／自分あて＝ローズ／所属チームあて＝地は水色・バッジは黄土色）。グラデーションの地はマウスを乗せても塗り替えず少し暗くするだけ
    - 上のアイコン（💬／💼／🏠）のバッジは **`_chatBadgeSkin(el, kind)` の1箇所**で塗る（HTML に書いた色は使われない）。💼 求人チャット・🏠 社内チャットの一覧も同じ `CHAT_MENTION_STYLE` / `CHAT_UNREAD_BG` を見る
  - 🔢 **企業カードの企業番号の枠は正方形＝ `CHAT_CO_NO_PX`(44＝左メニューの見出しの高さ) の1箇所**。文字は左メニューの見出しと同じ16px（5文字以上だけ13px）。企業名は左メニューの項目と同じ（13px・#1e3a5f・ふつうの太さ。未読があるときだけ太字）
  - 🎨 **企業カードのアイコンの色は `CHAT_CO_ICON_BG` の1箇所**（左メニューの見出しと同じ青→水色）。🟡所属チームあてのカード・行の地は黄色ではなく水色（`#e6f2fc`）
  - 🎨 💬 チャットの絞り込み（担当のみ・未読のみ・@メンション・申請種別）と凡例の**文字は黒、色はアイコン（丸・絵文字・@）だけ**。企業カードの「メンションが来ている人材名」のチップは**水色の地・黒の文字**（自分あてかは頭の 🔴／🟡 だけで見分ける）
  - 一覧の上の凡例（`updateMentionLegend`）の**件数を押すとその内訳だけに絞れる**
    （`setChatMentionKind`。もう一度押すと解除）。絞り方は `_chatMentionKind`
    （`''` 両方／`'direct'`／`'group'`）で、**見るのは `renderChatRooms` の中の1箇所だけ**。
    ［@メンション］のチェックは今までどおり両方まとめて（`_chatMentionKind` は空に戻す）
- **🔕 チャットの離脱（管理者の承認つき）**: `chat_leave_requests` テーブル。
  全社員が全チャットに入っているので、関係のないチャットは通知を止められる
  - 申請の単位は2つ（**`CHAT_LEAVE_SCOPES` の1箇所**）＝ `room`（チャット1件）／`company`（企業まるごと）。
    **どちらも同じ1テーブルで持つ**（`room_id` か `company_id` のどちらかが入る）
  - **承認が要るのは「自分がメイン担当・サブ担当になっている案件」だけ。
    判定は `_chatLeaveNeedsApproval(scope, id)` の1箇所**
    （企業の `main_staff` / `sub_staff`。人材チャットは人材の担当 `staffStr` も見る）
    - 担当のとき … **理由の記入が必須**（空だと出せない）→ `status='pending'` で管理者の承認へ
    - 担当外のとき … 理由は任意で、**その場で `status='approved'`**（承認欄には出ない）。
      `decided_by` に「（担当外のため承認不要）」と残す
    - 部屋が見つからないときは**安全側（承認を通す）**にする
  - **承認されると通知だけ止まる。一覧には残す**（あとから読めるようにするため）＝
    未読・メンションの数を0にし、ブラウザ通知の対象からも外す
  - **離脱しているかの判定は `_chatIsLeftRoom(r)` の1箇所だけ**
    （チャット単位で承認されたぶん＋その企業ごと承認されたぶん）。
    未読集計では `_leftRoomIds` を作って合計からも外す（バッジと一覧で必ず同じ数になる）
  - 入口は2つ。企業カードの🔔（`_leaveBtn`）と、チャットのヘッダーの🔔（`_chatLeaveHeadBtn`）。
    **同じボタンで取り消し・解除もできる**（`requestChatLeave` が状態を見て切り替える）
  - **onclick に名前を埋め込まない**。表示用の名前は `_chatLeaveName()` で引く
    （企業名に `"` が入ると属性が壊れるため）
  - **管理者ではないが「承認だけ」できる人は `APPROVE_ONLY_USERS` の1箇所だけ**（いまは アヒュ）。
  できるのは **🔕 チャット離脱の承認**（`canApproveChatLeave()` の1箇所で判定）と
  **🔁 更新の承認・依頼**（`REN_APPROVERS`）だけ。`isAdminUser()` / `requireAdmin()` は変えていないので、
  **ほかの管理者向けの画面（設定・アナウンス作成・電子印など）は使えないまま**
  - 離脱の承認は4か所で見る＝`loadChatLeavePending` / `renderChatLeaveApprovals` /
    `updateApproveAlerts` の件数 / `decideChatLeave`。**全部 `canApproveChatLeave()` を通す**
  - 💼 求人チャットぶんは今までどおり `CHAT_LEAVE_JOB_APPROVERS`（ニサ）だけ。
    `_chatLeavePendingForMe()` がふるうので、ほかの承認者の一覧には出ない
- 承認は**管理者のマイページ【✅ 承認】**（`renderChatLeaveApprovals`）。
    承認待ちの件数はサイドバーとマイページのアラート欄にも出す（`updateApproveAlerts`）。
    ⚠️ アラートから開くときの画面キーは **`my_account`**（`myaccount` では開かない。実際に開かなかった）
  - **💼 求人チャット・🧑 候補者チャットは別あつかい**（`kind='job'`）
    - **担当かどうかに関係なく必ず承認が要る**（`_chatLeaveNeedsApproval` の中で
      `is_job_chat` / `is_candidate_chat` を見て先に true を返す）。理由の記入も必須
    - **承認できるのは `CHAT_LEAVE_JOB_APPROVERS` の人だけ**（いまは ニサ）。
      ほかの管理者の【✅ 承認】には出さない。ふるいは **`_chatLeavePendingForMe()` の1箇所**で、
      一覧の件数もアラートの件数もこれを見る（必ず同じ数になる）
    - 求人ぶんかどうかは**申請したときに入れる `kind` の1つ**で見分ける
      （`_chatLeaveKind()`。あとから部屋を引き直さなくていいように列に持たせている）
    - **人材・企業のチャットは今までどおり**（`kind='general'`。担当外はその場で承認なし）
- 📌 **企業を開いたときの上の2つ（← 企業名 ／ 企業全体のチャット）は一番上に貼り付ける**
  （`renderGroupRooms` の中の `_chatStickTop` の1箇所）。人材が多い企業だと下までスクロールしたとき、
  どの企業を見ているのか分からなくなり、企業全体のチャットにも戻れなかったため
  - ⚠️ **2つまとめて1つの箱に入れて `position:sticky` にする**（別々に貼ると、
    上の高さを測って2つめの `top` を出すことになる＝計算を2つ持つ）
  - ⚠️ 箱には**必ず背景色**を付ける（透けると下の行が重なって見える）
  - 企業チャットがまだ無いときの［💬 企業チャットを開始］も同じ箱に入れる
- **ピン留め**: `chat_pins` テーブル。`room_id` が入っていれば個別チャットのピン、
  無ければ企業カードのピン（`_chatPinnedCompanyIds` / `_chatPinnedRoomIds`）。
  個別ピンは企業内リストで先頭に並び、`_prependPinnedRoomSection()` が一覧最上部にも表示する。
  **求人チャットのピンも同じテーブル**（💬 チャットの一覧は求人ぶんを最初から外しているので混ざらない）
- ☑ **選んで既読・未読にする（メールのように）**＝ 💬 チャット（キー `general`）と 💬 求人チャット（キー `job`）。
  一覧の上の［☑ 選んで既読・未読にする］（`#chatSelBar` / `#jobChatSelBar`。描くのは `renderChatSelBar(key)`）
  - ⚠️ **🏠 社内チャットの `_tcSel` / `tcMarkRooms()` とは別の入れ物**。2つの画面どうしも
    **`_chatSelMode[key]` / `_chatSel[key]` で分けて持つ**（共用にすると片方で選んだものがもう片方にも効く）
  - **書き替えるのは `chatMarkRooms(key, ids, unread)` の1箇所だけ**で、さわるのは**自分の `chat_read_at` だけ**
    - 既読 … いまの時刻／未読 … **ほかの人のいちばん新しい発言の 1ms 前**（＝件数 1。`markUnreadFromMessage` と同じ考え方）。
      発言は `chat_room_id=in.(…)` で40ルームずつまとめて引く（ルームごとに引くと数百回になる）。
      ほかの人の発言が無いルームは未読にできない（トーストで件数を知らせる）
    - ⚠️ **未読に戻した発言は `_notifSeen` に入れる**（入れないと、未読に戻しただけでブラウザ通知が鳴る）
    - ⚠️ **開いているチャットを未読にしたら `_chatCloseCurrentRoom()` で閉じる**＝ **Realtime の購読も止める**
      （止めないと新しい発言が届いた瞬間に `markChatRead` で既読に戻る）
    - `CHAT_SEL_CONFIRM_AT`(30) 件以上まとめて切り替えるときは1回たずねる
    - 数え直しは `loadChatUnread()` にまかせる＝ 一覧・バッジ・ショートカットが必ず同じ数になる
  - ［すべて選択］の対象は **`_chatSelVisible[key]` の1箇所**＝ いま一覧に出ているぶん（絞り込み・検索にそのまま従う）。
    入れるのは `renderGroupList`（企業カード＝その企業のチャット全部）／`renderGroupRooms`（その企業のチャット）／`renderJobChatList`
  - チェックボックスを作るのは **`_chatSelChkHtml(key, ids)` の1箇所**。企業カードはその企業のチャット全部を1つで選ぶ
    （企業を開けば1件ずつ選べる）。**行を押したときの動き（開く）は変えていない**
  - これまでの行ごとの ✓/◉ ボタン・ヘッダーの ◉（`toggleRoomReadStatus` / `toggleCompanyRoomsReadStatus` /
    `openMarkUnreadDialog`）は**そのまま残してある**
- **添付**: `chat_messages.attachments`（`[{url,name,mimeType,size}]`）。実体は GAS 経由で Google Drive にアップロード。
  画像（`isChatImageAttachment()` が true）は `driveImageUrl(url, 800)` でサムネイル化してチャット内に直接表示、
  それ以外はファイルリンク。表示に失敗したら `_chatImgFallback()` がリンクに戻す
  - 📁 **アップロード先のURL → フォルダIDは `_driveFolderId(url)` の1箇所だけ**。
    送るときは **`_driveFolderUrl(url)` で `https://drive.google.com/drive/folders/<id>` にそろえる**
    （古い `open?id=…` / `folderview?id=…` / IDだけ もここで拾う）
    - ⚠️ **欄には URL 以外の文字が入っている**（`なし` `-` `？` `無し` `（デモ用）` など。実際に56件あった）。
      そのまま GAS に渡すと、ドライブが
      **「指定した ID のアイテムは見つかりませんでした」**で落ちて**送信そのものが失敗していた**
      （本文も添付も消えた。実際に起きた）。
      **IDが取れないものは「未設定」としてあつかう**＝ `updateChatUploadTargetUI()` が
      そのチェックを押せなくし、**チェックも必ず外す**（外さないと押せないのに入ったままになる）
  - ⚠️ **1つのドライブが失敗しても throw しない。** 失敗した先を `uploadFails` にためて、
    **1件も入らなかったときだけ**「本文だけ送りますか？」とたずねる（`askChoice`）。
    片方に入っていればそのまま送る＝**書いた本文を絶対に捨てない**
  - ⚠️ 領収書と同じで、**`fileUrl` が返っていれば `success:false` でも入ったものとしてあつかう**
  - **エラーの言い換えは `_chatDriveErrText(err, label, url)` の1箇所だけ**
    （領収書の `_receiptErrText` と対になるもの）＝
    「指定した ID …」→ フォルダが消えている／`RECEIPT_GAS_ACCOUNT` に共有されていない ／
    「アクセスが拒否…」→ `RECEIPT_SHARE_HINT`。そのフォルダを開くリンクも一緒に出す
  - 🩺 **「返事が返ってこなかった」を「入れられなかった」と決めつけないこと。
    判定は `_chatDriveNoReply(e)` の1箇所だけ**（`Failed to fetch` / `NetworkError` /
    タイムアウト等）。**ドライブへの書き込みは終わっているのに、返事だけ受け取れない**ことがある
    - > ⚠️ **過去の事故**: 2026/09/15 に「ドライブに1件も入れられませんでした／
      > KMT Drive：Failed to fetch」と出たのに、**ファイルは両方ドライブに入っていた**。
      > そのまま入れ直すと**同じファイルが二重に入る**
    - このときは見出しも本文も**「入ったかどうか分かりませんでした」**にして、
      フォルダを開いて確かめてもらう。**入れ直させない**
    - 🔑 **いちばん多い原因はフォルダの共有設定**（`RECEIPT_SHARE_HINT` を一緒に出す）。
      ドライブ側は「ファイルを作る」→「リンクで見られるようにする」の順に動くので、
      **後半で止まるとファイルは入ったまま返事だけ返らない**＝領収書と同じ原因・同じ直し方
      - ⚠️ **大きさは関係ない**（1.05MB のPDFで実際に起きた）。
        `CHAT_FILE_WARN_MB` の警告は別の保険で、これが原因ではない
    - 🔗 逃げ道は **`_chatAttachByPastedLinks(fails)` の1箇所だけ**＝
      ドライブに入っていたら**そのファイルのリンクを貼れば添付できる**
      （アップロードし直さない）。**ファイル名ごとに1回だけたずねる**
      （同じファイルが「KMT側」「大房側」と複数行で並ぶため）
  - 📏 **大きいファイルほどこの症状が出る**（base64 で1.33倍になり、GAS への送信が重くなる）。
    **めやすは `CHAT_FILE_WARN_MB`(8) の1箇所だけ**で、`addChatFiles()` が**知らせるだけ**
    （添付は止めない）。失敗したときは `kmtLog` にファイル名と**大きさ**も残す
- 😊 **絵文字（リアクションの😊・入力欄の絵文字ボタン）の一覧は `EMOJI_GROUPS` の1箇所だけ**（タブ＝よく使う〈`COMMON_EMOJIS`〉／顔／手・人／ハート・記号／動物・自然／食べ物／活動・もの）。
  中身を作るのは `_emojiPanelHtml(mode)` の1箇所（`react`／`input`）。タブを押したときは一覧（`#emjGrid_<mode>`）だけ描き直す。
  🕘 最近使ったものは `localStorage`（`kmt_emoji_recent_<user_id>`・`EMOJI_RECENT_MAX` 件）に覚えてタブの先頭に出す
  - 🖱️ **枠の外を押したかの判定は `_emojiOutside(e, box)` の1箇所だけ**（浮かせたピッカー・入力欄のピッカーが共用。入力欄のほうも枠の外で閉じる）。
    ⚠️ **タブを押したときにタブのボタンを作り直さない**（`emojiSetTab` は色だけ塗り替える）＝
    押したボタンが document から外れて「枠の外」と見なされ、種類を切り替えるたびに枠が閉じていた（実際に閉じた）
- 🙇 **文字のスタンプ（ありがとうございます／承知しました! など）は `STAMPS` の1箇所だけ**（`t`＝送る文字／`b`＝改行の位置〈/〉／`c`＝`STAMP_COLORS`）。
  ⚠️ **画像は使わない**＝ 太い丸文字＋白いふちどりを `_stampHtml(st, size)` の1箇所で描く（`msg`／`pick`／`chip`）
  - 送ると **`STAMP_PREFIX`（`[スタンプ] `）＋ t の本文で1件のメッセージ**になる（`sendChatStamp` ／ 🏠 `tcSendStamp`）＝ 通知・一覧・大房側でも文字で読める。
    **スタンプかどうかは `_stampOf(content)` の1箇所だけ**（STAMPS に無い文字はふつうの本文のまま）。スタンプは吹き出しなしで大きく出し、✏️ 編集は出さない
  - リアクションにも付けられる（`emoji` 列に同じ文字。チップは `_reactLabelHtml()`）
  - ⚠️ **`t` は変えない**（入っているメッセージ・リアクションと結び付いている）。足すときは末尾に足す
  - ⭐ よく使うスタンプ＝ 使った回数の多い順（`localStorage` の `kmt_stamp_use_<user_id>`・`STAMP_FAV_MAX` 件）。⭐ タブと 🙇 タブのいちばん上に出す（`_stampFav()`）
  - ピッカーは mode で4つに分かれる（`react`／`input`／`tcreact`／`tcinput`）。押したときの振り分けは `emojiPick()` / `stampPick()` の2つだけ、浮かせて出すのは `openEmojiPopup()`
- 入力欄での画像貼り付けは `initChatPasteImage()`（document の paste を拾って `addChatFiles()` に渡す）
- 👀 **既読の時刻（`markChatRead`）は「いま」と「開いている部屋のいちばん新しい発言」の遅いほう**（10分先まで）＝
  送った人のパソコンの時計が進んでいても、読んだ発言が未読に残らない
- **本文のURLのリンク化**: 見つけ方は **`CHAT_URL_RE` の1箇所だけ**（`renderMessageContent`）。
  - **URLに使う文字は半角だけ**にしてある。全角・日本語まで拾うと
    「（https://…/x）を見てください」の後ろの文章までリンクに入る（実際に入った）
  - 末尾の `.` `,` `)` などは `CHAT_URL_TAIL_RE` で落とす（「…/view です。」対策）
  - **メンションの色付けとは分けて処理する**＝ URL のところで文字列を切り、
    URL 以外の断片にだけ `_mentionHtml()` を掛ける。まとめて replace すると
    `.../@user` の @ をメンションと間違えたり、作った `<a>` の中をメンションが壊す
  - リンクの色は自分の吹き出し（濃い青）だけ明るくする（`renderMessageContent(text, isMine)`）

#### 🙋 大房側ドライブURLの記入依頼（外国人材の【4. ドライブリンク】）

「大房側ドライブURL」の下の［🙋 担当者に依頼］→ 担当者を選ぶ → **その人材のチャットに
依頼を投稿し、選んだ人を @メンション**する（`askOfusaDriveRequest` / `sendOfusaDriveRequest`）。

- **依頼先の一覧と並び順は `OFUSA_REQ_TEAM`（`大房チーム`）／`OFUSA_REQ_TOP` の1箇所だけ**。
  `OFUSA_REQ_TOP` に書いた人がその順で先頭（いまは 神出　紘陽 → サンデー）、残りは名簿の順。
  `is_active=false` の人は出さない
- **文面は `OFUSA_REQ_TEXT` の1箇所だけ**
- 氏名の**全角／半角スペースの違いは同じものとして扱う**（`_ofusaNm()`）。
  名簿に `team` が入っていないときは `users` を取り直してから並べる
- 投稿は `_ensureWorkerRoomId()` で人材チャットを用意してから `chat_messages` に1件入れる。
  **`mentions` には選んだ人の名前をそのまま入れる**（本文の `@名前` だけだと、
  `@姓　名` は空白で切れて拾えない。通知の判定は `isMentionForMe()` ＝ `mentions` を見る）
- **人材を保存する前は使えない**（`editingWorkerId` が無いときはトーストで知らせる）。
  依頼したあとは欄の下に「✅ ○○さんに依頼しました ／ 💬 チャットを開く」を出す（画面だけ・DBに列は持たせていない）

### 🏠 社内チャット（`team_chat_*`）＝ **3つめのチャット。既存の2つとは別**

社員どうしが自由にグループを作って話す画面。左メニュー「社内」の**いちばん上**（📋 社内共有事項の上）。

- ⚠️ **テーブルも関数も完全に分けてある**＝ `team_chat_rooms` / `team_chat_members` / `team_chat_messages`、
  関数は **`tc` 始まり**。**`chat_rooms` に相乗りさせない**
  （上の「ルームの取得は2系統に分かれている（絶対に1本化しない）」と同じ理由＝
  片方が壊れたときに 💬 チャット・💬 求人チャットまで巻き添えになる）
- **画面キーは `TC_SCREEN_KEY`（`team_chat`）の1箇所だけ**（`SCREENS` の登録・`renderScreenContent` の
  振り分け・サイドバーがこれを見る）
- 既存チャットから**そのまま使い回しているのは「純粋な部品」だけ**＝
  `renderMessageContent()`（URLのリンク化・@の色付け）／`extractMentions()` / `expandMentions()` /
  `_withReplyMention()` / `isMentionForMe()`／`isChatImageAttachment()` / `driveImageUrl()` / `_chatImgFallback()`／
  `getChatAvatar()`／`_driveFolderUrl()` / `CHAT_FILE_WARN_MB` / `_chatDriveErrText()` / `_chatDriveNoReply()`。
  **これらには1行も触っていない**

| やること | 1箇所 |
|---|---|
| 見てよいか（公開 or 参加中） | `_tcCanSee(r)` |
| 参加しているか | `_tcIsMember(r)` |
| ルームの名前（DMは相手の名前） | `_tcRoomName(r)` |
| アイコン（画像 → 絵文字 → 頭文字） | `_tcRoomIconHtml(r, px)` |
| 1対1のキー（同じ相手のDMを2つ作らない） | `_tcDmKey(a, b)` → `team_chat_rooms.dm_key`（一意） |
| 未読の数え方 | `loadTeamChatUnread()`（サイドバーのバッジ `updateTeamChatBadge()` も一覧も `_tcUnread` だけを見る） |
| 一覧に出すルーム | `_tcVisibleRooms()` |
| 絞り込みのチップ | `TC_FILTERS` |
| アイコンの絵文字の一覧 | `TC_ICON_EMOJIS`（先頭が既定） |
| @の候補 | `_tcMentionSuggest()`（そのルームのメンバー＋@全員） |

- **グループはだれでも作れる**（［＋ グループ］）。作るときに **🌐 公開（全社員が入れる）／🔒 非公開（招待した人だけ）**
  を選ぶ（`team_chat_rooms.is_public`）。名前・説明・アイコン・メンバーは**入っている人ならだれでも**直せる
  （社内の道具なので承認は付けていない）
- **メンバーの足し引きを書くのは `tcSaveRoom()` の1箇所だけ**（いまのメンバーとの差分で POST / DELETE）
- 🚪 離脱は `tcLeaveRoom()`（自分の `team_chat_members` を消すだけ。公開グループなら入り直せる）／
  ＋ 参加は `tcJoinRoom()`（公開グループを読んでいる人に出る）
- 🗑 **グループの削除は論理削除**（`is_deleted`）。**消す前に `_confirmDeleteTwice()` で2回たずねる**。
  ⚠️ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の**両方**に `team_chat_rooms` / `team_chat_messages` を入れてある
- 🖼️ **アイコンは絵文字が既定**。画像も選べる＝ 実ファイルはチャットの添付と同じ
  **GAS → Google ドライブ（チャット用フォルダ）**に入れ、URLだけ `icon_url` に持つ。
  ⚠️ **kmt.html に画像を埋めない**（電子印・社団ロゴと同じ考え方）
- 📎 **添付の入れ先を決めるのは `_tcRoomDriveUrl(r)` の1箇所だけ**＝
  そのグループに**専用フォルダー**（`team_chat_rooms.drive_url`）があればそこ、無ければ共通のチャット用フォルダー。
  人材・企業のドライブは使わない（社内の話なので置き場を分ける）
  - 📁 **グループごとの専用フォルダー**は ⚙️ 設定の欄（`tcf_drive`）にフォルダーのURLを貼るだけ。
    **欄の下の1行（`renderTcDriveHint()`）も送信と同じ `_driveFolderUrl()` で見る**ので、
    「入ります」と出たものは必ずそこに入る（⚠️ 欄に `なし` のような文字が入っても落ちない＝
    フォルダIDが取れなければ共通のフォルダーに入る）
  - 📁 **チャットの上（［● 未読にする］の左）からも設定できる**＝ まだ無いときは［📁 フォルダーを設定］、
    設定ずみなら［📁 フォルダー］（開く）＋［✏️］（変える）。**出し分けは `_tcDriveHeadHtml(r, joined)` の1箇所**、
    入力は `openTcDriveEdit()` → `saveTcDrive()`（書くのは ⚙️ 設定と同じ `drive_url` の1列だけ）。
    直せるのは参加している人だけ。欄の下の1行は ⚙️ 設定と同じ `renderTcDriveHint(inputId, hintId)` を使う。
    保存したら**ヘッダーの `#tcDriveHead` だけ**描き直す（ペインごと描き直すと発言が消える）
  - 設定してあるグループは**チャットの上に［📁 フォルダー］**が出て、
    ファイルを選んだときも添付の欄に「→ ◯◯ 専用フォルダー に入ります」と出る
  - ⚠️ **GAS の接続先は、ほかの添付と同じく `localStorage.kmt_gas_url` → 無ければ `KMT_DRIVE_GAS_URL`**
    （`_tcUploadFiles` の1箇所）。以前は既定値を持っておらず、設定を開いたことのない人は
    **「GAS URL または保存先が未設定です」で必ず送れなかった**（実際に送れなかった）
  - ⚠️ **専用フォルダーは `RECEIPT_GAS_ACCOUNT`（kmt@k-m-t.jp）に編集者で共有されていないと入らない**
    （ドライブが「指定した ID のアイテムは見つかりませんでした」で落とす）。
    **「リンクを知っている全員（編集者）」の共有にはしない**（領収書と同じ理由）
  - ⚠️ **アイコン画像は専用フォルダーに入れない**（`_tcUploadFiles(_tcRoomDriveUrl(null))` を渡す）＝
    書類を入れる場所に見た目の画像を混ぜないため
  - ⚠️ **1件も入らなかったときだけ「本文だけ送りますか？」とたずねる**＝ **書いた本文を絶対に捨てない**
    （既存チャットとまったく同じ考え方。言い換えも `_chatDriveErrText()` を共用する）
- 😊 **リアクションは `team_chat_reactions`**（`room_id` ＋ `message_id` ＋ `user_id` ＋ `emoji`。一意は message_id,user_id,emoji）。
  **読むのは `loadTcMessages` の1箇所**（ルームごとに1回。変わったら既読と同じく描き直す）、**書くのは `tcToggleReaction()` の1箇所**（参加している人だけ）。
  入力欄の［😊］から絵文字・🙇 スタンプ（`tcinput`）
- 👀 **既読は `team_chat_members.last_read_at` の1箇所**（書くのは `_tcMarkRead()` だけ）
  - ✓✓ **発言ごとの既読（人数とだれか）は `_tcMsgReaders(m)` の1箇所だけ**＝ そのルームのメンバーのうち、
    `last_read_at` が発言の送信時刻より後の人。**送った本人は数えない**（💬 チャットの `_msgReaders` と同じ考え方）。
    新しいテーブルは作らない
    - 発言の下に「✓✓ 既読 2 / 5」（全員なら「全員既読」）＝ `_tcReadReceiptHtml(m)`。
      押すと `showTcReaders()` が **読んだ人（時刻）と、まだ読んでいない人**を出す
      （メンバーが決まっているので未読の人も出せる＝💬 チャットとちがうところ）
    - 12秒ごとの読み直し（`loadTcMessages`）で**開いているルームのメンバーも読み直す**。
      ほかの人が読んだだけのときは**スクロールを動かさず描き直すだけ**（既読にし直さない）
    - ⚠️ **変わったかの印（`_tcReadSig`）に自分の行を入れない**＝ 開いているあいだ自分の既読は毎回進むので、
      入れると12秒ごとに描き直し・既読の書き込みが続く
- ↩ **返信の引用を押すと返信元の発言へ飛ぶ（LINE と同じ）＝ `tcScrollToMsg(msgId)` の1箇所**（発言の行に `data-tcmid` を付けてある。💬 チャットは `scrollToChatMsg()`＝ `data-mid`）
- 🔔 通知は `_tcNotify()`。**同じ発言で二度出さない**（`_tcNotifSeen`）／
  ⚠️ **開いた直後の既存分では鳴らさない**（`_tcLoaded` を見る。ログインのたびに古い未読で鳴らないため）
- 🔁 画面を開いているあいだだけ `TC_POLL_MS`(12秒) で読み直す。
  **ほかの画面に移ったら自分で止まる**（`_tcStartPoll` の中で `currentScreen` を見る）
- ⚠️ **未読を数えるときに読む発言は `TC_UNREAD_SCAN`(800) 件まで**（`limit` を書くので `sbFetch` の
  ページ送りには入らない）。これより古いものは未読に数えない
- 💬 **発言の削除は論理削除**（`deleted_at`）＝ 一覧には「🗑️ このメッセージは削除されました」と残す。
  消せるのは**自分の発言だけ**
- ✏️ **発言の編集**（［✏️ 編集］→ その場の入力欄 →［💾 保存］／Ctrl+Enter）。
  **できるかどうかは `_tcCanEdit(m)` の1箇所だけ**＝
  **自分の発言はだれでも** ／ **自動メッセージ（`team_chat_messages.is_auto`＝グループの説明など）は管理者**
  （だれの名前で入っていても直せる。いまは総務の2グループの説明に `is_auto` を付けてある）。
  ⚠️ **自動メッセージを新しく入れるときは `is_auto=true` を付けること**（付けないと入れた本人しか直せない）
  **同じ行の `content` ＋ `edited_at` を書き替えるだけ**（行を増やさない＝既読・未読の数は変わらない）。
  @メンションは送信と同じ作り方（`extractMentions` → `expandMentions` → `_withReplyMention`）で付け直す。
  時刻の横に「（編集済み）」を出す
  - 📜 **編集履歴は `team_chat_message_edits`（1回の編集＝1行：変更前・変更後・だれが・いつ）**。
    **見られるのは管理者だけ**＝「（編集済み・履歴）」を押すと `openTcEditHistory()` が開く（`requireAdmin()`）。
    管理者以外には「（編集済み）」の印だけを出す
  - ⚠️ **保存は「履歴を書く → 本文を直す」の順。履歴が書けなかったら本文も直さない**（`tcSaveEdit`）＝
    履歴の残らない編集を作らない。直した内容は入力欄に残る
  - 履歴の無い古い編集（ver.20260924.1 のあいだ）は、履歴の画面に「中身が記録されていません」と出す
  - **いま編集している発言は `_tcEditingId` の1箇所だけ**（入力中の文字は `_tcEditDraft`）
  - ⚠️ **編集中は12秒ごとの読み直しで描き直さない**（`loadTcMessages` の中の1箇所）＝
    描き直すと入力欄が作り直されて、打っている途中の文字が消える
  - 直したまま別のルーム・画面へ移るときは1回たずねる（`_tcEditLeaveOk()` ／ `showScreen` の中）
- ☑ **メールのように選んで既読・未読にする**（一覧の上の［☑ 選んで既読・未読にする］→ チェック →［✓ 既読にする］／［● 未読にする］）。
  ［すべて選択］は**いま一覧に出ている・参加しているルームだけ**（絞り込み・検索にそのまま従う）。
  開いているチャットはヘッダーの［● 未読にする］でも未読に戻せる
  - **書き替えるのは `tcMarkRooms(ids, unread)` の1箇所だけ**で、さわるのは**自分の `team_chat_members.last_read_at` だけ**
    （発言そのもの・ほかの人の既読・💬 チャット／💬 求人チャットの `chat_read_at` には一切ふれない）
    - 既読 … いまの時刻／未読 … **ほかの人のいちばん新しい発言の 1ms 前**（＝その1件が未読＝件数 1）。
      ほかの人の発言が1件も無いルームは未読にできない（トーストで件数を知らせる）
  - 選んでいるのは **`_tcSel` の1箇所**（選択モードは `_tcSelMode`）。**参加していないルームは既読の記録が無いので選べない**
  - ⚠️ **未読に戻した発言は `_tcNotifSeen` に入れる**（入れないと、未読に戻しただけでブラウザ通知が鳴る）
  - ⚠️ **開いているチャットを未読にしたら閉じる**（開いたままだと読み直しですぐ既読に戻るため）
  - 数え直しは `loadTeamChatUnread()` にまかせる＝ 一覧・サイドバーのバッジ・ショートカットが必ず同じ数になる
- ⚠️ **`showGenModal` は本文しか受け取らない**ので、モーダルのフッターは
  **`_tcFooterHtml()` の1箇所**で本文の最後に足す
- 🔴🔵 **自分あて／全体あての分け方は `_tcMentionKind(m)` の1箇所だけ**
  （`''`／`'direct'`🔴／`'all'`🔵）。合計は `_tcMentionDirectTotal` / `_tcMentionAllTotal`
  - ⚠️ **見る順番がそのまま優先順位**（💬 チャットの未読集計とそろえてある）＝
    ① 本文に @自分の名前（`_mentionNamedInText()`）→ 🔴 ② @全員（`isMentionToAll()`）→ 🔵
    ③ それ以外で `mentions` に自分がいる → 🔴
  - ⚠️ **③を①より先に見てはいけない**＝ 本文が「@全員」だけの投稿でも `mentions` には
    全員の名前が入っているので、**全部が🔴自分あてになってしまう**
  - そのため未読集計の GET には **`content` も入れてある**（`mentions` だけでは分けられない）
- ↗ **左メニューの「💬 求人チャット」のすぐ下に、社内チャットのショートカットを1行出す**
  （`#teamChatShortcut`。押すと `showScreen('team_chat')`）
  - **出すかどうかを決めるのは `updateTeamChatShortcut()` の1箇所だけ**＝
    🔴自分あて ＋ 🔵全体あて が1件でもあるとき。呼ぶのは `updateTeamChatBadge()` の最後
  - ⚠️ **💼 求人チャットと違い、🔵全体あて（@全員）だけのときも出す**
    （社内の連絡はそれ自体が用件で、見落とすと困るため。実際にそう頼まれた）
  - ⚠️ **件数は数え直さない**＝ 上の2つの合計をそのまま見るので、
    一覧の @バッジ・ナビのバッジと**必ず同じ数**になる
  - ⚠️ **やりとりの本体は 🏠 社内チャットの画面のまま**（ショートカットに一覧を持たせない）
  - 色は**青**（`#eff6ff` / `#93c5fd` / `#1e40af`）＝ オレンジの求人チャットと一目で見分けるため

### 📒 社内ノート（社内 → 📒 社内ノート ／ 画面キー `GN_SCREEN_KEY`＝`group_notes`）

STOCK のような「メンバーだけが見られるノートの入れ物」（旧名グループノート。**テーブル名・関数名・画面キーは `group_*` / `gn` のまま**）。**左メニューは【社内】の 📋 社内共有事項 のすぐ下**（🔑 STOCK共有 の上）。左＝入れ物／まん中＝ノートの一覧／右＝ノートの中身の3ペイン。

| 実体 | 中身 |
|---|---|
| `group_note_folders` | 1行＝1グループ（名前・説明 `topic`・`icon_emoji`・`drive_url`）。論理削除 |
| `group_note_members` | だれがメンバーか（`folder_id` ＋ `user_id` で一意） |
| `group_notes` | ノート（`title` / `content_html` / `attachments`）。論理削除 |

- 📱 **スマホ（`GN_MOBILE_MAX`＝768px 以下）では3列をならべず1画面ずつ**＝ どれを出すかは `#gnWrap` の `data-gnpane`（folders／notes／note）の1つだけ、
  切り替えは **`gnSetPane()` の1箇所**（`gnOpenFolder`＝notes／`gnOpenNote`・新規ノート＝note／読み込み直後＝folders）。戻るのは上の帯 `#gnMobBar`。見た目は CSS の `@media(max-width:768px)` の `#gnWrap` の1かたまり（パソコンは今までどおり3列）
- **見られるのはメンバーだけ**（公開のグループは作らない）。判定は **`_gnIsMember(f)` の1箇所だけ**で、
  一覧に出すグループもここを通す。グループは**だれでも作れる**、設定・メンバーは**メンバーならだれでも**直せる
- **メンバーの足し引きを書くのは `gnSaveFolder()` の1箇所だけ**（いまのメンバーとの差分で POST / DELETE）。
  🚪 抜ける＝`gnLeaveFolder()`（自分の行を消すだけ）／🗑 削除＝`gnDeleteFolder()`（論理削除・2回たずねる）
- 👤 **メンバーが自分1人だけ＝個人ノート。判定は `_gnIsSolo(f)` の1箇所だけ**（別の列は持たない）。
  作るとき・⚙️ 設定で「👤 個人（自分だけ）／👥 グループ」を選ぶ（`gnPickKind()`。値は `_gnEditKind`）。
  個人を選ぶと保存でメンバーは自分だけになる（ほかのメンバーがいれば1回たずねる）。個人ノートに 🚪 抜ける は出さない
- 🔐 **管理者は、個人ノートもグループも（メンバーでなくても）開ける。見てよいかは `_gnCanSee(f)` の1箇所だけ**
  （メンバー ／ 管理者）。管理者として（メンバーでないのに）見ているかは `_gnAdminView(f)`、
  だれのノートかの説明は `_gnOwnerText(f)` の1箇所
  - 左の一覧のいちばん下に「🔐 ほかの人のノート（管理者）」として**たたんで**出す（`_gnAdminOpen`）
  - 🔐 **入れ物の見出しの ⚙️ 設定 のとなりの［🔐 管理者設定］（`_gnAdminBtnHtml()` の1箇所。管理者だけに出す。
    入れ物を開いていないときも見出しの位置に出す）＝ `openGnAdminList()` / `renderGnAdminList()` の1組**。
    ⚠️ 管理者向けの変更なので、アップデートのお知らせ（`WHATS_NEW`）には中身を書かない（`notify:false` / `screens:[]`）。
    持ち主・メンバー・件数・最終更新・管理者が最後に開いた日時の一覧で、行を押すと `gnOpenFolder()` を通る（確認と記録は同じ）
  - 開くときに1回たずね、**`group_note_folders.admin_viewed_at` / `admin_viewed_by` に残す**（`gnOpenFolder` の中）＝
    本人・メンバーの画面の上に「🔐 管理者（◯◯）が 日時 にここを開きました」と出る
  - 管理者として見ているあいだは ⚙️ 設定・メンバーは出さない（設定を直すと管理者がメンバーに入ってしまうため）。
    ノートを読む・書くことはできる
  - 画面を開いたとき自動で開くのは**自分がメンバーのものだけ**（`loadGroupNotes`）
- 📖 **画面右上の［📖 使い方］は `openGnGuide()`。文章は `GN_GUIDE_*` の一かたまりだけ**
  （説明・2つの種類・📦 STOCK からの引っ越し・使いかた・使用例・気をつけること）。仕組みを変えたらここも直すこと
- ⚠️ 社内チャット（`team_chat_*`）とは**テーブルも関数も分けてある**（関数は `gn` 始まり）。
  メンバーの選択肢だけ `_tcUserList()` を共用する
- 📝 **ノートの中身は求人・候補者のフリーノートと同じ部品**＝ `NOTE_SCOPES.group`。
  表・文字の大きさ／色・添付はそのまま。違うところは**スコープのフックだけ**（⚠️ **社内ノートだけは自動保存しない**＝ `manual`）
  | フック | 中身 |
  |---|---|
  | `render` | `renderNotes()` の代わりに `renderGnMain()` で描く |
  | `drive` | 添付の入れ先＝ **`_gnDriveDest()` の1箇所**（グループの `drive_url` → 無ければ共通のチャット用フォルダー） |
  | `soft` | `deleteNote()` を論理削除にする（2回たずねる） |
  | `links` | ツールの［📎 ファイルを貼る］［🔗 リンク］を出す |
  | `conflict` | `saveNote()` の前に、**ほかの人が**あとから保存していないかを見て、上書きしてよいかを1回たずねる（キャンセルなら保存しない） |
  | `manual` | **自動保存しない**（💾 を押したときだけ書く）。添付・リンクの追加や外したときも未保存の印を付けるだけ |
  | `onAdd` / `onDelete` / `afterSave` | 開いているノート・一覧の描き直し |
  - ⚠️ **求人・候補者のノートにはフックが無いので動きは今までどおり**（添付の `success:false` でも `fileUrl` があれば入ったものとする、だけ共通で直した）
- 📎 **本文に入れるファイルのリンクは `.jn-file`**（作るのは `_jnFileChipHtml()` の1箇所・`contenteditable=false`）。
  押すと新しいタブで開く（document の click で拾う）。入れる位置は **`jnSaveRange()` で覚えたカーソル**
  （ファイルを選んでいるあいだにフォーカスが外れるため）→ `jnInsertAtRange()`。表のマスの中にも入る
  - ［📎 ファイルを貼る］＝ `addNoteFiles(scope, id, files, {insert:true})`（アップロードして本文にも入れる）／
    ［🔗 リンク］＝ `addNoteLink()`（アップロードせずURLだけ）。どちらも下の📎添付の一覧にも入る
  - 🗑 **本文のファイルを消すのは `jnFileDelete()` の1箇所**＝ チップにマウスを乗せると、すぐ上に［↗ 開く］［🗑 削除］
    （`#jnFileBar`。出し入れは `_jnFileBarShow()`。開くか消すかを取り違えないよう文字付きのボタンを並べる）。**消す前に1回たずねる**。本文のどこにも同じファイルが残らなければ📎添付の一覧からも外す
    （`_noteSnapAtt()` で控えてから＝保存せずに移れば戻る）。⚠️ チップの HTML は変えない＝［✕］は `document.body` に置く
- 検索は**一覧の中身だけ**描き直す（`setGnQuery` → `_renderGnNoteItems`。検索欄を作り直すと日本語入力が切れる）。
  並べ方は **`GN_SORTS` の1箇所**（更新日／作成日／タイトル）。アイコンは `GN_ICON_EMOJIS`
- 💾 **社内ノートは手動保存。未保存のまま移るときにたずねるのは `noteManualUnsavedOk()` の1箇所だけ**
  （［💾 保存して移動］／［保存せずに移動］／［キャンセル］。有無は `noteManualHasUnsaved()`）
  - 呼ぶのは `showScreen`（社内ノートから出るとき）／`gnOpenNote` / `gnOpenFolder` / `addNote`（manual のスコープ）／
    `loadGroupNotes`（🔄 更新）／`gnLeaveFolder` / `gnDeleteFolder` ／ `beforeunload`
  - ⚠️ `flushNoteSaves()` と入力欄の `onblur` は **manual のスコープを書かない**（勝手に保存しない）
  - ⚠️ **添付は選んだ時点でメモリの `attachments` を書き替える**ので、書き替える前に `_noteSnapAtt()` で控え、
    保存せずに移るときは `_noteSavedAtt` から戻す（戻さないと一覧の📎の数がずれる）。ファイル自体はドライブに残る
  - 求人ノート・候補者メモ（manual なし）は今までどおり自動保存
- ⚠️ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に `group_note_folders` / `group_notes` を入れてある

### 🏢 社内管理（社内 → ⑪ 社内管理 ／ 画面キー `OM_SCREEN_KEY`＝`org_mgmt`）

- 実体＝ `org_units`（code＝ all 社内全体／dept 部／sec 課＝ parent_code で部にぶら下がる・`overview` 概要）／`org_unit_members`（unit_code・user_id〈人事だけの人は空〉・user_name・position・duties＝タスクと役割分担）／`org_issues`（grp 大項目・sub 中の項目・issue・improvement・plan・status・assignees jsonb・due_date）。後ろ2つは論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）
- メンバーと役職ははじめ人事管理システム（`employees`）から写した（`source`＝hr）。⚠️ 名前は DB にだけ持つ
- **見られる人は `app_settings.org_mgmt_members`（ユーザーidの配列・管理者が［閲覧メンバーの設定］で足す・外す）＋ 管理者＝ `_omIsMgmt()`**。それ以外の人は自分が入っている部・課だけ（`_omCanSee()`）。左メニューの出し入れは `refreshOrgNav()`（`_refreshTrashNav()` から呼ぶ）
- **書けるのは `_omCanEdit()` の1箇所だけ**＝ 管理者／部＝その部の部長／課＝その課のリーダー・上の部の部長（社内全体は管理者）。メンバーを足せるのは `_omCanAddMember()`＝ 管理者・部長・リーダー（ほかの課にも）
- 🗓 **通常業務の一覧＝ `org_tasks`**（content・freq＝ `OM_FREQS`・assignees＝名前の配列・sort＝番号）。概要のすぐ下（`_omTasksHtml()`）、並べ替えは `omMoveTask()`。メンバーの表の「タスク・役割分担」（自由記入）の下に、その人が担当する業務を番号つきで出す（`_omMembersHtml()`）。論理削除＝ 両方のリストに入れてある
- WEB作成事業部は部長なし（書けるのは管理者だけ）
- 🏢 **社内全体の ① の下に組織図＝ 人事管理システムの組織図（HR DB `brktkgkbmcqubeuhehpv` の `org_chart` id=main）を写したもの＝ `app_settings.org_chart_hr`（{synced_at, hr_updated_at, doc}）**。読むのは `_omLoadHrChart()`、入れ物は `_omOrgTreeHtml()`、中身は `_omHrChartHtml()` の1組（操作＝ 人で見る／部署で見る・範囲・仕事の説明・英語版・拡大縮小・出力は `_om.hrc` の1つ。下に 各部のメイン仕事・2つのグローバル人材課の違い・報告の流れ）。HR の部・課 → 社内管理の部・課は `OM_HR_UNIT_MAP`（押すと `omPick()`）。⚠️ 人事管理の DB は RLS で外から読めないので、人事管理で直したら SQL で写し直す（2026/12/24 に写した）。名前は DB にだけ持つ
- 🖊 **画面の見出しの「記入者」は実際の責任者の名前（役職）＝ `_omUnitHeads()` の1箇所**（部＝部長／課＝リーダー〈いない課はメンバー全員〉。課に部長は書かない。社内全体・だれもいないときは「管理者」）
- 💬 **課題ごとの「改善点の意見」＝ `org_issue_opinions`（課題 × 人で1行・一意は issue_id,user_id）**。書けるのは部長・リーダー・管理者＝ `_omCanOpine()`。課題の行のすぐ下に出す（`_omOpinionRowHtml()`）、社内全体の課題では部長・リーダー全員（`_omLeaders()`）のうちまだ書いていない人を赤で出す
- 🔕 社内管理の変更はアップデートのお知らせ（`WHATS_NEW`）に出さない（そう頼まれた）
- 📨 **ほかの部署・課への課題の提示＝ その画面を見られる人ならだれでも（`_omCanPropose()`）**＝［＋ 課題を提示］。具体的な改善計画・期限は任意、状況・対応担当は出さない（`org_issues.proposed_by`＝提示した人・一覧に「提示：◯◯」）。
  開き方は `openOmIssue()` の `mode` の1つだけ（full＝書ける人／propose＝提示・自分の提示を直す／plan＝その部・課のメンバーが計画だけ書く＝ `_omIsUnitMember()`）。計画を書いた人は `plan_by` / `plan_at`
- 👥 **リーダーがいない課は、その課のメンバー全員が書ける**（`_omCanEdit()` の最後。営業課＝蛭田・高村の2人だけ・2026/12/23）
- ✏️ **課題の一覧はスプレッドシートのようにその場で直す（小窓では直さない）**＝ 欄を押して書き、離れると保存。**1つの欄を書くのは `omIssueSet(id, 列, 値)` の1箇所だけ**、直してよい欄は **`_omIssueFieldOk(x, u, 列)` の1箇所だけ**（書ける人＝全部／提示した本人＝課題・改善点・計画・期限／その部・課のメンバー＝計画だけ）。文の欄の［⤢］＝ `openOmIssueBig()`（大きな欄）、対応担当＝ `openOmAssignPick()`（チェックを変えるたびに保存）、大項目・中の項目の見出し＝ `omIssueRename()`（その見出しの課題をまとめて書き替え）。左の列に通し番号。［＋ 課題を追加／提示］だけは今までの小窓（`openOmIssue('')`）
- 🗓 社内全体の週次ミーティングの課題は 2026/12/23 に「進行」を 流れ・確認事項・進行役・頻度・時間 の5行（中の項目＝週次ミーティングの進行）に分けた＋ 参加・不参加・遅刻のルール
- ✅ **左の一覧の上の【やることリスト】＝ 中身・期限・だれのものかは `OM_TODOS` の1箇所だけ**（`who`＝ leaders 部長・リーダー全員／unitHead 部は部長・課はリーダー〈いない課はメンバー全員〉＝ `_omUnitHeads()`／unitAll その部・課のメンバー全員／mgmt 閲覧メンバー／all 全員）。左の一覧の上はボタン1つ（残りの件数）だけ＝ `renderOmTodo()`、押すと右側がやることリストのページ（小窓ではない＝ `_om.view`＝'todo'・`openOmTodo()` → `_renderOmTodoPage()`。左の部署を押すと戻る）。タブ①【あなたのやること】＝ `_renderOmTodoBody()`（自分の分だけ＝ `_omTodoRows(true)`・済み／まだ・［開く］・下に「このあと：」の流れ）／②【スケジュール】＝ `_omTodoCalHtml()`（スライドと同じ形＝ 上が線表〈今日の週の月曜〜いちばん遅い期限＋4日・期間＝ from〜due の帯／from が無いものは範囲のはじめ〜due の帯＋◆・今日の縦線〉、下が期限の順のカード。色・短い名前は `OM_TODOS` の `c` / `s`）／③【全体の進み】＝閲覧メンバーだけ（`_renderOmTodoAll()`。タブは `_om.todoTab`）。済みかは 意見＝ 社内全体の `OM_WEEKLY_GRP` の課題ぜんぶに意見がある（`_omOpinionDoneBy()`）／記入＝ 概要・通常業務・課題がある（`_omFillMissing()`）／ほかは手で ✓＝ `app_settings.org_mgmt_todo_done`（{キー:{at,by}}・書くのは `omTodoToggle()` の1箇所。✓を付けられるのは責任者と管理者）
- 🗂 **右側は横タブ3つ＝ `OM_MAIN_TABS(u)` の1箇所だけ**（① 部署について＝概要＋通常業務／② メンバーと役割／③ 課題・改善点・具体的な改善計画。社内全体は ① 社内全体について／② 部署とメンバー）。3つともDOMに置いて `setOmTab()` が display で切り替える＝ 書きかけの概要が消えない。いまのタブは `_om.tab`（部署を移っても同じタブのまま）。見出しの番号はタブごとに1から
- 役職は `OM_POSITIONS`、状況は `OM_STATUSES`。課題の一覧は 大項目 → 中の項目 でまとめる（`_omIssuesHtml()`）
- 📒 部署ノート・課ノート＝ 社内ノートの入れ物（`group_note_folders.org_unit_code`）。`omOpenNote()` が無ければ作り、開くたびに部（＋下の課）／課のメンバーを `group_note_members` に足す

### 🔑 STOCK 共有アカウントの貸出ボード（社内 → 🔑 STOCK共有 ／ 画面キー `STOCK_SCREEN_KEY`＝`stock_accounts`）

STOCK は同じアカウントに別の端末でログインすると前の人がログアウトされるので、
**「いまだれが使っているか」をボタンとステータスだけでやりとりする**（チャットには流さない＝そう頼まれた）。

| 実体 | 中身 |
|---|---|
| `stock_accounts` | 1行＝1アカウント（いまは3つ）。使用中＝`holder_id` / `holder_name` / `since`、最後に使った人＝`last_user` / `last_until` |
| `stock_account_log` | 1回の利用＝1行。終わり方 `end_kind`＝ `return` 返却／`taken` 代わりに使用（`ended_by`）／`auto` 自動で空きに／`force` 管理者が空きに戻した（`ended_by`＝押した人。履歴は「◯◯さんが空きに」＝「管理者」の文字は出さない） |
| `stock_account_secrets` | **ID・パスワード。RLS を有効にしてポリシーなし＝公開キーから直接は読めない** |

- **状態を決めるのは `_stockStateOf(a)` の1箇所**（`free`／`mine`／`busy`）。
  🚫 **自動で空きに戻さない（全部手動で［■ 返す］）＝ `STOCK_AUTO_RELEASE_HOUR` が `null`**（そう頼まれた）。
  数字（例 18）を入れると毎日その時刻に空きに戻る仕組みが元どおり動く＝ 判定は `_stockCutoff()` / `_stockExpired()` の1箇所、
  カードの「⏱ ◯:00 に自動で空きに戻ります」は `_stockAutoHtml()`、使い方の文は `STOCK_GUIDE_NOTES` が同じ値を見て出し分ける。
  サーバーで時刻に動くものは無いので、戻すときは**だれかの画面が読み込んだときに見つけて書く**（`loadStockAccounts()`）
- **使用中の人を外すのは `_stockRelease(a, kind)` の1箇所だけ**（返す／代わりに使う／自動）。
  ⚠️ **書くときは必ず「いまの holder_id」を条件に付ける**（`holder_id=eq.◯` ／ 空きを取るときは `holder_id=is.null`）＝
  同時に2人が押しても片方だけが通る。返りが0件なら「先にほかの人が…」と知らせる
- 入口は `stockUse(id)`（空き → 使う ／ 使用中 → `askChoice` で確認してから代わりに使う）と `stockReturn(id)`
- 🔐 **返し忘れを管理者が空きに戻す＝ `stockForceRelease(id)`**（`requireAdmin()`）。ほかの人が使用中のカードに
  管理者だけ［🔐 空きに戻す（管理者）］が出る（`.stk-force`）。確認を1回出してから `_stockRelease(a, 'force', 管理者名)` を通す
  - ⚠️ **STOCK本体からログアウトさせるわけではない**（この画面の表示を空きに戻すだけ。次の人がログインした時点で前の人が落ちる）
  - 履歴の言い方は **`_stockHowText(l)` の1箇所だけ**（画面の `_stockHowHtml()` も CSV もここを通す）
- 🔒 **ID・パスワードは DB の関数を通してだけ読み書きする**（`stock_account_secrets` は公開キーから直接は読めない）
  - 👀 **見るのはログインしている全員・暗証番号なし**＝ `stock_secret_list(p_user_id)`（`is_active` のユーザーなら全アカウントぶん返す）。
    読むのは **`_stockLoadSecrets()` の1箇所**で、`loadStockAccounts()` が画面を描く前に呼ぶ。
    カードではパスワードは伏せ字（👁 で表示・📋 でコピー）。画面を離れたら手元から消す（`_stockHideSecrets()`）
  - ✏️ **変更は管理者だけ**＝ `stock_secret_set(...)`。**暗証番号（`users.pin_code`）を聞くのはこのときだけ**
    （`_stockNeedPin()` → `stockSubmitPin()` が `stock_secret_get` で確かめる。まちがいなら `_stockPin` を空に戻す）
    - ⚠️ 暗証番号の欄は `type="text"` ＋ `-webkit-text-security:disc`（`type="password"` だと Chrome が「パスワードを保存」を出す。実際に出た）
  - 呼ぶのは **`_stockRpc()` の1箇所だけ**。⚠️ **`sbFetch` を使わない**（送った中身＝暗証番号・パスワードを操作ログ `kmtLog` に残すため）
  - ⚠️ **kmt.html に ID・パスワードを1文字も書かない**（公開リポジトリのため）
  - ⚠️ 暗証番号（`users.pin_code`）自体は公開キーで読めるつくりなので、**技術的に知識のある人が公開キーを使えば取り出せる**。
    本当に守るには Supabase Auth でのログインに変える必要がある（いまはそこまでしていない）
- 📜 **ボードの使用履歴は `STOCK_LOG_LIMIT`(40) 件まで**。**過去の全期間は管理者だけ**＝ 履歴の見出しの右の
  ［🔐 全期間の履歴（管理者）］（`openStockLogAll()`）。期間（開始日）・アカウントで DB から引き（`limit` を書かない＝`sbFetch` が最後まで読む）、
  使った人で絞り、人ごとの回数・時間と CSV を出す。状態は `_stockLogAll` の1箇所、終わり方の文字は `_stockHowHtml()` をボードと共用
- 左メニューの「空き n/3」は `updateStockBadge()`。起動時に `startStockBadge()` が読み、`STOCK_BADGE_MS`(60秒) ごとに読み直す。
  画面を開いているあいだは `STOCK_POLL_MS`(20秒) ごと
- 使っている人のオンライン／離席は `userPresence`（🟢 だれがいま使っているか の節）をそのまま見る
- 📖 **［📖 使用方法確認］は画面のいちばん上**（`openStockGuide()`）。**文章は `STOCK_GUIDE_STEPS` / `STOCK_GUIDE_NOTES`、
  見本は `_stockGuideSamplesHtml()` の1箇所だけ**。見本は**画像を埋めず、本物と同じ部品（`.stk-card` など）で描く**＝
  kmt.html を重くしない・画面を直せば見本の見た目も追従する。仕組みを変えたらここも直すこと

### 大房行政書士法人 案件システムとの連携

KMT → 大房の「📥 受信トレイ」に案件依頼を直接入れる仕組み。

- 大房は**別のSupabaseプロジェクト**（`ehwlgbwpycglmopiqyty`）。受信トレイの実体は
  **`intake_requests` テーブル**で、`status='pending'` が未確認として並ぶ
- 従来は KMT → 依頼スプレッドシート → 大房のGAS巡回 → `intake_requests` だったので反映が遅かった。
  いまは `ofusaFetch()` で同じ行を直接 INSERT している（スプレッドシート送信も従来どおり残してある）
- 接続先は `OFUSA_SB_URL` / `OFUSA_SB_KEY`（大房の公開ページに埋まっているのと同じ publishable キー）。
  `OFUSA_AGENCY_NAME` は大房の `agency_master` に登録されている KMT の機関名
- **書き込むテーブルは `intake_requests` だけ。** 大房の他のテーブルには触らない
- ⚠️ **入れるのは大房DBの関数 `kmt_intake_insert(p_rows)` を通す＝ `ofusaInsertIntake()` の1箇所だけ**（読むのは `kmt_intake_query` ＝ `ofusaRpc()`）。
  2026/12/08 に大房側で公開キーからの直接の INSERT・SELECT（`anon_insert_intake_requests` / `anon_read_intake_requests`）が外され、
  12/15 まで他社支援・企業単独・発注書が1件も届いていなかった。関数は 状態＝pending・source＝kmt_anshis・row_number／sheet_url なしに固定し、入れられる列を決めてある（1回30件まで）。
  **`ofusaIntakeRow` に列を足したら、この関数の列の並びにも足すこと**（足さないと黙って入らない）
- 行を作るのは **`ofusaIntakeRow(f)` の1箇所だけ**。決定報告も内定後の発注書もここを通す。
  列の一覧は `OFUSA_INTAKE_MAP` に日本語の対応表がある
- **送信できるのは決定報告の「他社支援（紹介）」と「企業単独（人材紹介）」だけ。**
  KMT案件は既存の「スプレッドシートに送信」の経路があるので、大房への直接送信は付けていない
  （重複対策は未設定。KMT案件も直送に寄せるときはここを見直す）
- 2つのフォームの追加項目は `ofusaSendSectionHtml(prefix, opt)` / `ofusaSectionValues(prefix)` で共通化。
  行の組み立ては `buildOfusaRowsFromOther()` / `buildOfusaRowsFromSolo()`
- 他社支援は人材名が複数行のことがあるので、**1名につき1行**を作って配列でINSERTする（大房は1案件＝1名）
- `delivery_method` は画面で選んだ交付方法をそのまま渡す。認定を電子交付に倒すのは大房側が案件登録時にやる

> ⚠️ **受信トレイに同じ決定報告が何件も入る件（2026/10/06 に原因が分かった）**
> KMT案件の送信（依頼スプレッドシートへの POST）は**1回だけ**で、シートにも1行しか入っていなかった。
> 重ねて入れていたのは**大房側の取込GAS**（`fetchIntakeRequests`＝時間トリガー／［🔄 今すぐ取込］）で、
> 取込が重なって走ると**同じシートの同じ行を何度も INSERT する**（JUSMAN 529行目が 9:51 の35秒のあいだに4件。
> 大房の `audit_log` で確認。KMTに限らず全機関で200組以上の前例があった）。
> GAS のコードはどのリポジトリにも無いので、**大房DBに `trg_zz_intake_dedupe`（AFTER INSERT）を入れて止めている**＝
> 「シートID＋gid × 行番号 × 人材名」（`intake_dedupe_key()`）がすでにあれば、あとから入った行をその場で消す。
> GAS には今までどおり「入った」と返るので GAS 側の動きは変わらない。`row_number` が無い行（`ofusaFetch` の直送）は対象外。
> 外すときは `drop trigger trg_zz_intake_dedupe on public.intake_requests;`（project `ehwlgbwpycglmopiqyty`）

> ⚠️ **`ofusaIntakeRow` に列を足すときは、必ず大房DBの `information_schema.columns` で実在を確かめること。**
> 存在しない列が1つ混ざるだけで INSERT がまるごと400で落ちる（chat_rooms のときと同じ事故になる）。
>
> ```sql
> -- project_id は ehwlgbwpycglmopiqyty
> select column_name from information_schema.columns
> where table_name='intake_requests' and column_name in ('足したい列名');
> ```

#### 📋 紹介案件の決定報告も **ボタン1つで全部やる**（`sendIntroDecisionAll(kind)`）

- **入口は `sendIntroDecisionAll(kind)` の1箇所だけ**（他社支援・企業単独とも
  ［📋 決定報告を作成（全部まとめて）］の1つ）。
  **押すと先に「何がどこに反映されるか」が出て、［✅ OK］のときだけ進む**
  - **確認の文面を作るのは `_introDecisionPlanHtml(kind, rows)` の1箇所だけ**（`askChoice()` で出す）。
    ⚠️ **実際に走る処理と同じ値・同じ条件から作ること**＝ `_drIntroRowsOf(kind)` の結果と
    `DR_INTRO_SALE` をそのまま見る。企業が所属機関に無い／登録支援機関が提携先に無い／
    金額が空のときは赤で知らせる
  - やることは4つ ＝ ①文面をコピー ②控えを `decision_report_log` に保存
    ③🤝（紹）決定者リスト ④💰 売上（③④は `linkIntroDecisionFromReport()` の1箇所）
- > ⚠️ **過去の事故**: 以前は［📋 テキスト生成・コピー］と［🤝 決定者リスト＋売上に登録］の
  > **2つのボタンに分かれていて、コピーだけ押して終わっていた**（KMT案件とまったく同じ事故）。
  > **押し分けを無くすためにボタンを1つにした。増やし直さないこと**
- 📥 **「大房側へ依頼」の押し忘れは `_drOfusaRemind(kind)` の1箇所**がたずねる
  （［📥 大房側へ依頼する］／［閉じる］）。押した日時は **`_drOfusaSent` の1箇所**に覚える
  （`sendDecisionFormToOfusa` が成功したときに入れる。画面を開き直すと空に戻る）
- ⚠️ **`_saveDecisionReportLog()` は同じ控えを2件作らない**＝ 1つの決定報告で
  ［📋 決定報告を作成］と［📥 大房側へ依頼］の**両方**を押すので、
  **人材・受付日・kind が同じ控えがあれば作らない**（見るのはこの1箇所だけ）

#### 🏢 決定報告（他社支援）の【登録支援機関名】＝ 提携先から選ぶ

- **入れ物は今までどおり `ot_support_org` の1つだけ**（手で打つこともできる）。
  ピッカーはそこに名前を入れるだけなので、文面・大房送信・決定者リストは何も変えていない
- **選んだ提携先の番号は `_drOrgNo` の1箇所**に覚え、控え
  （`decision_report_log.org_no` / `org_name`）に残す＝ 提携先の【📋 決定報告の履歴】はこれを見る
- **［＋ 新規提携先］は求人登録と同じ `createIntroRegOrg()`**（登録のしかたを2つ持たない）
- 依頼元（`of_ot_agency`）には選んだ名前をそのまま写す。
  ⚠️ **手で直されたぶんは上書きしない**（写した文字を `_drOrgMirror` に覚えておく）
- ⚠️ `pickDrCandidate()` は `change` しか出さないので、**流し込んだあと `onDrOrgInput()` を1回通す**
  （`oninput` で見ているため）

#### 📋 提携先登録支援機関の【決定報告の履歴】タブ（3つめ）

- **読むだけの画面。元データは `decision_report_log` の1箇所だけ**
- **その提携先のぶんかは `org_no` で見る**（会社名の文字列一致では判定しない）。
  古い控えには `org_no` が入っていないので、**機関名（`org_name`）でも拾う**
- 読むのは `loadIroDecisionLog()`（タブを開いたときだけ）／描くのは `renderIroDecisionLog()`／
  1件は `openIroDecisionDetail(i)`（そのときの文面をそのまま出す・コピーできる）

送信済みの記録は3か所に残す（どれも二重送信のチェックと「送信済」表示に使う）:

| 送信元 | 記録先 |
|---|---|
| 発注書（内定後） | `candidate_job_progress.ofusa_intake_id` / `ofusa_sent_at` |
| 求人案件 | `job_progress.ofusa_intake_id` / `ofusa_sent_at` / `ofusa_flag` |

- 求人管理の上のタブは3つ（**`JP_BUCKETS` の1箇所**）＝ ① 現在の求人 ／ ② アラート ／ ③ 過去の求人。
  見た目は外国人材のタブと同じボタンの形（`#jpBucketBar .ws-tab`＝ 番号は `_circledNo()`・名前・件数だけ。アイコンは出さない＝ CSS で svg を隠している）。描くのは `renderJobBucketTabs()`
  - 🔔 **② アラート（`JP_ALERT_BUCKET`）は案件の枠ではない**＝ 一覧（`#jpListWrap`）を隠して求人・候補者アラート（`#jpAlertWrap` の `#jobAlertArea`）を出す。出し分けは **`_jpApplyBucketView()` の1箇所**。
    中身は今までの `computeJobAlerts()` / `renderJobAlerts()`（項目ごとにたたんだ1行＝ `<details>`、開いているものは `_jaOpen`）。件数はタブに出す（`updateJobAlertNavBadge()` → `_jaTotal`）。求人管理を開くと `loadJobAlerts()` が裏で読む
  - 左メニューの「求人・候補者アラート」は外した（画面キー `job_alerts` は残してある）
  枠に入るかどうかは **`_jpInBucket()` の1箇所**
  - 📦 **過去に移る進捗は `JOB_PAST_STATUSES` の1箇所だけ**（停止・決定・募集停止＝変えたらすぐ過去）。
    判定は `jobProgBucket()`（売上見込みの現在／過去も同じ）。翌月から移す `JOB_PAST_NEXT_MONTH_STATUSES` はいま空
  - ⚠️ **「🏢 大房側の求人」のタブと、求人詳細の「🏢 大房側の案件」のチェック（`jpf_ofusa`）は外した**
    （**紹介案件＝大房側の求人**なので、区分で分かるため）。フィルターの「大房側の案件ごと」も外した。
    **`ofusa_flag` の列と値は残してある**＝ 保存（`saveJobProgress` / `saveJobProgressNew`）では書かない。
    発注書を送ったときに立てる処理と `isOfusaJob()` はそのまま
- **「大房側の案件」の判定は `isOfusaJob(r)` の1箇所だけ。** 会社名の文字列一致では絶対に判定しない
  （大房側の実データに `株式会社KMT` / `株式会社ＫＭＴ` / `KMT(82)` のような表記ゆれがある）。
  `ofusa_flag` が唯一の正で、発注書を送った案件は自動で立つ
- 求人詳細の「📱 求人LINEグループ名」は
  **区分が【紹介案件】のときだけ出す**。開閉するidは `JP_INTRO_ONLY_BLOCKS` の1箇所にまとめてあり、
  `toggleJpOrgPicker()` が区分の変更で連動させる（登録支援機関検索もこの配列に入っている）
- 発注書の対象ステータスは `OFUSA_ORDER_STATUSES`（内定・決定）。増やすときはここだけ直す

### 📨 メール受信（左メニュー【求人・人材紹介】の① ／ 画面キー `mail_inbox`）

- kmt@k-m-t.jp の Gmail のラベル【求人応募】（`MAIL_LABEL`）のメール＝ KMT WORK（求人サイト）の応募フォームから届くもの
- 実体は **`mail_inbox`**（1行＝1通・一意は `gmail_id`）。**取り込むのは Google Apps Script（kmt@k-m-t.jp で動く `syncJobApplyMails`・5分ごとの時間トリガー）＝ このリポジトリには無い**
  - ⚠️ GAS が書くのはメールの列（subject / body / received_at / from_addr …）だけ。**状況（`status`）・対応者（`handled_by/at`）・メモ（`memo`）は画面の列**＝ 取り込み直しても消えない
- 🔑 **一意のキー（`gmail_id` の列）は「送信日時（秒まで）＋ `|` ＋件名」**＝ どのアカウントの控えでも同じになる（Gmail のメッセージidはアカウントごとに違うため）。GAS も手で入れるときもこの形
- 👤 **担当は国籍で決める＝ `_mailStaffOf(国籍, 受信日時)` の1箇所だけ**（`MAIL_STAFF_BY_NAT`／その他＝ `MAIL_STAFF_OTHER`）。インドネシアは `MAIL_INDO_ROTA`（シスカ → レシカ → リアン）を `MAIL_INDO_ROTA_FROM`（2026-12＝シスカ）から月ごとに交代（受信した月・日本時間で決まる）。DBには持たない
- 🙋 **担当をほかの担当にお願いできる**＝ お願い中は `mail_inbox.staff_req_to` / `staff_req_by` / `staff_req_at` / `staff_req_note`、承認すると `staff` が相手になり `staff_log` に1行。
  **実際の担当は `_mailStaff(r)` の1箇所だけ**（`staff` → 無ければ `_mailStaffOf()`）。お願いできるのは今の担当と管理者（`_mailCanAsk()`）、承認・断るのはお願いされた本人（`_mailIsReqToMe()`）。
  お願いされた本人には上の🔔に `#mailReqAlerts`（`loadMailReqAlert()` / `updateMailReqAlerts()`・起動時と3分ごと）。担当欄は `_mailStaffCellHtml()`
- 🔔 **自分が担当の未対応のメールは上の🔔に `#mailTodoAlerts`＝ 判定は `_mailTodoOf()` の1箇所だけ**（担当＝ `_mailStaff()` が自分＝ `_mailIsMine()`・状況が【未対応】か空）。読むのは `loadMailReqAlert()` の中（お願いと一緒に3分ごと）、状況を変えたら `setMailStatus` が数え直す。押すと `_mailUI.st`＝未対応・`_mailUI.mine`＝true で開く（一覧の上の［自分の担当］と同じしぼり）
- 💡 **【提案】の欄（状況の右）＝ `mail_inbox.propose`（可能／不可／確認中）＋ 不可のときだけ詳細 `propose_note`（＋ `propose_by` / `propose_at`）**。選択肢は `MAIL_PROPOSE`、詳細を聞くのは `MAIL_PROPOSE_NG`、欄は `_mailProposeCellHtml()`、書くのは `setMailPropose()` / `saveMailProposeNote()` の2つだけ（不可でなくしたら詳細は空にする）
- 🔗 **メール ⇄ 候補者は `mail_inbox.candidate_id`（＋ `candidate_by` / `candidate_at`）の1列だけ**。自動で結ぶのは `_mailCandAutoLink()`＝ 電話（下9桁）→ メール → 名前（空白・大文字小文字を無視）で**1人に決まるときだけ**。
  結び付いたメールがある候補者は②候補者一覧（KMTWorks）に出る（`_candIsKw()`）＝ ②の一覧の右に「メール受信」の欄（`_candMailCellHtml()`＝ 求人コード・状況・提案・担当）、上に未登録の応募（`_candKwMailBandHtml()`）。
  状況・提案・担当はメールの列のまま＝ どちらの画面も同じ関数で書き、描き直しは `_mailRerender()` の1箇所。メール受信の画面の［候補者］欄＝ `_mailCandCellHtml()`（［候補者に登録］＝ `mailCandRegister()`／手で結ぶ＝ `mailCandLink()`／外す＝ `mailCandUnlink()`）
- ➡️ 絞り込みの行の［② 候補者一覧（KMTWorks）へ］＝ `goCandKwList()`（候補者管理を開いて、できたら `setCandidateTab('kw')`）
- 🚫 **件名も本文もまったく同じメールは入れない＝ DB のトリガー `trg_mail_inbox_skip_dup`（`_mail_inbox_skip_dup()`。BEFORE INSERT で黙って捨てる＝ GAS には今までどおり入ったと返る）**。
  > ⚠️ 2026/12/22 に同じ応募のメールが Gmail に2通届き、`gmail_id`（送信日時）がちがうので2件入っていた（12/23 に1件消した）
- 本文から項目（求人コード・お名前・国籍・電話…）を読むのは **`_mailParse(body)` の1箇所だけ**。求人コード → 求人案件は `_mailJobOf()`。状況の選択肢は `MAIL_STATUSES`

### 🌏 一覧の国籍（求人管理リスト・売上見込み）

- **作るのは `_jpNatChips()` の1箇所だけ**＝【募集状況】と同じ「頭文字＋色」（色と頭文字は `CAND_STATUS_NATS`）。
  一覧に無い国（ネパール・中国 など）は「その他」の色で、**その国の頭文字**を出す。国名は title
  - ⚠️ 国名の照合は**完全一致**（`_csNatOf()` の先頭1文字で見ると「スリランカ」「中国」も拾えないため）

### 🏷️ 案件区分（個人評価のため ／ `job_progress.case_kind` ・ `decision_report_log.case_kind`）

- **選択肢・並び・色は `CASE_KINDS` ＋ `CASE_KIND_GROUPS` の1箇所だけ**＝
  🏢 KMT案件（KMT支援案件／KMT紹介案件）・🤝 大房側案件（紹介＋申請案件／申請のみ案件）。保存は文字のまま
- ⚠️ **上の段は今までの `kmt_flag` のまま**＝ 求人の【区分】（id は `jpf_kmt` のまま）を選ぶと、
  **`caseKindFromSel()` の1箇所**が `case_kind` と `kmt_flag` を一緒に返す（保存2か所はこれを展開するだけ）。
  `kmt_flag` を見ている処理（登録支援機関検索・LINEグループ・アラート・売上見込み）は変えていない
- **移行はしない**＝ `case_kind` が空の案件は、一覧・絞り込み・グループでは「KMT案件（未選択）」「大房側案件（未選択）」（`caseKindLabelOf()`）。
  一覧の印は `_jpCaseKindBadge()`、絞り込み・グループの「案件区分ごと」は `caseKindLabelOf()` ＋ `caseKindRank()`
  - 🏢 **求人管理の【案件区分ごと】の絞り込みは大枠（KMT案件／大房側案件）ごとにまとめる＝ `_jpCaseKindChipsHtml()` の1箇所**（大枠の件数＝中の区分〈未選択も〉の合計。大枠を押すと値 `JP_CK_GROUP_PREFIX`＋グループのキー＝ `_jpMatchDim` が `caseKindGroupOf()` で当てる）
  - ⚠️ **求人の【区分】の選択欄には「◯◯案件（未選択）」を出さない**（optgroup の見出しと重なると言われた）。
    未選択の案件は「-- 選択してください --」（空）で開き、下に「いまは◯◯案件としてあつかっています」と出す
  - ⚠️ **空のまま保存しても `case_kind` / `kmt_flag` を書かない**＝ `caseKindFromSel('')` は `{}` を返す（大房側の案件が KMT に化けないように）。
    紹介案件かどうか（登録支援機関検索・LINEグループの出し入れ）は **`_jpCaseIsIntro()` の1箇所**＝ 空ならその案件のいまの `kmt_flag` を見る。
    新規登録は【区分】が必須（`JP_NEW_REQUIRED`）なので空では作れない
- 📋 **決定報告は3フォームとも【基本情報】のいちばん上に必須の欄**（`drCaseKindFieldHtml(type)` の1箇所）。
  **選べる区分は `DR_CASE_KINDS` の1箇所**（KMT案件＝4つ／他社支援・企業単独＝KMT支援案件を除く3つ）。
  読むのは `drCaseKindValue()`、送信の入口3つ（`sendKmtDecisionAll` / `sendIntroDecisionAll` / `sendDecisionFormToOfusa`）が
  **`drCaseKindRequire()` で止める**。最初は空＝👤 候補者から自動入力したときだけ紐付いた求人の区分を入れる（`pickDrCandidate`）
  - KMT案件フォームは「**1.** 案件区分」＝ もともと空いていた番号。**2〜28 は変えない**（依頼スプレッドシートの項目番号とそろえてある）
  - ⚠️ **ver.20261116.7 で 14. 現在の在留期間 を入れたので、もとの 14〜20 は 15〜21、支援委託費は 22 にずらした**（25〜28 はそのまま）
- 🪪 **【現在の在留期間】は3フォームとも必須**（KMT案件＝14・他社支援／企業単独＝在留期限の次）。選択肢は `CUR_STAY_OPTS`（3ヶ月〜5年／確認中／なし（認定・在留なし））、
  欄は `curStayFieldHtml()`、止めるのは KMT＝`DR_KMT_REQUIRED`／他社支援・企業単独＝`drCurStayRequire()`（`sendIntroDecisionAll` / `sendDecisionFormToOfusa`）。
  スプレッドシート・大房に列が無いので、コメント（KMT＝`comment`／大房＝`other_support_note`）にも入れる
- ☑ **確認事項のチェックは `DR_FLAG_ITEMS` の1箇所だけ**（国保・国民年金加入者／2017年以前の技能実習修了者 且つ 監理団体アイムジャパン）。
  欄は `drFlagsHtml(prefix)`（KMT＝案件・人材情報の最後／他社支援＝■人材名の最後／企業単独＝■本人ステータスの最後）、
  入れるときだけ `drFlagConfirm()` が1回たずねる。チェックしたものだけ `drFlagLines(prefix)` が【 】でテキストとコメントに出す
  - 文面は見出しのすぐ下に「案件区分：◯◯」（`drCaseKindLine()`）。KMT案件はスプレッドシートのコメント欄にも1行入る。
    大房の `intake_requests` には列が無いので送らない
  - 控え（`_saveDecisionReportLog`）に `case_kind` を残す。同じ控えがすでにあって区分が空なら足す

### 🔮 求人案件の見込み状況（`job_progress.forecast_status`）

- **選択肢・色は `JP_FORECAST_OPTS` の1箇所だけ**＝ 全決定を目指す／応募者がいればでOK／条件の見直しが必要／要確認・催促
- 🎨 **優先度と見込み状況の色は `JP_OPT_RED` / `JP_OPT_YELLOW` / `JP_OPT_WHITE` の3段でそろえる**＝
  赤＝非常に高い・全決定を目指す ／ 黄＝高い・応募者がいればでOK ／ 白＝普通・条件の見直しが必要・要確認・催促
- ⭐ **求人案件の優先は「優先度」（`priority_level`）だけ**。「★ 優先マーク」（`job_progress.priority`）はまぎらわしいのでやめた
  （列と今の値は残っているが、画面・保存・同期プラグインでは使わない）。情報タブの入力はラジオボタン（`jpPriorityRadiosHtml()` ＋ 隠しの `#jpf_priority_level`）。「未設定」は無い＝ 空は普通（`JP_PRIORITY_DEF`。DB の列の既定値も 普通）
- **前の名前の読み替えは `JP_FORECAST_ALIAS` ＋ `_jpForecastNorm()` の1箇所だけ**
  （ほぼ決定・全員決定を目指す → 全決定を目指す ／ 検討中・様子を見る・要催促 → 要確認・催促）。
  ⚠️ **`forecast_status` を読むところは必ず `_jpForecastNorm()` を通す**（バッジ・選択欄・絞り込み・並べ替え）

### 📖 求人管理・候補者管理の使い方（ガイド）

- 入口は2つ＝求人管理と候補者管理の**画面右上の［📖 使い方］**。
  どちらから開いても中身は同じで、タブで切り替える（`openJobCandGuide('job'|'cand')`）
- **説明の文章と図は `JC_GUIDE` / `_jcGuideSvg()` の1箇所だけ。**
  2つの画面は「求人と候補者の紐付け」でつながっているので、**ガイドを分けない**
  （分けると片方だけ直して食い違うため）
- 各タブの中身は `purpose` / `steps` / `tabs` / `links` / `tips` / `cautions` の6つ。
  仕組みを変えたら該当するところだけ直す

### 📄 求人票の3分類（特定技能 ／ 一般 ／ 高度人材）

同じ求人案件でも、出す求人票は3種類ある。**どれで作るかは案件ごとに選ぶ**
（【📄 求人票＋よくある質問】タブのいちばん上）。

| 分類（`sheet_kind`） | 中身 | 項目の定義 | 入力した値の保存先 |
|---|---|---|---|
| `ssw`（既定・空も同じ） | 🌏 特定技能の求人票（従来のフォーマット） | `JOB_SHEET_GROUPS` | `job_progress` の列そのもの |
| `hsp` | 🎓 高度人材の求人票（107項目・日英併記） | `JOB_SHEET_HSP_GROUPS` | `job_progress.sheet_ext.hsp` |
| `general` | 📋 一般の求人票（86項目） | `JOB_SHEET_GEN_GROUPS` | `job_progress.sheet_ext.general` |

- **並びは 特定技能 → 高度人材 → 一般**（`JOB_SHEET_KINDS` の順そのまま。選択欄・書類・一覧の印が追従する）
- 🎨 **種類ごとのテーマ色は `JOB_SHEET_KINDS` の `theme` の1箇所だけ**
  （`bg`＝見出しの帯／`fg`＝帯の文字／`line`＝タイトルの下線／`cell`＝項目名の背景／`border`＝枠線）。
  読むのは **`jobSheetTheme(kind)` の1箇所**。特定技能＝紺／高度人材＝薄い青／一般＝明るいグレー
- 書類の題名は `title`（＝「求人票」）＋ `title2`（種類名）の**2行**。特定技能は `title2` なしの1行

- **分類は `JOB_SHEET_KINDS` の1箇所だけ。** 選択欄・入力欄・書類・労働局指定項目のチェックが
  ここから同時に追従する。**案件がどれかを決めるのは `jobSheetKindOf(r)` の1箇所**
- 一般・高度人材は**列を増やさない**（項目が195もあるため）。`sheet_ext`（jsonb）に分類ごとに入れる。
  読み書きは **`_jsExt()` / `_jsExtSet()` の2つだけ**を通す
- ⚠️ **項目の `no` と キー（`k`＝`g<no>` / `h<no>`）は、入力済みの内容と結びついた内部の番号。
  振り直さないこと**（入力済みの内容が迷子になる）。足すときは使っていない番号を末尾に足す
- 🚫 **今後使わない項目は消さずに `off:true` を付ける**（入力済みの内容を残すため）。
  **ふるうのは `jobSheetGroups(kind, all)` の1箇所だけ**で、項目が1つも残らない見出しは落とす。
  `all` を渡すと**参考用（元の全項目）**になる
  - 📄 **参考用の様式は管理者だけ**（`openJobSheetRefDoc()` ／ 求人票作成の画面のボタン）。
    これまでの様式をそのままの内容で残してある（読むだけ・印刷はしない）
  - 📄 **【見本】ハローワークの「求人票（高卒）」の様式も管理者だけ**
    （`buildJobSheetSampleDoc()` / `openJobSheetSample()` の1箇所。読むだけ）。
    KMTの求人票とは別物で、ここを直しても実際の求人票には影響しない
    - ⚠️ **たて書きに `writing-mode` を使わない**（環境によって文字が重なって出る。実際に重なった）。
      **1文字ずつ改行する `_jsVert()` の1箇所**を通す
    - A4縦1枚に収めるための縮小率は **`JS_SAMPLE_ZOOM` の1箇所**
  - いま使う項目数は 📋 一般 78（元86）／🎓 高度人材 75（元107）。
    高度人材は**日英併記で1行が2段になる**ので、75項目でも**A4縦2枚**（1枚にすると読めない大きさになる）
  - **画面と書類に出す番号は `_jsExtNoMap(kind)` の1箇所**が並び順から作る通し番号。
    項目を外すと `no` に飛びが出るので、表に出す番号は分けてある
    （記録簿の `regTaskDispNo()` と同じ考え方）
- 印は様式の凡例どおり＝ `req:true` ◎ 労働局指定（職安法5条の3・規則4条の2の明示義務。空欄だと受理できない）／
  `agent:true` △ 紹介事業者が記入／`opt:true` ○ 任意／どれも無ければ ● 必須
- `ph` は記入例（欄の中に薄く「例）…」と出す）、`note` は法令根拠・留意点（欄の下）、
  `en` は英語の項目名（高度人材だけ。日英併記の様式のため）
  - ✏️ **使っている項目にはすべて `ph`（記入例）を付ける**＝ 外部の記入フォーム（`_jobFormExtFieldHtml`）にも同じ記入例が出る。
    項目を足すときも `ph` を忘れずに書く
  - ⚠️ **記入例には必ず「例）」を付ける**（`_jsExtFieldHtml` の1箇所）。付けないと値が入っているように見える。
    色は `.jsx-f::placeholder` の1箇所で薄くしてある
- 🔘 **「あり／なし」で答えられる項目・雇用形態などは選択式**（項目に `opts:JS_OPT.<名前>` を書く）。
  **選択肢は `JS_OPT` の1箇所だけ**（雇用形態＝正社員／契約社員／パート・アルバイト／派遣社員／嘱託 など）
  - **どの項目にも「その他（記入）」が付く**（`JS_OPT_OTHER`）。選ぶと記入欄（`jsxd_<k>`）が出て、書いた文字をそのまま入れる
  - `{ v:'あり', d:'3か月' }` と書くと、選んだときだけ中身の記入欄も出て **「あり（3か月）」の形**で入る
  - **保存先は今までどおり `sheet_ext[kind][k]` の文字1つ**（列もキーも変えない）。
    読み替えは `_jsOptParse()` の1箇所＝ 選択肢に無い書き方（これまでの自由記入・自動反映の「有期　1年」など）は
    **「その他」の欄にそのまま出して消さない**
  - 欄を作るのは **`_jsOptInputHtml()` の1箇所**（社内の `_jsExtFieldHtml` と外部の `_jobFormExtFieldHtml` が共用）
  - ⚠️ **値を読むのは `_jsxValue(k)` の1箇所だけ**（`_jsExtFormValues` / `_jobFormValues` がこれを通す）。
    `jsx_<k>` は選択欄なので、`.value` をそのまま読むと「__other」が入る
- **すでに入っている内容を自動で入れる対応表は `JOB_SHEET_EXT_FILL` の1箇所だけ**
  （会社名・就業場所・職種・仕事の内容・勤務時間・賃金など）。**入れるのは空いている欄だけ**
- **書類を組み立てる入口は `buildJobSheetDoc(j)` の1箇所**（分類を見て振り分ける）。
  求人票作成の画面（`renderFlyerByMode`）も、モーダルの［📄 求人票を表示］（`openJobSheetPreview`）も必ずここを通る
  - 特定技能＝`buildJobOrderSheet`（従来どおり）／一般・高度人材＝`buildJobSheetKindDoc`
  - 🎓 **高度人材の書類は専用の組み方＝ `_buildJobSheetHspDoc(j)`**（2026/11/18 に Excel の案で形を決めてから入れた。`buildJobSheetKindDoc` の先頭で振り分ける。参考用＝ opt.all は今までの組み方）
    - **並び・1行に2項目の組・最低の高さは `JS_HSP_LAYOUT` の1箇所だけ**（1ページ＝[左の列, 右の列]。`s` 見出し／`f` 1行1項目＋最低の行数／`p` 1行に2項目＝答えが短いもの／`m` メモ欄）。A4縦2枚
    - **項目名の改行位置は `JS_HSP_LABEL_BR` の1箇所だけ**（`|` で改行。行ごとに nowrap＝言葉の途中で切らない。印 ◎○△ は最後の行のうしろ）。記入欄は `txtWrap()` ＋ `TXT_WRAP_CSS`
    - 色は関数の中の1かたまり（`LINE`＝黒の罫線／`LAB_BG`・`LAB_FG`＝項目名／`SEC_BG`・`SEC_FG`＝見出しの帯）。1行のいちばん低い高さは `JS_HSP_ROW_PX`
    - 行の高さは中身に合わせて自然にのびる。A4を超えたページは印刷の直前に `_jobSheetFitFirstPage()` が縮める（`data-fit` のページは全部＝ `_jobSheetFitPage()`）
    - 📊 **Excel出力は `_jobSheetHspXlsx(j)` の1箇所だけ（.xlsx を JSZip で組み立てる）**＝ `_flyerExcelHtml()` を通さない。
      🛡️ **KMTのロゴの透かし**＝ 画面はシートの背景（`<picture>`）・印刷はヘッダーの画像（`&G`）。画像は `_jsXlWatermarkPng()`（濃さ `JS_XL_WM_ALPHA`）。
      **シート保護＋ブックの構成の保護**（パスワードは毎回の乱数で、どこにも残さない＝ `_jsXlProtectHash()`）。記入欄（vl／vy）だけロックを外す。⚠️ **記入欄には塗りを付けない**（Excel は塗ったセルの下の背景・透かしを隠す＝ 未記入の黄色も Excel では出さない）。画面の背景は小さめのロゴをくり返す（列の幅の換算がずれても、どの記入欄にも出る）。⚠️ Excel の保護は専用ソフトで外せるので、絶対に消せないわけではない（確実なのは PDF）。
      色は 2026/11/18 にユーザーが Excel で直したもの（項目名＝黒／見出し・タイトル＝#003366／凡例は ◎赤・○緑・△青）
      **シートは2枚＝【記入欄】（その案件の内容）／【記入例】（項目の ph）**。1シートの中身（行・セル・結合・行の高さpt）は **`_jobSheetHspExcelRows(j, ex)` の1箇所**（列の幅は `JS_HSP_XL_COLS`）。
      どの案件の書類かは、ページの `data-hsp`（＝ `_jsHspDocs` の番号）で `exportJobFlyerExcel()` が引く
    - ⚠️ 項目を使うようにしたら（off を外したら）`JS_HSP_LAYOUT` にも足すこと（足さないと最後のページの右下の「その他」に出る）
    - 以下の「1ページ2列」の説明は 📋 一般（と参考用）のもの
  - 🎓📋 **高度人材・一般は特定技能の求人票と同じ「1ページ2列」**（`JS_COL_W` / `JS_COL_GAP` の1箇所）。
    左の列を上から使い、入りきらないぶんを右の列へ送る。**空欄でA4縦2枚**（1行1項目にしたため）
    - ⚠️ **ページ幅いっぱいに1行4項目ずつならべない**。項目名も記入欄も細切れになって
      「構造的に見にくい」と言われた（実際に言われた）。2列にすると1列の中は
      **項目名｜記入欄の横ならび**（`fCell()`）にでき、特定技能の求人票と同じ読み方になる
    - **項目の幅を決めるのは `_jsUnits(f)` の1箇所だけ**＝ **1項目＝1行（列いっぱい＝12）**。
      項目名の帯の幅も **`JS_LAB_W` の1つ**でどの行も同じ＝ 縦の線が1本にそろう。
      定義に `w:` を書けばそれが優先される
      - > ⚠️ **過去の事故**: 以前は短い項目を列の半分（6）にして1行に2項目ならべていたので、
        > 1マスが「項目名90px｜記入欄80px」まで細くなり、項目名も記入欄も3〜4行に折り返し、
        > 縦の線も行ごとにずれて**とても見にくかった**（実際に言われた）。半分の幅に戻さないこと
    - 📐 **1ページ（2列）に入るときは左右の高さをそろえる**（左を天井まで詰めると
      右の列の下が大きく空く）。`JOB_SHEET_COL_PX` は**1列に入る高さ**
    - ⚠️ **2列は `<table>` で組む（grid にしない）**＝ Chrome の印刷は grid をページで分割できない
    - ⚠️ **行は必ず幅いっぱいにする**（セルは `flex:<units> 1 0%`。`width:%` にすると
      右側があまってギザギザに見える）
    - ⚠️ **枠線はセルが右と下だけを持つ**ので、**左端は行の入れ物**（`border-left`）、
      **見出しの帯の下**（`secBar` の `border`）で受け持つ。どちらかを外すと線が切れる（実際に切れた）
      - ⚠️ **見出しの途中で列が変わると、右の列の1行目だけ上の線が無くなる**（実際に切れた）。
        **列のいちばん上が「行」のときは `_jsTopLine()` の1箇所**で上の線を足す
    - 📐 **どのページも同じくらいの高さになるように割る**＝ `budget` は
      `min(JOB_SHEET_COL_PX, ceil(totalH / (2 × ページ数)) + 30)`。
      ⚠️ **均等割りで紙が1枚増えたら、元の詰め方（`JOB_SHEET_COL_PX`）に戻す**
      （見出しが列をまたげないぶんの取りこぼしで 4枚 → 5枚 になった）。
      割るのは `_jsPack(bud)` の1箇所で、**枚数を増やさないほうを必ず優先する**
    - 🇬🇧 **🎓 高度人材に英語を出すかどうかは `_flyerShowEn()` の1箇所だけ**
      （求人票作成の画面・種類の行の［🇬🇧 英語の項目名も入れる］。値は `_flyerShowEnOn`）。
      **既定は出さない**＝英語を出すと1行が2段になり、A4縦1枚におさまらない（出すと2枚になる）。
      チェック欄が無い画面（求人案件モーダルの求人票プレビューなど）でもこの値を見る
      - ⚠️ **チェックを外したら、書類の中の英語は1つ残らず消すこと。**
        項目名（`f.en`）だけ消していたので、**見出しの「Ⅰ．受付情報（紹介事業者が記入） / Intake」と
        いちばん上の「Job Order for Highly-Skilled Foreign Professionals」が英語のまま残っていた**
        （実際に残った）
      - **英語を落とすのは `_jsJaOnly(t)` の1箇所だけ**＝ `/`（半角・全角）で区切られたかたまりのうち、
        **英字があって・かなも漢字も無い**ものを落とす。見出しも上の1行も同じきまりで日本語だけになる。
        通すのは `buildJobSheetKindDoc` の中の `jaOnly()`（`secBar(g.sec)` と `def.sub` の2か所）
    - 🎨 **見た目は【見本】（ハローワークの様式）にそろえてある**＝ 番号は丸数字（`_jsSmpNo()`。求人票は黒・見本はピンク）、
      罫線は黒い細線（`JS_LINE`）、見出しは太字で字間を空ける（`secBar`）
    - 🔠 **文字の設定は `JS_FS_L` / `JS_FS_V` ＋ `JS_LW_W` / `JS_LH` ／
      `JS_VLH` / `JS_PAD_Y` / `JS_PAD_X` / `JS_VAL_MIN` の一かたまりだけ**
      （項目名 10px・太さ600・行間1.3 ／ 記入欄 10.5px・行間1.35 ／ 欄の余白 上下1px・左右6px ／
      いちばん低い高さ10px）。
      ⚠️ **項目名を太字にすると窮屈に見える**（実際に「余裕がなさそう」と言われた）ので、
      太字にはしない
    - 📐 **紙の下の余白を埋めるのは `_jsGrow` の1箇所だけ**（＝どの行にも同じだけ足す高さ）。
      **1回組んで高さを数える → 足りないぶんを1行ずつに配る → もう1回組み直す**の2回組み
      （`_jsBuildBlocks()`）。足す先は **`_jsPad()`＝欄の上下の余白**で、
      `_jsCellH()` も同じ `_jsGrow` を足すので**見積もりと実物が必ずそろう**
      - ⚠️ **いちばん低い高さ（`JS_ROW_BASE`）だけを上げても埋まらない。**
        項目名が2行に折り返している行には効かないため（実際に下が空いたままだった）
      - **2枚以上のときも、その枚数のまま埋める**（`_pg0`＝埋める前の枚数。余らせ幅はページごとに取る）。
        ⚠️ 余らせ幅を小さくすると列に入りきらず**紙が1枚増える**（50 で 2枚 → 3枚 になった）
      - 上限は `JS_GROW_MAX`(22)、はみ出し防止の余らせ幅は `JS_FILL_SAFE`(140＝1ページあたり)
    - ⚠️ **項目名と記入欄は1行の高さが違う**ので、`_jsCellH()` は**それぞれ別に数えて高いほう**を採る
    - ⚠️ **記入欄は「言葉の切れ目で折る」ので字数どおりには入らない**（`keep-all` / `auto-phrase`）。
      `_jsCellH()` は1行ぶん少なめに見ておく（見ないと紙からはみ出す。実際にはみ出した）
    - 📐 **紙の収まりを直すのは `JOB_SHEET_COL_PX`（995＝1列ぶん）の1箇所だけ**。
      ⚠️ これは**見積もりの単位**で、実物はこれより1割ほど低く出る（`_jsCellH()` を安全側に
      振ってあるため）。**実物の1列は A4縦(1123px) − 用紙の余白(10mm×2＝76px) − 見出し(約50px)
      − いちばん下の署名欄(約76px) ＝ 約920px** まで
      文字や幅の設定を変えたら、**空欄・5字・15字・25字・40字・60字**を流し込んで
      **空欄が1枚におさまること**と**どのページも A4（1123px）を超えないこと**を
      必ず測ってから決める（記入が増えれば2枚になるのは想定どおり）
    - ✂️ **文字の切れ目は `_jsWrap()` と `JS_WRAP_CSS` の2箇所だけ**＝**言葉の途中で改行しない**
      （「銀行決／済」ではなく「コンビニ決済・／銀行決済」）。区切り記号のうしろに見えない改行位置
      （U+200B）を入れ、CSS は `word-break:keep-all` →（新しいChromeでは）`auto-phrase`。
      どうしても1行に入らない語だけ最後の手段として途中で折る（`overflow-wrap:break-word`）
      - ⚠️ **◎●○△ の印の手前では折らない**（`⁠`＝word joiner ＋ `white-space:nowrap`）。
        入れないと**印だけが次の行に落ちる**（実際に落ちた）
    - 🏷️ **書類の題名はまん中に「求人票」だけ。ページ数（1 / 2）と種類（高度人材／一般）は右上の端っこ**
      （`head(n)` の1箇所。ページ数のほうを大きく、その下に種類）。ページ数は2枚以上のときだけ出す
    - ⚠️ **行の高さは px で見積もる**（`_jsCellH()`）。1行の高さは**その行でいちばん高い項目**で決まる
    - ⚠️ **折り返しの字数は列の幅から出す**（甘く見るとページからはみ出す。実際にはみ出した）
    - ⚠️ **記入欄には `line-height` を必ず書く**。書かないとブラウザの既定（日本語フォントで約2倍）
      になり、2行のつもりが3行ぶんの高さになる（実際になった）
    - 見出しだけがページの最後に残らないよう、**次の1行まで入るか**を見てから置く
    - 🎓 高度人材の**書類には英語の項目名を出さない**（既定）＝ 英語を出すと1枚に収まらないため。
      入力画面と参考用には出る。**出したいときは上の `_flyerShowEn()` のチェックを入れる**
      （`JOB_SHEET_DOC_EN` は常に出したいときの逃げ道）
  - ⚠️ **紙のページは自分で分ける**（`JOB_SHEET_DOC_ROWS`＝1ページの行数のめやす）。
    表を1枚に流し込むと、途中のページに余白が付かない（`@page{margin:0}` のため）。
    末尾の署名欄が入りきらないときは `JOB_SHEET_DOC_SIGN` ぶんのページを足す
  - ⚠️ **透かしの上に載せる `position:relative` の箱は必ず閉じること。**
    閉じ忘れると次のページが前のページの中に入れ子になる（実際になった）
  - ◎の未記入は**黄色**（`JOB_SHEET_BLANK_BG`）。様式の黄色いセルと同じ意味
- **労働局指定項目は分類で変わる。判定は `_jpLaborFieldsOf(r)` の1箇所だけ**
  （特定技能＝`JP_LABOR_FIELDS` そのまま／一般・高度人材＝情報タブぶん＋その様式の ◎）。
  `missingJpLaborFields()` も欄の薄赤（`JP_MARK_FIELDS`）もここを見るので、必ず同じ内容になる
- 入力欄の id は **`jsx_<k>`**（特定技能は今までどおり `jsf_<col>`）。
  `_jpTabOfField()` は `jsf_` と `jsx_` の両方を求人票タブとして見る
- **「📥 他社の求人票から読み込む」と「❓ よくある質問」は特定技能のときだけ出す**
  （読み込みの対応表が `JOB_SHEET_FIELDS` のため／FAQは寮・国籍・宗教など特定技能向けの質問のため）
- 種類を切り替えても**打ちかけは種類ごとに残る**（`_jsExtDraft`。モーダルを開き直すと忘れる）。
  ⚠️ **書類は打ちかけを見ない**（`_jsExtDocValues()`）。見ると別の案件の求人票に前の案件の内容が出る
- 一覧のコードの右に出る印は `_jpSheetKindBadge()`。**特定技能のときは出さない**（今までの一覧を変えないため）
- **種類を選ぶ場所は2つ。役割が違うので混ぜないこと**
  | 場所 | できること | 書き込み |
  |---|---|---|
  | 求人案件の【📄 求人票】タブ（`_jsKindPickerHtml`） | 種類を決めて**項目を入力**する | ［💾 保存］で `sheet_kind` と `sheet_ext` を書く |
  | 求人票作成の画面（`renderFlyerKindBar`） | **表示の切り替えだけ**（印刷・PDFの前に見る） | **書き込まない**（`_flyerSheetKind` に持つだけ） |
  - 求人票作成で見ている種類は **`_flyerKindNow()` の1箇所**。求人を選び直すと `null` に戻る
    ＝その案件に保存されている種類に戻る
  - **求人を選んでいなくても種類は選べる**（空の様式を印刷して企業に渡せるように）。
    ⚠️ そのため `loadJobFlyer` の最後で、何も選ばなかったときに `renderFlyerByMode()` を呼んでいる
    （これが無いと `onFlyerJobSelect` が走らず、種類の行が出ない）
  - ［✏️ 項目を入力］（`flyerEditSheet`）は、**いま見ている種類のまま**求人案件の【📄 求人票】タブを開く
    （開いてから `_jpSheetKind` に入れる。保存は今までどおり 💾 のとき）

### 📣 募集状況（国籍ごとに1行）

- 一覧では「**更新日付 ／ 国籍 ／ 状況**」を**縦に**並べる（例: `9/1　イ　募集中`）
  - > ⚠️ **以前は `job_progress.candidate_status` の1つの文字列に
    > 「7/29 イ：募集中 ／ 6/17ミャ：募集中」と全部入れていた**ので、
    > 一覧が横に長くなって**すぐ確認できなかった**（実際に言われた）
- **国籍の一覧・頭文字・色は `CAND_STATUS_NATS` の1箇所だけ**
  （インドネシア（イ）／ベトナム（ベ）／タイ（タ）／カンボジア（カ）／ミャンマー（ミ）／
  その他（他）＋記入欄）。入力は選択式、**一覧に出すのは頭文字だけ**（国名は title に出す）
- 実体は **`job_progress.candidate_status_rows`**（jsonb の `[{date, nat, nat_other, status}]`）。
  別テーブルを作らない
- ⚠️ **保存するときは 1本の文字列（`candidate_status`）も必ず一緒に書く**＝
  これまでの検索・並べ替え・書き出しがそのまま動くようにするため。
  組み立てるのは **`_csText()` の1箇所だけ**。書くのは2か所
  （`saveJobProgress` / `saveJobProgressNew`）で、どちらも `_csFormRows()` を通す
- **読むのは `_csRows(r)` の1箇所だけ**。`candidate_status_rows` が**配列なら空でもそのまま返し**、
  無いときだけ 1本の文字列を `_csParseText()` で行に分ける
  （⚠️ 空を返さないと、**全部消したのに古い文字列がまた出てくる**）
- **移行はしない**。これまでの文章はそのまま行に分けて表示され、
  開いて保存したときだけその案件が新しい形にそろう
- 📛 **書き方の読み替えは `_csNatOf(token)` の1箇所だけ**
  - ひらがなはカタカナに直す（「べ」＝ベトナム）
  - ⚠️ **見るのは先頭の1文字だけ**。中に入っている文字まで拾うと
    「**タイ**」がインドネシア（イ）に、「スリラン**カ**」がカンボジアになる（実際になった）
  - 先頭に残った日付・記号は落としてから見る（「19 ミャ」→ ミャンマー）
- 🗓 年が書かれていない日付（「9/2」）は **`_csGuessDate()` の1箇所**が
  「今日を過ぎない一番近い年」とみなす
- 一覧のセルを作るのは **`_csCellHtml(r)` の1箇所だけ**（求人管理リストと売上見込みで共通）
- 入力は求人案件の【📋 求人進捗 情報】タブ。編集中の行は **`_jpCsRows` の1箇所だけ**に持つ
  - ⚠️ **1文字打つたびに描き直さない**（フォーカスが飛んで打てなくなる）＝
    `updCandStatusRow()` は配列を書き替えるだけ。描き直すのは
    **国籍を選び直したとき**（記入欄の出し入れがある）と**追加・削除**のときだけ
  - ⚠️ 欄の id が `jpf_` 始まりでないので、**未保存の印は `_csTouch()` の1箇所**で自分で立てる
  - 👥 **国籍ごとの見込み人数＝ 行の `count`**（国籍と状況のあいだの小さな欄）。**合計を【見込み人数】（`jpf_prospect_count`）に入れるのは `_csApplyProspect()` の1箇所だけ**
    （合計は `_csProspectSum()`。入れたあと `_jpFeeCalc()` も通す）。⚠️ **全部空のときは【見込み人数】に触らない**（手で入れた人数を消さない）。
    一覧のセル（`_csCellHtml`）にも「◯名」と出す
  - 📊 **行ごとに 問い合わせ人数（`inq`）／0人の理由（`inq_reason`）／今週の投稿回数（`posts`）／人材担当のコメント（`cmt`）**（入力は行の2段目。数は 0〜`CS_NUM_MAX` の選択）。
    **必須の確認は `_csCheckRequired()` の1箇所だけ**（新規・保存の両方の先頭）＝ ⚠️ **保存を止めるのは今回さわった行だけ＝ 判定は `_csRowTouched()` の1箇所**（開いたときの中身 `_orig`＝ `_csRowSig()` とくらべる＝ 元に戻した行はさわっていないあつかい／開いたあとに足した行はさわった行）。さわっていない行（ほかの担当）の空きは赤枠とトーストで知らせるだけ（2026/12/01）＝ 0人なら理由／優先度が `CS_REQ_PRIORITIES`（非常に高い・高い）なら投稿回数とコメント。止めたら赤枠（`_csShowErr`）。
    ⚠️ 一覧の優先度の選択（`_jpOptSelect`）から高いにしたときは確かめない（モーダルの保存のときだけ）。一覧に小さく出すのは `_csExtraHtml()`（問◯ 投◯ 💬＝ コメントは title）
  - 🇮🇩 **インドネシアは人材担当ごとに1行＝ 行の `staff`。担当と頭文字は `CS_INDO_STAFF` の1箇所だけ**（レシカ＝レ／シスカ＝シ／リアン＝リ。一覧の頭文字は `_csNatShort()` が担当の頭文字にする）。
    🔁 **担当が空のインドネシアの行は、読むときに `_csFillIndoStaff()` の1箇所がまだ使っていない担当を `CS_INDO_STAFF` の順（レシカ → シスカ → リアン）で入れる**（`_csRows` が通す＝ 一覧の頭文字もモーダルも同じ。DB に入るのは保存したとき。入れた行は「さわっていない行」あつかい）
    インドネシアを選ぶと、まだ無い担当の行を足す（`updCandStatusRow` の中。日付・状況はコピー）。選んだ行は自分がインドネシアの担当なら自分の名前（`_renSameName`）。⚠️ **自動で足したほかの担当の行は `_orig` を入れて「さわっていない行」にする**＝ 空でも保存を止めない（2026/12/02 にほかの担当のぶんまで書かないと保存できなかった）。1本の文字列は「インドネシア（レシカ）」
    📥 2026/12/01 に現在の求人71件のインドネシアの行を DB で3行に分けた（日付・状況はコピー・見込み人数はレシカの行だけ。1031番は状況の「レシカ：」から担当を入れた）。直す前は `job_progress_cs_backup_20261201`
  - 🗨 **求人案件のコメントは行ごとの「今週のコメント」（`cmt`・複数行のテキストエリア）の1つだけ**（2026/12/01）＝【人材担当のコメント】（`jinzai_comment`）と下の【コメント】（`comment`）の欄はなくした。
    **列は残すが画面・保存では使わない**（どちらも DB では空にした）。前に書いてあったものは国籍の行の `cmt` へ移した＝「5/19イ：…」のように国籍が付いた部分はその国籍の行、ほかは
    ① 本文の国名が1つ ② その求人の行の国籍が1つ ③ 書いた人（`updated_by`）の担当国籍 ④ 分からなければ先頭の行（行が無い国籍は行を足した）。
    控えは `job_progress_comment_backup_20261201` / `job_progress_jcmt_backup_20261201`。労働局 求人管理簿の「備考」は **`_csCmtText(r)` の1箇所**（行ごとのコメントをつなぐ）。国籍が空の行にもコメント欄を出す
  - 📅 **募集開始日と日数＝ `job_progress.recruit_start`（今までの【募集開始日】の欄）**。進捗が `JP_OPEN_STATUSES`（新着・募集中・募集再開）以外 → このどれかに変わったら今日を入れ直す＝ **決めるのは `_jpOpenStartOf()` の1箇所だけ**（3つのあいだの移動では変えない／その保存で手で直していたらそちら）。
    入れるのは `saveJobProgress` / `saveJobProgressNew`（空のとき）/ `sfSaveField`。⚠️ **日数は【募集開始日】を見ない＝ 起点は `progress_changed_at`（いまの進捗が3つのどれかのときだけ・案件登録でも入る）を決める `_jpOpenFrom()` の1箇所**（2026/12/01 に頼まれた。前の募集開始日が古くて365日などと出たため）。スプレッドシートから取り込んだまま進捗が一度も変わっていない28件には、取り込んだころの 2026/8/13 を入れた（控え `job_progress_pca_backup_20261201`）。日数は `_jpOpenDays()`（過去の求人は出さない）、一覧の「(◯日)」は `_csCellHtml` の行ごとの `_jpOpenDaysHtml()`、画面の上の1行は `_jpCsStartRefresh()`（`#jpCsStart`）。
    job_progress は操作ログに残っていないので、2026/12/01 に空だった募集中の27件は `progress_changed_at` の日を入れた（控え `job_progress_recruit_start_backup_20261201`）
  - 外側の入れ物の id は **`jpf_candidate_status` のまま**（売上見込みのセルを押したときの
    `openJobProgressDetail(src_row,'jpf_candidate_status')` がそのまま効く）

### 👥 求人案件の人数は2つある（募集人数 ／ 見込み人数）

- **名前と説明は `JP_COUNT_LABEL` / `JP_COUNT_NOTE` の1箇所だけ**

  | 列 | 画面の名前 | 意味 |
  |---|---|---|
  | `expected_count` | **募集人数** | 企業が何名ほしいか。**労働局指定項目**（`JP_LABOR_INFO_FIELDS` の ＊） |
  | `prospect_count` | **見込み人数** | 実際に応募があって提案できる人数（あとから増える） |

- ⚠️ **`expected_count` の列名は変えない。** 旧「見込（人数）＝ 求人数」の名前を変えただけで、
  **これまで入れてきた人数はそのまま残る**（求人票の「採用予定人数」・労働局 求人管理簿・
  求人票の外部フォームも、今までどおりこの列を見る）
- 一覧は **求人管理リスト**と**売上見込みの一覧**の2つに「募集」「見込」の列を出す。
  **求人管理リストのセルを作るのは `_jpCountCell()` の1箇所だけ**で、
  押すとその欄まで開く（`openJobProgressDetail(src_row, 'jpf_<列>')`。
  ⚠️ 行のクリックと二重に発火しないよう `event.stopPropagation()` が必須）
- 見出しと合計は「募集 ◯人 ・ 見込 ◯人 ・ 初期費用 ¥◯」の順で全部出す

#### 💰 初期費用（合計）＝ 初期費用単価 × 見込み人数

- **欄の名前は `JP_FEE_LABEL` の1箇所だけ**（`unit_price`＝初期費用単価（円）／`amount`＝初期費用（合計））。
  ⚠️ **列名は `unit_price` / `amount` のまま変えない**＝ これまで入れてきた金額がそのまま残る
  （売上見込みの一覧・手数料管理簿の算出根拠も今までどおりこの列を見る）
- **計算するのは `_jpFeeCalc()` の1箇所だけ**。単価か**見込み人数**（`prospect_count`）を直すと走る
  （例: 2,000円 × 2名 ＝ 4,000円）
  - ⚠️ **募集人数（`expected_count`）は金額に使わない**（以前は募集人数で計算していた）
  - ⚠️ **どちらかが空のときは合計に触らない**＝ 単価を入れていない過去の案件の金額を消さないため
  - 合計はそのまま手でも直せる（あとで単価か見込みを直すとまた計算し直す）
- **一覧に単価は出さない。** 直すときは「見込」か「初期費用」のセルを押す＝
  **セルを作るのは `_jpFeeCell()` の1箇所**（`openJobProgressDetail(src_row, 'jpf_amount')`。
  `_jpCountCell()` と同じく `event.stopPropagation()` が必須）

### 📋 求人管理リスト（KMT管理リスト）の見た目

- 🔢 **いちばん上の件数の枠（`#jpForecast`）は `_jpRenderForecast()` の1箇所**＝ KMT案件／紹介案件／合計 を「◯件　◯人」（人数＝募集人数）の1行の小さな枠で出す。
  🎨 **色は1色だけ**（3つを1本の枠に ｜ で区切って並べる。案件区分ごとに色を変えない＝ シンプルにと言われた）
  ⚠️ **金額は出さない**（売上見込みは 売上管理【🟡 売上見込み】で見る＝そう頼まれた）
- **見た目は CSS の `.jp-list` の1かたまりだけ**（文字を大きめ・1行で出して横にスクロール・`min-width:1500px`）。会社名（`.jpl-co`）だけ折り返す
- 印を大きくするのは各部品の **`lg` 引数**＝ `_jpStatusBadge(s, true)` / `_jpPriorityBadge(v, true)`（枠なしの文字。「非常に高い」だけ赤字）/
  `_jpForecastBadge(v, true)` / `_jpCaseKindBadge(r, true)` / `_jpNatChips(arr, true)` / `_csCellHtml(r, true)`。
  チップの大きさは `_csChipSize(lg)` の1箇所。**`lg` を付けないほかの一覧（売上見込みなど）は今までどおり**
- 見出しの並べ替えの印（▲▼）は**選んでいる列だけ**に出す（⇅ は出さない）
- 📐 **列の幅は `JP_LIST_COLS` の1箇所だけ**（並び・見出し・幅px・寄せ）＝ `<colgroup>` ＋ `table-layout:fixed`、表の幅は列の合計（`_jpListW()`）。
  ⚠️ **表を横幅いっぱいに引き伸ばさない**（`width:100%` だと、つまみで縮めたときに余った幅が列に配られて、すき間だらけになった。実際に言われた）。
  グループの枠も表の幅まで（`max-width`）。どのグループも列の位置がそろう
- ✂️ **長い文字の列（会社名・分野・職種・企業担当メモ）は言葉の切れ目で下の行へ折り返す**（幅は `JP_LIST_COLS`）。
  1つぶんは **`_jplTxt(v, col)` の1箇所**、メモは `JP_LIST_MEMO_LINES`(3) 行まで（全文は title）
  - 🔤 **文字の切れ目を入れるのは `txtWrap()` / `TXT_WRAP_CSS` の1箇所だけ**（求人票の書類の `_jsWrap` / `JS_WRAP_CSS` はこれを指すだけ）
- 🔍 **表示の大きさのつまみ**（合計の行の［🔍 表示の大きさ 小 ━●━ 大 ◯%］）＝ 一覧（グループの表）だけを `#jpZoomBox` の `zoom` で縮める・広げる。
  **範囲・きざみ・既定は `JP_LIST_ZOOM` の1箇所だけ**（50〜130%・5%きざみ・既定100%）、いまの値を読むのは **`_jpListZoom()` の1箇所だけ**
  （`localStorage` の `kmt_jp_zoom_<user_id>`＝この端末・このユーザー）。つまみは `_jpZoomBarHtml()`、動かすのは `setJpListZoom(v, save)`。
    ［⇔ 幅に合わせる］＝ `jpZoomFit()`（`#jpGroupArea` の幅 ÷ `_jpListW()` をきざみで切り捨て＝ 横に入るいちばん大きい％）
  - ⚠️ **引っぱっているあいだは描き直さない**（`oninput` は zoom と％の文字だけ書き替え、離したとき＝`onchange` で覚える）
  - 上の売上見込み・検索欄・タブ・合計の行は縮めない。⛶ 全画面の `_fullFit()` はこの上からさらに合わせる（つまみを動かしたら測り直す）

### 🟡 売上見込みの上のサマリ（売上管理【🟡 売上見込み】タブ）

- 🎨 **売上見込み（と全体目標のタブ）の色は水色のテーマ＝ `SF_THEME` ＋ `SF_BTN_ON` / `SF_BTN_OFF` の1かたまりだけ**（タブ・現在／過去のボタン・件数・［このページを更新］・サマリの3枚・一覧の見出し（`--bar-grad-v`＋白文字）と行）。⚠️ 黄色に戻さない（統一してと言われた）。タブの並びの［売上見込み］［全体目標］は**ボタンの形**（白地＋水色の枠・線のアイコン。**開いているときも同じ見た目**＝ そう頼まれた）＝ **見た目は `_sfTabCss(active)` ＋ `SF_TAB_ICON` の1箇所だけ**（画面を作るときと `switchSaleTab` の両方が通る）。進捗のチップ・【非常に高い】【全決定を目指す】の赤は意味のある色なのでそのまま
- 🗂 **KMT案件／紹介案件の切り替え（いちばん上のボタン）＝ 分け方と担当の列は `SF_CASES` の1箇所だけ**（kmt＝ 求人コード KM／KS（`_sfIsTarget`）・担当＝企業担当 `sales_staff`／intro＝ それ以外で `kmt_flag` が空・担当＝GLT担当 `glt_staff`）。
  ボタンの ①②③ は `_sfCaseBarHtml()` が並び順から振る（手で書かない）。いまの種類は `_sfCase`（`kmt`／`intro`／`fill`。切り替えは `setSfCase()`＝ 担当・国籍のしぼりは外す）、読み込んだ求人ぜんぶは `_sfAllJobs`、`_sfRows` はいまの種類のぶん。上のまとめもいまの種類で数える
- 📊 **［充足状況］（`_sfCase`＝`SF_FILL`）＝ KMT案件（企業担当別・国籍別）と紹介案件（GLT担当別・国籍別）を1画面にまとめる＝ `_sfFillHtml()`**（現在／過去に従う・上のまとめと絞り込みの行は隠す）。表を作り・数えるのは **`_sfGroupHtml(list, kind, ck)` の1箇所だけ**（案件数・募集・見込・見込み充足率・不足・全決定を目指す）。
  担当が何人か（「A、B」）・国籍がいくつかある案件はそれぞれの行に数え、合計の行は案件を1回ずつ（名前を分けるのは `_sfStaffNames(r, ck)` / `_sfNatNames()`）。行を押すと `sfPickGroup(ck, kind, i)`＝ その種類の一覧を `_sfFilter.staff` / `_sfFilter.nat` でしぼって出す（［✕ 解除］＝ `sfClearGroup()`）。⚠️ 一覧の上に見せ方の切り替えは置かない（シンプルにと言われた）
- **作るのは `_sfSummaryHtml(list)` の1箇所だけ**（いま一覧に出ているぶん＝絞り込み・現在／過去に従う）。カードは3つ
  - 📋 案件 … **進捗ステータスを全部出す**（`JP_STATUSES` ＋ データにある古い値・（未設定））。
    **いくつでも押して選べる。選んでいる進捗は `_sfFilter.progs` の1箇所だけ**（`sfSumPickStatus(i)`／
    ［✕ 選択を解除］＝`sfSumClearStatus()`）。選んだチップは水色（`SF_SUM_SEL_BG` / `SF_SUM_SEL_LINE`）、
    右の合計は「選択中の合計」＝選んだ進捗の件数の合計、一覧もその進捗だけになる
    - ⚠️ **チップの件数は進捗の絞り込みだけを外して数える**（`_sfFiltered(true)`）＝ 外さないと選んでいない進捗が全部0になる。
      人数・金額のカードは今までどおり一覧に出ているぶん（`_sfFiltered()`）
    - 上の［全状況］の選択欄も同じ `progs` を見る（`sfSetProgSelect()` / `_sfSyncProgSelect()`。2つ以上は「複数選択中（N）」）
    - ［☑ 全部選択］（`sfSumSelectAll()`）／［✕ 解除］（`sfSumClearStatus()`）は見出しの行の右に置く。
      ⚠️ **まとめは小さく保つ**（上に場所を取ると一覧が押し下げられる）＝ 説明文は出さず title に入れる
  - 👥 予定人数（＝募集人数 `expected_count`）vs 見込人数（`prospect_count`）と**見込み充足率**（見込 ÷ 募集。旧「達成」）
    - 🎯 カードの右に**見込み状況が【全決定を目指す】の案件だけ**の 募集 vs 見込・達成率・あと◯人 を小さく出す。
      **数えるのは `_sfAimCalc()` の1箇所だけ**（対象の値は `SF_AIM_ALL`）。あと◯人＝**案件ごとの（募集−見込）の合計**
      （見込が募集を超えた案件でほかの案件の不足を打ち消さない）
  - 💰 見込み金額 … 募集人数が全員決まったら（単価 × 募集）vs いまの見込み（`amount` の合計）と％
- **数え方は `_sfSumCalc()` の1箇所だけ**。単価は `_sfUnit()`＝ `unit_price`、空なら `amount ÷ prospect_count`。
  それでも出ない案件は「全員決まったら」にも今の `amount` をそのまま入れる（件数を注記する）
- 📐 **3つのカードは grid で横にならべ、同じ高さにそろえる**（`.sf-sum-grid`。1100px 以下は縦に積む）。
  【📋 案件】のチップは小さく（9.5px）、**必ず2段**（列の数＝件数の半分）
- 📌 **一覧は見出しの行と左の3列（【コード】【会社名】【進捗】の順＝いちばん左）を貼り付ける**（スプレッドシートのように）。
  見た目は **`SF_STICKY_TH`（見出しの行）／ `SF_FREEZE_W` ＋ `_sfFreeze(i, isTh)`（左の3列）の1かたまり**＝
  列の幅は `SF_FREEZE_W` の配列だけで決め、左からの位置はそこから足して出す（幅を直すならこの配列だけ）。
  枠（`#sfTableWrap`）の高さを画面の下まで合わせるのは **`_sfFitTable()` の1箇所**（一覧の中だけが上下左右にスクロールする）
  - ⚠️ 表は `border-collapse:separate`（collapse だと貼り付けた行・列の線が消える）＝ 区切り線は td の `border-bottom`、見出しの下線は `box-shadow`
  - ⚠️ 貼り付けた列の td には**その行と同じ背景色**を必ず付ける（透けると横にスクロールした中身が重なって見える）
- 📏 一覧の【進捗】【優先度】【見込み状況】は**1行で出す**（td に `white-space:nowrap`）。
  優先度・見込み状況の枠（`_jpOptSelect`）は**中身の高さ**＝ ⚠️ セルの高さいっぱいに伸ばさない
  （以前は伸ばしていて、列が細くなると1文字ずつ縦に折り返して見づらかった）
- 一覧の上の説明文（「売上見込み（求人コードが KM・KS の案件を集計）…」）は外した。
  **対象は今までどおり `_sfIsTarget()`（KM／KS）**

### 求人案件のモーダル（3タブ）

| タブ | 中身 | 保存 |
|---|---|---|
| 📋 求人進捗 情報 | 進捗・区分・コード・所属機関・担当・優先度・**手数料管理**・KMT社内・コメント | `saveJobProgress` |
| 📄 求人票＋よくある質問 | **求人票の種類**（上の節）→ 求人ノート → 求人票の項目編集（📥テキストから読み込む付き）→ よくある質問 | `saveJobSheet` / `saveJobFaq` |
| 👥 候補者リスト | `candidate_job_progress` の紐付け | 行ごとに即保存 |

- 🔢 **【求人進捗 情報】は大枠ごとに ①②… の見出し（`_jpSec(n, 見出し)`。番号は `_jpInfoTabHtml` の並び順に手で振る）**＝ ① 求人ステータス ／ ② 企業情報（【新規企業／既存企業】は企業住所のすぐ下）／ ③ 求人内容（分野・職種・国内外・対象国籍）／ ④ 優先度・担当 ／ ⑤ 手数料管理 ／ ⑥ KMT社内 ／ ⑦ 募集状況・コメント。⚠️ 欄の id（`jpf_*`）は変えていない。
  タブの番号は CSS の `#jpModalTabs` の counter。紹介案件だけの2つ（登録支援機関検索＝左／求人LINEグループ＝右）は `.jp-intro-2col` の2列（どちらも隠れていれば枠ごと出さない＝ `:has()`。出し入れは今までどおり `JP_INTRO_ONLY_BLOCKS`）
- 🧰 **右上の［求人票・求人登録リンク ▾］は1つのボタン**＝ 押すと 求人票作成／求人登録リンク／回答状況 を選ぶメニュー（`openJobToolMenu()`）。**中身と説明は `JOB_TOOL_MENU` の1箇所だけ**（項目が多すぎないよう3つのボタンをまとめた。増やし直さないこと）
- 👤 **【営業担当】【GLT担当】は選択式。選択肢を作るのは `jpStaffOptionsHtml(kind, cur)` の1箇所だけ**
  （`JP_STAFF_TEAMS`＝ 営業担当は 営業・大房チーム・GLT／GLT担当は GLT・営業 のユーザー）。**営業担当は漢字の名前のユーザーが上、GLT担当は下**
  （判定は `_jpHasKanji()`）。いまの値が一覧に無いときは先頭に残す（保存先は今までどおり `sales_staff` / `glt_staff` の文字）。
  名簿（チームつき）がまだ無いときは `_jpFillStaffSelects()` が取り直して2つの欄だけ作り直す
  - 🧑 **値はユーザー名＝フルネーム（「高村　康太」）で入れる**。名字・名前だけの前の値（「高村」「康太」）は `_userByName()` で名簿の人に読み替えて選んだ状態で開く（保存するとフルネームになる）。
    2026/12/01 に DB の値もそろえた（控えは `job_progress_staff_backup_20261201`）。名簿にいない人（みなみ・ゆや・永田・金丸・林裕也・ワンナー・高橋　康太）・2人書き（中林・宮澤／蛭田　ニサ／ガイ・ファウザン）・金額が入っていたものはそのまま
- **タブごとに保存する範囲を分けてある。** 開いていないタブの欄を空で上書きしないため、
  `saveJobProgress` は求人票の列に触らない／`saveJobSheet` は `JOB_SHEET_FIELDS` の列だけを書く
- 🔢 **求人票の数字の列（支給額・上限・年間休日＝ `JOB_APPLY_TYPED_COLS` の num/int）は送る前に `_jobNumFix()` の1箇所で数字に直す**（カンマ・円・日・全角は外す）。
  直せないもの（「20万円」など）は保存を止めてその欄へ動かす。通すのは `saveJobSheet` と企業向けの外部記入リンクの送信（`submitJobForm`）
  - > ⚠️ **過去の事故**（2026/12/25）: 「197,513円」をそのまま送って `invalid input syntax for type numeric` で求人票の保存がまるごと落ちた
- 🔍 **【👥 候補者リスト】の「候補者を名前で検索」（`#jpCandSearchBox`）は
  `setJpCandSearch(v)` の1箇所**が受ける。**入れ替えるのは `<select>`（`#jpCandPick`）の中身だけ**で、
  中身を作るのは **`_jpCandOptionsHtml()` の1箇所**（全部描き直すときも同じものを使う）
  - ⚠️ **打つたびに一覧ごと（`box.innerHTML`）描き直さない。** 検索欄そのものが作り直されるので、
    **1文字入れただけでフォーカスが外れて続けて打てない**（実際に打てなかった）。
    日本語の変換も途中で切れる
  - ⚠️ 「描き直してからフォーカスを戻す」やり方（`setRenCycleQ` など）より**こちらを優先する**＝
    検索欄に触らないので**カーソルの位置も変換中の文字もそのまま**残る
    （フォーカスを戻すやり方はカーソルが必ず末尾に飛ぶので、途中に文字を足せない）
- `openJobProgressDetail(src_row, focusId)` の第2引数で、開いたあと特定の項目まで飛ばせる。
  **どのタブの項目かは `_jpTabOfField()` の1箇所だけで判定する**（`jsf_` / `jsx_` 始まり＝求人票タブ、
  `cands`＝候補者リスト、それ以外＝情報タブ）。`_jpFocusField` がタブを開いてから黄色く光らせる。
  タブの中身が描かれる前に呼ばれても数回だけやり直すので、呼ぶ側で待たなくてよい
- 求人票の項目は **`JOB_SHEET_GROUPS` の1箇所だけ**で定義する。画面・保存・テキスト読み込みが同時に追従する。
  **列名は求人票（`buildJobOrderSheet`）が読む名前とそろえてある**ので、足すときも同じ名前にすること
  - `hint` は**単位**（円・日・分・名 …）。項目名の横に「（円）」と出し、
    読み込み時に値の末尾から落とすのに使う。**placeholder には使わない**
    （欄の中に薄く「円」と出て、値が入っているように見えてしまうため。実際に直した）
  - 入力例を出したいときは `ph`。1行いっぱいに広げたいときは `full:true`
  - 2列に流れるので、**対になる項目は隣り合う順に並べる**（始業／終業、手当① 名称／金額 など）
- 「📥 他社の求人票から読み込む」は3段構え。**必ず一覧で見せて確認してから反映する**
  1. **表の貼り付けが本命**。`initJobSheetPasteTable()` が paste を拾い、
     `text/html` に `<table>` があれば `_jsHtmlTableToLines()` で「ラベル\t値」に直す。
     Excel/Word/スプレッドシートは**文字だけコピーするとラベルの塊と値の塊が別行になり対応が壊れる**ので、
     表のまま貼ってもらうのが唯一の確実な方法。ここを崩さないこと
  2. `_jsSplitLine` … タブ区切り → 全角コロン等 → 半角コロン（ラベルに空白なし）→ 空白区切り の順。
     「始業 8:00」の時刻と区切りのコロンを取り違えないための順番
  3. `_jsMatchField` … 完全一致 > ラベルがキーワードを含む(3字以上) > その逆(4字以上) で score を付ける。
     **双方向の部分一致で拾うと無関係な行が別項目に入る**（実際に事故った）。空白区切りの行は score 100 のときだけ採用
- 当てはめは一覧の `<select>`（`jsImportRetarget`）で選び直せる。拾えなかった行も手で入れ先を指定できる

### 💴 【月給換算】（⑶ 賃金・手当 ／ `job_progress.salary_monthly`・text）

- **給与形態が【日給】【時給】のときだけ**、支給額の上限の下に【月給換算（月給にするとどれくらいか）】の欄が出る（月給・空のときは出ない）。入力は手で（自動計算はしない）
- 条件は**項目定義の `when`（`{col, in:[…]}`）の1箇所だけ**。見せるかは `_jsWhenShow(f, 値)`、給与形態を変えたときの出し入れは `_jsWhenSync()`（document の change で `jsf_salary_type` を見る）。欄の入れ物の id は `jsfw_<col>`。**社内の求人票タブ・企業向けの外部記入フォームの両方が同じ部品**を通る
- ⚠️ **隠れているときは保存で空にする**（`saveJobSheet`）／外部フォームの送信・一時保存にも含めない（`_jobFormValues`）＝ 月給に戻したのに前の換算額が残らないように
- 列を足したので Supabase の `information_schema.columns` で実在を確かめてある（2026/10/30）。高度人材・一般の様式（`sheet_ext`）には入れていない（特定技能の求人票だけ）

### 🌐 HP（WordPress）に載せるための項目（求人票タブ）

- 求人票（特定技能）の項目定義 `JOB_SHEET_GROUPS` で **`hp:true` を付けたものが HP 用**（印は「HP用・任意」。`hpReq:true` で「HP用・必須」＝ 下の項）。
  項目名の横に「🌐 HP用・任意」の印が出る（`_jsHpBadge()` の1箇所）

  | 列 | 画面の名前 | 置き場所 |
  |---|---|---|
  | `hp_title` | HP掲載タイトル | ⑴ のいちばん上 |
  | `nearest_station` | 最寄り駅・交通 | 🏢 会社情報（就業場所の下） |
  | `holiday_text` | 休日 | ⑵（年間休日日数の下） |
  | `salary_max` | 支給額の上限（幅があるとき） | ⑶（支給額の下）。numeric |
  | `hp_features` | ✅ チェックポイント（こだわり条件） | (10) の下 |

- 🏷️ **HP掲載タイトルは空欄なら自動**。HPへ送るときに読むのは **`hpTitleOf(r)` の1箇所だけ**（手で書いたもの ＞ 自動）、
  **作るのは `_jobHpAutoTitle(r)` の1箇所だけ**＝「【勤務地】職種スタッフ｜月給20〜23万円｜寮・社宅あり・賞与あり」（「（特定技能）」は付けない＝ 特定技能のサイトのため）
  - 勤務地＝就業場所 → 無ければ所属機関の住所（`_prefCity()`）／職種＝`job_type` の最初の区切りまで（`HP_TITLE_JOB_MAX` 字）→ 無ければ分野／
    給与＝給与形態＋支給額（＋上限）／タイトルに出すチェックポイントは `HP_TITLE_TAGS` の順で最大 `HP_TITLE_TAG_MAX` 個。入っていない要素は飛ばす
  - 求人票タブでは欄の下（`#jsHpTitleAuto`）と placeholder に**いま載るタイトル**を出す（`_jsHpTitleRefresh()`。関係する欄を直すと出し直す）。
    ［入れて手直しする］／［自動のタイトルに戻す］は `jsHpTitleUseAuto()`
- ✅ **チェックポイントの選択肢は管理者が画面から足せる**（求人票タブの項目名の横［⚙️ 選択肢を編集（管理者）］＝ `openJobHpFeaturesEdit()`）。
  保存先は `app_settings.job_hp_features`（`[{g, k, opts:[{t:文言, v:WPの値}]}]`。まだ直していなければ `JOB_HP_FEATURES_DEFAULT`）、
  **読むのは `jobHpFeatures()` の1箇所だけ**（起動時に `loadJobHpFeatures()`）。足す・消す・並べ替えだけで、**文言の書き換えはさせない**
  （求人の値は文言で持っているので別物になる）。`k` は ACF のチェックボックス（visa/house/allowance/training/style）＝ グループは増やせない。
  新しく足した項目の WP の値 `v` は自動（`k`＋英数字）
  - 保存先は `hp_features` の1列（選んだものを `JOB_HP_FEATURE_SEP`＝「、」でつなぐ）。
    欄は `t:'checks'` で、作るのは **`_jsChecksHtml()` の1箇所**、値を入れるのは **`_jsChecksSync()` の1箇所**
  - 値は**隠しの `jsf_hp_features` に入る**ので、保存・プレビュー・外部フォームは今までどおりそこを読むだけ。
    チェック自体の id は `jsf_hp_features__<番号>`＝未保存の印（prefix `jsf_`）がそのまま付く
  - 一覧に無い値はチェック済みのまま「（一覧にない値）」に残す（消さない）
  - 「📥 他社の求人票から読み込む」の対象にはしない（`_jsMatchField` で飛ばす）
  - 🖨 **求人票（特定技能＝`buildJobOrderSheet`）には、チェックの入ったものだけ (10) の下に出す**（`_hpfHtml`。分類ごとに1行）。
    出すときは (10) の欄を 190px → 110px に低くする＝ **ページ1（A4）から押し出さないため**。チェックが無ければ枠ごと出さない
- **HP掲載タイトルとチェックポイントは企業向けの外部フォームには出さない**（`JOB_FORM_INTERNAL_COLS`）。
  最寄り駅・休日・支給額の上限は企業にも書いてもらえる
- 🌐 **求人サイト（work.k-m-t.jp・WordPress のカスタム投稿 `jobs`）へは WordPress 側が Supabase を読みにくる**（プラグイン `kmt-job-sync`。**このリポジトリには無い**）
  - ⚠️ **kmt.html から WordPress に送るのは案件の番号だけ**＝ アプリケーションパスワード等のキーを kmt.html に置かない（公開リポジトリのため）
  - ⚡ **すぐの同期**：［🌐 掲載する］［⏹ 掲載停止］を押したとき・掲載中の求人を保存／削除したときに、`hpSyncNow()` が
    `HP_SYNC_URL`（`/?rest_route=/kmt-job-sync/v1/sync`、form で `src_row` だけ）を呼ぶ。プラグインは中身を Supabase の `hp_sync_one()` から読む
    （鍵が無いので、呼べるのは「その求人を正しい内容で同期し直す」ことだけ。同じ番号は15秒に1回・全体で1分30回まで。超えたら少しあとに1回）。
    つながらなければ 掲載予約／掲載停止予約（画面では「掲載待ち」「停止待ち」＝ `HP_STATUSES` の `l`）のまま残り、毎週金曜22時の自動同期でやり直す。
    結果は WordPress が `hp_sync_mark()` で書き戻すので、案シスは `job_progress` の hp_* を読み直して出すだけ
  - 掲載ステータスは `job_progress.hp_status`（空＝未掲載／掲載予約／掲載中／掲載停止予約／掲載終了）。
    **選択肢・色・説明は `HP_STATUSES` の1箇所だけ**、**書き込むのは `setHpStatus()` の1箇所だけ**（その場で保存）。
    人が選べるのは `pick:true` だけで、行き先は `_hpNextOf()` でしぼる。「掲載中」「掲載終了」は同期が書く
  - 欄は【📋 求人進捗 情報】タブのいちばん上（`#jpHpBox` ＝ `_jpHpBoxHtml()`。新規登録のときは出さない）、求人管理の一覧は「求人サイト」列（`JP_LIST_COLS` の `hp_status` ＝ `hpStatusBadge()`）。同期のタイミングの文言は `HP_SYNC_WHEN`
  - WP の投稿へのリンクは `hpPostUrl()`（公開ページ `/jobs/ID/`）／`hpEditUrl()`（編集画面）の2つだけ。
    ⚠️ `/?p=ID` はカスタム投稿だと 404 になる。公開ページのリンクは「掲載中」「掲載停止予約」のときだけ出す（下書きは 404）
  - 業種（タクソノミー `industry`）はプラグインの `KMT_JS_INDUSTRIES` が案シスの「分野」の言葉から選ぶ。分野は選択式（`JP_INDUSTRY_OPTS`＝ 特定技能の `SSW_FIELD_LIST` ＋ 技人国。`jpIndustrySelectHtml()`）だが、前の手書きの値も残るので言葉で拾う
    （当たらなければ職種でもう一度。それでも無ければ同期結果に「業種に合うものがありません」）。最寄り駅が空なら WP も空（住所で埋めない）
  - 印は **「HP用・必須」（`hpReq:true`）／「HP用・任意」の2つだけ**。⚠️ 「HP掲載」と分けたことがあるが、ユーザーの希望で HP用 に統一した（2026/10/17）。
    いま必須＝ アピールポイント・給与形態・支給額・日本語レベル・チェックポイント。空なら［🌐 掲載予約にする］で止める。
    ⚠️ 給与形態は「＊（労働局指定＝ `req:true`）」にはしない（空の求人に労働局のアラートが一斉に出るため。ユーザーの判断）。
    確かめるのは **`hpMissingOf()` の1箇所だけ**。日本語レベルの選択肢は `JOB_JP_LEVELS`（ACF の `job_jp`・プラグインの `kmt_js_jp()` とそろえる）
  - `t:'sel'` の欄は、選択肢に無い今の値（選択式にする前の書き方）を消さずに残して出す（求人票タブ・企業向けフォームの両方）
  - Supabase の関数は2つ＝ **`hp_sync_list()`**（同期の対象を HP に出してよい列だけで返す。紹介料・担当・連絡先・メモは入れない。**会社名・優先度は管理用**＝ WP の ACF「KMT管理用」（`jobs_code` / `jobs_company` / `jobs_priority`）に入れるだけでサイトには出さない。⚠️ `jsonb_build_object` は引数100個まで＝ 足すときは `|| jsonb_build_object(...)` でつなぐ）／
    **`hp_sync_mark(p_results, p_summary)`**（結果の書き戻し＝ `hp_status` / `hp_wp_post_id` / `hp_synced_at` / `hp_sync_note`、
    前回の結果は `app_settings.hp_sync_last`＝ 案シスには出さない）。⚠️ **WP に出す列を足すときは `hp_sync_list()` に足す**
  - 求人サイトの表示順（ACF `jobs_priority`）＝ 非常に高い1／高い2／普通3。**過去の求人（`JOB_PAST_STATUSES`＝ 停止・決定・募集停止）は掲載はそのままで 9＝ いちばん下**
    （プラグインの `KMT_JS_PAST_STATUSES` とそろえる。`hp_sync_list()` が `progress` を返す）。サイトの並べ替え自体はテーマの PHP 側
  - 対象＝ 掲載予約・掲載中（→公開）／掲載停止予約・未掲載に戻したのに投稿がある・削除した案件（→非公開＝下書き）
  - チェックポイントの選択肢は **案シスが正**＝ プラグインが同期の最初に Supabase の `hp_features_def()` を読み、ACF のチェックボックスに無いものを足す
    （並びも案シスに合わせる。消したものは ACF からは消さない）。プラグインの `KMT_JS_FEATURES` は既定と昔の書き方の読み替えだけ
  - 自動のタイトル（`_jobHpAutoTitle`）はプラグインの `kmt_js_title()` が同じ形で作る＝ **形を変えたら両方直す**

### 求人票のページの組み方（印刷・PDF）

- **ページ1の2列は `<table>` で組む。grid にしない。**
  Chrome の印刷は **grid コンテナをページで分割できない**ので、1mm でもはみ出すと
  2列がまるごと次のページへ送られ、**1ページ目がヘッダーだけの空白ページになる**（実際になった）。
  table なら足りないぶんだけ次ページへ続く
- 📏 **1ページ目は印刷・PDFの直前に `_jobSheetFitFirstPage(doc)` の1箇所が A4縦1枚に収める**（中身の高さが A4−余白 `JOB_SHEET_FIT_PAD_MM` を超えるときだけ `zoom` で縮める。下限 `JOB_SHEET_FIT_MIN`）。
  > ⚠️ 記入が長いと table でも1ページ目が見出しだけの空白ページになった（2026/11/04 に実際に起きた）
- **用紙の余白は `.jobsheet-page` の `padding` の2箇所**（印刷用＝`_flyerPrintHtml`／
  画面用＝`#jobFlyerPreview.sheet-mode .jobsheet-page`）。**必ず同じ値にする**
  （違うと画面と印刷で入る量がズレる）。いまは `10mm 12mm`

### 📊 求人票のExcel出力（PDFと同じ票の形にする）

- ⚠️ **ExcelのHTML取り込みは `display:flex` / `display:grid` を読まない。**
  画面のHTMLをそのまま渡すと**すべての欄が縦1列に崩れる**（実際に崩れた）。
  Excelが分かるのは `<table>` だけなので、**出力の直前に flex / grid を
  `<table><tr><td>` に組み替える**（3種類の求人票も候補者向けチラシも同じ経路）
- **組み替えるのは `_flyerExcelHtml()` の1箇所だけ**（画面のHTMLには触らない。
  画面の外に同じ幅で置いたコピーを直す）。順番は
  ① `_xlMeasure()`（実寸と罫線を先に測る）→ ② 画像を落とす →
  ③ `_xlFlexToTable()` / `_xlGridToTable()`（flex・grid を表にする）→
  ④ **`_xlGridify()`（入れ子をやめて「1枚の表」にたたむ）**
- ⚠️ **表を入れ子にしたまま渡してはいけない。** Excelは内側の表を**上下に積むだけ**なので列がそろわず、
  **A列とB列に項目名と記入欄が縦に並ぶ**（実際になった）。
  **`_xlGridify()` が画面での位置（px）から縦横の罫線を拾い、`colspan`／`rowspan` 付きの
  1枚の表に組み直す**（`<colgroup>` に列幅を入れるのでExcelの列幅もそろう）
  - **セルを拾うのは `_xlLeafCells()` の1箇所**（表をこれ以上含まない要素まで下りる）
  - **罫線の位置を決めるのは `_xlBounds()` の1箇所**（`XL_SNAP`(3)px 以内のズレは同じ線とみなす）
- ⚠️ **作り替える前に実寸をまとめて測ること**（1つ直すたびに配置が変わって測れなくなる）。
  flex の比率はExcelに伝わらないので、**幅は px で入れる**
- ⚠️ **入れ子の表にしない。** 子がすでに1行の表になっているとき（「項目名｜記入欄」）は、
  **そのセルをそのまま横にならべる**（`_xlAppendKid`）。入れ子にするとExcelがうまく開けない。
  そのとき**外側が持っていた下・右の罫線は、ならべ直したセルに配り直す**
  （やらないと区切り線と外枠が消える。実際に消えた）
- ⚠️ **画像は1つ残らず落とす。** Excelは外部URLの画像を出せず、
  「リンクされたイメージを表示できません」が出る（実際に出た）。透かしのロゴも同じ
- Excelに渡さないCSS（レイアウト系）は **`XL_DROP_CSS` の1箇所**

### 求人票の写真（作業場・寮等）

- 実体は `job_progress.photos`（`[{url,name,at,by,hp}]`。`hp:true`＝ 求人サイトにも載せる）。実ファイルは
  **GAS経由で Google Drive の共有フォルダ**に入れる（チャットの添付と同じ経路）。
  置き場は `JOB_PHOTO_DRIVE_URL` の1箇所だけ
- 最大 `JOB_PHOTO_MAX`(8) 枚。求人票では `JOB_PHOTO_PER_PAGE`(4) 枚ずつ並べるので**写真ページは最大2ページ**
- 貼る欄は `jobPhotoBoxHtml()` / `renderJobPhotos()` / `addJobPhotoFiles()`。
  **社内の求人票タブと外部の記入フォームで同じ部品を使う**（`_jobPhotos` が共用の入れ物）
- 🌐 **求人サイトに載る写真＝ 社内の写真で「🌐 サイトに載せる」（`hp:true`）にしたもの → 求人サイト用の写真（`job_progress.hp_photos`）の順**。
  組み立てるのは Supabase の `hp_sync_list()`（WordPress には合わせた1本の `photos` で渡す）。
  - 「サイトに載せる」のチェックは**社内の求人票タブだけ**に出す（`_jobPhotoHpUI`＝ `jobPhotoBoxHtml({hpNote:true})` のとき）。外部の記入フォームには出さない
  - サイト用の写真の欄は `jobHpPhotoBoxHtml()` / `renderJobHpPhotos()` / `addJobHpPhotoFiles()`（`_jobHpPhotos`・最大 `JOB_HP_PHOTO_MAX`）。求人票（印刷）には出さない。
    アップロードは社内の写真と同じ `_uploadJobPhotoFiles()` の1箇所
  - **合わせて1枚も無いと［🌐 掲載する］で止める**。数えるのは `hpPhotoCount()` の1箇所
  - 2026/10/30 に切り替えたとき、掲載中だった求人の写真（17件・37枚）は全部 `hp:true` にした（サイトの見た目を変えないため）
- 求人票のページは `_jobPhotoPagesHtml(photos)` が作り、`buildJobOrderSheet` の
  page1 + page2 の後ろに足す。**ページ1に (11)(12) の空欄は置かない**
  （よくある質問はページ2の一覧、写真は3ページ目以降の専用ページ）
- (10) 確認事項・追加事項は `job_progress.order_memo`。未記入なら
  `_jpToFlyerJob` が `progress_note`（案件担当のコメント）にフォールバックする

### 求人票の外部記入リンク

- 🔒 **外部の画面の読み書きは DB の関数だけ**（`job_form_*` / `job_apply_submit`。下の「社内の画面だけが使う表を閉じる計画」の B）。**求人票の項目を足したら `_job_form_sheet_cols()` にも足すこと**

企業（先方）に求人票の項目を直接書いてもらう仕組み。

- 実体は **`job_sheet_links`**。1リンク＝1レコードで、`token` で開く
- **`#jobform=<token>` でログインなしに開ける**（`initLogin` の先頭で分岐）
- 一時保存は `draft` / `draft_at`、送信は `answers` / `answered_at` / `answered_by`。
  送信すると `job_progress` の該当列にそのまま反映する
- 📄 **出す質問は「その案件の求人票の種類」で変わる。決めるのは `_jobFormKind()` の1箇所だけ**
  （中身は `jobSheetKindOf(job_progress)`。社内の求人票タブと必ず同じ種類になる）

  | 種類 | 出す項目 | 欄のid | 保存先 |
  |---|---|---|---|
  | 🌏 特定技能 | `JOB_SHEET_GROUPS` | `jsf_<列名>` | `job_progress` の列そのもの |
  | 🎓 高度人材 ／ 📋 一般 | `jobSheetGroups(kind)` | `jsx_<キー>` | `job_progress.sheet_ext[kind]`（`_jsExtSet()` を通す） |

  - ⚠️ **種類を見ずに `JOB_SHEET_GROUPS` を出すと、高度人材・一般の案件でも
    特定技能の質問が並ぶ**（実際に並んだ）
  - 1項目を作るのは **`_jobFormExtFieldHtml()` の1箇所**。項目の定義は社内と同じものを使うが、
    **社内向けの印（◎労働局指定・△紹介事業者）と未記入の薄赤は出さない**（記入する方には関係がないため）
  - 送信は**書かれた項目だけを上から重ねる**（`sheet_ext` を丸ごと入れ替えない）
  - 種類はフォームの見出し（帯の下）と、社内の「🔗 外部記入リンク」の欄の両方に印で出す。
    欄の印は **`_jpSheetKindNow()`＝いま画面で選んでいる種類**（上のボタンと必ず同じ）
  - ⚠️ **リンクを発行するときは、選んだ種類を先に `sheet_kind` に書く**（`createJobSheetLink` の1箇所）。
    種類の選択は 💾 保存までメモリにしか無いので、これが無いと
    **高度人材を選んでいるのに特定技能の質問のリンクが出る**（実際に出た）。
    発行の確認にも「出る質問は【🎓 高度人材】の項目です」と出す
- **どの項目が企業回答で、どれを社内で直したかは `job_progress.sheet_meta` の1箇所だけに残す**

  ```js
  sheet_meta[col] = { ext:{v, at}, int:{v, at, by} }   // ext=企業回答 / int=社内編集
  ```

  表示は `_sheetFieldNote(r, col)` が作る（入力欄の下の1行）。
  `ext` は社内で直しても消さない。「企業回答 → 内部編集あり」と並べて出すため
- `saveJobSheet` は**値が変わった項目だけ** `int` を書く（開いただけでは記録しない）
- 外部フォームの入力欄idは社内タブと同じ（🌏 特定技能＝`jsf_*` ／ 🎓📋＝`jsx_*`。
  写真の部品も共用しているので**ずらさないこと**）
- **スマホ対応は `@media(max-width:640px)` の1箇所**（`#candFormOverlay` / `#jobFormOverlay`）。
  中の欄は inline style の grid なので `[style*="1fr 1fr"]` を1列に倒す（`!important` が要る）。
  写真のサムネイル（`minmax(...)`）は対象外にしてある。
  入力欄は 16px にする（iOSで勝手に拡大しないため）。外枠の余白は `.extform-head` / `.extform-card`
- **「読み込む」機能は社内タブだけ。** 外部フォームには付けていない（そのまま欄に記入してもらう）
- リンクは `open` → `closed`（🔒 無効に）→ 削除の順。**削除できるのは `closed` のものだけ**
  （`deleteJobSheetLink`）。`closed` になったリンクはコピーボタンも出さない
- **リンクの発行は任意。** 出さなくても求人票タブの項目を直接入力して保存できる
  （見出しに［任意］と案内を出してある。必須の手順と誤解されたことがある）
- **有効（`open`）なリンクは1案件に1本まで。** 何本も出すと企業がどれに書いたか分からなくなり、
  回答が上書きし合うため。判定は `_openJobSheetLink()` の1箇所。
  `createJobSheetLink` は毎回 `loadJobSheetLinks` で取り直してから見る
  （別の人が先に発行しているかもしれないので、ボタンのdisabledだけに頼らない）
- 📧 **企業へ送る案内文は `JOB_LINK_MSG` の1箇所だけ**（✉️ メール用 ／ 💬 チャット・LINE用＝`JOB_LINK_MSG_KINDS`）。
  リンクの行の［📧 案内文］（`openJobLinkMsg`）で開く
  - 差し込む中身を作るのは **`_jobLinkMsgCtx()` の1箇所**＝ 企業名・リンク・お名前・名乗り・期限。
    **名乗りは求人票の種類に合わせる**（`FLYER_HEAD` を使う。🌏＝登録支援機関KMT／🎓📋＝株式会社KMT）
  - 期限のめやすは **`JOB_LINK_MSG_DUE_DAYS`(7) の1箇所**（土日なら翌営業日）
  - 開いた画面で直せるが、**直した内容はどこにも保存しない**（コピーするだけ）
- アラートは2つ。`extAnswered`（回答が届いて `seen_at` が無い）と
  `linkStale`（`JOB_LINK_STALE_DAYS`=30日以上 未回答）。
  「✅ 確認済みにする」で `seen_at` が入り、アラートから消える

### 🤝 大房 → KMT 人材紹介の依頼リンク（`job_sheet_links.kind`＝`OFR_KIND`＝'ofusa'・1依頼＝1本）

- 流れ＝ 大房の担当が案シスの［KMTに人材紹介を依頼］→ 依頼リンク → 登録支援機関か企業が記入して送る → KMT の求人案件が1件できる（区分＝紹介＋申請案件・`kmt_flag=false`・`source`＝`OFR_SOURCE`（ofusa）・`ofusa_flag=true`）
- **項目と必須は `OFR_FIELDS` の1箇所だけ**（画面・貼り付けの読み取り・足りない項目＝ `_ofrMissing()`・社内の枠が同じものを見る）。建設分野だけ聞くことは `OFR_CONSTRUCTION`。受付番号・受付日・有効期間は出さない
  - 貼り付け［読み取って入れる］＝ `ofrReadPaste()`（AIではなく「項目：内容」の読み取り＝ `_jsSplitLine` ＋ `_ofrMatch()`。入っている欄は上書きしない）。入った欄は緑・空の必須は赤（`_ofrPaint()`）
  - ［前の求人を使う］＝ 同じ会社の前の求人（DB の `_job_ofusa_past`＝ `_kmt_co_norm()` で会社名をくらべる）→ `job_ofusa_past_row`
- リンクに入っているもの（`ofusa_meta`＝ org_id・org_name・company_id・company_name・ofusa_staff・base_job）は画面で書き替えない。送った内容と記録は求人案件の **`job_progress.ofusa_req`**（＋ link_token・submitted_at・answered_by・remarks・construction・nat_any・missing・ready_at＝必須がそろった日・recruit_at／recruit_by＝募集を始めた日）
- DB の関数＝ `_job_ofusa_make`（作る・内部）／`job_ofusa_admin_create`（社内の画面から・入館証）／`job_form_open` の ofusa の分岐（`_job_ofusa_open`＝ 送ったあとは続きのリンクを返す）／`job_ofusa_submit`（1回だけ・続きのリンク kind='job' を作る）／`_job_ofusa_status`（案シス用）。営業日は `_kmt_biz_days_between()` / `_kmt_is_bizday()`（土日・年末年始・年間カレンダーの休み）
- 🔑 **案シスの窓口＝ Edge Function `ofusa-kmt-window`**（verify_jwt なし・ヘッダー `x-kmt-secret` が Supabase の Secrets の `OFUSA_KMT_SECRET` と同じときだけ動く。未設定なら全部 `NOT_READY`）。`KMT_APP_URL`（無ければ GitHub Pages の kmt.html）で依頼リンクのURLを作る
  - `{action:'create_request', org_id, org_name, company_id, company_name, ofusa_staff, base_job}` → `{ok, request_token, url}`
  - `{action:'past_jobs', company_name | org_name, limit}` → `{ok, jobs:[{src_row, code, reception_date, progress, job_type, industry, expected_count, salary_type, salary_amount, location}]}`
  - `{action:'status', org_id | request_tokens:[…]}` → `{ok, requests:[{request_token, company_name, org_name, created_at, src_row, code, progress, stage, ready_at, recruit_at, missing, stalled}]}`（stage＝ waiting_form／need_info／preparing／recruiting／decided／stopped／closed／deleted）
  - `{action:'list_jobs', updated_since?, status?（1つか配列）, limit?（上限500）, offset?}` → `{ok, total, jobs:[{job_id, code, company_name, company_corp_no, org_name, source_group, job_type, expected_count, location, salary_type, salary_amount, reception_date, status, status_label, posted_at, closed_at, referral_fee, referral_fee_source, contract_count, contract_from, contract_date, days_to_contract, updated_at, request_token}]}`＝ 中身は DB の **`_job_ofusa_list(p_since, p_status, p_limit, p_offset)` の1箇所**（公開キーからは呼べない）。status＝ preparing 準備中／recruiting 掲載中／selecting 選考中／offer 内定／on_hold 保留／decided 決定／stopped 終了（窓口の `JOB_STATUSES` とそろえる。⚠️ `status` アクションの stage とは別の区分）。応募者の名前・連絡先・社内メモ・担当者名は返さない。削除した求人は返らないだけなので、案シスは毎回全件取り直すのがおすすめ
  - ⚠️ 合言葉は kmt.html にもチャットにも書かない（Supabase の画面で入れる）
- 社内＝ 求人管理の【アラート】に「大房から新しい依頼が届きました」（`_ofrIsNew()`）と「必須がそろってから `OFR_STALL_BIZ_DAYS`(1) 営業日（2026/12/28 に3から1にした。DB の `_job_ofusa_status` の stalled も同じ数）たっても募集が始まっていない」（`_ofrStalled()`）。案件の画面の【求人進捗 情報】のいちばん上の枠は `ofrJobBoxHtml()`
  - ［担当を決めて募集を始める］＝ `ofrStartRecruit()`（GLT担当が空なら先にその欄へ・進捗を募集中にして recruit_at を書く・連絡文を出す）／［足りない項目を企業に聞く］＝ `ofrAskMissing()`（足りない項目と続きのリンクの文）
  - 大房への連絡文は **`OFR_NOTICE_KINDS` の1箇所だけ**（受付・募集開始・応募・面接日・内定・見送り）＝ `openOfrNotice()`［文章をコピー］。LINE・メールに貼る（自動では送らない）
  - 社内で直して必須がそろったら `ofrSyncReady()` が ready_at を入れる（`saveJobProgress` / `saveJobSheet` のあと）
  - 社内から試しにリンクを出す＝［求人票・求人登録リンク ▾］→［大房からの人材紹介の依頼リンク］（`openOfrIssue()`）
- 📊 **大房向け進捗ページ（`#jobshare=`）にも同じ段階を出す（第2弾）**＝ 段階を決めるのは DB の **`_job_ofusa_job_stage(job_progress)` の1箇所だけ**（need_info／preparing／recruiting／interview＝企業面接待ち・結果待ちの候補者がいる／offer＝内定の候補者がいる／decided／stopped）、止まっているかは **`_job_ofusa_stalled()`**。案シスの `_job_ofusa_status` も `job_share_list` もこの2つを通す。
  `job_share_list` は求人ごとに `ofusa`（stage・stalled・staff・org_name・submitted_at・ready_at・recruit_at・missing）、ページに `ofusa_wait`（まだ入力されていない依頼＝ 会社・登録支援機関・大房の担当・日付だけ）を返す。
  画面の言い方・色・次にやることは **`JSH_OFR_STAGES` の1箇所だけ**（一覧の印＝ `_jshOfrBadge()`／詳細の流れ＝ `_jshOfrDetailHtml()`／入力待ち＝ `_jshOfrWaitHtml()`／上のカード［大房からの依頼］＝ `JOB_SHARE_STEPS.ofusa`）
- まだ作っていないもの＝ 面接日の調整の画面・内定の引き継ぎ（第3弾）

### 🤝 大房向け「KMT 求人進捗」（`#jobshare=<token>`・ログインなし・見るだけ）

- O-Link の共有ページ（`share.html?token=…`）の逆向き＝ 大房側が KMT の紹介案件の進み具合を見るページ。入口は求人管理の［求人票・求人登録リンク ▾］の5番目（管理者だけ＝ `openJobShareLinks()`）
- **出す求人は DB の `_job_share_scope()` の1箇所だけ**＝ 大房側案件ぜんぶ（`caseKindGroupOf()` と同じ見方＝ 区分が 紹介＋申請／申請のみ、空なら `kmt_flag=false`。優先度では絞らない＝ 2026/12/17）。列は `job_share_list(p_token, p_pass)`（登録支援機関名 `org`＝ `intro_reg_orgs.code` で引く・提案待ち以降の候補者 `cand_list`）
  ⚠️ **金額・社内メモ・募集人数と見込み・充足率・人材担当のコメント（`cmt` など）は返さない**（そう頼まれた）。出す列を足すときはこの関数に足す
- 👤 **候補者の履歴書は `job_share_resume(token, pass, 候補者id)`**＝ その範囲の求人に提案待ち以降で紐付いた候補者だけ（ほかは `CAND_NG`）。社内メモ・担当者の感想・連絡先・パスポート・在留カード・人材資料・一次面接の列は返さない。画面は `jshOpenResume()`＝ `buildResumeHTML()` の1ページ目だけ、印刷・Excel は社内の `printResume` / `exportResumeExcel` を **`_resumeExt`（開いているあいだだけ）**で通す
- 画面の上の数字のカードを押すとその求人だけ（`JOB_SHARE_STEPS` ＋ `jshSetStep()`）／見出しを押すと並べ替え（`JOB_SHARE_SORTS` ＋ `jshSort()`）／［国籍別］［登録支援機関別］のチェックで見出しの行をはさむ（`JOB_SHARE_GROUPS` ＋ `_jshGroups()`）
- 🔑 **開くときにパスワードが要る**＝ `job_share_links.pass`（発行のとき8文字を自動で作る＝ `_job_share_gen_pass()`／管理者が［変える］＝ `job_share_admin_set_pass`。空なら作り直す）。
  確かめるのは DB の `_job_share_check()` の1箇所（5回続けてまちがえると15分止める＝ `fail_count` / `fail_at`）。`job_share_list(p_token, p_pass)` はまちがいを例外ではなく `{error}` で返す（例外にすると失敗の回数が残らないため）。
  画面は `_jshPassForm()` → `jshPassSubmit()`（この端末に `JOB_SHARE_PASS_LS`＋token で覚える・まちがっていたら消す）
- ⚠️ **URL の関数は `jobShareLinkUrl()`**＝ `jobShareUrl` は求人案件の共有リンク（`#job=`）の関数。同じ名前にしたら上書きされて `#job=row-…` の開けないリンクになった（2026/12/17）
- リンクは `job_share_links`（RLS 有効・ポリシーなし＝ 公開キーから直接は読めない）。発行・一覧・停止は `job_share_admin_create` / `_list` / `_close`（管理者でなければ `ADMIN_NG`）。止めたリンクは `TOKEN_NG`
- 画面は `openJobShareByToken()` → `_jshRender()` / `_jshRenderRows()`（状態は `_jsh` の1つ）、詳細は `jshOpenDetail()`（出す項目は `JOB_SHARE_DETAIL`）。募集状況は社内と同じ `_csCellHtml()`、候補者の進みは `JOB_SHARE_CAND_STEPS` の人数だけ

### 📣 求人登録リンク（1本を何社にでも送る求人の登録フォーム）

- 候補者の📣 募集リンクと同じ考え方＝ **案件を先に作らず、企業が送信した瞬間に求人案件（`job_progress`）が1件でき、
  その会社専用の続きリンクも自動で出る**。入口は求人管理の右上［求人票・求人登録リンク ▾］→［求人登録リンク］（`openJobApplyLinks()`）
- 実体は今までと同じ **`job_sheet_links`**。**見分けるのは `kind` の1つだけ**
  （`'job'`＝案件ごとの記入リンク（今までどおり）／`JOB_APPLY_KIND`＝`'apply'`）。
  求人登録リンクは **`job_src_row` が null**（そのために NOT NULL を外した）。`label`＝社内の名前／`sheet_kind`＝出す項目
  - ⚠️ 案件ごとのリンクを読むところ（`loadJobSheetLinks` / 求人アラート）は `job_src_row` で引くので、求人登録リンクは混ざらない
- **画面は外部記入フォームの `_jobFormHtml()` をそのまま使う**（項目を二重に持たない）。
  求人登録リンクのときだけ変わるところは **`_jobApply`（`ap`）の1つ**で見る
  - **必須は事業所名（法人名）だけ**（`jfaCompany`）。ほかは任意。
    一般・高度人材の様式の「事業所名（法人名）」（**`JOB_APPLY_NAME_KEY`**＝`g8` / `h7`）は様式の中では出さず、送信時にこの欄の値を入れる
  - ⚠️ **1本を何社も使うので、一時保存（draft）は読まない・書かない**（前の会社の内容が出てしまう）。
    冒頭の案内（`_jobFormIntroHtml()`）も「一時保存」の話があるので出さず、`_jobApplyLeadHtml()` が代わりに出る
- 送信は **`submitJobApply()` の1箇所**＝ ① 進捗「詳細確認中」・source **`JOB_APPLY_SOURCE`（`jobapply`）** で案件を作る
  （⚠️ `src_row` は送らない）② その会社専用の続きリンク（`kind='job'`・回答ずみ）を作る
  （`created_by`＝`JOB_APPLY_AUTO_BY`、`label`＝求人登録リンクの `token`）③ 完了画面に続きリンクを出す（`_jobApplyDone()`）
  - 区分は仮に入れる＝ 記入者が【登録支援機関】なら紹介案件、それ以外はKMT案件（精査のときに直す）
  - 🌏 特定技能の数字・日付の列（**`JOB_APPLY_TYPED_COLS`**）は `_jobApplyCoerce()` を通す。
    **読めない値は列に入れず `hearing_note` に残す**（1つでも入らない値があると登録がまるごと落ちるため）
  - 続きリンクは **`seen_at` を入れて作る**＝ 最初の登録は「📣 求人登録リンクから届いた未精査の案件」（`applyRaw`）で知らせ、
    「📬 回答が届いています」には重ねない（あとで追記されたらそちらに出る）
- 登録が何件来たかは**数え直して出す**（続きリンクの `label` を数える。候補者の募集リンクと同じ）
- 📋 **回答状況**＝ 求人管理の右上［求人票・求人登録リンク ▾］→［回答状況］（`openJobApplyLinks('resp')`）／求人登録リンクの画面のタブ／各リンクの「登録 ◯件」・［📋 回答状況］。
  **元データは `job_progress`（`source`＝`JOB_APPLY_SOURCE`）と続きリンク（`_jobApplyKids`）の2つだけ**＝ 同じ案件なので**求人リストにもそのまま出る**（別に持たない）
  - 画面の状態は **`_jalUI` の1箇所**（view／link／raw／q）。検索・しぼり込みは **`_jalRenderRespList()` が一覧の中身だけ**描き直す
  - **未精査かどうかは `_jalIsRaw()` の1箇所**（進捗が「詳細確認中」のまま＝アラートの `applyRaw` と同じ見方）。
    あとから専用リンクで追記されたかは `_jalAddInfo()`（最初の送信の1分以上あと／`seen_at` より新しければ 📬）
  - ［📄 回答内容］＝ `openJobApplyAnswer(src_row)`。続きリンクの `answers` を求人票の定義（特定技能＝`JOB_SHEET_GROUPS`／
    一般・高度人材＝`jobSheetGroups(kind, true)`）の項目名つきで出す。［💼 案件を開く］＝ `jalOpenJob()`（モーダルを閉じてから `openJobProgressDetail`）
- 🔗 **既存案件への統合**（同じ会社の求人がすでにあるとき）＝ 送信のときは今までどおり新しい案件で登録し、**自動では合併しない**（同じ会社でも職種・就業場所のちがう求人が並ぶため）
  - 同じ会社の案件を探すのは **`_jalDupsOf(r)` の1箇所だけ**（`_jaCoNorm()`＝ `_drCoNorm` ＋ 末尾の様・御中を落とす。ひも付いた所属機関の名前も見る）。出す場所は 回答状況／回答の案件の画面（`_jaDupBannerHtml`）／求人アラートの applyRaw
  - 統合は **`openJobApplyMerge(srcRow)` → `jaPickTarget()` → `runJobApplyMerge()` の1組だけ**。既定は 既存が空なら回答を入れる／両方にあれば既存を残す（上書きは選んだ項目だけ）。求人票の種類がちがう案件にはまとめない
  - 統合すると ① 統合先の `sheet_meta[k].ext` に `src:'apply'`（欄の下が「📣 求人登録リンクの回答（統合）」）② 統合先の **`job_progress.apply_merges`**（jsonb・1件＝ だれの回答を・いつ・項目ごとの act）＝ 案件の画面の枠 `_jaMergedBoxHtml()`／詳細 `openJobApplyMergeDetail()`
    ③ 回答の案件は論理削除＋ **`merged_into` / `merged_at` / `merged_by`**（回答状況には「🔗 統合済み」で残す＝ `loadJobApplyLinks` が別に読む）④ 専用リンクの `job_src_row` を統合先に付け替え、**`job_sheet_links.merged_from`**＝元の番号、下書きは統合先のいまの値（`_jalKidOf` は merged_from を先に見る）
  - やり方の説明は **`JOB_APPLY_MERGE_GUIDE` の1箇所**＝ ［求人票・求人登録リンク ▾］の4番目（`openJobApplyMergeGuide()`。いま統合を待っている回答の一覧＝ `_jalMergeWaiting()` も出す）
- 🏢 **外部の記入フォーム（求人登録リンク・案件ごとの記入リンクの両方）に出さない項目は `_jobFormHideField(f)` の1箇所だけ**＝
  一般・高度人材は `agent:true`（Ⅰ．受付情報＝紹介事業者が記入）、特定技能は `JOB_FORM_INTERNAL_COLS`（受付年月日・有効期間）。
  番号は**フォームに出している項目だけで1から振り直す**（社内の画面・書類の番号とは別）
- 📅 **求人受付日＝企業から回答が届いた日**。`job_progress.reception_date` に入れる
  （求人登録リンクは必ず／案件ごとのリンクは空のときだけ）。一般・高度人材の「求人受付日」（`g1` / `h1`）は
  `JOB_SHEET_EXT_FILL` が `_jsRecvText(reception_date)` から作る（「2026年9月4日」の形）
- 👁 **閲覧用（下見）は `_jobApplyPreview` の1箇所**（`openJobApplyPreview(kind)` / `closeJobApplyPreview()`）＝
  リンクを発行しなくても同じフォームを確かめられる。**DBには何も書かない**
  （送信・写真の追加・登録支援機関の新規登録を止める）
- 発行・無効にはだれでも、削除は管理者だけ（無効にしたものだけ）

### 労働局指定項目・求人管理簿

- 定義は **`JP_LABOR_INFO_FIELDS`（情報タブぶん）＋ `JOB_SHEET_GROUPS` の `req:true`（求人票タブぶん）**。
  この2つを合わせたものが `JP_LABOR_FIELDS`。項目を足すときはどちらか片方だけを直す
- ⚠️ **求人票の種類（特定技能／一般／高度人材）で見る項目が変わる。分けるのは `_jpLaborFieldsOf(r)` の1箇所**
  （一般・高度人材は `JOB_SHEET_GEN_GROUPS` / `JOB_SHEET_HSP_GROUPS` の `req:true` を見る）。
  `missingJpLaborFields()` も `JP_MARK_FIELDS()` もここを通す
- 欄の下の赤い注記は `_laborNote()`。**＊マークと注記はセットで付ける**
- 未記入の欄が薄赤（`.field-empty`）になるのは `JP_MARK_FIELDS()` に入っているものだけ。
  情報タブ・求人票タブの両方の労働局指定項目を見るので、**`req:true` を付ければ薄赤も付いてくる**
  （求人票タブは `switchJpTab('sheet')` の中で `initJpEmptyMarks()` を呼んで反映している）
- **未記入でも保存できる**。`saveJobProgress` / `saveJobSheet` が confirm で知らせるだけ
- アラートは `missingJpLaborFields(r)` の1箇所。候補者リストが空の案件は
  「求職者（候補者リスト）」も未入力として数える（`allCjpLinks` を見るので、
  `loadJobProgress` で必ず取っておくこと）

#### 国籍のまとまりの並び順

- 求人管理リストのグループ（`_jpBuildGroups`）と絞り込みチップ（`_jpRenderFilterPanel`）は
  **どちらも `_jpNatRank()` の1箇所**で並び順を決める。`JP_NAT_NONE`（（国籍指定なし））は
  国を問わず出せる案件なので必ず先頭、以降は `JP_NAT_ORDER` の順、それ以外は末尾に五十音順
- 「国籍の指定なし」の文字列は `JP_NAT_NONE` を使う（ベタ書きしない）

#### 労働局 求人管理簿（`_jpView === 'ledger'`）

- 求人管理の右上「表示」で `KMT管理リスト` ⇄ `労働局 求人管理簿` を切り替える（`setJobView`）
- 様式そのままの並び（①〜⑪＋備考）。**列順は様式なので勝手に変えない**
- ⑪ 職業紹介の取扱状況は `candidate_job_progress` から作る（`_ledgerCandRows`）。
  候補者が複数いれば行が分かれ、左側は rowspan でまとめる
- **③ 連絡担当者は `client_contact_name`（企業側の担当者）。**
  所属機関の `main_staff`（社内のメイン担当）ではないので、そこから取らないこと
- 各行の「✏️ 編集」で `openJobProgressDetail(src_row)` を開き、その場で直せる
- **セルをクリックするとその項目の編集画面が直接開く。** 対応表は **`JP_LEDGER_EDIT` の1箇所だけ**
  （管理簿の列 → 入力欄id）。クリックの入口は `ledgerEditField(src_row, col)`
  - 当たり判定には `class="jp-led-hit" data-led="<col>"` を付ける。ホバー色はこのクラスのCSS1箇所
  - **文字を選んでいる間は開かない**（`window.getSelection()` を見ている）。
    管理簿はコピーして使うことがあるので、選択を潰さないこと
  - ①②③ と ⑦ は1セルに複数項目が入っているので、**セルではなく中の `<div>` ごと**に当たり判定を付ける
  - ⑪ の欄は `cands` を渡して候補者リストのタブを開くだけ（個別の入力欄には飛ばさない）
  - ✏️ 編集ボタンは `event.stopPropagation()` を入れてある（セルのクリックと二重に発火しないように）
- **見出しを押すと並べ替えができる（もう一度押すと逆順）。** 使うのは**KMT管理リストと同じ `jpSort(key)` / `_jpSort` の1組**
  （`JP_SORT_VALUE` に値の取り方をまとめてある）。管理簿だけの列（`client_contact_name` / `contact_phone` /
  `reception_date` / `valid_until` / `location` / `employment_period_type` / `salary_amount` / `comment`）は
  `JP_SORT_VALUE` に足してある。⑪の候補者ぶんは `cand_date` / `cand_name` / `cand_result` / `cand_hired`
  （`_ledgerCandRows(r.src_row)` の**1件目**の内容。候補者が複数いても行の先頭は1件目なので見た目とそろう）
- 日付は令和表記（`_ledgerYmd`）、賃金は `_ledgerWage`。未記入は赤字の「未記入」
- 印刷（A4横）と Excel出力あり（`printJobLedger` / `exportJobLedgerExcel`）。
  **いま絞り込んでいる行だけ**を出す
- アラートの算出元は **`missingJpLaborFields(r)` の1箇所だけ**。
  求人・候補者アラートの「労働局指定項目（求人受理票）が未入力の求人案件」に出る
- 求人票の表示は `openJobSheetPreview(srcRow)`（求人票タブのフッター「📄 求人票を表示」）。
  **保存前の入力も反映する**ため、保存済みの行に画面の `jsf_*` と FAQ を重ねてから組み立てる
- 印刷・PDF・Excel は求人票作成の画面と同じ関数を使い回す。対象は `_flyerPreviewEl()` が決める。
  **モーダルが表示中かどうかで切り替える**こと（閉じてもDOMに残るので、
  id の有無だけで判定すると求人票作成の画面で古い内容が印刷されてしまう）
- 求人オーダー票（`buildJobOrderSheet`）の **(9) 求人受理票** が同じ項目を印刷する。
  (8) の下に入るので、以降は (10)確認事項／(11)よくある質問／(12)写真。
  **番号を足すときは (9) の位置と以降の採番をまとめて直すこと**
- 見出しは「求人票」。左上は **`_flyerLogoHead(kind, 分野)` の1箇所**＝ KMTロゴ ＋ 名前 ＋ 職業紹介番号
  - **名前は求人票の種類で変える。対応表は `FLYER_HEAD` の1箇所だけ**
    （🌏 特定技能＝`登録支援機関KMT` ／ 📋 一般・🎓 高度人材＝`株式会社KMT`）
  - **番号は `KMT_AGENCY_LICENSE_NO` の1箇所だけ**（3種類とも共通）。
    一般・高度人材の「有料職業紹介事業 許可番号」の欄にも `JOB_SHEET_EXT_FILL` から自動で入る
  - 🏢 **この分野だけ「一般社団法人KMT」＋無料職業紹介番号にする。
    対象と番号は `JOB_SHADAN_FIELDS`（建設・自動車運送）／`KMT_SHADAN_LICENSE_NO`(13-ム-300152) の1箇所だけ**、
    **判定は `_isShadanField(分野)` の1箇所だけ**（左上の名乗り・番号・ロゴ・背景の透かしが同時に追従する）。
    分野は**前方一致**で見る（「建設」「建設分野」「自動車運送業」のどれでも拾う）
    - **案件から分野を取り出すのは `_jobFieldOf(j)` の1箇所**（求人案件・求人登録とも `industry`）。
      ⚠️ `_flyerLogoHead()` / `_flyerWatermark()` を**新しく呼ぶときは必ず分野を渡すこと**
      （渡さないと株式会社KMT扱いのまま出る）
- **ロゴを出すかどうかは `_flyerShowLogo()` の1箇所だけ**（求人票作成の左側のチェック `ff_show_logo`）。
  左上のロゴ・社名と、背景の透かし（`_flyerWatermark`）の**両方**がこれで消える。
  チェック欄が無い画面（求人案件モーダルの求人票プレビューなど）では今までどおり出す。
  チェックの onchange は `renderFlyerByMode()`（`previewFlyer()` だと候補者向けに戻ってしまう）

### 候補者の労働局指定項目（求職票）

- 定義は **`CAND_LABOR_FIELDS` の1箇所だけ**（氏名・生年月日・本国住所・希望職種・受付年月日・有効期間）。
  `or:'cf_jp_address'` は「日本住所が入っていればOK」の意味
- **見出しでまとめない。** ＊マーク（`_starMark()`）と欄の下の赤い注記（`_laborNote()`）を
  **項目ごとにセットで**付ける
- 未記入は薄赤（`updateCandEmptyMarks` / `initCandEmptyMarks`）。
  **未記入でも保存できる**＝ `saveCandidate` は confirm で知らせるだけ（止めない）
- ステータスは空（`－（未設定）`）にもできる。新規登録のときだけ `新規登録` を初期選択する
- **現在地（`domestic_overseas`）で日本住所の必須が変わる。** 選択肢は `CAND_LOCATIONS` の1箇所
  （日本国内／海外。古い `国内` `国外` は `_candLocationNorm()` が読み替える）
  - 日本国内 → 本国住所＋日本住所（在留者）の両方が必須
  - 海外 → 本国住所だけ必須。「いまいる国」（`overseas_country`）の欄が出る
  - 連動は `onCandLocationChange()` の1箇所（国の欄の出し入れ・日本住所の＊と注記・薄赤）。
    必須の判定は `CAND_LABOR_FIELDS` の `when` に書く

### 候補者のステータス

- **選択肢・並び・色・説明は `CANDIDATE_STATUSES` の1箇所だけ。**
  新規登録 →（見送り）一次面接 → 提案待ち → 企業面接待ち → 結果待ち → 内定 ／
  （見送り）企業面接不合格 ・（見送り）企業からのキャンセル ・（見送り）募集終了 ・（辞退）本人が応募キャンセル
  - 🚫 **（見送り）募集終了**（2026/12/24）＝ 求人の募集が終わって見送りになった人。統計の到達は提案待ちと同じ重み、新規登録→提案待ちの日数には数えない（企業からのキャンセルと同じ）
- **求人案件の【👥 候補者リスト】に出さないものは `hideJob:true` の1箇所で決める**
  （新規登録 と（見送り）一次面接＝まだ企業へ出していない段階）。
  `JP_CAND_HIDDEN_STATUSES` はここから作るので、足すときは `hideJob` を付けるだけ
- 一覧のバッジ（`candStatusBadge`）・絞り込み・モーダルの選択欄・タイトルは全部ここから作る
- **以前のステータス（選考中・入国待ち・配属済 など）が入っている候補者は、
  その値も選択肢に足して残す**（`candidateStatusOptionsHtml`）。保存で勝手に書き換えない
- ステータス欄は候補者情報タブの**いちばん上**（氏名の上）。変えると
  `_cndSyncTitle()` がモーダルのタイトルと説明文も更新する
- **モーダルの見出しは氏名**（`📋 <氏名> — <バッジ>`）。名前を決めるのは `_cndTitleName()` の1箇所で、
  **`cf_name` が空なら空のまま**（`rf_name` に戻さない。消したのに前の名前が残って見えるため）。
  氏名が空・新規・`CAND_LINK_PLACEHOLDER` のときだけ「候補者詳細／候補者登録」に戻す。
  打っている先から追いかけるのは `_bindCandSyncFields()` の中（`cf_name` / `rf_name`）
- 人材担当（`cf_staff`）は**チームが `GLT` のユーザーから選ぶ**（`gltStaffOptionsHtml`）。
  名簿が未読込なら `_cndFillStaffSelect()` が取り直して作り直す。
  いまの値が一覧に無いときは、その値も選択肢に残す

#### 🪪 候補者の在留期限と【有効期間（終了日）】は別もの

- **在留資格・在留期限（在留カード）＝ `current_visa_status` / `current_visa_expiry`**。候補者情報タブ（`cf_`）と履歴書作成タブ（`rf_`）の両方に欄があり、`CAND_SYNC_FIELDS` に入れてあるので打った先から写る
- **【有効期間（終了日）】（`valid_until`）は求職の有効期間＝ 受付年月日から `CAND_APPLY_VALID_MONTHS` か月（`candValidUntil()`）**。在留期限を入れる欄ではない
  - 受付年月日を入れると空なら自動（`onCandReceptionChange()`）／保存でも空なら計算して入れる（`saveCandidate`）／本人が履歴書作成リンクから送信したときも、受付年月日（送信日）と有効期間が空なら入れる（`submitCandForm`）
  - > ⚠️ **過去の事故**（2026/12/18）: 候補者情報タブに在留期限の欄が無かったので、在留カードの期限を【有効期間（終了日）】に入れていた（2026/12/18 時点で32件が在留期限と同じ日）

#### 📝 履歴書の「選べる項目」（RESUME_OPTS）

- ご本人（特にミャンマーの方）に記入をお願いすると**自由記入では何を書けばよいか分からない**ので、
  よく使う項目を選択式にしてある
- **選択肢は `RESUME_OPTS` の1箇所だけ**（履歴書作成の画面・候補者モーダルの【📝 履歴書作成】タブ・
  候補者情報タブ・本人が書く外部リンクが同時に追従する）

  | キー | 選択肢 |
  |---|---|
  | `jp_language_level` 日本語レベル | N5／N4／N3 |
  | `jp_exam_1` 日本語試験 | なし／JFT A2／JLPT N1〜N4 |
  | `skill_exam_1` 技能試験 | なし／専門級／評価調書／特定技能評価試験 |
  | `overtime_preference` 残業（現職） | あり／なし ＋ あり のときだけ月◯時間（⚠️ **夜勤は別の欄**なので、ここに夜勤を混ぜない） |
  | `night_shift_count` 夜勤の回数（月） | 0回／1〜4回／4回以上 |
  | `temp_return_wish` 一時帰国希望 | 希望する／希望しない（⚠️ **希望するのときだけ タイミングと期間を聞く**＝下の節） |
  | `family_consent` 就労についての家族の同意 | 同意している／**相談中**／同意していない（⚠️ **相談中のときだけ【いつまでに結論が出ますか】を必須で聞く**＝下の節） |
  | `health_status` 健康状態 | `HEALTH_STATUSES` の5つ・チェック式（下の節） |

- **保存先は今までどおりの1列**（列は増やさない）。足したのは
  `night_shift_count` / `health_note` / `skill_exam_item` /
  `cur_net_salary_base` / `cur_net_salary_overtime` / `lifestyle` /
  `temp_return_timing` / `temp_return_period` / `family_consent_due` / `chronic_disease` の10列だけ

#### 🏠 履歴書の住所は「本国住所」と「日本住所」の2つ

- 入力欄は `rf_home_country_address` / `rf_jp_address`（候補者情報タブ・📣 募集フォームと同じ2つ。
  `CAND_SYNC_FIELDS` に `home_country_address` と `jp_address` の両方を入れてある）
- **書類の行を作るのは `_resumeAddrRowsHtml(c)` の1箇所だけ**＝ 記入があるほうだけ出す（両方あれば2行）。
  どちらも空なら手書き用に空の「本国住所」を1行だけ残す
- > ⚠️ **過去の事故**: 以前は「現住所」の1欄で、`home_country_address || jp_address` を出していた。
  > 日本住所しか無い候補者で履歴書を保存すると、**日本住所が本国住所の列に書き込まれていた**。
  > 1欄にまとめ直さないこと

#### ⏳ 履歴書の【在留可能期間】（特定技能の残り）

- 保存先は **`candidates.ssw_remaining`**（text・「2.5年」のように文字のまま）。入力欄は `rf_ssw_remaining`
- **項目名・記入例・説明は `SSW_REMAIN_LABEL` / `SSW_REMAIN_PH` / `SSW_REMAIN_NOTES` の一かたまりだけ**。
  欄は `sswRemainFieldHtml()`、説明は `sswRemainNoteHtml()`（1行ずつ `data-i18n`）。
  ⚠️ **説明の文を変えたら `EXT_FORM_I18N` のキーも直すこと**（キーは画面の日本語そのまま）
- 置き場所は**修了予定日の隣**。修了予定日（技能実習２号・３号だけ）と違い、**在留資格を問わず全員に出す**
- 書類の行は **`_resumeStayRowHtml(c)` の1箇所**＝ 技能実習２号・３号は「修了予定日｜在留可能期間」の1行、
  それ以外は在留可能期間だけの1行
- 📝 **履歴書のいちばん上の表は1行に2項目**（生年月日｜年齢／国籍｜出身地／性別｜宗教／配偶者｜子供／身長・体重｜靴）＝
  年齢・出身地などを値のセルの中に「年齢：30歳」と書き込まない（別の項目なので見出しのセルで区切る。実際に言われた）。
  列の幅は `buildResumeHTML` の `<colgroup>` の1箇所。靴を出さない人は身長/体重を `colspan=3` にする
- 📋 **【在留資格・連絡情報】の並びは 在留資格・在留期限 → 修了予定日・在留可能期間 → 在留カード → 住所 → 電話・メール**
  ＝ 在留のことをひとまとまりに置く（在留カードを住所・電話の下に離さない。実際に言われた）。入力欄も同じ並び
- 計算はしない（本人・担当者が書く）。計算のしかたは説明文のとおり＝ 5年 －（これまで特定技能で働いた期間の合計）、
  技能実習だけで特定技能になったことがない人は「5年」

#### 💴 履歴書の給料は「現職」と「希望」の2組

| 画面の名前 | 列 |
|---|---|
| 現職の給与 手取り(残業あり) | `cur_net_salary_overtime` |
| 現職の給与 手取り(残業無し) | `cur_net_salary_base` |
| 希望の給与 手取り(残業あり) | `net_salary_overtime` |
| 希望の給与 手取り(残業無し) | `net_salary_base` |

- **希望のほうは今までどおりの2列**（`net_salary_*`）。現職のぶんだけ `cur_net_salary_*` を足した
- 🚫 **旧「希望月給」（`desired_salary`）は履歴書から外した。列も値も消していない**＝
  候補者情報タブの【希望月給】でこれまでどおり見られる・直せる
  - ⚠️ そのため **`CAND_SYNC_FIELDS` から `desired_salary` を外してある**
    （履歴書に欄が無いので写す相手がいない。残すと「＊履歴書作成から自動反映」の注記だけが出る）
  - ⚠️ **履歴書の保存（`getResumeFormData`）から `desired_salary` を送らないこと**＝
    送ると候補者情報に入っている金額を空で上書きする
- 🗓 **面接可能日時は入社可能日のとなり**（1行いっぱいの欄から移した）＝
  給料が2行に増えたぶん、**履歴書がA4縦1枚に収まる**ようにするため
- 📋 **【就労状況・希望条件】の並びは 分野・職種 → 残業・夜勤 → 現職の手取り → 希望の手取り →
  一時帰国希望・家族の同意 → 入社希望日・面接可能日時**（履歴書の表 `buildResumeHTML` と入力欄 `resumeFormFieldsHtml` を同じ並びにする。
  行の数は前と同じ＝A4縦1枚のまま）
- 🕘 **残業・夜勤は「いまの仕事（現職）の状況」を書く欄**（希望ではない）。項目名は「残業（現職）」「夜勤（現職）」、
  入力欄の上に黄色い案内（`data-i18n`＝本人が書くフォームでは訳も出る）。候補者情報タブの `cf_overtime_preference` も「残業（現職）」
- ⏱ **残業も夜勤と同じ作り＝「あり／なし」＋ あり のときだけ月◯時間**。保存先は `overtime_preference` の1列のままで
  `なし` ／ `あり` ／ `あり（月40時間）` の形。**読み書きは `_overtimeParse()` / `_overtimeValue()` / `_overtimeSet()` の3つだけ**、
  欄の出し入れは `onOvertimeChange()` の1箇所（時間の欄は `rf_overtime_hours`）
  - 🔢 **「月◯時間」「月◯回」の単位を付ける・外すのは `_monthNumText()` / `_monthNumStrip()` の2つだけ**（残業・夜勤で共用）＝
    数字だけ（全角も可）なら単位を付け、「1〜4回」のような昔の書き方はそのまま残す
  - ⚠️ 履歴書の選択欄（`rf_overtime_preference`）は あり／なし だけなので、候補者情報タブ（`cf_`）との写しは
    **`_cndCopyField()` の中で `_overtimeValue()` から組み立て直す**（そのまま写すと時間が落ちる）
  - ⚠️ `fillResumeForm` で生の値を `g('rf_overtime_preference', …)` で入れ直さないこと（`_overtimeSet()` を通す）
- 🌙 **夜勤は「あり／なし」＋ あり のときだけ回数**。**保存先は `night_shift_count` の1列のまま**で、
  `なし` ／ `あり` ／ `あり（月3回）` の形で入れる。
  **読み書きは `_nightShiftParse()` / `_nightShiftValue()` の2つだけ**、欄の出し入れは
  `onNightShiftChange()` の1箇所
  - ⚠️ **古い値（`0回` `1〜4回` `4回以上`）も必ず あり／なし のどちらかに寄せること。**
    `has` を空のままにすると画面に出ないまま**保存で消える**（実際に消えかけた）
  - ⚠️ **`fillResumeForm` で生の値を入れ直さないこと**＝ ほどいたあとに
    `g('rf_night_shift_count', c.night_shift_count)` が走ると上書きされる（実際に上書きされた）
- 🗣️ **【日本語会話】は1つ選ぶだけ**（`JP_TALK_LEVELS` ＋ `jpTalkOptionsHtml()` の1箇所）。
  保存先は今までどおり `jp_language_detail` の1列。
  以前の「聞き取り／会話」の2欄（`JP_SKILL_PARTS` / `_jpDetailParse` / `_jpDetailValue`）は
  **昔の値を読むためだけに残してある**（移行はしない）
- 🗓 **入力欄は「退職予定日」（旧・修了予定日）＝ だれにでも出して、だれでも保存する**（列は今までどおり `completion_date_expected`）。
  以下の技能実習のときだけのきまりは、**過去①〜③のフォーマットの書類**に修了予定日として出すときだけ（入力欄は出し入れしない）
- 🎓 **【修了予定日】は在留資格が技能実習２号・３号のときだけ出す。判定は `_jissyuVisa()` の1箇所**
  （`RESUME_JISSYU_VISAS` を**前方一致**で見る）。欄の出し入れは `onResumeVisaChange()`、
  書類（`buildResumeHTML`）も同じ `_jissyuVisa()` を通すので画面と必ずそろう。
  ⚠️ **ほかの在留資格に変えたら保存で空にする**（学歴の中退メモと同じ考え方）
  - ⚠️ **日付の列を空にするときは必ず `null`。`''` を送ってはいけない**＝
    「invalid input syntax for type date: ""」で**保存がまるごと落ちる**
    （技能実習以外の候補者で履歴書がまったく保存できなくなった。実際に起きた）。
    `getResumeFormData()` の `g()` は空の欄を `null` で返すので、
    **`? … : ''` のように `g()` を通さず空文字を書いたところだけが危ない**
    （`education_note` / `health_note` / `lifestyle` / `night_shift_count` は text なので `''` でよい）
  - 📋 **置き場所は入力欄も書類も「在留資格のすぐ下」**（【📋 在留資格・連絡情報】の中）。
    在留のことなので【📚 日本語・技能試験】には置かない
- 🈚 **【日本語試験】（`jp_exam_1`）は履歴書から外した**＝【日本語資格】（`jp_language_level`）と
  同じ内容だったため（実際に言われた）。**列も値も消していない**ので、これまで入れた値はDBに残る
  - ⚠️ **`getResumeFormData()` から `jp_exam_1` を送らないこと**（送ると空で上書きする）
  - `RESUME_OPTS.jp_exam_1` は**昔の値を読むためだけに残してある**
- ⚠️ **一覧に無い値（これまでの自由記入）は消さない**。選択欄を作るのは
  **`resumeOptsHtml(key, cur)` の1箇所**で、いまの値が一覧に無ければ先頭に残す
  - ⚠️ **`fillResumeForm` の `g()` も同じことをする。**
    `<select>` に一覧に無い値をそのまま `el.value =` で入れると**空になって値が消える**
    （「N4相当」のような昔の書き方が消えてしまう）。**足すのは `g()` の1箇所だけ**
- 🗣️ **聞き取り・会話は JLPT の N1〜N5 を別々に選ぶ**（`JP_SKILL_LEVELS` / `JP_SKILL_PARTS` の1箇所）。
  **保存先は今までどおり `jp_language_detail` の1列**で「聞き取り:N4 会話:N5」の形。
  読み書きは **`_jpDetailParse()` / `_jpDetailValue()` の2つだけ**を通す
  - ⚠️ 以前は ◎○△✕ にしていたが、**応募フォームでご本人が答えるには分かりにくい**ので
    JLPT のレベルに変えた（実際に言われた）。**移行はしない**＝
    ◎○△✕ で入っている行は選択欄の先頭に残るので、選び直すまでそのまま出る
  - ⚠️ `_jpDetailParse()` は**区切りの手前まで**取るので、2文字以上の値（`N4`）も1文字（`○`）も同じように読める
- ⚠️ **項目名も選択肢も `EXT_FORM_I18N` に足すこと**（本人が読む外部フォームに出るため）

#### 🧪 履歴書の【技能試験】と 🚗【運転免許】

- **技能試験の欄は `skillExamFieldHtml(prefix, cur)` の1箇所だけ**（`rf_` / `cf_`。選択肢は `RESUME_OPTS.skill_exam_1`＝ なし／専門級／随時３級／評価調書／特定技能評価試験 ＋ `SKILL_EXAM_OTHER`）。
  「その他（記入）」は**書いた文字をそのまま `skill_exam_1` に入れる**（宗教と同じ持ち方）。読み書きは `_skillExamValue()` / `_skillExamSet()` の2つだけ
  - ⚠️ `cf_skill_exam_1_other` は列が無いので、旧・応募者登録リンク（`_cndFormValues`）では総なめから外してある
- 🚫 **評価調書（`hyoka_chosho`）の個別の欄は外した**（技能試験の選択肢にあるため）。**列と値は残す**＝ 履歴書作成は隠しの `rf_hyoka_chosho` で持ち回り、
  候補者情報タブ（`saveCandidate`）は送らない。ver5 では「有」のとき技能試験の横に「（評価調書：有）」と出す。過去④〜①は今までどおり
- 🚗 **運転免許は `candidates.licenses.drive`**（`{car, car_type, bike, bike_cc}`。列を増やさない）。選択肢は `DRIVE_HAS` / `DRIVE_CAR_TYPES` / `DRIVE_BIKE_CC`、
  欄は `driveLicenseFieldHtml()`、出し入れは `onDriveChange()`、読み書きは `_driveSet()` / `_driveValue()`、履歴書の1行は `_driveText()`
  - **読むのは `_licSplit(lic)` の1箇所だけ**＝ 保有資格の項目「普通車運転免許」（`DRIVE_LEGACY_ITEMS`）を抜き出し、チェックがあれば自動車＝あり に読み替える
    （移行はしない＝開いて保存したときにそろう）。ver5 の保有資格の行もこれを通す（過去④は今までどおり `_licItems()`）
  - 🟥 空欄のまとめ（`RESUME_PRINT_ITEMS`）は自動車・バイクの両方が答えてあるまで「運転免許」を出す

#### 🛂 職歴の【在留資格】（選択式）

- 職歴1行＝ 勤務期間 → **在留資格** → 所属機関 → 勤務地 → 職種（履歴書の表もこの並び）。
  保存先は `candidates.work_history` の各行の **`visa`**（列は増やさない）
- **選択肢は `WORK_HIST_VISAS` の1箇所だけ**、選択欄を作るのは `workHistVisaOptionsHtml(cur)` の1箇所
  現在の在留資格の `RESUME_VISA_STATUSES` とは別もの（職歴には技能実習１号があり、「なし」は無い）
  - **（ー）＝ `WORK_HIST_VISA_NONE`**（日本で働いていない職歴。いちばん上）
  - **その他（記入）＝ `WORK_HIST_VISA_OTHER`**。選ぶと記入欄（`rf_wh_visa_other_<行>`）が出て、
    **書いた文字をそのまま `visa` に入れる**（宗教と同じ持ち方。空のあいだは「その他」）。
    読み分けは **`_workHistVisaParse()` の1箇所だけ**＝ 一覧に無い値（前からの自由な書き方）も記入欄に出る（消さない）
  - 選び直すのは `onWorkHistVisaPick()`（行を描き直す）、記入欄は `onWorkHistVisaOther()`（⚠️ 描き直さない＝打っている途中で切れないように）
- ⚠️ 外部フォームの「何も書かれなかった行は送らない」（`_cndFormValues`）にも `visa` を入れてある
- 項目名・選択肢は `EXT_FORM_I18N` に入れてある（`在留資格（選択）` / `技能実習１号` / `（ー）` / `在留資格を記入`）

#### 🛫 一時帰国（希望するときだけ聞く2つ）

- **【一時帰国希望】が「希望する」のときだけ**、下に2つの欄を出す＝
  **一時帰国のタイミング**（`temp_return_timing`）／**一時帰国期間**（`temp_return_period`）
- **聞くかどうかの判定は `_tempReturnAsk(v)` の1箇所だけ**で、
  欄の出し入れ（`onTempReturnChange()`）・履歴書に出すか（`_tempReturnNote()`）・
  保存で空にするか が同じものを見る
- **選択肢は `TEMP_RETURN_TIMINGS` の1箇所だけ**（入社前／入社後1〜2年目以内／入社後3年目以降）
  ＋ `TEMP_RETURN_TIMING_OTHER`（その他（記入））。
  ⚠️ 「その他」は**宗教と同じで、記入した文字をそのまま列に入れる**（`_other` の列は持たない）。
  読み書きは **`_tempReturnTimingValue()` / `_tempReturnTimingSet()` の2つだけ**を通す
  （⚠️ `fillResumeForm` で生の値を `g()` で入れ直さないこと。選択肢に無い書き方が消える）
- 欄を作るのは **`tempReturnFieldHtml(prefix, timing, period)` の1箇所だけ**
  （履歴書作成の画面・候補者モーダルの【📝 履歴書作成】タブ・本人が書く外部リンク・
  📣 募集フォームが同時に追従する）
- ⚠️ **「希望しない」に戻したら保存で空にする**（学歴の中退メモ・病名と同じ考え方）。
  どちらも text の列なので `''` でよい（日付の列だけは `null`）
- 履歴書では**【一時帰国希望】のセルの中に小さく**出す（「タイミング：◯◯ ／ 期間：◯◯」）＝
  行を増やさない（A4縦1枚に収めるため）
- 📋 **入力欄の並びは 一時帰国希望 → タイミング → 期間 → 就労についての家族の同意 の順**＝
  ⚠️ **追加の欄は「その項目のすぐ下」に出す**（以前は2列の枠のうしろにまとめて出していたので、
  家族の同意をはさんだ下に出ていて、どの項目の続きなのか分からなかった。実際に言われた）
- ⚠️ **項目名・選択肢・記入例は `EXT_FORM_I18N` にも足すこと**（本人が読む外部フォームに出る）

#### 👪 就労についての家族の同意（相談中のときだけ聞く1つ）

- **項目名は `FAMILY_CONSENT_LABEL` の1箇所だけ**（`就労についての家族の同意`。入力欄・履歴書が追従する）。
  選択肢は `RESUME_OPTS.family_consent` ＝ 同意している／**相談中**／同意していない
- **【相談中】のときだけ**下に【いつまでに結論が出ますか】（`family_consent_due`）を出す。
  **聞くかどうかの判定は `_familyConsentAsk(v)` の1箇所だけ**で、
  欄の出し入れ（`onFamilyConsentChange()`）・履歴書に出すか（`_familyConsentNote()`）・
  記入必須のチェック（`_familyConsentOk()`）・保存で空にするか が同じものを見る
- 欄を作るのは **`familyConsentFieldHtml(prefix, due)` の1箇所だけ**
  （履歴書作成の画面・候補者モーダルの【📝 履歴書作成】タブ・本人が書く外部リンク・
  📣 募集フォームが同時に追従する）
- ⚠️ **【いつまでに結論が出ますか】は記入必須。判定は `_familyConsentOk(prefix)` の1箇所だけ**で、
  **履歴書の 💾保存（`saveResume`）／本人が書く履歴書作成リンクの送信（`submitCandForm`）／
  📣 募集フォームの送信（`submitApplyForm`）の3つが同じものを通る**
  （募集フォームは別のページから送られても止まるよう、集めた値（`_applyVals`）でも見る）＝
  **病名（`_healthNoteOk()`）とまったく同じ作り**
- ⚠️ **「相談中」以外に切り替えたら保存で空にする**（病名・中退メモと同じ考え方）。
  text の列なので `''` でよい
- 履歴書では**【就労についての家族の同意】のセルの中に小さく**出す（行を増やさない）
- ⚠️ **項目名・選択肢・記入例は `EXT_FORM_I18N` にも足すこと**（本人が読む外部フォームに出る）

#### 🏥 健康状態（チェック式・5つ）と【病名】【持病名】

- **選択肢は `HEALTH_STATUSES` の1箇所だけ**（`RESUME_OPTS.health_status` はこれを見るだけ）
  ＝ ①良好（持病なし・入院歴なし・通院中ではない）＝`HEALTH_OK` ／②持病あり＝`HEALTH_CHRONIC` ／
  ③通院歴はあるが、完治している ／④入院歴はあるが、完治している ／⑤治療中
- ☑ **チェック式。①【良好】はほかと一緒に選べない**（選ぶとほかは外れて押せなくなる）。②〜⑤はいくつでも選べる
  - 欄を作るのは **`healthFieldHtml(prefix, cur)` の1箇所**（履歴書作成の画面・【📝 履歴書作成】タブ（`rf_`）・
    候補者情報タブ（`cf_`）・本人が書く外部リンク・📣 募集フォームが同時に追従する）。描き直しは `_healthRender(prefix)`、
    チェックを押したときは `onHealthCbChange(prefix, el)`
  - **保存先は今までどおり `candidates.health_status` の1列**。選んだものを **`HEALTH_SEP`（`／`）** でつなぐ
    （⚠️ 選択肢の中に「、」があるので「、」では区切らない）。**読むのは `_healthParse()` の1箇所**
  - 値は隠しの `<prefix>health_status` に入れて `input` を出す＝ 未保存の印・`cf_`⇄`rf_` の写し（`CAND_SYNC_FIELDS`）が今までどおり効く。
    写したあとのチェックの描き直しは `_cndCopyField` の中
  - ⚠️ **一覧に無い値（これまでの自由記入）はチェック済みのまま残す**（消さない）
- 🩺 **②【持病あり】を選んだときだけ【持病名】の記入欄**（`rf_chronic_box`。保存先は `candidates.chronic_disease`）。
  判定は **`_healthNeedsChronic()`**、履歴書に出す文字は `_healthChronicText()`
- 🩺 **③〜⑤のどれかを選んだときだけ【病名】の記入欄を出す**（`rf_health_note_box`。
  保存先は今までどおり `candidates.health_note` の1列）。
  **出す状況は `HEALTH_NOTE_STATUSES` ＋ `_healthNeedsNote()` の1箇所だけ**で、
  欄の出し入れ（`onHealthStatusChange`）・履歴書に出すか（`_healthNoteText()`）・保存が同じものを見る
  - ⚠️ **【病名】【持病名】は記入必須。判定は `_healthNoteOk(prefix)` の1箇所だけ**で、
    **履歴書の 💾保存（`saveResume`）／本人が書く履歴書作成リンクの送信（`submitCandForm`）／
    📣 募集フォームの送信（`submitApplyForm`）の3つが同じものを通る**
    （募集フォームは別のページから送られても止まるよう、集めた値（`_applyVals`）でも見る）
  - ⚠️ **当てはまらなくなったら保存で空にする**（学歴の中退メモと同じ考え方）
  - ⚠️ 昔の値（`あまりよくない` / `入院歴あり`）も `HEALTH_NOTE_OLD` に残してある＝
    すでに書いてある内容が履歴書から消えないようにするため。**移行はしない**
- ⚠️ **項目名・選択肢・説明（`HEALTH_HINT`）は `EXT_FORM_I18N` にも足すこと**

#### 🚬 ライフスタイル（複数選択）

- **選択肢は `LIFESTYLE_OPTS` の1箇所だけ**（タバコを吸う／吸わない・アルコールを飲む／飲まない・
  運動を定期的にする／あまりしていない）。**あてはまるものをいくつでも選べる**
- **保存先は `candidates.lifestyle` の1列**で、選んだものを「、」（`LIFESTYLE_SEP`）でつないで入れる
  （提携先の区分・主な職種と同じ持ち方。列を増やさない）
- **読み書きは `_lifestyleValue(prefix)` / `_lifestyleSet(prefix, v)` の2つだけ**を通す。
  欄を作るのは `lifestyleFieldHtml(prefix, cur)` の1箇所（履歴書作成の画面・候補者モーダルの
  【📝 履歴書作成】タブ・本人が書く外部リンク・📣 募集フォームが同時に追従する）
- ✏️ **【その他（自由記入）】の欄（`<prefix>lifestyle_other`）**＝ 選択肢を選ばなくても書ける。**保存先は同じ1列**で、
  チェックしたもの → 自由記入 の順に「、」でつなぐ。読むときに選択肢と自由記入を分けるのは **`_lifestyleSplit()` の1箇所だけ**
  （`LIFESTYLE_OPTS` に無いものは全部自由記入の欄に戻る）。項目名・記入例は `LIFESTYLE_FREE_LABEL` / `LIFESTYLE_FREE_PH`（`EXT_FORM_I18N` にも入れてある）
  - ⚠️ **これまで入っていた一覧に無い値もこの欄に出る**＝選び直さなくても消えない（以前はチェック済みのまま末尾に残していた）
- ⚠️ **候補者情報タブには出していない**（夜勤と同じで履歴書だけの項目）。
  `CAND_SYNC_FIELDS` にも入れていない

#### 🖨 履歴書の【🏥 健康・その他】の出しかた

- 表は **健康状態（＋病名）／ライフスタイル の1行だけ**
- ❓ **本人からの質問は別の枠**（`resume-memo-box`。志望動機と同じ作り）。
  ⚠️ **中身が空のときは枠ごと出さない**（履歴書が1枚に収まらなくなるため）

#### 🎓 学歴（最終学歴・卒業状況）

- **選択肢は `EDU_LEVELS`（中学校〜大学院）／`EDU_STATUSES`（卒業・中退・在学中）の1箇所だけ**。
  保存先は `candidates.education_level` / `education_status`
- 卒業年月しか無いと「2年生で中退」「まだ在学中」が書けないので、
  **どこまで行ったか（最終学歴）と、卒業したかどうか（卒業状況）を分けて持つ**
- ⚠️ **最終学歴に「卒業」を入れない**（`大学` であって `大学卒業` ではない）。
  卒業したかどうかは隣の卒業状況で選ぶので、入れると「**大学卒業 / 中退**」と食い違って見える（実際に言われた）
  - **末尾の「卒業」を落とすのは `_eduLevelText()` の1箇所だけ**＝ 旧データ（`大学卒業` など）が
    入っていても画面・履歴書では「大学」と出る。**移行はしない**（列の値はそのまま）
  - 選択欄を作るのは **`eduLevelOptionsHtml(cur)` の1箇所**で、
    **一覧に無い値（旧データ）はそのまま先頭に残す**（選び直さなくても消えない）
- 卒業状況で**日付の見出しが変わる**（`onEduStatusChange()` の1箇所。中退＝中退年月／在学中＝入学年月）。
  履歴書の学歴の表も同じ見出しで出す。学歴の1行を作るのは `_eduLine()` の1箇所
- 📝 **中退のときだけ自由記入欄を出す**（`rf_education_note_box`。保存先は `candidates.education_note`）。
  **出す卒業状況は `EDU_NOTE_STATUSES` ＋ `_eduNeedsNote()` の1箇所だけ**で、
  欄の出し入れ（`onEduStatusChange`）・履歴書に出すか（`_eduNoteText()`）・保存が同じものを見る
  - 履歴書では **【最終学歴】のセルの中、`_eduLine()` のすぐ下**に小さい字で出る（未記入なら何も出ない）
  - ⚠️ **中退以外に切り替えたら保存で空にする**（`_eduNeedsNote()` を通す）＝
    卒業に直したのに中退の説明が履歴書に残らないようにするため
  - 本人が書く履歴書作成リンクにも出る（項目定義を共用しているため）。
    **`EXT_FORM_I18N` に項目名・記入例・注記も入れてある**

#### 🕌 宗教（選択式）

- **選択肢は `CAND_RELIGIONS` の1箇所だけ**（仏教／ヒンズー教／イスラム教／キリスト教）。
  欄を作るのは `religionFieldHtml(prefix, cur)` の1箇所で、候補者情報タブ（`cf_`）・
  履歴書作成（`rf_`）・外部の履歴書作成リンクが同時に追従する
- 選択肢に無いものは「その他（記入）」（`CAND_RELIGION_OTHER`）の欄に残す。
  **保存先は今までどおり `candidates.religion` の1列**（`religion_other` という列は無い）
  - 読み書きは **`_religionValue(prefix)` / `_religionSet(prefix, val)` の2つだけ**を通す
  - 旧・応募者登録リンクは `cf_*` を総なめして保存するので、`_cndFormValues()` で
    `religion` / `religion_other` を除いてから `_religionValue('cf')` で組み立てる
    （でないと存在しない列が混ざって保存がまるごと落ちる）
- 2つのタブで写すため `CAND_SYNC_FIELDS` に `religion` と `religion_other` の両方を入れてある。
  写したあとの記入欄の出し入れは `_cndCopyField` の中で `onCandReligionChange()` を呼んで合わせる
- 外部フォームの訳は `EXT_FORM_I18N` に選択肢ぶんも入れてある（`option` は「日本語 / 訳」になる）

#### 📢 冒頭の案内（はじめにお読みください）

- **文章は `app_settings.job_form_intro` の1箇所**（1行＝1項目のJSON配列）。
  まだ直していないときは `JOB_FORM_INTRO_DEFAULT` を出す
- **直せるのは管理者だけ**（`requireAdmin`）。求人票タブの「🔗 外部記入リンク」の横の
  ［✏️ 冒頭の案内を編集］（`openJobFormIntroEdit`）。プレビュー付き・［元の文章に戻す］あり
- `**…**` ではさむとその部分が太字になる（`_jobFormIntroLineHtml`）
- 外部フォームを開くときに `loadJobFormIntro()` で読む（ログイン不要のページなので、
  `app_settings` の読み取りだけで済ませる）

#### 👤 求人の外部フォームの「ご記入者」

- ① お名前 ② 記入者情報（`JSF_BY_KINDS` ＝ 受け入れ企業／登録支援機関／その他＋記入欄）。
  保存先は `job_sheet_links` の `by_kind` / `by_other` / `org_no` / `org_name`
  （**回答（`answers`）には入れない**。answers は求人案件の列にそのまま書くので、
  存在しない列を混ぜると保存がまるごと落ちる）
- 「登録支援機関」のときだけ **登録支援機関検索** を出す。
  **外部の方には一覧を全部見せない**＝打った名前に近いものだけを出す（`_jsfOrgMatch`）。
  ゆらぎ（株式会社などの有無・全半角・記号）は `_jsfNorm()` の1箇所で吸収する
- 見つからないときは「新規登録をお願いします」と案内。［＋ 新規登録］は最初から出ている
- 新規登録は社内の「＋ 新規提携先」と**同じ `intro_reg_orgs`** に入れる（別管理にしない）。
  出す項目は **`JSF_ORG_NEW_COLS` の1箇所**（社内の提携先情報から選ぶので、
  入力欄の作り方＝`_iroFieldHtml` は共用。コードは社内で後から付ける）
- 新規登録のモーダルは **z-index 99999**（外部フォームが 99998 なので、それより上に出す）
- 送信のとき、選ばれた機関にコードがあり、求人案件の登録支援機関コードが空なら入れておく

### 📣 募集リンク（1本を全員で共有する応募フォーム）

- **これまでと順番が逆**。候補者を先に作らず、**本人が送信した瞬間に候補者が1件できて、
  その人専用の続きリンクも自動で出る**
  | | 入口 | 順番 |
  |---|---|---|
  | これまで（今までどおり） | 候補者詳細【📝 履歴書作成】 | 候補者を作る → リンク発行 → 本人が記入 |
  | 📣 募集リンク | 候補者管理【📣 募集リンク】タブ | リンクを配る → 本人が記入・送信 → **候補者ができる** |
- ⚠️ **これまでの1人1本のリンク（`kind='resume'` / `'info'`）には1文字も触っていない。**
  見分けるのは **`kind` の1つだけ**で、募集リンクは **`candidate_id` が null**
  （そのために `candidate_form_links.candidate_id` の NOT NULL を外した）
- **ページは0/1/2の3つ。定義は `CAND_APPLY_PAGES` の1箇所だけ**
  ＝ 0 必須（**これだけで応募できる**）／1 履歴書①／2 履歴書②（人材資料）
  - **0ページ目の項目は `APPLY_P0` の1箇所だけ**（欄のidは `af_<列名>`）。
    - 🔘 **性別・現在地はラジオボタン（`t:'radio'`）／分野は一覧から選ぶ（`t:'field'`）**（2026/12/22。分野が記入式で「農業／Pertanian／農家」のようにばらばらだったため）。
      ラジオの文字は `.i18n-inline`（「男 / Laki-laki」）・value は日本語のまま、見た目は CSS の `.af-radios` / `.af-rb`（選んだほうに `.on`＝ `onApplyRadio()`）。
      分野の選択肢は求人と同じ `JP_INDUSTRY_OPTS` ＋ `APPLY_FIELD_OTHER`（その他（記入）＝ 書いた文字をそのまま `applicant_field` に入れる）。一覧に無い値（前の手書き・求人の古い書き方）は **`_applyFieldParse()` の1箇所**が「その他」の欄に出す（消さない）。分野19個の訳は `EXT_FORM_I18N` に入れてある
    ⚠️ **受付年月日・有効期間は出さない**（社内が入れる欄なので、応募者には書けない）
  - 1・2ページ目は**社内の履歴書とまったく同じ部品**を使う＝項目の定義を二重に持たない。
    `resumeFormFieldsHtml({external:true, docs:false})` ＋ `resumeDocBoxHtml()`
    - **`docs:false` は募集フォームのためだけの逃げ道**。既定は今までどおり人材資料も出す
  - **どこまで書いてもらうかはリンクの `max_page`**（発行するときに決める）
  - 1ページ目に入るとき `fillResumeForm(_applyVals)` で**0ページ目の内容を写す**
    （`CAND_SYNC_FIELDS` と同じ考え方。氏名・国籍などを2回書かせない）
- 🔗 **求人サイト（work.k-m-t.jp）の応募からの引き継ぎ**＝ 自動返信のリンクが `#candform=<募集リンク>&pf=<Base64(JSON)>`
  （作るのは WordPress テーマの `inc/entry-followup.php` の `kmt_entry_apply_url()`、メールのタグは `[_kmt_apply_url]`）。
  - 読むのは `_applyReadPf()`、欄に直すのは `_applyPfVals()` の1箇所だけ。読んだら URL から pf を消す（履歴に個人情報を残さない）
  - 中身は応募フォームと同じ項目だけ（氏名・性別・国籍・地域・電話・メール・日本語レベル）＋ `e`（WordPress の応募の番号）＋
    `jobs`（応募した求人の求人コードの**一覧**＝ 複数同時の応募にしても並べるだけ）。問い合わせ元は「ホームページ」
  - 送信したら、`jobs` の求人に `candidate_job_progress` で自動でつなぐ（手で［求人に紐付け］したのと同じ形・`created_by`＝ `APPLY_AUTO_BY`）
  - そのあと `_applyNotifyWp()` が WordPress の `/?rest_route=/kmt-entry/v1/done`（候補者の番号と `e` だけ）を呼ぶ＝
    WordPress が候補者を Supabase から読み直して管理者にメール（宛先は応募の管理者メールと同じ人・`#cand=` のリンクつき。Gmail のスレッドにまとめるのは、送信の途中で Message-ID が付け直されてまとまらなかったのでやめた）。
    ⚠️ `e` が無いとき（SNS で配った募集リンクから入力した・読み込み直した）は、WordPress がメールアドレスで応募を探す。
    「まだ」のままの応募も、毎日の確認と管理画面「応募の記録」を開いたときに、案シスの候補者とメールアドレスで照らし合わせて「入力ずみ」にする
    （そのとき応募した求人にも WordPress 側からつなぐ。案シスがもうつないでいれば何もしない）。
    読んだ pf は `sessionStorage`（`_applyPfKey()`）に覚えて、読み込み直しても消えないようにしてある（送信したら消す）。
    5営業日たっても送信がない応募は、WordPress が本人に1回リマインド。応募の記録は90日で消す
  - 🔗 **`#cand=<候補者の番号>`** で開くと、候補者管理を開いてその候補者を出す（`openCandFromShareLink()`）
- 🗓 **受付日＝送信した日／有効期限＝そこから `CAND_APPLY_VALID_MONTHS`(6) か月後**。
  **計算は `candValidUntil()` の1箇所だけ**（月末をまたぐときは末日に寄せる）
- 🚫 **二重登録のくらべ方は `_candDupKey()` の1箇所だけ**（空白と大文字小文字を無視。
  人材の `_dupNameKey()` と同じ考え方）。探すのは **`findCandDup()` の1箇所**で、
  **手元のリストではなくDBに聞く**
  - 有効期限**内**の同じ人がいる → **登録させない**（赤で知らせる）
  - 期限**切れ**の同じ人 → 黄色で知らせて**そのまま登録できる**
  - ⚠️ **送信の直前にもう一度見る**（書いている間に別の人が登録しているかもしれない）
- 👥 **応募が何人来たかは数え直して出す**（`_applyCounts`）。リンクの行にカウンタを持たせると
  同じ時間に2人送信したときに数がずれるため。**自動でできた続きリンクの `label` に
  募集リンクの `token`** を入れてあるので、それを数えればよい（`APPLY_AUTO_BY` で絞る）
- 🧪 **テスト用リンクは `is_test=true` の1本だけ**（`APPLY_TEST_LABEL`）。
  **これを社員みんなに配って試してもらう**＝募集リンクはもともと1本を全員で使うものなので、
  試すときも同じ形にする。
  ⚠️ **人ごとに1本ずつ作らない**（以前GLT13名ぶんを作ったが、配る手間が増えるだけで
  試したいこと自体は変わらないのでやめた）
  - ここから登録された候補者は**氏名の頭に `TEST_CAND_PREFIX`（【テスト】）が付く**
  - `createTestApplyLink()` で作り、`purgeApplyTestCandidates()` でまとめて消せる
    （**消すのは【テスト】が付いた候補者だけ**）
  - すでに受付中のテストリンクがあるときは［＋ テスト用リンクを作る］を出さない（1本に保つ）
- 👁 **下見モード（社内の人だけ・`_applyPreview` の1箇所だけ）**＝
  リンクを発行しなくても、**公開リンクとまったく同じ応募フォーム**を開いて項目を確かめられる。
  入口は候補者管理【📣 募集リンク】タブの［👁 項目を確認（下見）］（`openApplyPreview()` / `closeApplyPreview()`）
  - ⚠️ **画面を2つ持たない**＝ 出すのは `renderApplyForm()` の1箇所そのまま。
    項目（`APPLY_P0` / `resumeFormFieldsHtml`）を直せば**下見にも必ず同じものが出る**
  - `_applyPreview` が見るのは3つだけ＝ ①`_applyValidate()` が素通し（**必須が空でも次へ進める**）
    ②`checkApplyDup()` が聞きにいかない ③`submitApplyForm()` が止まる ＝ **DBには何も書かない**
  - `max_page` は `CAND_APPLY_MAX_PAGE_DEF` にするので、履歴書①・人材資料まで全部見られる
  - ログインしている人しか開けない（`#candform=` のような外から開く道は作っていない）

- 📮 **【求人の問い合わせ元】＝ `candidates.inquiry_source`（1列）。選択肢は `INQUIRY_SRCS`（＋ `INQUIRY_SRC_OTHER`）の1箇所だけ**（2026/12/23〜 Facebook／Instagram／Whatsapp／Tiktok／ホームページ（KMT Works ウェブサイト）／知り合いなどからの紹介。項目名は `INQUIRY_SRC_LABEL`＝「どこでこの求人を知りましたか？」。前の「SNS（…）」で入っている値は `INQUIRY_SRCS_OLD` で「（前の選択肢）」として読む。ホームページの値は同じ日に DB も新しい書き方にそろえた）＝ 募集フォームの1ページ目・就労希望の下の別の枠（必須・`APPLY_P0` の `t:'src'`）／候補者情報の「希望・就労条件」の下。
  候補者一覧の絞り込み `cFilterInq`（全国籍の右）＝ 選択肢は `inqSrcFilterOptionsHtml()`、当たり方は `_inqSrcHit(c, f)`（'__other'＝その他／'__none'＝未記入）。ステータスの件数（`renderCandStatusCounts`）も同じ絞り込みに従う
  欄は `inqSrcInputHtml(prefix, cur)`、読むのは `_inqSrcRead(prefix)`、その他は「その他：◯◯」の形（`_inqSrcParse` / `_inqSrcValue`）。訳は `EXT_FORM_I18N`（番号つきの選択肢は `_extTr` が番号を外して引く）
- 🚫 **二重送信を止めるのは2つ**＝ 画面は `submitApplyForm()` の `_applySending`（送信中はボタンも押せない）／DB はトリガー `trg_candidates_block_dup`（`_candidates_block_dup()`）＝
  氏名が同じで、id・作成／更新日時・作成者・削除の列を除いた中身がまったく同じ候補者（削除ずみは除く）がいれば `DUP_CAND` で止める（記入待ちの仮の行は対象外）。画面は DUP_CAND なら「同じ内容ですでに送信されています」
  > ⚠️ 2026/12/22〜23 に1秒の中に2〜3回送られて、同じ候補者が並んでいた（4名）。12/23 に最初の1件を残してあとを論理削除し、続きリンクは残した1件へ付け替えた
- 🌏 **国籍の選択肢は `CAND_NATIONALITIES` の1箇所だけ**（＋ `CAND_NAT_OTHER`）。
  以前は履歴書の中に直に書いてあり**ネパールが抜けていた**。
  履歴書の国籍欄・候補者一覧の絞り込み・募集フォームが同時に追従する。
  ⚠️ 一覧に無い値が入っている候補者もいるので、`candNationalityOptionsHtml()` は
  **いまの値が一覧に無ければ先頭に残す**

### 📝 候補者管理の右上の［履歴書・使い方 ▾］

- 前の3つ（使い方／履歴書を開く…／履歴書作成）を1つのボタンにまとめた（2026/12/18）。**中身は `CAND_TOOL_MENU` の1箇所だけ**、開くのは `openCandToolMenu()`
- 「1. 履歴書を開く」はメニューの中で候補者を探す（`#candToolQ` → `_candToolRenderList()` が一覧だけ描き直す）→ 押すと `openResumeForCandidate()`。⚠️ 3つのボタンに戻さないこと

### 🗂 候補者管理のタブ（①〜④）

- ① 候補者一覧（一般） ② 候補者一覧（KMTWorks） ③（紹）決定者リスト ④ 募集リンク（中に［リンク発行履歴］＝ `setCandApplySub()`）。切り替えは `setCandidateTab()`
- ①と②は同じ一覧（`candPanel_list`）。**どちらに出すかは `_candSrcTab` ＋ `_candInTab()` / `_candIsKw()` の1箇所だけ**（`applyCandidateFilters` と件数チップが通る）
- 🌐 **KMTWorks の候補者＝ 名前に `KMTWORKS_LINK_RE`（KMTWorks）が入った募集リンクの続きリンク（`label`＝その token・`created_by`＝`APPLY_AUTO_BY`）を持つ人**。読むのは `loadCandKwIds()`（`loadCandidates` の中）。⚠️ 専用リンクの名前から「KMTWorks」を消すと②に出なくなる
- 🔀 **手で②へ移した人も②**＝ `candidates.list_kind`＝'kw'（＋ `list_kind_at` / `list_kind_by`）。候補者の詳細のいちばん下（保存の行の上）の［② 候補者一覧（KMTWorks）に移動する］／［① に戻す］＝ `_cndKwMoveHtml()` / `candMoveKw()` の1組（確認を1回出す・その3列だけ PATCH）

### 👤 候補者管理の⑥ 担当別（タブ `staff`）

- 人材担当（`candidates.staff`。空＝担当未定）ごとに 全案件・ステータス別の件数（`CANDIDATE_STATUSES` の並び＋その他）・対応求人の件数。行を押すと求人一覧（求人コード・企業・進捗・候補者とその求人での紐付けのステータス）
- 数えるのは `_candStaffCalc()`、描くのは `renderCandStaff()` の1箇所だけ（状態は `_candStaffUI`）。求人は `candidate_job_progress`（`loadCandStaff()` が読む）＋ 求人登録（`_candJobMap` の src が null）。①②の切り替えは統計と同じ

### 📊 候補者管理の⑤ 統計（タブ `stats`）

- 候補者数・提案待ち〜内定まで「到達」した人数（全期間／登録月）・担当ごとの対応件数・担当未定・新規登録→提案待ちの日数。数えるのは `_candStatsCalc()`、描くのは `renderCandStats()` の1箇所だけ
- 段階は `CAND_STATS_STAGES` ／ 到達の重みは `CAND_STATS_RANK`（見送り・辞退も、そこまで進んでいれば数える）
- ステータスの記録は DB の **`candidate_status_log`**（トリガー `trg_cand_status_log` が書く・前のぶんは操作ログから取り込んだ＝ `src`＝audit_import）。日数は登録日 → はじめて提案待ち（以降）になった日

### 候補者の外部記入リンク（履歴書作成リンク）

- 🔒 **外部の画面（履歴書作成リンク・📣 募集リンク）の読み書きは DB の関数だけ**（`cand_form_*` / `cand_apply_*`）。**候補者の表に社内だけの列を足したら `_cand_form_hidden_cols()` にも足すこと**

- 実体は **`candidate_form_links`**。
  **`#candform=<token>` でログインなしに開ける**（`initLogin` の先頭で分岐）
- **本人へ渡すリンクは1種類だけ＝「履歴書作成リンク」（`CAND_FORM_KIND`）。**
  発行できるのは **【📝 履歴書作成】タブの1箇所だけ**（候補者情報タブには置かない）。
  候補者情報の項目は重複ぶん（`CAND_SYNC_FIELDS`）が自動反映されるので、リンクを分ける必要がない
- `kind:'info'`（旧・応募者登録リンク）は **すでに渡したぶんを開く／無効にするためだけに残してある**。
  `CAND_FORM_KINDS.info.retired = true` が目印で、パネルの一覧では「応募者登録リンク（旧）」と出る。
  **新しく発行することはない**（`createCandFormLink` は kind を無視して `CAND_FORM_KIND` にする）
- **ルールは求人票の外部記入リンクと同じ。** 有効なリンクは**候補者につき1本まで**
  （種類は問わない。判定は `_openCandFormLink()`）、発行時に確認、`closed` にしたものだけ削除できる
- 文言は **`CAND_FORM_KINDS` の1箇所**（パネルのid・案内文もここ）。パネルは1枚だけ
  （`renderCandLinkPanels()` → `cndResumeLinkPanel`。旧リンクも同じ一覧に並べる）
- 外部フォームの中身は**社内と同じ部品を使い回す**（項目の定義は1箇所のまま）
  - 履歴書作成＝`resumeFormFieldsHtml({external:true})`（1・2ページ目）。
    **社内用の欄は `ext` で出さない**＝ 履歴書の見た目（KMTロゴ・靴サイズの「履歴書に出す」）／
    🗣️ 一次面接／📝 担当者記入欄（担当者の感想・企業面接メモ）
  - **ご記入者と氏名は別物**なので、それぞれ下に説明を出す。
    ご本人が書いているときは「記入者名と同じ」（`rfNameSameAsBy`）にチェックすると
    `cndFormBy` の値が `rf_name` に入り、チェック中は氏名を直接いじれない
    （`onCandFormNameSame` / `onCandFormByInput` / `_cndFormCopyBy` の1組）
  - **職歴は空の1欄目を最初から出す**（`_ensureOneWorkHistoryRow()`）。
    2件目からは本人が［＋ 追加］で増やす。**何も書かれなかった行は送信時に落とす**
    （社内側は今までどおり0欄から。増やすのは外部フォームだけ）
  - 旧・応募者登録＝`_cndSecBasic` + `_cndSecNat` + `_cndSecJp` + `_cndSecWish`
    （ステータス・企業面接・担当・求人への紐付けは社内用なので出さない）
- 送信時、履歴書のほうは `interview1` / `resume_opts` / `staff_impression` / `interview_memo` を**送らない**
  （外部フォームに出していない項目を空で上書きしないため）。
  **`ext` で欄を消したら、`_cndFormValues()` からも必ず外すこと**
- **外部フォームには「＊自動反映」の青い注記を出さない**（本人には関係がないため）
- **登録前の候補者にもリンクだけ先に渡せる**（新規登録モーダルの【📝 履歴書作成】タブにある
  「＋ 新規リンクのみ発行」＝ `createCandFormLinkNew()`）。`candidates.name` は必須なので
  `CAND_LINK_PLACEHOLDER` の行を作り、外部フォームでは氏名を空欄で出す（本人が書く）。
  **`CAND_LINK_PLACEHOLDER` の文字列は変えない**（既存の行の判定に使っているため）
- 発行の履歴は候補者画面の「🔗 リンク発行履歴」タブ（`loadCandLinkLog` / `renderCandLinkLog`）。
  いつ・だれが・どこへ・回答の有無が並ぶ。「記入待ち（未登録）だけ」で絞れる
  - **列は `CAND_LINK_LOG_COLS` の1箇所だけ**（見出し・並べ替えのキー・検索の対象）。
    列を足せば、見出し・A→Z/Z→Aの並べ替え・検索が同時に付いてくる
  - 見出しを押すと並べ替え（`setCandLinkLogSort`。1回目 A→Z、もう一度で Z→A。
    発行日時だけ新しい順から）。検索は `setCandLinkLogQ`（全列＋日付の見た目から探す）
  - 打つたびに描き直すので、**検索欄のフォーカスとカーソル位置を戻してから返す**
    （戻さないと1文字ごとにフォーカスが外れて打てない）

### 🔠 提携先の求人コード（ELN27 → 次の候補 ELN28）

- 紹介案件で提携先を選ぶと「最後に使ったコード」と「次に使えるコードの候補」が出て、
  **求人コードが空のときだけ**候補を入れる（`pickJpOrg()`）
- **コードを読むのは 3つの1箇所だけ**
  | 関数 | 中身 |
  |---|---|
  | `_jobCodePrefix(code)` | 接頭辞（`FC01` → `FC`） |
  | `_jobCodeDigits(code)` | 番号の部分を**文字のまま**（`FC07` → `'07'`）＝桁数を数えるのに使う |
  | `_jobCodeNum(code)` | 番号（`FC07` → `7`） |
  - ⚠️ 接頭辞と番号のあいだの**空白・ハイフンは無視する**（`_JOB_CODE_RE` の1箇所）＝
    「ELN 20」「BW 01」のように空けて入っている案件が実際にあり、番号として拾えていなかった
- ⚠️ **番号を数えるのは「その提携先のコードで始まる求人コード」だけ**（`iroLastCode()` の1箇所）。
  `iroCases()` は **登録支援機関コード（`org_code`）が一致するだけ**の案件も集めるので、
  そこに別の接頭辞のコードが混ざっていることがある
  - > ⚠️ **過去の事故**: 株式会社エラン（`ELN`）の案件に **`FC86`**（＝ファーストクラスのコード）が
    > 付いた行が1件あり、そこから番号 86 を拾っていた。さらに桁数を
    > `last.replace(key,'')` で数えていたので `'FC86'.length` ＝ 4桁になり、
    > 次の候補が **`ELN0087`** と出た（正しくは `ELN28`）。
    > **桁数は `_jobCodeDigits()`＝番号の部分だけ**から数える
- ⚠️ **候補はあくまで候補**。手で直せるので、出た番号をそのまま信じない

### 🔢 求人案件の案件番号（`job_progress.src_row`）

- `src_row` は**求人案件の業務キー**。候補者リスト（`candidate_job_progress.job_src_row`）・
  求人票の外部記入リンク・求人チャット・求人ノートが**全部これで結び付いている**ので、
  **同じ番号の行が2つあってはいけない**
- ⚠️ **採番するのはDB**（`job_progress_src_row_seq` を `src_row` の DEFAULT にしてある）。
  **クライアントからは `src_row` を送らないこと。**
  DBには **`job_progress_src_row_uniq`（一意）** も付けてあるので、ぶつかれば保存が落ちて気づける
  - > ⚠️ **過去の事故**: 以前は登録するときに
    > 「**手元の一覧（`allJobProg`）の最大値＋1**」で番号を決めていた。そのため
    > **①同じ時間に別の人が登録した ②［登録］を2回押した ③一覧が古いまま**のどれかで
    > **同じ番号の案件が2件**でき、削除は `src_row=eq.◯` の PATCH だったので
    > **片方を消すと両方消えた**（2026/09/02〜03 に実際に起きた。7組の重複ができていた）
  - 番号を決めていたのは**3か所**（新規案件登録・売上見込みからの新規登録・
    求人ヒアリングフォーム）。**足すときも絶対に自分で採番しない**
  - POST の返り（`return=representation`）に `src_row` が無ければ**そこで止める**
    （番号の無い行は開くことも消すこともできない）
- ⚠️ **消すときは必ず `id`（主キー）で1件だけ**（`deleteJobProgress`）。
  `src_row` で消すと、万一重複したときに巻き添えになる
- ⚠️ **二重クリックで2件作らせない**＝ `_jpSavingNew` の1箇所で止め、ボタンも無効にする
  （`finally` で必ず戻す。戻さないと失敗したあと二度と登録できない）

### 🗑 削除（求人案件・候補者）

- **消す前に必ず2回たずねる**（`_confirmDeleteTwice()` の1箇所）。
  1回目＝何を消すか、2回目＝取り消せない確認
- 実体は残す**論理削除**（`is_deleted` / `deleted_at` / `deleted_by`）。
  取得は `is_deleted=not.eq.true` を付ける。**新しく取得口を足すときもこれを付けること**
- 入口は `deleteCandidate()` / `deleteJobProgress(srcRow)`。
  ボタンはフッターの右端（フッター配置の統一ルールどおり）

### 候補者の「🔗 求人への紐付け」

- 🔗 **候補者一覧の氏名の隣に、紐付いた求人のコードを出す**（`_candJobCodesHtml(c)`。押すとその求人案件が開く）
  - **持つのは `_candJobMap`（候補者id → `[{code, title, src}]`）の1箇所だけ**、1人ぶんを作るのは `_candJobItems()` の1箇所だけ
  - 入れるのは3か所＝ 一覧を読んだとき（`loadCandidates` → `loadCandJobCodes()`）／
    候補者の【🔗 求人への紐付け】を読み直したとき（`loadCandidateJobLinks` の最後の `_candJobCodesSet()`。
    追加・削除のあと必ずここを通る）／求人側の【👥 候補者リスト】で足し引きしたとき（`refreshCandJobCodes()`）
  - ⚠️ **一覧を描くときに数え直さない**（紐付けを1件ずつ引きにいかない）＝ 上の3か所でそろえた `_candJobMap` を見るだけ
  - 上の検索欄は求人コードでも引っかかる（`applyCandidateFilters`）
- **求人は2系統あるので、どちらも出す**（片方だけだと登録済みの求人が出てこない）

  | 出どころ | 紐付けの実体 | 選択肢の値 |
  |---|---|---|
  | 求人案件（求人管理 `job_progress`） | `candidate_job_progress`（求人詳細の👥候補者リストと同じ） | `jp:<src_row>` |
  | 求人登録（`job_openings`） | `candidate_job_openings`（従来ぶん） | `jo:<id>` |

- **`jp:` / `jo:` の接頭辞が唯一の判別**（`addJobToCandidate` / `removeJobFromCandidate`）。
  `jp:` で足したものは求人側の候補者リストにもそのまま出る（同じテーブルなので二重管理にならない）
- **表示するステータスは必ず候補者本体の値**（`_linkStatusOf()`）。古い紐付けに以前の値が
  残っていても、開いたときに `_repairLinkStatuses()` がDBごとそろえる
- **求人側の【👥 候補者リスト】に出るのは「提案待ち」以降だけ。**
  新規登録・未設定の候補者は出さない（判定は `_jpCandListVisible()` の1箇所）。
  紐付け自体は消えないので、候補者側の「求人への紐付け」には出る。
  隠れている人数は一覧の上に出て、［表示する］（`toggleJpHiddenCands`）で確認できる
- 🔀 **紐付けのステータスは求人ごとに別々**（2026/12/15〜。ある求人で見送り・別の求人は提案待ち、ができる）＝ 選択肢は `CANDIDATE_STATUSES`。
  **求人ごとに変えるのは `_setLinkStatus(linkId, candId, status)` の1箇所だけ**（候補者側の紐付けの欄＝ `cjSetLinkStatus(candId, status, linkId)`／求人側の【👥 候補者リスト】＝ `jpUpdateLinkStatus` が通る。`naitei_at` もその紐付けだけ）。
  行に出す値は `_linkStatusOf(l)`＝ その紐付けの値（空なら候補者本体）。`_repairLinkStatuses()` はもう何もしない（呼び出しは残してある）
  - **候補者本体（`candidates.status`）は `_candOverallStatus(links, justSet)` の1箇所**＝ 見送り・辞退以外でいちばん先に進んでいる値。全部が見送り・辞退ならいま変えた値。`_setLinkStatus` のあとに書く
  - 候補者情報のいちばん上を変えて保存（`_syncCandidateStatus()`）したときは、**紐付けが1件以下なら今までどおりそろえ、2件以上なら紐付けは書き替えない**（`{multi:true}` を返す＝ トーストで知らせる）
  - 求職管理簿の⑦の採否（`_candLedgerJobRows`）も紐付けごとの値を見る
- **一覧から求人を選んだ時点で紐付ける**（`chooseCjPick` → `addJobToCandidate`）。
  別の［追加］ボタンは置かない（選んだのに反映されない、が起きるため）。取り消しは一覧の［削除］
- 逆に求人側の【👥 候補者リスト】（`jpAddCandidate`）で足したものも、同じ行なので
  候補者側の「求人への紐付け」にそのまま出る。**どちらの画面も開くたびに取り直す**
  （`loadCandidateJobLinks` / `loadJpCandidates`）ので、片方で足した分は必ず反映される
- 絞り込みは **`CJ_PICK_KINDS` の1箇所**（全求人／KMT案件／紹介案件）。
  **KMT案件と紹介案件の判定は `kmt_flag` だけ**（求人管理の分け方と同じ。会社名では判定しない）。
  求人登録には区分が無いので、（全求人）のときだけ出す
- 検索は `renderCjPickOptions()` の1箇所（コード・企業名・分野・職種・就業場所・進捗・営業担当）
- **求人を選ぶ欄は `<select>` ではなく自前のパネル**（`toggleCjPickPanel` / `chooseCjPick`）。
  検索欄と絞り込みチップを**一覧の一番上（開いたパネルの中）**に置くため
  （`<select>` の中には入れられない）。選んだ値は隠しの `#cjAddSelect` に入れるので、
  追加・削除の処理は今までどおりそこを見る。
  モーダルの下のほうにある欄なので、下に入りきらないときは上に開く

### 候補者モーダル（2タブ）と履歴書

| タブ | 中身 | 保存 |
|---|---|---|
| 📋 候補者情報 | これまでの項目（労働局指定項目・基本情報・希望条件・求人への紐付け） | `saveCandidate` |
| 📝 履歴書作成 | メモ（`candidate_notes`）→ 履歴書の項目 → 印刷／PDF／Excel | `saveResume` |

- 2つのタブは**両方DOMに置いたまま** `display` で切り替える（写すために両方必要）
- 💾 **操作ボタンは2タブ共通の1行だけ＝ `_cndFooterHtml()` の1箇所**（保存・候補者チャット・履歴書を表示・閉じる・削除）。［保存］は必ず `saveCandidateAll()`。
  > ⚠️ 以前はタブごとに［保存］［閉じる］があり、履歴書タブの［保存］（`saveResume` だけ）を押して候補者情報が保存されないことがあった。タブの中にボタンを戻さないこと
- 🔢 **タブ（`#cndModalTabs`）と中の見出し（`.section-title`）の ①②③ は CSS の counter だけ**（`#cndTabInfo` / `#cndTabResume` で `cndsec`。見えている見出しに上から通し）。数えたくない見出しは `.no-num`（いまは「履歴書の項目」）。
  見出しの頭の絵文字は `TAB_NOEMOJI_SEL` で**候補者モーダルの中だけ**落とす（⚠️ HTML の文字は変えない＝ 外部フォームの訳 `EXT_FORM_I18N` のキーが絵文字つきのため）

#### 🔄 2つのタブで重複している項目（自動反映）

- **どちらのタブも同じ `candidates` の行を見る。** 同じ列を出している欄（`cf_xxx` と `rf_xxx`）は
  **打った先からもう片方へ写る**。どちらのタブで直しても、本人が外部リンクから送ってきても、両方そろう
- **重複している項目の一覧は `CAND_SYNC_FIELDS` の1箇所だけ**（いま24項目）。
  欄の下に出る「＊履歴書作成から自動反映」の注記（`_candSyncNote()` / `_applyCandSyncNotes()`）も
  ここから作るので、**足せば注記まで付いてくる**
- **注記を出すのは【📋 候補者情報】タブ（`cf_`）だけ。** 履歴書作成タブと履歴書作成の画面には出さない
  （入れる本人が元なので不要。画面がうるさくなる）。
  **項目名より目立たせない**＝ 8px・細字・水色（`#3d9bd1`）。
  以前の `#a8d8ef` は白地で読めなかったので、色味とサイズはそのままに濃さだけ上げてある
- 写す本体は `_cndCopyField(id)`。**候補者モーダルの中だけ**を見る
  （履歴書作成の画面を開いていると `rf_*` が二重になるため、`getElementById` では引かない）。
  選択肢の並びが違う select は、同じ選択肢があるときだけ写す
- 入力のたびの反映は `_bindCandSyncFields()`（document に1回だけ付ける委任リスナー）。
  タブを移るときは `_syncCandidateResumeFields(from)` がまとめて写す
- **食い違ったときは履歴書作成が残る**＝ `saveCandidateAll()` が候補者情報 → 履歴書の順に書く。
  履歴書タブの読み込み（`_cndLoadResumeTab`）もDBの最新を取り直してから `rf` → `cf` に写す
- 似ているが**別の列**なので写らないもの（このままにする）:
  実務経験 `experience` ↔ 職歴 `work_history`・退職理由 `resignation_note` ／
  メモ `memo` ↔ 企業面接メモ `interview_memo` ／
  評価コメント `jp_eval_note` ↔ 本人からの質問 `candidate_questions`
- **外部フォームにも出さない**（本人には関係がないため）
- **証明写真（顔写真）は `resumePhotoBoxHtml()` / `addResumePhotoFile()` の1箇所**。
  URLを貼るのではなく、その場でファイルを選ぶ。実体は人材資料と同じ GAS → Google Drive
  （置き場は `_resumeDocDriveUrl()`）。値は今までどおり `candidates.photo_url`＝隠しの `rf_photo_url` に入るので、
  保存・読み込みは触らなくてよい。**履歴書に出すときは必ず `driveImageUrl()` を通す**
  （Driveの共有URLはそのままでは画像として表示できない）
- 履歴書の入力項目は **`resumeFormFieldsHtml()` の1箇所**。
  📝 **入力欄の並びは履歴書（新フォーマット＝`_resumeNewPageHtml`）と同じ**＝ 基本情報（＋証明写真）→ 住所・分野・志望動機 → 保有資格（日本語・試験を含む）→
  在留資格・入社希望日 → 学歴 → 職歴 → 給与・面接可能日時 → 一時帰国・家族の同意・健康 → 本人からの質問・備考欄（担当者の感想・企業面接メモ）→
  **いちばん下に【📎 履歴書に出さない情報（追加情報）】**（`RESUME_EXTRA_ITEMS` の欄）。
  ⚠️ 新フォーマットの並びを変えたら、入力欄と `RESUME_PRINT_ITEMS`（［▶ 次の空欄へ］の順）も同じ並びに直すこと。
  履歴書作成の画面（`buildResumeScreen`）とこのタブで共用する。idは必ず `rf_` 始まり
- **履歴書作成の画面を開いている間は、このタブは案内文だけにする**（`rf_*` のidが二重になるため）
- 新規候補者（未保存）のときも案内文だけ。メモも履歴書も保存後から
- 📄 **出力のファイル名は `_resumeFileBase()` の1箇所だけ**＝「【履歴書】フリガナ」（ひらがなはカタカナに直す）。フリガナが空なら氏名（ローマ字）。印刷・PDF・Excel とも同じ
- 出力は `_resumeExportHtml()` が元になる。画面ではプレビューをそのまま、
  モーダルでは入力中の値から `buildResumeHTML()` で組み立てる（モーダルにプレビュー欄が無いため）。
  PDFはブラウザの印刷ダイアログ任せ（求人票と同じ）
- 履歴書に「出す／出さない」を選べる項目は `candidates.resume_opts`（jsonb）。
  いまは KMTロゴ（`_resumeShowLogo()`）と靴サイズ（`_resumeShowShoe()`）。
  **既定はどちらも出す**＝ `false` がはっきり入っているときだけ隠す。
  チェック欄は `resumeFormFieldsHtml()` の中（ロゴはいちばん上の「🏢 履歴書の見た目」）
- 🏢 **ロゴの種類は `KMT_LOGOS` の1箇所だけ**（`corp`＝株式会社KMT ／ `shadan`＝一般社団法人KMT）。
  **画像を読むのは `_kmtLogoSrc(kind)` の1箇所だけ**で、履歴書も求人票も透かしもここを通る
  - `corp` … ヘッダーの `<img class="logo-mark">` を流用する（画像を二重に持たない）
  - `shadan` … **`app_settings.kmt_logo_shadan`**（data URI）。読むのは `loadKmtLogos()` の1箇所
    （起動時に1回）。⚠️ **kmt.html に2枚目の base64 を埋めない**（さらに重くなるため。
    電子印 `app_settings.reg_org_seals` と同じ考え方）
  - **登録は管理者だけ**＝ `openKmtLogoModal()`（【📝 履歴書作成】の「🏢 履歴書の見た目」の
    ［🏢 ロゴを登録］）。上限は `KMT_LOGO_MAX_KB`(300) の1箇所＝ **超えるときは断らず `_kmtLogoShrink()` の1箇所が自動で縮める**（以前は断っていたので、大きいロゴを選んでも保存されず「社団を選んでも反映されない」と言われた）
  - ⚠️ **登録するまでは `corp` のロゴで出す**（`_kmtLogoSrc` の中）＝黙って画像が消えないように。
    登録されているかを見るのは `_kmtLogoReady(kind)` の1箇所。**履歴書フォームの選択欄の下に、未登録なら赤い案内を出す**（`_resumeLogoHint()` の1箇所。選び直したとき・開いたとき・登録したときに呼ぶ）
- **履歴書がどちらのロゴを使うかは `_resumeLogoKind(c)` の1箇所だけ**。保存先は
  `resume_opts.logo_kind`（列は増やさない）で、**既定は `KMT_LOGO_DEF`（株式会社KMT）**
  ＝ これまでの履歴書の見た目は変わらない。選択欄は `resumeFormFieldsHtml()` の中の `rf_logo_kind`
- 置き場所は `.resume-head`（左＝ロゴ／右＝日付）の1行
- 🎨 **履歴書の見た目は5つ。選択肢は `RESUME_FMTS`、いま選んでいるのは `_resumeFmt` の1箇所だけ**（先頭の `new`＝既定）。
  名前は **新フォーマット ／ 過去⑤ ／ 過去④ ／ 過去③ ／ 過去② ／ 過去①**（古いものほど番号が小さい＝いちばん下が①）。新しく足すときは先頭に足し、今の新フォーマットを「過去◯」（次の番号）にする
  | キー | 見た目 |
  |---|---|
  | `new` | **既定＝新フォーマット**（下の節）。電話・メールを出さない／在留資格・在留期限・退職予定日は `_resumeShowStay(c)` で出し分け |
  | `p5` | 過去⑤＝ 2026/11/04 より前の新フォーマット（【分野】の行に【経験】が無い。ほかは new と同じ） |
  | `p4` | 過去④＝ 2026/10/09 より前の新フォーマット（電話・メールあり・在留の5項目は必ず出す） |
  | `light` | 過去③＝ 💧 水色の見出し＝ **`RESUME_V2_CSS`** で変えたもの。見出しはまん中・13px・KMTロゴの青を薄くした水色（`#e4f2fb`）・文字は黒／項目名（`td.lbl` / `th`）は 12px（いちばん長い「就労についての家族の同意」も枠に収まる）／「入社希望日」 |
  | `dark` | 過去②＝ 濃い紺の見出し・文字は左・**絵文字なし**／「入社希望日」 |
  | `old` | 過去①＝**実装前と同じ見た目**（濃い紺の見出し・絵文字あり・項目名10px・「入社可能日」） |
  - 🔢 **選択欄の名前のうしろの「verN」は `_resumeFmtLabel()` の1箇所が並びから振る**（いちばん下＝ver1・先頭＝いちばん大きい＝いまは新フォーマット ver6）。名前（`l`）に手で書かないこと＝ 先頭に足せば番号は自動でずれる
  - 見出しに絵文字を出すかは **`_resumeShowIco()`**（`old` だけ）、「入社希望日」にするかは **`_resumeNewLabel()`**（`old` 以外）、
    うしろに足すCSSは **`_resumeExtraCss()`**（`light`＝`RESUME_V2_CSS`）の3つだけで見る
  - 選ぶのは［🎨 見た目］の選択欄（`resumePagePickerHtml()` の中・`setResumeFmt(k)`）。⚠️ **覚えない**＝開き直すと既定に戻る
  - ⚠️ `RESUME_V2_CSS` は `buildResumeHTML` の <style> の**うしろに足して上書きする**＝ 印刷（`printResume` の resumeCss）・Excel にも同じ <style> が入るので、どこでも同じ見た目になる
  - 見出しを足すときは `<div class="resume-section-title">` を直に書かず **`${_rsTitle('絵文字', '見出し')}`** を使う（絵文字は `old` のときだけ出る）
- 🆕 **新フォーマットの1ページ目を作るのは `_resumeNewPageHtml(c, today, ver)` の1箇所だけ**（ver＝6 が new／5 が過去⑤／4 が過去④。どれを使うかは **`_resumeNewVer()` の1箇所**）。
  - 📞 **電話・メールは ver 5 以上では出さない**（入力欄・📣 募集フォームにはそのまま残す＝ `RESUME_EXTRA_ITEMS` に入れて「（追加情報）」の印）
  - 🛂 **在留資格・在留期限・退職予定日を出すかは `_resumeShowStay(c)` の1箇所だけ**（`resume_opts.stay`。既定は出す＝ false のときだけ隠す）。
    チェックは【在留資格・連絡情報】のいちばん上（`rf_show_stay`。社内だけ）で、**変えるときは `onResumeShowStayChange()` が1回たずねる**（やめたら元に戻す）。
    出さないときは 🟥 空欄のまとめ（`RESUME_PRINT_ITEMS` の `when`）にも数えない。在留可能期間・入社希望日は今までどおり出す
  -（`buildResumeHTML` が `_resumeFmt === 'new'` のときだけ差し替える。2〜3ページ目は共通）。
  見た目は **`RESUME_NEW_CSS` の1かたまり**（黒の細線・項目名は灰色の地のゴシック・中身は明朝＝`RESUME_NEW_FONT_JA`）
  - 並び＝ 題名（左）・ロゴと日付（右）→ **左**：フリガナ／氏名／生年月日｜年齢／国籍｜出身地／性別｜宗教／配偶者｜子供／身長/体重｜靴／電話｜メール／
    住所（本国・日本の入っているほうだけ）／分野（「◯◯　／　職種：◯◯」。見出しは「希望」ではなく【分野】。候補者情報・📣 募集フォームの欄も【分野】【職種】）／志望動機／保有資格（日本語資格・日本語会話・技能試験・評価調書・技能試験項目・その他の資格）、
    **右**：写真 → 在留資格／在留期限／在留可能期間（特定技能）／退職予定日／入社希望日 を縦に →
    学歴 → 職歴（⚠️ 退職理由は出さない）→ 現職の手取り｜希望の手取り｜面接可能日時 → 一時帰国希望｜家族の同意｜健康状態｜ライフスタイル → 本人からの質問／備考欄
  - 🧰 **【分野】の行の右半分は【経験】**（`candidates.experience`＝候補者情報タブの【実務経験】と同じ列。`CAND_SYNC_FIELDS` に入れてあるので cf ⇄ rf で写る）。入力欄は `rf_experience`（分野・職種のすぐ下・2行のテキストエリア）、📣 募集フォームの0ページ目にもある（`APPLY_P0`）。過去⑤・過去④は分野だけの1行（ver 6 から）
    - 📏 **経験が長い（`RESUME_EXP_LONG` 字を超える）ときだけ、その行に1行の表を入れて項目名と分野の欄を狭め、経験の欄を横に広げる**＝ `_resumeFieldExpRow()` の1箇所（ほかの行の列はそのまま）
  - 手取りは1枠に「18万（残業なし）／20万（残業あり）」（入力は今までどおり2つの欄）。備考欄＝担当者の感想＋企業面接メモをつなげて出す（列は今までどおり2つ）
  - ⚠️ 2段組みは **table で組む**（grid / flex にすると Excel で崩れる）。右のほうが高いときの左の余りは**左の表の全部の行に配る**（1つの行に寄せない＝左の table が `height:100%`）
  - ⚠️ 言葉の途中で改行しない＝ `word-break:keep-all`。見出しの改行位置は `<br>` で決める（「在留可能期間<br>（特定技能）」）
  - 📏 **A4の1枚にきれいに収めるのは `_resumeNewFit(root)` の1箇所だけ**。1ページの高さ＝ いまの横幅 × `RESUME_NEW_A4_RATIO`（281/194＝A4から余白8mm×2を引いた中身）−`RESUME_NEW_FIT_SAFE`
    - ① はみ出す → `.rzin` に**収まるいちばん大きい zoom**（二分探索・下限 `RESUME_NEW_FIT_MIN`(0.72)）
    - ② 余る（①のあとも）→ 表の行の上下の余白 `--rzpy` と段と段のすき間 `--rzgap`（＝6＋余白×`RESUME_NEW_GAP_RATE`）を**同じ割合で**広げてA4の下まで埋める
      （上限 `RESUME_NEW_PAD_MAX`(16px)。二分探索）＝ 内容が少なくても多くても、余白とすき間のつり合いが変わらない
    - 高さは `getBoundingClientRect()` で測る（zoom を掛けたあとの見た目の高さ）
    - 左右の段の高さが違うときは、低いほうの表の行に配る（左＝table の height:100%／右＝`.rz-right` の flex）
    - 描いたあとに必ず呼ぶ＝ `previewResume` ／ `openResumePreview` ／ `setResumeFmt`。幅が無い（見えていない）ときは何もしない。
      画面に出していない文字列は `_resumeFitHtml()` が見えない所で組んでから返す（`_resumeExportHtml` の最後の道）。DOM に書くので印刷・Excel にもそのまま入る
  - 📎 **新フォーマットに出ない入力欄の印は `RESUME_EXTRA_TAG` の1箇所だけ**（「（追加情報）」・`.i18n-inline`）＝ **どの欄かは `RESUME_EXTRA_ITEMS` の1箇所だけ**（在留カード番号／退職理由・状況／残業（現職）／夜勤（現職））。
    社内の画面だけ欄を点線の枠で囲む（CSS の `.rz-extra` の1箇所。外部フォーム `#candFormOverlay` では囲まない）。
    履歴書作成の画面のいちばん上（🏢 履歴書の見た目の下）にまとめ＝ `_resumeExtraSummaryHtml()`（押すと `resumeExtraGo()` でその欄へ）
    ⚠️ 入力・保存は今までどおり（欄は消さない）。新フォーマットに出ない欄を増やしたらここも付けること
  - 🟥 **新フォーマットに出る項目で空いている欄は `RESUME_PRINT_ITEMS` の1箇所だけ**（`l` 名前／`go` 飛ぶ先の欄／`more` 一緒に赤くする欄／`has(d)` 入っているか／`when(d)` 見る条件。
    d は `getResumeFormData()`＝履歴書と同じ値）。「あれば書く」項目（本人からの質問・備考欄・その他の資格・技能試験項目・専攻）は入れない
    - 描き直すのは **`_resumeBlankRefresh()` の1箇所だけ**＝ 上のまとめ（`#rfBlankBox`＝社内の画面だけ）と欄の `.rz-blank`（薄い赤＋「空欄」）。
      入力・変更・クリックのたびに `_resumeBlankSoon()`（200ms待つ）＋ `fillResumeForm` / `previewResume` から呼ぶ
    - 押すと `resumeBlankGo(id)`（その欄へ移動して光らせ、入力欄にフォーカス）／［▶ 次の空欄へ］＝ `resumeBlankNext()`
    - ⚠️ 新フォーマット（`_resumeNewPageHtml`）に出す項目を足したら、ここにも足すこと
- **印刷・PDF・Excel に出すページは `RESUME_PAGES` の1箇所**で定義する
  （`main` / `docs`＝`.resume-doc-page` / `iv1`＝`.resume-iv1-page`）。
  選択は `_resumePageSel`、出力時のふるい落としは `_resumeFilterPages()`。
  **先頭に残ったページの改ページは外す**（白紙が1枚できるため）。
  画面のプレビューは `_applyResumePageSel()` が display で隠す
  （`previewResume()` は毎回描き直すので、最後に必ず呼ぶこと）

#### 🔍 画像を大きく見る（拡大・回転・切り替え）

- **作るのは `openImgView(list, i, opt)` の1箇所だけ**（`[{url,name}]` の配列と番号を渡す）。
  - 🔄 ［⟲ 左］［⟳ 右］で90度ずつまわす。**`opt.onSave(i, rot, w, h)` を渡すと［💾 この向きで保存］が出る**（いまは 📎 人材資料だけ＝ `openResumeDocView()`）
  - ⚠️ **ドライブの元のファイルは書き替えない**＝ 向き（`rot`＝右回りの度数）と画像の縦横（`w` / `h`）を `resume_docs` の1枚ぶんに持つ（保存は履歴書の 💾 保存で確定）。
    向きを読むのは **`imgRotOf(p)` の1箇所**、書類（2ページ目）に出すのは **`_rdocImgHtml(p, size)` の1箇所**＝
    90度／270度は**縦横が入れ替わるので SVG で組む**（img を CSS でまわすと場所の取り方が元のままで枠からはみ出す）。180度は CSS でまわすだけ
  ここを直せば**どの画面でも同じ見え方**になる
  - > ⚠️ 人材が送ってきた在留カード・資格証は、サムネイルのままでは
    > **文字が読めず中身を確かめられなかった**（実際に言われた）
- できること＝ 拡大・縮小（ボタン／ホイール／`+` `-`）／90度まわす／ドラッグで動かす／
  ‹ › と ← → で切り替え／`⤢` で元に戻す／🔗 ドライブで開く／✕・Esc・背景クリックで閉じる
- ⚠️ **z-index は `IMG_VIEW_Z`(100200)**＝ 外部フォーム（`#candFormOverlay` は 99998）より**上**にする
  （下だと押しても出てこない）
- ⚠️ **90度・270度にまわしたときは縦横の上限を入れ替える**（`_imgViewRender()` の中）。
  入れ替えないと、横長の書類をまわした瞬間に**画面からはみ出す**（実際にはみ出した）
- ⚠️ **ドラッグは `pointer` イベントで書く**（マウスも指も同じ処理。タブレットでも動く）
- 呼んでいるのは3か所＝ 人材資料保存（`openResumeDocView(key, i)`）／証明写真／求人票の写真
- 📄 **書類のサムネイルは `object-fit:contain`**＝切り取らずに全体を出す
  （`cover` だと在留カードの端が切れて確かめられない）

#### 📎 人材資料保存（履歴書の2ページ目）

- 在留カード・資格証などの写真を貼る台紙。**枠の定義は `RESUME_DOC_SLOTS` ＋ `RESUME_DOC_OTHER` の1箇所だけ**
- 実体は `candidates.resume_docs`（jsonb）＝ `{ キー: [{url,name,at,by}] }`。
  読み替えは **`_resumeDocList()` の1箇所**（配列でない古い形・多すぎる分の切り捨てもここ）
- 枠は様式どおり。上＝在留カード（表/裏）、真ん中＝評価調書／技能試験、下＝その他。
  上と真ん中は1枠 `RESUME_DOC_SLOT_MAX`(4) 枚まで（在留カードは更新のたびに増えるため）、
  その他は `RESUME_DOC_OTHER_MAX`(6) 枠。**写真が無い枠も空の枠のまま出す**（あとから貼れるように）
- 実ファイルは求人票の写真と同じ GAS → Google Drive。置き場は `_resumeDocDriveUrl()` の1箇所
  （`JOB_PHOTO_DRIVE_URL` はこの下で定義されるので、const ではなく関数にしてある）
- ページを組み立てるのは `_resumeDocPageHtml()`。`buildResumeHTML` の最後に足すので、
  画面・印刷・PDF・Excel のどれにも同じものが出る

#### 🗣️ 一次面接（履歴書の3ページ目）

- 質問（項目名）は**全社共通のマスタ `interview_questions`**（`label` / `sort_order` / `is_active`）。
  初回アクセス時に `INTERVIEW1_SEED` の14問を自動投入する
- 回答は候補者ごとに `candidates.interview1`（jsonb）＝ `{ company_name, answers:{ 質問id: 回答 } }`
- **回答は誰でも入れられるが、質問の書き替え・追加・削除は管理者だけ。**
  判定は `isAdminUser()` / `requireAdmin()` の1箇所を使う（UIも管理者のときだけ出す）
- **質問の削除は行を消さず `is_active=false`**（入力済みの回答を残すため）
- ページは `_interview1PageHtml()`。左＝前半／右＝後半の2列で、番号は表示時に振る
  （マスタの `label` に番号は入れない）
- 候補者モーダルの【履歴書作成】タブのフッターは **「📄 履歴書を表示」だけ**。
  印刷・PDF・Excel はその画面（`openResumePreview`）から出す。
  出力の向き先は `_resumeExportHtml()` が決める（表示中のモーダル → 画面のプレビュー → 入力値から組み立て）

### 📝 フリーノート（求人案件・候補者で共通）

- 接続先は **`NOTE_SCOPES` の1箇所だけ**（`job` → `job_notes` / `candidate` → `candidate_notes`）。
  `loadNotes(scope)` / `renderNotes(scope)` / `addNote(scope)` / `saveNote(scope,id)` / `deleteNote(scope,id)`
- `loadJobNotes()` などの旧い名前は `'job'` を渡すだけの包みとして残してある
- 書式ツール（`jnExec` / `jnInsertTable` / `markJobNoteDirty`）はノートidで動くので scope 不要
- 💾 **ノートは自動保存**（入力が止まって `NOTE_AUTOSAVE_MS`(1500)ms 後）。
  未保存のぶんは `_noteDirty`（noteId → scope）に持ち、**書き込むのは `flushNoteSaves()` の1箇所だけ**
  - 呼ぶのは「入力欄を作り直す・閉じる」**3か所**＝ `switchJpTab`（`jpTabBody` を差し替える前）／
    `renderNotes`（描き直す前）／`closeGenModal`。入力欄の `onblur` でも走る
  - ⚠️ `saveNote()` は入力欄を**同期で**読むので、`innerHTML` を差し替える**前**に呼べば
    （await しなくても）内容は失われない。**差し替えたあとに呼んでも手遅れ**
  - ⚠️ **入力欄がもう無いときは保存しない**（`jnT_` / `jnB_` の両方が無ければ即 return）＝
    空で上書きしないため
  - ⚠️ **自動保存が落ちたときこそ黙らない**＝ トーストと、ノートの右上に赤で
    「⚠️ 保存できませんでした」を出す
  - > ⚠️ **過去の事故**: ノートの 💾 ではなく**求人票タブの下の［💾 保存］**（`saveJobSheet`）を
    > 押すと、その最後の `switchJpTab('sheet')` が入力欄ごと作り直すので
    > **書いた内容が黙って消えていた**（「✅ 求人票の内容を保存しました」と出るので
    > 保存されたと思ってしまう）。タブの切り替え・モーダルを閉じたときも同じだった。
    > FC98／有限会社渡部工務店 で実際に起きた（ノートが作成時のまま空のまま残っていた）
- **表の大きさを変えるのは `_jnHitEdge()` ＋ `_jnInitResize()` の1組だけ**（`.jn-table`）
  - **罫線をドラッグ**＝列幅（縦の罫線）／行の高さ（横の罫線）。掴める距離は **`JN_EDGE` の1箇所**
  - **表の右下の［⇔］をドラッグ**＝表全体の幅（列の比率はそのまま）。目印は `_jnShowGrip()`、
    いま動かす罫線を示す青い線は `_jnGuide()`
  - 列幅は `<colgroup>` に入れる（`_jnEnsureColgroup()`）。`table-layout:fixed` が要る
  - **`pointer` イベントで書く**（マウスも指も同じ処理。タブレットでも動く）
  - ⚠️ **`#jnGrip` / `#jnGuide` は `document.body` に置くので z-index を最大にする**。
    モーダル（99999 まである）より下だと、つまみが隠れて掴めない（実際に掴めなかった）
  - 動かしたら `markJobNoteDirty()` で「未保存」にする（保存し忘れの防止）
- ➕➖ **行・列をあとから足す／消す（STOCK と同じ）**＝ 表にマウスを乗せると**上のレール（列）と左のレール（行）**に点が出る。
  点（罫線の位置）にさわると［＋］になり、押すとそこに列・行が入る。マスにマウスを乗せると、その列の上・その行の左に赤い［−］
  - **出し入れは `_jnShowTblTools(table, cell)` の1箇所だけ**、足す・消すのは **`jnTblAdd(kind, idx)` / `jnTblDel(kind, idx)` の2つだけ**
    （`kind`＝`row`／`col`、`idx`＝入れる位置・消す番号）。レールの位置は `JN_TOOL_GAP` の1箇所
  - 道具（`#jnTblTools`）は `#jnGrip` と同じく **`document.body` に置き、z-index を最大**にする。
    押したときは `pointerdown` で `preventDefault`＝ノートのカーソルを動かさない
  - 列を足したら `<colgroup>` にも1つ足す（`_jnEnsureColgroup()`）。見出し行には `th`、それ以外は `td` を入れる
  - 消すとき**入力があれば1回たずねる**。**最後の1行・1列なら表ごと消すかたずねる**
  - 変えたら `markJobNoteDirty()` ＝ 自動保存に乗る。社内ノート・求人ノート・候補者メモで共通
  - 📢 **アナウンスの本文（`#annEditorBody`）の表でも効く**（`.jn-body` の中の `.jn-table` ならどこでも）。
    ⚠️ 仕組みは document に1回だけ付けるので、**表を編集できる画面を開くときは `_jnInitResize()` を呼ぶこと**
    （いまは `renderNotes` / `renderGnEditor` / `openAnnouncementModal`）
- **添付ファイル**: `job_notes.attachments` / `candidate_notes.attachments`（jsonb の
  `[{url,name,size,mimeType,at,by}]`）。実体はチャットの添付と同じ Drive フォルダー
  （`CHAT_DRIVE_URL_DEFAULT`／設定の `kmt_chat_only_drive_url`）に GAS 経由で入れる。
  表示は**リンクだけ**（`_noteAttachHtml`）。追加・削除したら `saveNote` まで自動で走らせる
  （アップロードしたのに保存し忘れる事故を防ぐため）

### 📅 支援スケジュール

- 種別の定義は **`SCHEDULE_EVENT_TYPES` の1箇所だけ**（キーは既存データと合わせるので変えない）。
  **色は種別ごとに必ず別の色にする**（同じ色が2つあると一覧で見分けがつかない）
- ⚠️ **予定の取得は `_fetchAllSchedules()` の1箇所。1000件ずつ最後まで読む。**
  Supabase（PostgREST）は1回のGETで**既定1000件までしか返さない**ので、そのまま取ると
  `scheduled_at` の**古い順に1000件で打ち切られ、新しい月が丸ごと出なくなる**
  （実際に「2026年9月 0件 / 全1000件」になり、予定が消えたように見えた）。
  **ほかの一覧でも件数が1000を超えるときは同じやり方にすること**
- 📅 ［＋ 登録してカレンダーに追加］は **先にシステムへ保存してから** Googleカレンダーを開く
  （`_schedOpenGcal()` の1箇所）。**カレンダー側で登録しなくても保存は残る**。
  ⚠️ `noopener` を付けた `window.open` は開けても必ず null を返すので、
  **開けたかどうかは判定しない**（判定すると「止められました」と嘘を出す。実際に出た）。
  代わりに `_schedGcalLink()` が［📅 Googleカレンダーを開く］のボタンを必ず出す
- 👥 **新規登録のときだけ人材を複数えらべる**（定期面談などを1社まとめて入れるため）。
  ⚠️ **データの形は変えていない**＝ 保存すると**人数ぶんの予定を1件ずつ**作るので、
  1人ずつ登録したのとまったく同じものができる（1予定＝1人材＝1記録）。
  面談記録・定期面談報告書（5-5号/5-6号）・相談記録書（5-4号）は**影響を受けない**
  - **選んでいる人材は `_schedPickedWorkerIds` の1箇所だけ**に覚える
    （書き替えるのは **`_schedSetPickedWorkers()` の1箇所**。`_schedPickedWorkerId` は先頭の1名で、
    企業の自動セットに使う）。⚠️ 検索や企業で `<select>` を描き直すと選択が消えるので、
    `renderSchedWorkerOptions()` が覚えてあるぶんを付け直す
  - ⚠️ **選択のたびに `<select>` を描き直さない**（Shift の範囲選びが切れる）。
    人数の表示だけ **`_schedWorkerHint()` の1箇所**で更新する
  - **複数えらべるかは `_schedMulti` の1箇所**（新規＝true／編集＝false）。
    ［☑ この企業の人材をすべて選ぶ］は `schedPickAllWorkers()`（**すでに選んだ人は残して足す**）
  - **人数ぶん作るのは `_schedSaveMany()` の1箇所だけ**。1件ずつ
    ①`support_schedules` に POST ②`_saveMeetingFromSchedule()` ③`_syncScheduleToWorker()`
- 🏢 **企業名で絞り込んで1社だけになったら、その企業をそのまま選ぶ**
  （`renderSchedCompanyOptions()` の中の1箇所）＝ 人材もその企業のぶんだけになる。
  ⚠️ **一覧に出ているだけでは `<select>` は選ばれない**ので、これが無いと
  **企業名を打ったのに人材が全員のまま**になる（実際になった）。
  すでに選んでいる企業が候補から外れたときも選び直す
  - いま選んでいる企業は企業の欄の下（`schedCompanyHint`）に出す。
    ［解除］は **`schedClearCompany()` の1箇所**で、⚠️ **検索の文字も一緒に消すこと**
    （残っていると1社に絞られたままなので、上の自動選択がすぐまた選び直して解除できない）
    を通す＝**1名のときの経路とまったく同じ関数**を人数分呼ぶだけ
    - ⚠️ **同じ人材・同じ種別・同じ日の予定がすでにあれば飛ばす**（先に1回のGETでまとめて調べる）。
      飛ばした人の名前もトーストに出す（黙って落とさない）
    - ⚠️ **Googleカレンダーは人数ぶん開かない**（タブがブラウザに止められる）＝
      **全員の名前を入れた1件ぶんのリンク**を出すだけ（`_schedGcalLink(url, 人数)`）。
      訪問は1回なので、カレンダー側が1件のほうが実態にも合う
    - モーダルは閉じない（ほかの保存と同じ）。もう一度押されても重複チェックで二重にならない
  - 🗓 **カレンダーの見え方は変えていない**＝ 1名＝1予定なので人数ぶん並ぶ。
    企業でまとめて「◯◯社 3名」の1行にするなら `renderScheduleMonthGrid` にまとめる処理が要る（未実装）
- 🗓 **日付がまだ決まっていない予定は「月だけ」で入れる＝ `support_schedules.plan_ym`（YYYY-MM）**。`scheduled_at` は空のまま
  - 予定モーダルの［📅 日付を決める］／［🗓 月だけ決める（日付未定）］＝ **`_schedDateMode` の1箇所**（切り替えは `setSchedDateMode()`）。
    月だけのときは時間・状態を出さない（予定のまま）。日付を決めて保存すると `plan_ym` は消す（`saveSchedule` の1箇所）
  - **日付未定かの判定は `schedIsUndated(s)`、言い方（「2026年10月中（日付未定）」）は `schedPlanYmText()` の1箇所だけ**
  - カレンダー（年・月・週のどれでも）の上に **📌 日付未定の予定の帯＝ `_schedUndatedBandHtml()` の1箇所**。
    表示している期間の月のぶん＋ **今月を見ているときは月が過ぎても日付が入っていないもの**を赤で出す。絞り込み（企業・担当・種別）に従う
    - 👤 **出すのは自分がその企業のメイン担当・サブ担当のぶんだけ＝ `_schedUndatedIsMine()` の1箇所**（名前くらべは `_renSameName()`＝名字だけの担当欄でも合う）
  - ⚠️ 日付が無いので **⏰ 面談記録の記入待ち（`_meetingSchedTodo`）にも人材情報への自動反映（`_syncScheduleToWorker`）にも入らない**。
    Googleカレンダーも開かない（入れる日が無いため）
- 📥 **2026/10/13 にニサの「業務管理用」シート（6社の面談・企業訪問）を取り込み済み**（`support_schedules.updated_by='システム取込'`）。
  1予定＝1人材なので、その日に在籍していた人材ごとに1行（配属前の打ち合わせは事前ガイダンス済みの人材に付けた）。
  過去の定期面談は面談記録（`company_meetings`・対応結果「実施済み（ニサ業務管理シートから取り込み）」）も一緒に作って ⏰ 記入待ちに出ないようにした。
  シートの黄色（面談予定）は日付未定（`plan_ym`）。灰色（面談できていなかった）・配属済み訪問なし・担当変更は入れていない
- 📅 **一覧に出す日付の1行は `schedDateText(s)` の1箇所だけ**
  （人材の【支援スケジュール】【支援履歴】・所属機関の【支援スケジュール】が必ず同じ見た目になる）
  - ⚠️ **見出しは「予定:」ではなく「日付:」**。予定モーダルは予定日と実施日を1つの「日付」に
    まとめてあるので、**実施済みの行まで「予定:」と出て分かりにくかった**（実際に言われた）
  - ⚠️ **実施日が予定日と同じときは「／実施:」を出さない**
    （`saveSchedule` は実施済にすると日付をそのまま `completed_at` にも入れるので、
    書くと同じ日付が2回並ぶ）
- 🔗 **予定（`support_schedules`）は1つのデータ。出る場所は4つ**＝ 📅 支援スケジュールの画面／
  外国人材【支援スケジュール】【支援履歴】／所属機関【支援スケジュール】。
  **どこからでも 追加・編集・削除ができ、どれも同じ1行を見る**（別テーブルを作らない）
  - **直したあとの反映は `_schedAfterChange(workerId, companyId)` の1箇所だけ**＝
    開いている一覧（支援スケジュール／人材の予定／支援履歴／所属機関の予定／面談記録）を全部取り直す。
    保存（`saveSchedule`）・実施済（`markScheduleDone`）・削除（`deleteSchedule`）が必ずここを通る
  - **1件を引くのは `_schedRowById(id)` の1箇所**（手元に無ければDBから引く）。
    ⚠️ `_supportSchedules` は支援スケジュールの画面を開いたときにしか埋まらないので、
    **`_supportSchedules.find()` だけで済ませない**（人材・所属機関のタブから
    ［✓ 実施済］を押しても黙って何も起きなかった。実際に起きた）
- 🗑 **予定の削除は `deleteSchedule(id)` の1箇所だけ**（一覧の🗑と、予定モーダルの［🗑 削除］が同じものを通る）
  - 消す前に**1回だけ**たずねる（支援履歴の `deleteWorkerHistory` は2回。あちらは人材の画面から
    カレンダーごと消すため）。文面を作るのは **`_schedDeleteConfirmText()` の1箇所**で、
    種別・予定日・人材名・企業名を出す＝**どれを消すのか確かめてから押せる**。
    メモリに無い予定は1件だけ引いてから聞く（黙って「この予定」とだけ出さない）
  - 予定モーダルの［🗑 削除］は**編集のときだけ**出す（新規は消すものが無い）。位置はフッター統一ルールどおり
    `📅 カレンダーに追加 │ 余白 │ キャンセル・💾 更新 │ 余白 │ 🗑 削除`
  - 消したら `forceCloseModal('scheduleModal')` で閉じ（未保存の確認は出さない）、
    反映は `_schedAfterChange()` に任せる（開いている一覧を全部取り直す）
  - ⚠️ **人材情報【8. 支援情報】の日付と、面談記録（`company_meetings`）の中身は消えない**。
    別のものなので、確認の文にもそう書いてある
- **表示は 週／月／年 の3つ**（並びは ［📍 今日］→ 週 → 月 → 年）。ボタンとの対応は **`SCHED_CAL_VIEWS` の1箇所**、
  期間の出し方は **`_schedCalRange()` の1箇所**、［◀ 前］［次 ▶］のずらし幅は
  **`_schedCalShift()` の1箇所**（年＝1年／週＝7日／月＝1か月）
  - 年表示は `renderScheduleYearGrid()`＝12か月ぶんの小さなカレンダー。
    予定は**種別の色の点**（4件以上は「+n」）、月の見出しを押すと `schedCalGoMonth()` で月表示に切り替わる
  - 件数の見出しの言い方は **`SCHED_PERIOD_LABEL` の1箇所**（この年／この週／この月／この期間）
  - 🏢 **企業×月（業務管理シートと同じ形）は `renderScheduleCoGrid(area, range)` の1箇所だけ**（ボタンは［🏢 企業×月］＝ view `co`）。
    期間は **`SCHED_CO_YEARS`(2) 年ぶん**（いまの年で終わる・前後は1年ずつ）、開いたときは今月のあと `SCHED_CO_AHEAD`(3) か月が見える所まで横に送る
    - 行＝その期間に予定がある企業（企業番号順。絞り込み・種別に従う）／1マスの中は **「日付・種別・状態」ごとに1行**（何名でも1行＝「3名」）
    - 色は **`SCHED_CO_CELL` の1箇所**（実施済＝白／日付ありの予定＝薄い黄／日付未定＝黄）。状態は `_schedCoKind()`（`schedIsDone()` を通す）
    - 📌 日付未定は帯と同じく **`_schedUndatedIsMine()` を通す**（自分がメイン・サブ担当の企業のぶんだけ）
    - 1行を押す＝ `openSchedCoCell()`（1件ならその予定・何件かなら一覧）／空いたマス＝ `openScheduleModalPreset(null, 企業, 月の1日)`
      - 何件かの一覧は**行ごとに［✏️ 編集］［🗑 削除］**がある（日付未定のいらなくなった予定をその場で消せる）。消すのは **`deleteSchedule()` の1箇所**（`schedCoCellDelete()` はそれを呼んで、消せたら一覧を閉じるだけ＝ 消すと企業×月が描き直されて一覧の行の対応が変わるため）。
        `deleteSchedule()` は**消したかどうか（true／false）を返す**（確認でやめたときは一覧をそのまま残す）
      - ☑ **一覧の行ごとのチェックで一括削除もできる**（［すべて選択］／［🗑 選んだ予定を削除］＝ `schedCoCellBulkDelete()` の1箇所。確認は1回だけ・`id=in.(…)` で1回の DELETE → `_schedAfterChange()`。状態の数え直しは `schedCoCellSyncSel()`）
    - ⚠️ 上の説明は左に貼り付ける＝ **外側の箱を `width:max-content` にしてから** `position:sticky;left:0`（しないと説明も横に流れる）
- 🔽 **カレンダーの上の3つ（種別ごとの件数・📌 日付未定・社内カレンダーの休み）は最初たたんだ1行（`#schedFoldBar`）。出し入れは `renderSchedFoldBar()` の1箇所だけ**
  （状態は `_schedFold`＝覚えない。画面を開くたびにたたむ＝ `buildSupportSchedulesScreen()` で戻す）。押すと `toggleSchedFold(k)`
  - 呼ぶのは `renderScheduleLegend()` の最後＝ どの表示（週・月・年・企業×月）でも必ず通る（⚠️ 週表示の「該当する人材がありません」で返るところでも凡例を呼んでいる）
  - 件数の合計は `_schedLegendTotal`、日付未定の数は `_schedUndatedList()`（帯の `_schedUndatedBandHtml()` と同じ一覧）。0件なら日付未定のボタンは出さない
  - ⚠️ 中身（`_schedCalOffNote()` / `_schedUndatedBandHtml()` / `#scheduleLegend`）をカレンダーの中（`scheduleCalArea`）に戻さないこと
- 📅 **社内の「年間カレンダー」の休みを、支援カレンダーにも出す。**
  **読むのは `loadCalDays()` の1箇所だけ**で、`company_calendars` の
  `days`（日付ごとの区分）と `holidays`（◇祝日）の**両方**を見る。
  その日が休みかは **`calDayOff(ymd)` の1箇所**、色は **`_calOffStyle()`**＝
  `CAL_DAY_KINDS` をそのまま使うので**年間カレンダーと必ず同じ色**になる
  - 年・月・週のどの表示にも出る。凡例は **`_schedCalOffNote()` の1箇所**
    （その年度が未登録のときは「まだ登録されていません」と出す）
  - 読み込みは `loadSupportSchedules()` の中で1回（`_calDayMap` に持つ）
- カレンダーの上の凡例は `renderScheduleLegend()`。**表示中の期間（年／週／月）の件数を種別ごとに出す**。
  数え方は `_schedPassCommon()`（企業・人材・担当・フリーワード）＋ `_schedInRange()` で、
  **種別の絞り込みだけは外して数える**（何件あるか分からなくなるため）。
  凡例を押すと `setScheduleTypeFilter()` でその種別だけに絞れ、
  下に `renderScheduleTypeList()` が「その種別の人材・企業」の一覧を出す（行を押すとその予定が開く）
- マイページの支援カレンダーも同じ数え方だが、**自分がメイン／サブ担当のぶんだけ**
- 「📍 今日」（`schedCalThis`）は期間を今日に戻すだけでなく、`_schedScrollToToday()` が
  **今日の列（月表示は `.sched-today-cell`）まで横スクロールして光らせる**。
  すでに今日の週を見ていると押しても変化が無く「効いていない」ように見えるため、合図は必ず出す
- **［📖 使い方］は画面の右上**（`SCREENS` のツールバー）。中身は `openScheduleGuide()` で、
  **説明の文章と図は `SCHED_GUIDE_PURPOSE` / `SCHED_GUIDE_LINKS` / `SCHED_GUIDE_LINKS_OTHER` /
  `SCHED_GUIDE_TIPS` / `_schedGuideSvg()` の1箇所だけ**。
  `SCHED_GUIDE_LINKS` は **`SCHED_WORKER_FIELDS` と対になる説明**なので、向こうを直したらここも直す
- **サイドバーの赤いバッジは出さない**（何の件数か分かりにくかったため。
  `updateSupportScheduleBadge` / `refreshSupportScheduleBadge` は空の関数として残してある）

#### 📜 外国人材の【支援履歴】タブ

- 中身は **`support_schedules` の同じ行**（別テーブルを作らない）。
  `loadWorkerHistory` → `renderWorkerHistory` で、並べ替え・絞り込みだけを付けたもの
- 行ごとに ✏️（`openScheduleModal`）と **🗑（`deleteWorkerHistory()` の1箇所）**
  - ⚠️ **論理削除ではなく行ごと消える**（`support_schedules` を DELETE する）。
    **消す前に必ず2回たずねる**（`_confirmDeleteTwice()`）
  - 確認の文には「📅 支援スケジュールからも消えること」と、
    **人材情報【8. 支援情報】の日付と面談記録（`company_meetings`）は消えないこと**を書く
    （別のものなので、必要ならそれぞれの画面から消してもらう）
  - 消したあとは、開いている支援スケジュールのカレンダーと人材の予定一覧も取り直す

#### ✍️ 確認書の電子サインのリマインド（事前ガイダンス／生活オリエンテーション）

- 予定の種別に **事前ガイダンス**・**生活オリエンテーション**をえらぶと、種別のすぐ下に
  「✍️ 電子サインもお願いします！」の枠が出て、**えらんだ人材が1行ずつ**並ぶ
- **種別 → 確認書の様式の対応は `SCHED_SIGN_TASKS` の1箇所だけ**
  （事前ガイダンス → 5-9号＝記録簿 no.4 ／ 生活オリエンテーション → 5-8号＝記録簿 no.7）。
  ⚠️ **`sign:true` の様式を足したらここにも足すこと**（`REG_SIGN_ITEMS` と対になる）
- **署名の状態は `_schedSignStateOf()` の1箇所**（`none` 未発行／`wait` ⏳ 署名待ち／`done` ✍️ 署名済み）。
  見た目は **`SCHED_SIGN_STATES` の1箇所**
  - ⚠️ **署名ずみかどうかは `signed_at` で見る**（`signature` は画像なので引くと重い）
  - ⚠️ 無効にしたリンクは**「未発行」と同じ扱い**（出し直せるようにするため）
  - 引くのは **`_loadSchedSignState(no, ids)` の1箇所**＝ **1回のGETで全員ぶん**。
    同じ人に何本かあれば**いちばん新しい1件**だけを見る
- 枠を出すのは **`renderSchedSignRemind()` の1箇所**（種別を変えたとき・人材を選び直したとき・
  保存したあとに呼ぶ）。枠の色は**その種別の色**（`SCHEDULE_EVENT_TYPES`）にそろえる
- ［✍️ ◯号をひらく］は **`openSchedSignDoc(no, workerId)` の1箇所**＝
  記録簿の画面へ移って、**その人材の記録があればそれを、無ければ人材を入れた新規**の記入フォームを開く
  - ⚠️ **署名リンクは記録を保存してからでないと発行できない**（`createRegSignLink` が `record_id` を要る）。
    新規で開いたときはトーストでその旨を知らせる
  - ⚠️ 予定の入力が未保存のときは確認してから移る（`_manualSave['scheduleModal'].dirty`）
- 🔔 **予定日が過ぎてもまだ署名がとどいていない人材**のお知らせ＝
  `loadSignTodos()` → `updateSignAlerts()`（サイドバー `signAlerts` ／ マイページ `mySignAlerts`）。
  一覧は `openSignTodoList()`
  - **同じ人材・同じ様式は、いちばん新しい予定1件だけ**にする（何度も面談していても1行）
  - 出す相手は**自分の担当ぶんだけ**＝ 担当の判定は面談記録の記入待ちと同じ
    **`_meetingTodoIsMine()` を使い回す**（判定を2つ持たない）
  - 担当マークは **GLT**（`ALERT_OWNER_OF` の `signTodo`）
  - 読み込むのは面談記録の記入待ちと同じ3か所（起動時・マイページ・記録を直したとき）
  - 🔕 **いまは出していない。出す・出さないは `SIGN_TODO_ALERT_ON` の1箇所だけ**（`false`）。
    電子サインはこれから始めるので、**過去の予定がまとめて残って160名を超えていた**ため。
    `loadSignTodos()` と `_signTodoMine()` の先頭で見るので、`true` に戻すだけで元どおり出る。
    ⚠️ **予定モーダルのリマインドと【✍️ 署名リンク】タブは止めていない**（お知らせだけ）

#### 🔁 支援スケジュール ⇄ 人材情報 の自動反映

- **対応表は `SCHED_WORKER_FIELDS` の1箇所だけ**（種別 → 人材の日付の列／担当の列）。
  **どちらで入れても、もう片方に入る**

  | 予定の種別 | 人材情報【8. 支援情報】 |
  |---|---|
  | `pre_guidance` 事前ガイダンス | 事前ガイダンス実施日／実施担当名 |
  | `life_orientation` 生活オリエンテーション | オリエンテーション実施日／実施担当 |
  | `entry` 入国（上陸日） | 入国：出迎え日（上陸日）／担当者名 |
  | `final_return` 本帰国（出国日） | 出国：見送り日（出国日）／担当者名 |
  | `temp_return` 一時帰国 | 一時帰国日（`return_home_date`。担当の欄は無い） |
  | `reentry` 再入国 | 再入国日（`return_jp_date`。担当の欄は無い） |

- 予定 → 人材は **`_syncScheduleToWorker()` の1箇所**（`saveSchedule` から呼ぶ）。
  人材 → 予定は **`_syncWorkerToSchedules()` の1箇所**（`saveWorker` から呼ぶ。
  同じ人材・同じ種別の予定があれば日付を書き替え、無ければ作る）
- **`staff` が `null` の種別（一時帰国・再入国）は日付だけ写す**（担当の列が人材情報に無いため）。
  ここを見落とすと `patch[null]` を書いて保存が落ちる
- 種別を足すときは **`SCHED_WORKER_FIELDS` と `SCHED_GUIDE_LINKS`（使い方の説明）をセットで**直す

### 📅 面談記録（所属機関と外国人材で共通 ／ `company_meetings`）

- **入口は2つ、実体は1つ**＝ 所属機関詳細の【📅 面談記録】タブと、外国人材詳細の【🗒️ 面談記録】タブ。
  **どちらから入れても `company_meetings` の同じ行**になる（別テーブルを作らない）
  - 所属機関側 … その企業の記録（`company_id`）
  - 外国人材側 … 参加外国人材にその人材が入っている記録（`worker_ids=cs.["<id>"]`）
  - 記入フォームは**ポップアップ1つを共用**（`openMeetingForm(m, {companyId, workerId})`）。
    人材から開くとその人材が最初から選ばれている
  - **1記録＝1人材**（支援カレンダーの予定が1人材なので、それと1対1にする）。
    フォームの人材は**ラジオで1名**。⚠️ ただし**以前の入れ方で複数人が入っている記録**は
    今までどおりチェックボックスで直せる（**判定は `openMeetingForm` の `_multi` の1箇所**）。
    この互換の道は残してあるが、**過去の合同記録（40件・のべ162名）は
    ver.20260831.351 で1名ずつに分割済み**（相談内容・対応結果は全員にそのままコピー）。
    元に戻せるよう `company_meetings_split_backup`（分割前の `worker_ids` / `schedule_id`）を残してある
  - **保存すると「▶ 次の人材を記録する」**が出て、共通項目（項目・年度・期間・面談日・実施方法・
    面談相手・対応者）を引き継いだ空のフォームが開く。**引き継ぐ中身は `_meetingCarry` の1箇所**。
    同じ日の記録がもう入っている人材には ✔ を出す（`_meetingDoneWorkerIds()`）
  - ⚠️ **保存したあとの一覧の取り直し（`_meetingAfterChange`）は待たない。**
    先に `showLoading(false)` を呼んでから確認のダイアログを出す
    （待つと「読み込み中」が出たままになり、［▶ 次の人材を記録する］が押せなくなる）
  - 描くのは **`renderMeetingList(side)` の1箇所**（`side` は `co`＝所属機関 / `wk`＝外国人材）。
    保存・削除のあとの取り直しは `_meetingAfterChange()`（開いているほうを両方とも取り直す）
- **項目（種類）と、その項目で出す欄は `MEETING_KINDS` の1箇所だけ**
  （📅 定期面談 ／ 💬 随時相談 ／ 🗒️ その他）。`fields` に書いた欄だけがフォームに出る
  （出し入れするのは `mfg_<名前>` の入れ物。切り替えは `renderMeetingKindFields()`）
  - **その他は項目名を書ける**（`kind_other`）。旧「やり取りの記録」の 電話・チャット等はここに入っている
  - **定期面談だけ 年度・期間・実施方法・面談相手 が出る**。随時相談・その他は
    **年度・期間を日付から自動で入れる**（`_meetingFyQ()` の1箇所。4月はじまり）
- 欄は 項目・年度・期間・面談日・**実施方法**・面談相手（企業担当者）・参加外国人材・
  **対応者の氏名**・**相談内容**・**対応結果**

  | 画面の名前 | 列 |
  |---|---|
  | 相談内容（旧・詳細メモ） | `memo`（**列名は変えない**。過去の記録がそのまま出るように） |
  | 対応結果 | `result_memo` |
  | 対応者の氏名 | `staff_name` |
  | 項目 ／ 項目名（その他） | `kind` / `kind_other` |
  | 実施方法 | `event_method`（`support_schedules` と同じ値） |
  | 支援カレンダーの予定 | `schedule_id` |

- ⚠️ 旧・外国人材の「やり取りの記録」（`workers.contact_log`）は**面談記録に移した**。
  列は消していない（保存でつぶさないよう `wf_contact_log` に元の値を持ち回るだけ）。
  Excel からの貼り付け取り込み（`importContactLogFromText`）は、
  **company_meetings に面談記録として入れる**（項目が合わなければ【その他】＋項目名）
- **実施方法の選択肢は `MEETING_METHODS` の1箇所だけ**（未設定／🖥️ オンライン／🏢 訪問）。
  **支援スケジュールのモーダルも同じものを使う**（`meetingMethodOptionsHtml()`）

#### 📆 支援カレンダー（定期面談）との連携

- **支援カレンダーで［定期面談］を選ぶと、メモの代わりに「面談記録の相談内容」「面談記録の対応結果」が出る。**
  保存先は予定ではなく **`company_meetings`**（その予定に紐づく1件）＝
  カレンダーから書いても【面談記録】タブから書いても同じ1件になる
  - 書き込むのは **`_saveMeetingFromSchedule()` の1箇所**（記録があれば更新／無ければ作る。
    中身が空のときは作らない）。予定は1人材なので `worker_ids` は1名
  - 逆方向は **`_syncScheduleNotes()` の1箇所**（面談記録を保存したら予定の `notes` もそろえる）。
    `notes` はカレンダー上の表示用の写しで、**正は `company_meetings.memo`**
  - 欄の出し入れは `onSchedTypeChange()` の中（メモに書きかけがあれば相談内容へ引き継ぐ）

- 支援カレンダーの **定期面談（`support_schedules.event_type='periodic_meeting'`）は、
  面談記録の一覧にもそのまま出る**。まだ記録が無いものは「📅 予定」の行で、
  ［📝 記録する］（`recordFromSchedule`）を押すと日付・実施方法・担当・人材が入った記入フォームが開く
  - 予定 → 1行に直すのは **`_meetingSchedRow()` の1箇所**。
    **支援カレンダーの「メモ」（`support_schedules.notes`）は面談記録の【相談内容】（`memo`）に入る**
    ＝ 一覧では「📝 支援カレンダーのメモ」として出て、［📝 記録する］でそのまま記入フォームに入る
    （予定の取得SELECTに `notes` を入れておくこと）
  - 記録が入った予定は「📅 予定」を出さず、記録のほうに 🔗 カレンダー を付ける
- **記録が入っているかの判定は `_meetingSchedDone()` の1箇所**
  ＝ その予定に紐づいた記録があり、**対応結果（`result_memo`）が入っていること**
  - ⏰ **記入待ちの印は「📅 予定」の行だけでなく「記録の行」にも出す**＝
    **見るのは `renderMeetingList` の中の `todoIds`（＝バナーの件数 `todo` と同じもの）の1箇所だけ**。
    記録の行には「［✏️ 編集］から【✅ 対応結果】を入れると消えます」の1行も出す
    - > ⚠️ **過去の事故**: 印が「📅 予定」の行にしか出ていなかったので、
      > **相談内容を書いた記録があるのに件数だけ残り**、「記入したのにアラートが消えない」と言われた
      > （記録がある予定は 📅 予定 の行を出さないため、どれが残っているのかも見えなかった）
  - 🗑 **一覧の「📅 予定」の行からも予定を消せる**（［🗑 予定を削除］＝ `deleteSchedule()` の1箇所を通す）。
    ⚠️ 入れ間違えた予定をここから消せないと、**⏰ 記入待ちが消せないまま残る**（実際に残った）
- **予定日から `MEETING_TODO_BIZ_DAYS`(3)営業日たっても対応結果が空＝「⏰ 記入待ち」。
  判定は `_meetingSchedTodo()` の1箇所**
  - **日数を足すのは `_meetingTodoLimit()` の1箇所だけ**（土日を飛ばす。祝日は見ない＝ほかの平日計算と同じ）。
    画面に出す言い方は `MEETING_TODO_DAYS_TEXT`（「3営業日」）
  - ⚠️ **`loadMeetingTodos()` も最後は `_meetingSchedTodo()` を通す**（日付での絞り込みは
    ざっくり7日前までにして、判定は1箇所に寄せる）＝お知らせの件数と一覧が必ず同じになる
  - ⏳ **記入の期限＝面談日（予定日）から `MEETING_TODO_DUE_DAYS`(14)日**。期限は `_meetingTodoDue()`、過ぎたかは
    **`_meetingTodoOver()` の1箇所だけ**（あと何日は `_meetingTodoLeft()`）。一覧の各行に「期限 ◯/◯（あと◯日／◯日超過）」
    （`_meetingTodoDueChip()`）、見出しの【要対応】／【期限超過】と案内の1行は `_meetingTodoTag()` / `_meetingTodoTagText()` /
    `_meetingTodoLine()`＝ **1件でも期限を過ぎていれば【期限超過】で点滅**。一覧は面談日の古い順
    - 🎨 **一覧の行で色を付けるのは【期限超過】の印と［面談記録を開く］だけ**（日付・企業名・人材名・期限内の期限は黒。ボタンに絵文字を付けない）
    - > ⚠️ 以前は 📅 報告書の日付と同じ決め打ちの日付（`MEET_DATE_FIX_DUE`＝9/4）を見ていたので、
      > 10月の面談まで全部【期限超過】と出ていた。**`_meetDue*` を記入待ちに戻さないこと**
- 🚫 **次回（2ヶ月後）の定期面談を自動で作らない。** 次の予定は支援カレンダーから手で入れる
  - > ⚠️ **過去の事故**: 実施済にすると勝手に予定が増えていたので、**だれも入れていない予定が36件**たまり、
    > そのまま ⏰ 記入待ちのお知らせに出ていた（**本帰国した人材にも出続けた**）。
    > `autoCreateNextPeriodicMeeting()` と2つの呼び出しを消し、たまった36件も削除した
    > （どれも面談記録が紐づいていないことを確かめてから消した）
- 🚫 **退職した人材には出さない**＝ `loadMeetingTodos()` が `workerBucket(w) === 'past'` を外す
  （`workers(...)` の embed に `status` / `kmt_support` を入れてある）
- 手で入れた定期面談も、**同じ企業・`MEETING_MATCH_DAYS`(3)日以内の予定があれば自動で結び付ける**
  （`_meetingMatchSchedule()`。これが無いと記入待ちが消えない）
- **担当者へのお知らせ**。数えるのは **`_meetingTodoMine()` の1箇所だけ**
  - **担当かどうかの判定は `_meetingTodoIsMine()` の1箇所**＝ その企業のメイン／サブ担当・
    **人材の担当（`workers.staff`）**・**🙋 お願いされた人**のどれかに自分であること。
    関係のない人には出さない
    - ⚠️ **予定の担当者（`staff_names`）は見ない。** 訪問に同行しただけの人にも出ていたため
      （処理するのはメイン・サブ担当と決めた）。`_meetingTodoStaffText()` も同じ顔ぶれにそろえる

##### 🙋 面談記録の記入をサブ担当にお願いする（委任）

- メイン担当が「この記録はサブ担当に書いてほしい」ときに使う。実体は **`meeting_delegations`**
  （1予定＝1件。`schedule_id` で結び付く）。**作りは 🔁 更新決定の `renewal_delegations` とそろえてある**
- **お願いされた人は自分の担当としてあつかう**（`_meetingTodoIsMine()` の中で**先に**見る）。
  お願いした側の一覧からも**消さない**＝ 🙋 お願い済み として残す（放りっぱなしにしないため）
- お願いすると**その人材のチャットに相手を @メンションして投稿する**（`_meetingPostDelegChat()` の1箇所）
- 入口は一覧の［🙋 お願いする］（`askMeetingDelegate` → `saveMeetingDelegate` ／
  取り消しは `cancelMeetingDelegate`）。相手の選択肢は `workerStaffOptionsHtml()` を共用する
- **引くのは `_meetingDelegOf(scheduleId)` の1箇所だけ**。読み込みは `loadMeetingDelegations()` で、
  `loadMeetingTodos()` の中から一緒に呼ぶ（別に読みにいかない）
- ⚠️ **`SB_SOFT_DELETE_TABLES` に `meeting_delegations` を入れてある**（取り消しは論理削除）

##### 🌐 担当ごとの対応状況（管理者だけ）

- `MEETING_TODO_WATCHERS` の人だけ、一覧の上の［🌐 担当ごとの対応状況を見る］から
  `openMeetingTodoAll()` を開ける（**だれに何件残っているか**を担当ごとにまとめる）
- ⚠️ **数え直さない**＝ `_meetingTodoAll` と `_meetingTodoStaffText()` の組み合わせだけを見るので、
  お知らせの件数・一覧と必ず同じ顔ぶれになる
- 🙋 お願いしてあるぶんは、**お願いされた人のところ**に出す（実際に書く人のところに出す）
- **一覧の1行を作るのは `_meetingTodoRowHtml(s, opt)` の1箇所だけ**（自分のぶんも全体表示も同じ見た目）
- ⚠️ z-index は一覧より上（`#meetingTodoAllModal` 1125 →`#meetingDelegModal` 1130）。
  **`.modal-overlay` の下の1箇所にまとめて書く**
  - **📅 定期面談報告書に必要な日付（配属日・退職日）が空の人材**のお知らせは別もの＝
    `loadMeetDateTodos()` → `updateMeetDateAlerts()`（サイドバー `meetDateAlerts` ／
    マイページ `myMeetDateAlerts`）。押すと `openMeetDateFix('mine')` が開く
    - **出すのは GLT の担当だけ**（営業には出さない）。**判定は `_meetDateFixStaff()` の1箇所**
      ＝ その企業のメイン・サブ・チーム担当と人材の担当のうち、**チームが GLT の人**
    - 人材は**足りないものだけを引く**（退職済で退職日が空／配属日が空）ので、全人材は読まない
    - **処理の期限は `MEET_DATE_FIX_DUE` の1箇所だけ**（いまは `2026-09-04`）。
      曜日は日付から出す（`_meetDateDueText()`）ので、**日付を変えるだけでよい**。
      これが入っているとサイドバーのチップ・マイページ・画面の見出しと案内に
      「【要対応】各担当 ◯月◯日（◯曜日）までに処理してください！」が出て、色が赤系になる。
      **空にすると期限の表示だけ消える**（お知らせ自体は残る）。
      ⚠️ **⏰ 面談記録の記入待ちはこの期限を使わない**（面談日から14日＝ `_meetingTodoOver()`）
    - **期限を過ぎたら赤く点滅する**（アナウンスの未確認と同じ `kmtAnnBlinkRed`）。
      **過ぎたかの判定は `_meetDueOver()` の1箇所だけ**で、見た目を作るのは
      `_meetDueTag()`（【要対応】／【期限超過】の印）・`_meetDueTagText()`（モーダルの見出し用の文字）・
      `_meetDueLine(inline)`（案内の1行。`inline` はお知らせの中に入れるとき）の3つ。
      サイドバーのチップは `_alertChipHtml(..., cls)` の最後の引数に `due-over` を渡す。
      **点滅のCSSは `.due-over` の1箇所**
    - サイドバー・マイページの並びは **📅 報告書の日付 → ⏰ 面談記録の記入待ち**
      （`meetDateAlerts` / `meetingAlerts` の並び順。マイページは `my` 付きの同じ2つ）
  - **`MEETING_TODO_WATCHERS` に書いた人だけは全社ぶんが出る**（いまは ニサ）。
    確認と全員への共有のためで、見出しに「（全体）」、一覧に🙋担当者名が付く（`_meetingTodoStaffText()`）。
    やめるときはこの配列を空にする
  - 出る場所は3つ＝ サイドバー `meetingAlerts` ／ マイページ `myMeetingAlerts`
    （どちらも `updateMeetingAlerts()`）／ 面談記録の一覧の上のバナー（`renderMeetingList`）
  - ブラウザ通知は `_meetingNotify()`。**同じ日に何度も出さない**（`localStorage` に日付を覚える）
  - 元データを取るのは `loadMeetingTodos()`（起動時とマイページを開いたとき、記録を直したとき）

- **対応者の選択肢を作るのは `meetingStaffOptionsHtml(cur, companyId)` の1箇所だけ**。並びは
  ① その企業の **メイン担当 → サブ担当**（`main_staff` / `sub_staff`。名簿にいない名前でも先頭に出す）
  ② 続けて **GLT と 営業** のユーザー（①に出したぶんは重ねない）。大房チーム・総務は出さない
  - いまの値が①②のどちらにも無いときは、**その値も選択肢に残す**（担当が変わっても消えないように）
  - 名前の**全角／半角スペースの違いは同じもの**としてあつかう
- 一覧では相談内容と対応結果を **見出しを付けて分けて出す**（どちらが何か分かるように）。
  対応者は面談相手の隣に 🙋 のバッジで出す
- 面談記録は **相談記録書（5-4号）の元データ**になる（下の節）

#### 📂 一覧の見せ方と記入フォームの使い勝手（ver.20260925.2 で取り込んだ改善）

- ⚠️ **見せ方だけを変えた。データ・列・支援カレンダーとのつながり・⏰ 記入待ちの判定は1文字も変えていない**
  （`company_meetings` / `support_schedules` の読み書き、`todoIds`、`_saveMeetingFromSchedule`、
  `_syncScheduleNotes`、`_meetingCarry`、`_meetingMatchSchedule` はそのまま）
- 一覧はフォルダ式（`<details>`）＝ 所属機関 **年度 ▸ 期間 ▸ 人材ごとの要約**／外国人材 **年度 ▸ 期間**
  - `renderMeetingList(side)` は**入れ物（⏰の帯・件数・検索欄・絞り込み）だけ**を描き、
    中身は **`_meetingRenderBody(side)` の1箇所**が描く。
    ⚠️ **検索は中身だけ描き直す**（`_meetingSetQuery`）＝ 検索欄を作り直すと日本語入力が切れる
  - 1件のカードは **`_meetingCardHtml(m, side, todoIds)` の1箇所だけ**
  - 絞り込みのチップは **`MEETING_CHIPS` の1箇所**（すべて／⏰ 記入待ち／📅 予定／`MEETING_KINDS` の項目）
  - 画面の状態（検索・チップ・フォルダの開き閉じ）は `_meetingView` / `_meetingOpen`。
    **別の所属機関・人材を開いたら `_meetingViewFor()` の1箇所が最初に戻す**
  - 既定で開くのは**いちばん新しい期間と ⏰ 記入待ちを含む所だけ**。絞り込み中は全部開く
- 記入フォーム（`openMeetingForm`）
  - 項目はボタン（`_meetingPickKind`）。**保存や欄の出し入れは今までどおり見えない `<select id="mf_kind">` を見る**
  - 入力途中かは **`_meetingDirty` の1箇所**。✕・キャンセル・Esc は `requestCloseMeetingForm()` を通って確認が出る
    （保存のあとは `closeMeetingForm()` を直接呼ぶ）
  - 二重保存は `_meetingSaving` で止める（本体は `_saveMeetingBody()`）。**日付が空なら保存しない**／
    人材が空なら1回たずねる（外国人材の【面談記録】に出なくなるため）
  - 定型の見出しは **`MEETING_MEMO_TEMPLATE` の1箇所**（［＋ 定型］＝ `insertMeetingTemplate()`）
  - 人材が `8` 名を超えるときだけ名前の検索欄を出す（`_meetingWorkerFilter()`。チェック済みの人は常に出す）
- 🟢🟡🔴 **面談後の人材の状態は `company_meetings.worker_status`**（空＝未設定／`ok` 問題なし／`watch` 要注意／`problem` 問題あり）。
  **ラベル・色・名前の色・重さ（`r`）は `MEETING_STATUSES` の1箇所だけ**（読むのは `_meetingCondOf()`）
  - 入れるのは記入フォームの【記録内容】のいちばん上のボタン（`_meetingPickCond` → 隠しの `#mf_cond`）。
    ⚠️ **［▶ 次の人材を記録する］には引き継がない**（人ごとに違うため。`_meetingCarry` に入れない）
  - 人材の行・フォルダの 🔴🟡 の人数は **その入れ物の中でいちばん悪い状態**（同じなら新しいほう）＝ `_meetingWorstCond()` の1箇所
  - 一覧の上の「🔴 問題あり（最新の面談）」は**人材ごとのいちばん新しい記録の状態**で数える（数え方が違うので混ぜない）
  - 絞り込みのチップ `cond`＝要注意以上（`r >= 2`）。検索も状態の名前で引っかかる
- 🚫 **面談記録の一覧・記入フォームの項目には絵文字を付けない**（`MEETING_KINDS` / `MEETING_STATUSES` / `MEETING_METHODS` の `icon` は空）。件数の印は「問題あり 1」「要注意 1」「記入待ち 2」のように文字で出す
- 見た目は **`.mt-*` のCSSの1かたまり**（メインの `<style>` の末尾）。
  ⚠️ `.mt-sec` は `grid-column:1/-1`（フォームの2列をまたぐ見出し。kmt.html の `.full` は `.form-group.full` だけなので）

### 求人ヒアリングフォーム

- `#hearing` のリンクで**ログインなしで開ける**（`initLogin` の先頭で分岐）。外に渡せる
- 送ると `job_progress` に `progress='詳細確認中'` / `source='hearing'` で登録される（🔒 DB の `hearing_submit` を通す）。
  **別テーブルを作らない**（＝「直でKMTシステムに反映」がそのまま成立する）
- 精査もれは求人・候補者アラートの「ヒアリングフォームから届いた未精査の案件」に出る
- **求人管理のツールバーからはボタンを外した**（企業への記入リンクは案件ごとに発行する運用にしたため）。
  いまフォームを開けるのは `#hearing` のリンクだけ。`openHearingForm()` / `copyHearingLink()` は残してある
- **求人LINEグループの「✅ 作成済み」**は `job_progress.line_group_done`（jsonb `{done,at,by}`）。
  判定は **`_lineGroupDone()` の1箇所**で、アラート（`noLine`）も欄の下の表示も同じものを見る。
  グループ名がまだ空でも、押せばアラートから消える（名前は後から入れられる）。「取り消し」で戻せる
- **LINEグループはKMT側では作れない**（LINE基盤は大房側にしかない）。
  `requestJobLineGroup()` が求人チャットに作成依頼を投稿し、作った人が
  求人案件の `line_group_name` に書き戻す運用。募集中なのに空の**紹介案件**はアラートに出る
  （LINEグループは紹介案件だけの話なので、KMT案件はアラートにも入れない）

### 📄 申請記録（1申請＝1行 ／ `visa_applications`）

- ⚠️ **1行＝1申請。人材ではなく「申請」を1件ずつ積み上げる**
  - > ⚠️ **なぜ作り直したか**: 以前は `workers` の `apply_*` の**1組しか持てず**、
    > 更新するたびに上書きされて**前の申請の記録が消えていた**。
    > チームは2019年からスプレッドシートで「1申請＝1行」で積み上げていて、
    > **「申請ごとに時系列で出るからやりやすい」＝好みではなくデータの持ち方の差**だった。
    > 実際 `apply_record_edits` は711行あって中身が入っていたのは24行だけ（3%）＝ほぼ使われていなかった
- **人材とは `worker_id` で結び付く**（人材情報・チャット・アラートと自動でつながる）
- 🔁 **いちばん新しい1件を `workers` に書き戻すのは `_vaSyncToWorker()` の1箇所だけ**＝
  `apply_date` / `apply_type` / `apply_status` / `apply_number`。
  **これまでの画面・更新リマインド・アラートは何も変えずにそのまま動く**
  - ⚠️ **書き戻すのはその人材でいちばん新しい申請日の1件のときだけ**（古い申請を直しても人材は動かない）
  - ⚠️ **書き戻すのは、いま直した欄だけ**（`_vaSyncToWorker(r, changed)`。新規の申請記録だけ全部）。ステータス・在留期限・特例期間・在留カード番号（`VA_SYNC_STATUS_KEYS`）を直していなければ申請ステータスは書かない
    > ⚠️ **過去の事故**（2026/11）: 対応日のスタンプ・追跡番号など、どの欄を直しても申請記録のステータスを書き戻していたので、
    > 人材情報で【申請予定なし】にした人材が【発行待ち】【発行完了】に戻っていた（9/16 のシート取込のぶんも含めて96名。11/19 に【申請予定なし】へ直した）
  - 🔁 **逆向き（人材 → 申請記録）は `_saveWorkerStatusToApplication()` の1箇所だけ**＝ 人材情報で申請ステータスを変えて保存したら、進行中の申請記録（いちばん新しい1件）も同じにする。
    申請記録がもう終わっている（`VA_STATUS_END`＝発行完了・入国済み・取り下げ・不許可）ときはさわらない（次の申請で前の記録を書き替えない）。自動で【申請予定なし】に戻るときは選んだ【発行完了】（`_applyPicked`）を渡す
    > ⚠️ **過去の事故**（2026/11・235-003）: 人材で【発行完了】にしても申請記録は【発行待ち】のまま → 申請記録にさわって人材が【発行待ち】に戻る →
    > あとで申請記録を【発行完了】にしても `_vaWorkerGuard` が「人材の在留期限のほうが新しい」で止めて、何も知らせずに終わっていた
  - ⚠️ **`_vaWorkerGuard` が申請ステータスを止めるのは、人材がもう【申請予定なし】（空）のときだけ**。それ以外は書く（発行完了・入国済みで在留期限が8か月以上先なら、保存と同じきまりで【申請予定なし】にする）。
    書いたとき・止めたときは必ずトーストで知らせる（黙って終わらせない）
  - 🪪 ステータスが **発行完了・入国済み**になったときだけ、在留期限・特例期間・在留カード番号も人材へ入れる
    （＝ 更新リマインドが自動で消える）
  - ⚠️ **申請記録の「在留期限」は申請したときの期限（古い期限）。人材の日付を古くしない＝ 決めるのは `_vaWorkerGuard(r, w)` の1箇所だけ**
    （書き戻す前に人材をDBから読み直す）。人材の在留期限・特例期間のほうが新しければ書かない／人材の在留期限が申請記録より新しい
    （＝もう新しい在留カードが入っている）ときは申請ステータス・在留カード番号も書かない（自動初期化の【申請予定なし】を戻さない）。
    在留カード番号は `workers.residence_card` に書く（`residence_card_no` は申請記録の列）
    > ⚠️ **過去の事故**（2026/10）: 発行完了の申請記録の古い在留期限で書き戻していたので、人材で新しい在留期限を入れて保存したあと
    > 申請記録の欄（対応日のスタンプなど）をさわるたびに、在留期限が古い日付に・申請ステータスが【発行完了】に戻っていた（7名。10/29 にDBを直した）
  - 発行完了・入国済みのチャットの自動投稿は、自動初期化の**前**のステータス（`_applyPicked`）で出す
  - 発行完了の欄（`panel_new_*`）に書いて［入力完了 → 在留情報に転記］を押し忘れても、`saveWorker` の先頭で `applyNewResidenceInfo()` を呼ぶ。
    説明は `APPLY_DONE_HINT`（発行完了の欄）／`VA_EXPIRY_NOTE`（申請記録の記入フォームの在留期限。`VA_FORM_FIELDS` の `note`）
- **選択肢は一かたまりの1箇所だけ**

  | const | 中身 |
  |---|---|
  | `VA_TYPES` | 認定／変更／更新／特活／特活→特定技能／特活更新／2号申請／2号特活（**8種**）。`wt` が `workers.apply_type`（認定/変更/更新）への読み替え |
  | `VA_STATUSES` | ⚠️ **`workers.apply_status` とまったく同じ言葉**（読み替えを持たない）。シートの言い方は `VA_STATUS_ALIAS` で取り込みのときだけ直す |
  | `VA_SITUATIONS` / `VA_RECEIVE` / `VA_CHAT` / `VA_MLIT` | 状況／受け取り方法／チャット／国交省 |
  | `VA_DONE_SITUATIONS` ＋ `VA_CLOSED_STATUSES` | ✅ 完了の枠に移る条件（**判定は `_vaBucket(r)` の1箇所**） |
  | `VA_STEPS` | 🖊️ 日付＋担当者のスタンプ（預り証 stock共有／預かり証 企業へ／在カパ 依頼連絡） |

- **列は `VA_COLS_DEF()` の1箇所だけ**（`k`／`l` 見出し／`w` 幅／`v` 表示／`s` くらべる値／
  `edit` その場で直せる種類／`step` スタンプ）。**列を足せば見出しの並べ替えもそのまま付いてくる**
- 🖊️ **スタンプは押すだけで「今日＋自分の名前」**（`vaStamp()`）＝
  シートの「4/23新宅」と同じ。手で打たせない
  - ⚠️ **すでに入っているところを押したときは1回たずねる**（押し間違いで消さないため。実際に頼まれた）＝
    **`_vaStampAsk()` の1箇所**（［やめる］が既定／［今日の日付と自分の名前で入れ直す］／［取り消す（空にする）］）。
    空のところは今までどおり押すだけで入る
  - **【対応日】もスタンプ**（`VA_STEP_HANDLE` ＝ `handle_date` ＋ `handle_by`）。列名がほかと違うので、
    **日付と名前を入れる列を引くのは `_vaStepKeys(k)` の1箇所だけ**（`at` / `by` を書けばその列、無ければ `<k>_at` / `<k>_by`）
  - 🚫 **使っていない列は一覧から外す＝ `VA_STEPS` に `off:true`**（いまは 預り証 stock共有）。
    **国交省（`mlit`）も一覧と記入フォームから外した**。どちらも**列と値は残してある**
- 📐 **一覧の文字の大きさは `VA_FS` の1箇所**（幅は `VA_COLS_DEF()` の `w`）。見出しは2行まで折り返す
- 📌 **見出しの行は表の枠（`#vaTableWrap`）の上に貼り付く**。枠の高さを画面の下まで合わせるのは **`_vaFitTable()` の1箇所**
  ＝ 枠の中だけが上下左右にスクロールするので、**横のスクロールバーがいつも画面の下に見える**（いちばん下まで行かなくても横に動かせる）
  - ⚠️ 描き直す（スタンプ・検索など）ときは**枠のスクロール位置を控えて戻す**（`renderApplyRecords` の中。戻さないと押すたびに左上へ飛ぶ）
- ↔ **表の上にも横スクロールのつまみと ◀ ▶**（`#vaHScrollBar`。支援委託費と同じ `bindHScrollBar()` を使う）＝ 下まで行かなくても左右に動かせる。
  ◀ ▶ は `vaHScrollStep()`（表の幅の6割ずつ）。横にあふれていないときは出さない
- 📐 **表の幅（いちばん狭いとき）は列の幅から出す＝ `_vaTableMinW(cols)` の1箇所**（`VA_OP_W` / `VA_GAP` / `VA_PAD_X` を足す）。
  ⚠️ 決め打ちの数字にしない＝ 列の合計がそれより広いと、見出しの紺の帯と行の白地が途中で切れて右端（備考）だけはみ出す（実際に切れた）
- ⛶ 全画面は申請記録だけのものではなく、**どの画面も共通の `setKmtFull()`**（下の「⛶ 全画面」の節）
- 💾 **その場で直したら自動保存**（`VA_AUTOSAVE_MS`(1200)ms 後）。
  **書き込むのは `saveVaRow()` の1箇所だけ**で、未保存ぶんは `_vaDirty`（id → 直した中身）。
  画面を移るときは `flushVaSaves()` が先に書き込む（**確認は出さない**＝自動保存なので）
- 🗓 **特例期間＝在留期限＋`VA_TOKUREI_MONTHS`(2)ヶ月。計算は `vaTokureiOf()` の1箇所だけ**
- ➕ **記入フォームの項目は `VA_FORM_FIELDS` の1箇所だけ**。
  **人材を選ぶと空いている欄だけ自動で入る**（`vaFormPickWorker()` の1箇所＝
  企業・企業番号・国籍・業種・在留期限・特例期間・企業担当（メイン）・書類担当（サブ））
  - ⚠️ **新規で作ったら `_vaEditId` に id を覚える**（続けて保存したときに二重に登録しないため）
- 🏢👤 **人材を選ぶ前に企業を選ぶ。選択肢を作るのは `_vaCoOptionsHtml()` / `_vaWkOptionsHtml(coId)` の2つだけ**
  （いま選んでいる企業と検索の文字は **`_vaPick`（`co` / `coQ` / `wkQ`）の1箇所**に持つ）
  - 企業を選び直すと人材はその企業のぶんだけになり、選択と検索の文字は外す（`onVaCompanyChange()`）
  - **企業を選ばずに人材を先に選んだときは、企業の欄もその人材の企業に合わせる**
    （`vaFormPickWorker()` の中の1箇所。一覧に無ければ検索を解除してから入れ直す）
  - 🔍 **検索は `<select>` の中身だけを入れ替える**（`setVaCoSearch()` / `setVaWkSearch()`）。
    ⚠️ 検索欄そのものを作り直さない＝**1文字入れただけでフォーカスが外れて続けて打てない**
    （求人の【👥 候補者リスト】の検索と同じ考え方）
  - ⚠️ **`allCompanies` は起動直後はまだ空**のことがある。`openVaForm()` は
    `ensureCompaniesLoaded()` を待ってから企業の欄だけ作り直す
- 上のタブは3つ＝ ⏳ 進行中 ／ ✅ 完了 ／ 🗂 すべて（`_vaUI.bucket`）。
  **既定は進行中だけ**＝ 終わった申請が一覧から消えるので「いま処理するもの」だけが並ぶ
  （以前は申請ステータスが「申請予定なし」以外の人材を全部出していて209件になり、ずっと増え続けていた）
- 👤 **人材モーダルの「受け取り方法／チャット／状況」は、その人材のいちばん新しい申請を見る**
  （`_syncWorkerApplyToForm()` / `_saveWorkerApplyFields()`。`_vaWorkerLatest` の1件だけを書き替える）
- 📥 **シートの「KMT(新)申請記録」タブ 318件は `source='sheet_import'` で取り込み済み**
  （2026/02〜2026/09/11。氏名で人材と突き合わせ＝316件が紐付き）
  - ⚠️ **Google Drive の `read_file_content`（テキスト読み取り）はタブの途中で打ち切られる。**
    このタブは実際 319行あるのに **136行しか返らず**、2026/04〜09 のぶんがまるごと抜けていた
    （件数が変わらないので気づけなかった。実際に起きた）。
    **シートを全部読むときは `download_file_content` で xlsx を落として openpyxl で読むこと**
  - ⚠️ **氏名は人材側にニックネーム・【２号】が付いている**（`PANMEE NAWIN（ナーウィン）`）。
    突き合わせは **カッコ以降を落とし・空白を無視し・大文字にそろえてから**、
    **1人に決まるときだけ**紐付ける（同姓同名が実際にいる）
  - ⚠️ 同じ申請番号に2名入っていることがある（**同時申請**。`東オンCV26015499`）ので、
    一意は `(apply_number, worker_name)` にしてある。**`apply_number` 単独で一意にしない**

### 🔁 更新状況ステータス

- **選択肢・並び・色・説明・月の見出しの件数チップは `REN_STATUSES` の1箇所だけ**。
  人材詳細の選択欄／更新リストの絞り込み（`REN_STATUS_OPTIONS`）／バッジの色（`REN_STATUS_COLORS`）／
  月の見出しの内訳が、ここから作られるので同時に追従する
  - `old:true` … いまは選ばせない古い値（すでに入っているぶんを残すために持っている。
    絞り込みでは【旧ステータス】に出る）
  - `chip` … 月の見出しに件数を出すもの（書いたものだけ出る）
- **前の名前の読み替えは `REN_STATUS_ALIAS` / `_renStatusNorm()` の1箇所だけ**
  （`更新決定`→`更新決定（通常）` ／ `優先度高め`→`更新決定（優先度高め）`）。
  DBは移行済みだが、取りこぼしがあってもバッジ・件数・絞り込み・選択欄で新しい名前になる
- **名前を変えるときは `workers.renewal_status` の移行も一緒にやること**
  （表示だけ変えると、絞り込みの件数と一覧が食い違う）
- `decide:true` … 更新決定チェックの［決定］ボタンに出すもの（5つ）。
  申請依頼済み・完了は決定の対象ではないので付けていない
  - 🎓 **更新決定（6年目）** … 5年満了のあと、通算6年目の更新をする人。
    `REN_APPROVAL_MATRIX` と `REN_APPLY_LATE_FROM` にも入れてあるので、
    決定ずみからの変更は承認が要り、⏰ 申請依頼まちにも出る

#### 🔁 更新状況リストの【更新確認が必要】

- ［🔁 更新確認が必要］（`#renNeedCheck`）を入れると、**更新の確認が要らない人材を一覧から外す**。
  **外すきまりは `REN_NEED_CHECK_EXCLUDE_STATUS` ＋ `_renNeedCheck(w)` の1箇所だけ**（いまは在籍ステータスが【配属前】）。
  外すものを増やすときはこの配列に足すだけ
- ⚠️ **更新状況のタブを開くたびに［🔁 更新確認が必要］［📅 月ごと表示］にチェックを入れた状態から始める**
  （`switchWorkersScreenTab('renewal')` の中の1箇所。開いたあとは外せる）
- ⚠️ これは**一覧の絞り込みだけ**。🔁 更新決定の対象（`_renCycleTargets`）には掛けていない
- 📏 **絞り込みの行（`.ren-filter-row`）は常に1行**（`flex-wrap:nowrap`）。並びは
  **検索 →［🔁 更新確認が必要］→［📅 月ごと表示］→ 今月の更新決定 → 流れ → ステータス → 企業 → 在留資格 → メイン → サブ → 件数**
  - 狭い画面では選択欄が縮む。`@media(max-width:1500px)` で余白と文字を詰め、`1250px` 以下は
    ［今月の更新決定］［流れ］を絵文字だけにする（`.rf-tx` を隠す）。**2つのチェックの文字は消さない**
  - ⚠️ **行に `overflow-x:auto` を付けない**＝ ステータスの選択パネル（`.ren-msel-panel`）が切れて見えなくなる

#### 📢 更新リストの月の見出しの【決定依頼状況】

- 🎨 **月の見出しのチップの色は `REN_MCHIP_BG` の1色だけ**（ステータス・在留資格・決定依頼状況・担当ごと）。**【要確認】だけ `REN_MCHIP_KEEP` で元の色**（色が多くて見づらいと言われた）

- ［📅 月ごと表示］の見出しの右端（もとの「リスト決定日」の場所）。**作るのは `_renMonthReqHtml(expYm)` の1箇所だけ**
- 見出しの月は**在留期限の月**なので、回（依頼の月）は `_renYmAdd(expYm, -REN_TARGET_MONTHS_AHEAD)`
- 出すのは［📋 依頼の履歴と対応状況］の1回ぶんと同じ＝ 依頼済み だれ／いつ・期限・決定 ◯/◯名・
  担当ごとの「決定ずみ/受け持ち」（全員決まった担当は ✅）・🙋 お願いの件数。押すと `openRenCycleHistory()`
- ⚠️ **数え直さない**＝ 担当ごとは `_renStaffProgress()`、全体は `_renCycleTargets` / `_renCycleUndecided` を見る
  （お知らせ・更新決定の一覧・依頼の履歴と必ず同じ数になる）
- 「リスト決定日」（`renewal_month_meta.decided_date`）は画面から外した。**列と値は残してある**

#### 📌 更新リストの上を貼り付ける

- タブの行（`#wsTabsBar`）→ 絞り込みの行（`#renStickyBar`）→ 一覧の見出し行（`.ren-sticky`）の
  3段を重ねて貼り付ける。**位置と高さを測るのは `_renStickTop()` の1箇所だけ**
  （`.topbar` と各行の高さから出すので、絞り込みが折り返しても崩れない）
- `#renTableArea` に `max-height` を入れて**一覧の中だけが縦にスクロール**する形にしてある。
  こうしないと、見出し行の `position:sticky` が画面ではなく箱に対して効いてしまう
- 「すべて開く／閉じる」と見出し行は**`.ren-sticky` の1つの箱にまとめて**貼り付ける
  （別々にすると重なる位置を2つ計算することになる）
- 描き直したあと（`renderRenewalList` の最後）とタブを開いたとき、`resize` のときに測り直す

#### 📝 更新決定のしくみ（チェック → 決定 → 承認 → チャット → 毎月のサイクル）

- **確認事項（質問・選択肢・出す条件・必須かどうか）は `REN_CHECK_ITEMS` の1箇所だけ。**
  `when` を書いた欄はその条件のときだけ出て、出ていない欄は未入力に数えない（`_renCheckVisible`）
  - 実体は **`renewal_checks`**（人材 × 対象月で1件）。対象月を決めるのは **`_renTargetYm(w)` の1箇所**
    ＝ 在留期限の `REN_TARGET_MONTHS_AHEAD`(4) か月前の月
  - ⚠️ **開くときは在留期限が入っている人材の行を必ず使う**（`openRenewalCheck` の先頭で、
    `allWorkers` の行に `visa_expiry` が無ければ取り直す）。
    画面によっては `allWorkers` が軽いSELECTで上書きされていて、そのまま対象月を出すと
    **空になり、別のシートとして保存されてしまう**（`target_ym=''` のシートが4件できていた）
  - 📋 **前回のシートを引き継ぐ。** その対象月のシートが無ければ、
    **その人材のいちばん新しいシート1件**（前の回ぶん／対象月が空のまま保存されたぶん）を
    そのまま流し込む（`_renCheck.carried`）。
    - **引き継いだときは `id` を持たない＝保存すると今回のぶんとして新しく作る**
      （前回のシートは書き替えない）
    - **引き継いだことは必ず画面に出す**（どの回のだれの記入かを緑の帯で出す）。
      黙って前の内容が入っていると、今回確認したものと見分けがつかない
  - **退職予定日・一時帰国日・5年満了は人材情報にも書き戻す**
    （対応は **`REN_CHECK_TO_WORKER` の1箇所**＝
    `resign_expected_date`→`expected_leave_date` / `temp_return_date`→`return_home_date` /
    `temp_return_back_date`→`return_jp_date` / `y5_expiry`→`tg2_expiry` / `y5_status`→`tg2_status`）。
    欄とチェックシートが必ず同じものを指すようにするため。
    **開いたときは空の欄だけ人材情報から持ってくる**（`openRenewalCheck`）
  - ⚠️ **同じ人材・同じ対象月のシートは1件だけ**（`worker_id` + `target_ym` が一意）。
    保存（`saveRenewalCheck`）は**すでにある行を PATCH で書き替える**。
    いつも POST していると2回目の保存が
    「duplicate key value violates unique constraint」で落ちる（実際に落ちた）。
    まだ無いときの POST にも **`?on_conflict=worker_id,target_ym` を必ず付ける**
    （付けないと id のほうで重複を見るので同じエラーになる）
  - 🔁 **更新ステータスは「選ぶ」と「反映する」を分ける。**
    ボタンは選ぶだけ（`renRcPickStatus()`。選んだ値は `_renCheck.pickStatus` の1つだけ／
    もう一度押すと解除）で、**書き込むのは［💾 保存］＝`saveRenewalCheckAll()` のときだけ**。
    押し間違いをそのまま反映しないため。選んでいるものは**その色で塗って ✓** を付ける
    （塗っていないものは白地に色枠）＝どれを選んでいるかがひと目で分かる
  - 記入できるのは**メイン／サブ担当と管理者**（`_renCheckCanEdit()` の1箇所）
  - **①ステータスを先に選び → ②確認事項を記入 → ③［💾 保存］で反映**の順。
    ステータスのボタンは**記入がすんでいなくても押せる**（先に選ぶ順番なので）。
    記入もれがあると保存しても反映しない（`decideRenewalFromCheck` が止める）
  - ⚠️ **ステータスを選ばないまま［💾 保存］したときに、黙って終わらせないこと。**
    以前は `saveRenewalCheckAll` が `if (!change) { … return; }` で**何も知らせずに返していた**ので、
    確認事項だけが `renewal_checks` に入り、`workers.renewal_status` は空のまま＝
    **決めたつもりなのに更新リストから消えない**（実際に FATAH さん・FIRMAN さんで起きた。
    `renewal_status_log` も `renewal_status_requests` も0件だったので、押されていないと分かった）。
    いまは**まだ一度も決まっていない人材**（`renewal_status` が空）のとき、
    ① チェックシートに赤い注意書きを出す ② 保存ボタンを［💾 保存（ステータス未選択）］にする
    ③ 保存の前に `askChoice` でたずねる（［① ステータスを選ぶ（戻る）］／［確認事項だけ保存する］）
    ④ 確認事項だけ保存したときはトーストで知らせる、の4つで気づけるようにしてある
  - 🔁 **選んだステータスで、聞く確認事項が変わる。分けるのは `REN_CHECK_ONLY` ＋
    `_renCheckItemsFor(status)` の1箇所だけ**＝【更新なし】のときは
    退職・5年満了まわり（`g:'resign'`）だけを出す。
    **未入力の数（`_renCheckMissing(vals, status)`）も同じものを見る**ので必ず一致する
  - **質問の番号は、いま出ている欄に上から通し**で振る（`renderRenewalCheck` の1箇所）。
    項目に `no` を持たせない＝欄の出し入れと必ず合う
  - 🎓 **本帰国予定・転職予定を選んだら、更新のための確認事項は聞かない**
    （一時帰国・税書類・収入印紙費用）。**`REN_Y5_LEAVE` ＋ `_renY5Leaving(v)` の1箇所だけ**で、
    欄が消えるので未入力にも数えない＝そのまま保存できる
  - 🎓 **2号変更予定のときだけ聞くことは `REN_Y5_2GO*` ＋ `_renY5Is2go(v)` の一かたまりだけ**＝
    2号に変わったあとの支援（引き続きKMT支援／KMT支援終了）→ 引き続きのときだけ委託費用
    （現在と同じ／変更あり）→ 変更ありのときだけ変更の内容（記入欄）
  - 📝 **そのほかのメモは `g:'always'` なのでどのステータスでも出る**
    （更新なしのときも書けるようにするため。`_renCheckItemsFor()` が必ず残す）
  - 🎓 **5年満了は `REN_Y5_PLANS` ＋ `_renIs5y(v)` の2箇所だけ**。
    ［☑ 5年満了］（`type:'check'` ＝ `renRcToggle()`）を押すと、
    5年満了日／5年満了のあとの予定／5年満了状況 が出る。
    ⚠️ **1つめの質問の選択肢に【5年満了】は置かない**（チェックとダブるため）。
    以前そうしていた時期のデータのために `_renIs5y()` は `resign_plan` も見る。
    **5年満了日は8番が空でも `worker5yExpiry()` から入れる**（10番の計算と同じ読み方）
  - 収入印紙費用の負担パターンは **`VISA_FEE_PATTERNS` の1箇所**（下の節）。
    `REN_FEE_PATTERNS` はそこから作るだけ
  - 💴 **【パターンB】＝本人の自己負担のときだけ聞くことは `REN_FEE_SELF` ＋
    `REN_FEE_B_PAY_OK` ＋ `_renFeeSelfAsk(v)` の一かたまりだけ**＝
    ① 本人が希望する在留期間（`STAY_PERIODS_3Y` を使い回す。印紙代が期間で変わるため）
    ② 本人が自分で決済できるか確認済みか ③ 支払いの詳細（任意）
    - パターンの記号は `VISA_FEE_PATTERNS` の `v` と同じ（`REN_FEE_SELF = 'B'`）。
      **パターンを増やすときは `VISA_FEE_PATTERNS` を直すだけでよい**
- 🚫 **更新決定の対象にしない在職ステータスは `REN_EXCLUDE_STATUS` ＋
  `_renExcludedWorker(w)` の1箇所だけ**（`退職済`／`支援機関変更済` の前方一致。
  辞退/キャンセルは `isAlertExcludedWorker()` が見る）。
  更新決定リスト（`_renCycleTargets`）と ⏰ 申請依頼まち（`_renApplyLate`）が同じものを通る
  （退職した人材が更新決定リストに出ていた）
- 🚫 **認定・変更の申請がもう動いている人材は、更新まわりから全部外す。判定は `_renOtherApply(w)` の1箇所だけ**
  ＝ 申請ステータスが入っていて `REN_REMIND_APPLY_IDLE`（申請予定なし・取り下げ・不許可）**以外**、かつ申請種別が `REN_OTHER_APPLY_TYPES`（認定・変更）。
  見るのは 🔁 更新決定の対象（`_renCycleTargets`）／⏰ 申請依頼まち（`_renApplyLate`）／📋 更新リマインド（`_renRemindSkip` はこれを呼ぶだけ）／
  更新状況リストの［🔁 更新確認が必要］（`_renNeedCheck`）の4か所
- 🚫 **更新決定の対象にしない在留資格は `REN_EXCLUDE_VISA` ＋ `_renExcludedVisa(w)` の1箇所だけ**
  （いまは `特定活動`。**前方一致**で見るので「特定活動（就職活動）」のような書き方も拾う）＝
  特定技能1号の更新ではないので、毎月の更新決定にはかけない
  - ⚠️ **見るのは `_renCycleTargets` だけ。⏰ 申請依頼まち（`_renApplyLate`）には掛けない**＝
    すでに【更新決定】が入っている人材は、特定活動でも申請の依頼もれとして出し続ける
  - 繰り越し（`_renIsCarry`）は `REN_CARRY_VISA`＝特定技能1号 しか通さないので、もともと入らない
  - 対象外にしたものは**一覧の上の案内にも出す**（`renderRenewalCycle` の回ごとの見出しの
    ※の1行。文言は `REN_EXCLUDE_VISA` から作る）＝「いるはずの人が出ない」を黙って起こさないため

### 📋 所属機関の【決定報告履歴】タブ（財務情報の左）

- **読むだけの画面**。どのテーブルにも書き込まないので、これまでの機能・紐づきには一切さわらない
- **元データは大房の `intake_requests` の1箇所だけ**（`ofusaFetch` で読む）。
  KMT案件（スプレッドシート送信）も大房のGASを通ってここに入るので、**過去分もこれからの分も同じ一覧**に出る
  - 読む列は **`DR_HIST_COLS` の1箇所**（存在しない列を書くと 400 で落ちる）
  - 企業名は表記ゆれがある（「第一舗道(株)」「第一舗道株式会社」）ので、
    **そろえ方は `_drCoNorm()` の1箇所だけ**（会社の種類・記号・全半角を落とす）。
    大房へは種類を落とした名前で `ilike` して、返ってきたものを `_drCoNorm` で絞り込む
  - 状態の言い換えは **`DR_HIST_STATUS` の1箇所**（pending／registered／rejected）
- 行を押すと中身を確認できる（`openCoDecisionDetail`）。上に**そのときの決定報告の文面**、
  下に受信トレイの中身（**出す項目は `DR_HIST_DETAIL` の1箇所だけ**）
- **文面は `decision_report_log` に控える**（KMT側の新テーブル）。
  **書き込むのは `_saveDecisionReportLog()` の1箇所だけ**で、
  スプレッドシート送信／大房送信が**成功したあとに1件足すだけ**。送り先も紐づけも何も変えていない
  - 文面は `buildKmtReportText()` ／ `copyOtherReport(true)` ／ `copySoloReport(true)`。
    引数 `true` を渡すと**コピーせず文面だけ返す**（コピーボタンの動きは今までどおり）
  - 受信トレイの1件と控えを結び付けるのは **`_drLogFor(r)` の1箇所**（人材名＋受付日が近いもの）
  - **控えが無い古い分は `_drRebuildReportText(r)` が受信トレイの内容から組み立てて出す**
- **請求条件・雇用条件・コメントは依頼スプレッドシートにしか無い**ので、受信トレイの
  `sheet_url` と `row_number` から**その行を読んでそのまま出す**（`_drFillSheetRow()`）
  - 読み方は申請記録と同じ **gviz の CSV**（`_drLoadSheet()`。読むだけ・シートには書かない）。
    同じシートは1回読んだら覚える（`_drSheetCache`）
  - 行は `row_number` を見て、人材名が合わなければ全体から探す（**`_drFindSheetRow()` の1箇所**）
  - ⚠️ **シートが「リンクを知っている全員が閲覧可」でないと読めない**。読めなかったときは
    その旨とシートへのリンクだけ出す（黙って空にしない）
- 読み込みは `loadCoDecisionHistory()`。**タブを開いたときだけ**引き、同じ企業なら2回目は引き直さない
  （［🔄 更新］で取り直す）

### 📑 所属機関詳細の見出しの通し番号

- 見出し（`.section-title`）に **1. 2. 3. …** の通し番号を出す。タブをまたいで通しなので、
  「◯番の項目」で1つに決まる（1〜7＝基本情報／8＝契約・委託費／9〜10＝財務情報／11〜14＝メモ）
- **番号を振るのは `numberCoSections()` の1箇所だけ**（画面に並んでいる順そのまま）。
  `openCompanyModal` から呼ぶ。**番号を手で書かないこと**（見出しを足すと自動でずれる）
- 2回目からは付け直さない（`data-co-no` を見る）

### 💰 初期費用と変更履歴（所属機関の【契約・委託費】のいちばん上）

- 場所は **所属機関の詳細【契約・委託費】タブのいちばん上**（💴 委託費設定の上）。
  見出しの通し番号は `numberCoSections()` が振るので、**以降の番号は自動で繰り下がる**
- 実体は **`companies.initial_fee`（いまの金額）＋ `initial_fee_log`**（jsonb の配列。別テーブルを作らない
  ＝企業の保存と一緒に入る）。1行＝1回の変更で `{date, from, to, staff, note, at, by}`
- **金額を書き替えると履歴に1行できるのは `onCoInitialFeeChange()` の1箇所だけ**
  （欄の `onchange`）。今日の日付・変更前・変更後・自分の名前が入った行を**先頭に**足す
  - くらべる相手は **`_coInitFeeBefore`（開いたときの金額）の1箇所だけ**（`fillCoForm` で入れる）
  - ⚠️ **同じ変更で2行にしない**＝ 先頭の行が「変更前が同じ・日付が今日」なら**変更後だけ書き替える**
    （100,000 → 120,000 → 130,000 と続けて直しても1行のまま）
  - **書き込むのは 💾 保存のとき**（その場では画面に足すだけ）
- 読み書きは **`renderCoInitFeeLog()` / `getCoInitFeeLog()` の2つだけ**。並びは**変更日の新しい順**、
  **中身が何も入っていない行は保存時に落とす**。［＋ 変更を追加］（`addCoInitFeeRow()`）で
  **過去のぶんも手で入れられる**
- 対応担当は `<input list="coStaffDl">` なので名簿の候補から選べて手入力もできる
  （候補は引継ぎの記録と同じ `_coStaffDatalistHtml()`）
- 【変更履歴】タブにも出す＝ `CO_WATCH_FIELDS` に `initial_fee: '初期費用'` を入れてある
- 💴 **支援委託費（1人あたり委託費）の変更履歴も同じ作り**（`companies.fee_per_person_log`。【💴 委託費設定】の欄の下）。
  **2つの違いは `CO_FEE_LOGS` の1箇所だけ**（履歴の入れ物・金額の欄の id）＝ 関数は `renderCoFeeLog(kind)` / `addCoFeeRow(kind)` /
  `onCoFeeChange(kind)` / `getCoFeeLog(kind)`（kind＝`init`／`pp`）、開いたときの金額は `_coFeeBefore[kind]`

### 📜 協力確認書（所属機関の【基本情報】7. ／ `companies.coop_*`）

- 列は `coop_submit_date`（提出日）／`coop_submit_to`（提出先）／`coop_submit_method`（提出方法）／`coop_text`（全文）＋ 取り込みの記録 `coop_updated_at` / `coop_updated_by`
- **人材に出す1行を作るのは `_coopLine(co)` の1箇所だけ**（「2025年4月11日に愛媛県伊予郡松前町にメールにて協力確認書を提出済み」）。
  出す先は記録簿 6.（住居確保・生活契約支援）の欄 `coop`「地域の協力依頼（協力確認書）」＝ `fromFn` ＋ `fillOnOpen`。外国人材の【その他支援】では、保存ずみの記録に入っていなくても所属機関のいまの内容を出す（`renderWorkerOtherSupport`）。読む列は `REG_COMPANY_SELECT_COLS` に入れてある
- 📥 **Excel からまとめて取り込むのは管理者だけ＝ `openCoopImport()` → `coopImportRead()` → `runCoopImport()`**（xlsx は JSZip で読む＝ `_coopReadXlsx()`）。
  列は見出しの言葉で自動で当てる（`COOP_IMP_COLS`・画面で選び直せる）。所属機関は 企業番号 → 企業名 → 全文の中の企業名 の順で1社に決まるときだけ（決まらない行は画面で選ぶ）。
  提出日・提出先・提出方法は列が無ければ全文から読む（`_coopParseDate` / `_coopParseTo`〈都道府県は `COOP_PREFS`〉/ `_coopParseMethod`）。既定は空いている欄だけ入れる（上書きはチェック）
- 🧹 **全文をそろえるのは `_coopCleanText(texts)` の1箇所だけ**＝ Excel は人材1人＝1行なので、同じ企業の文が人数ぶん重なる。「 / 」で区切った1つずつのうち雛形の「〇県〇市」を落とし、同じものは1つに・同じ行も1つにする（`runCoopImport` が通す）
- 📥 2026/11/30 にニサが画面から取り込んだ（163社）。そのとき重なりと「〇県〇市」が残ったので DB で同じきまりでそろえた（149社に文が残り、14社は雛形だけだったので空）。直す前の値は `companies_coop_backup_20261130` に残してある

### 🗂 所属機関の画面のタブ（① 一覧 ／ ② 収入印紙代の支払い）

- タブは **`CO_SCREEN_TABS` の1箇所だけ**、切り替えは `setCoScreenTab(k)`（状態は `_coScreenTab`。画面を開くたびに ① に戻す）。② のときは上の数字（`statsRow`）と一覧の絞り込み（`.filters-section`）を隠す
- ② は **所属機関の【💴 入管申請費用】（`visa_fee_pattern` / `visa_fee_note`）を読むだけ**＝ 直すのは行を押して所属機関の詳細で（押した欄まで開く＝ `_feAttr`）
  - 描くのは `buildCoFeeArea()`（絞り込みの欄）／`renderCoFeeList()`（中身だけ。⚠️ 検索欄は作り直さない）。`renderTable()` の先頭からも呼ぶので保存後も描き直る
  - 絞り込みは `_coFee` の1つ（企業名・企業番号／人材名＝ `allWorkers` の名前／備考／ステータス〈既定は支援中〉／担当・負担パターン＝複数選択）。担当はメインと「A, B」のサブを区切った名前（`_coFeeStaffList()`）
  - 一覧の上に負担パターンごとの社数（未選択・A・B・C）＝ `#coFeeSum`。**パターンの絞り込みだけを外して数える**（`renderCoFeeList` の `base`）。押すと `coFeePickPat()`＝ そのパターンだけ（もう一度で解除）
  - ⚠️ 負担パターンの選択肢は `_coFeePatOpts()`（関数）＝ `VISA_FEE_PATTERNS` はもっと下で定義するので、上で const にすると読み込みの時点で落ちる（実際に落ちた）

### 🔁 所属機関の担当の変更履歴（引継ぎの記録）

- 場所は **所属機関の詳細【基本情報】タブ → 🏢 KMT担当 → 社内メモの上**
- 実体は **`companies.staff_handovers`**（jsonb の配列。別テーブルを作らない＝企業の保存と一緒に入る）。
  1行＝1回の引継ぎで、`{date, kind, from, to, method, note, at, by}`
- **選択肢は `HANDOVER_KINDS`（区分）／`HANDOVER_METHODS`（引継ぎ方法）の1箇所だけ**。
  前の担当・新しい担当は `<input list="coStaffDl">` なので**名簿の候補から選べて手入力もできる**
  （候補を作るのは `_coStaffDatalistHtml()` の1箇所＝`KMT_STAFF_ROSTER` ＋ `TEAM_STAFF_DEFAULTS`）
- 読み書きは **`renderCoHandovers()` / `getCoHandovers()` の2つだけ**。並びは**引継ぎ日の新しい順**、
  **中身が何も入っていない行は保存時に落とす**。［＋ 引継ぎを追加］は先頭に今日の日付で1行足す
- **担当の最終更新（日時・ユーザー名）は `loadCoStaffMeta()` の1箇所**が
  **`company_change_log`** から引く（`CO_STAFF_LOG_FIELDS` ＝ メイン／サブ／チーム内サブ／引継ぎ予定）。
  **列を別に持たない**ので、【変更履歴】タブの内容と必ず一致する。
  出すのは チーム内サブ担当の下（`co_staff_meta`）で、モーダルを開いたときと保存したあとに描き直す

### 💴 入管申請費用（収入印紙代）の負担パターン

- **選択肢は `VISA_FEE_PATTERNS` の1箇所だけ**（A＝受け入れ企業全額負担 ／
  B＝特定技能人材の自己負担（本人へ直接請求）／C＝受け入れ企業にて全額お支払い後、本人負担分を回収）。
  **保存するのは `A` / `B` / `C` の1文字**（更新チェックシートに入っている値と同じ）
- 画面に出す文字（「パターンA：【…】」）を作るのは **`visaFeePatternText(v)` の1箇所**、
  選択欄を作るのは `visaFeePatternOptionsHtml(cur)` の1箇所
- 出る場所は3つ。**どれも同じ選択肢**
  | 画面 | 欄のid | 保存先 |
  |---|---|---|
  | 所属機関の詳細（🏢 KMT担当の上） | `co_visa_fee_pattern` / `co_visa_fee_note` | `companies.visa_fee_pattern` / `visa_fee_note` |
  | 決定報告（請求条件の下・3つのフォームすべて） | `dr_` / `ot_` / `sl_` + `_visa_fee_pattern` / `_visa_fee_note` | 報告テキストとコメント欄に出す |
  | 更新チェックシート | `fee_pattern`（`REN_FEE_PATTERNS`） | `renewal_checks` |
- ⚠️ **所属機関の欄は画面に直に書いてある `<select>`** なので、選択肢は
  `fillVisaFeeSelects()` が入れる（`class="visa-fee-sel"` を見る）。
  **`openCompanyModal` の先頭で `fillCoForm` より前に呼ぶこと**（後だと選んだ値が入らない）。
  決定報告はテンプレートで作るので `${visaFeePatternOptionsHtml('')}` を直接書いている
- 決定報告は**大房の `intake_requests` には送らない**（列が無い。存在しない列を混ぜるとINSERTが落ちる）。
  報告テキストとコメント欄にだけ入れる

#### 💬 チャットに送る（所属機関の【💴 入管申請費用】の下）

- ［💬 チャットに送る］で、**画面に出ている負担パターンとメモをそのまま**その企業のチャットに投稿する
  （`sendVisaFeeToChat()`）。送る前に文面とメンション先を出して1回たずねる
- **文面は `_visaFeeChatText()` の1箇所だけ**（負担パターンの文字は `visaFeePatternText()` を通すので
  画面と必ず同じ言い方になる）
- **メンションする相手は `_visaFeeChatMentions()` の1箇所だけ**＝ その企業の**メイン担当・サブ担当**。
  サブ担当は「A, B」のように並んでいることがあるので区切って読む（重複は落とす）
- 📣 **実際に送る宛先を作るのは `_visaFeeChatTargets(co)` の1箇所だけ**
  （本文の `@…`＝`tokens` も、通知の宛先＝`mentions` も、送る前の確認も必ずここから作る）
  - ⚠️ **送る人自身がメイン／サブ担当のときは、自分あてのメンションを @全員 に変える**
    （自分で書いて送った内容が自分に🔴で返ってきても意味がないため。実際に言われた）。
    **ほかの担当あてのメンションはそのまま残す**
  - 名前くらべは **`_renSameName()`**（空白を無視して前方一致でも見る）＝
    担当欄が「蛭田」で名簿が「蛭田　裕紀」でも同じ人とみなす
  - `mentions` には **@全員 のぶんを全員の名前に展開して入れる**（`_renPostStatusChat` と同じ考え方。
    `is_active=false` の人と自分は入れない）。本文に名前が書いてある担当は未読集計の①で🔴自分あて、
    それ以外は②で🔵全体あてになる
  - ⚠️ **本文には `tokens`、`mentions` には展開したほうを入れる**（取り違えると
    本文に無い名前が🔴になる・@全員 なのにだれにも届かない）
- **企業チャットの部屋を用意するのは `_ensureCompanyRoomId()` の1箇所だけ**
  （企業チャット＝ `company_id` が入っていて `worker_id` が空の部屋。人材の `_ensureWorkerRoomId()` と同じ作り）
- 送ったあとは欄の下に「✅ チャットに送りました ／ 💬 チャットを開く」を出す（画面だけ・DBに列は持たせていない）。
  ⚠️ 開くときは **`_pendingChatRoomId` に入れてから `showScreen('chat')`**
  （`showScreen` → `openChatRoom` を続けて呼ぶと初期化に上書きされる）
- ⚠️ **所属機関を保存する前は使えない**（`editingCompanyId` が無いときはトーストで知らせる）
- 🤖 **決定報告（KMT案件・申請種別【更新】）を送ると、更新状況を【申請依頼済み】にする＝ `_renAutoFromDecision()` の1箇所**（`saveDecisionAsWorker` の既存人材の更新・新規登録のあとに呼ぶ。⏸ 待機申請に入れたときは呼ばない）。
  変える先と言い方は `REN_AUTO_DR_STATUS` / `REN_AUTO_DR_NOTE`、変えないのは `REN_AUTO_DR_SKIP`（申請依頼済み・完了）。`_renWriteStatus()` に `note` を渡して `renewal_status_log.note` に残す（承認は要らない）。
  人材詳細の【3. 更新状況】のステータスの下に、いちばん新しい記録がこの自動変更なら【決定報告による自動変更】の枠（`renderWorkerRenLog`）、記録の行には印（`_renLogNoteHtml()`）
- **`workers.renewal_status` を書くのは `_renWriteStatus()` の1箇所だけ。**
  入口は `applyRenewalStatus()` で、人材詳細の選択欄（`onRenewalStatusChange`）も
  チェックシートの決定（`decideRenewalFromCheck`）も必ずここを通る＝**履歴が必ず残る**
  - 履歴は **`renewal_status_log`**（いつ・だれが・何から何へ・承認者）。
    人材詳細（`renderWorkerRenLog`）とチェックシート（`renderRenewalLog`）に出る
  - ⚠️ 人材詳細の選択欄は、承認が要るときは**元の値に戻す**（DBと画面が食い違わないように）
- **更新の管理者は `REN_APPROVERS` の1箇所だけ**（いまは ニサ・白井・アヒュ）。
  **システムの管理者（`isAdminUser()`）とは別あつかい**で、ここに書いた人は管理者でなくても
  ①更新ステータスの変更を承認できる ②毎月の依頼をかけられる（`REN_CYCLE_ADMINS` は同じ配列）
  ③どの人材のチェックシートでも記入できる。**更新の件だけ**で、ほかの管理者向け画面には効かない
  - 判定は **`_renNameIn()` の1箇所**。名簿が「白井　美紗」でここが「白井」のように
    **名字だけ／フルネームのどちらでも合うよう前方一致でも見る**（完全一致だけだと外れる。実際に外れた）
  - マイページの【✅ 承認】タブは `canApproveChatLeave() || _renIsApprover()` で出す
  - サイドバーの承認待ちのお知らせ（`updateApproveAlerts`）は、中身に合わせて見出しを変える
    （更新だけ／離脱だけ／両方）
- **承認が要る組み合わせは `REN_APPROVAL_MATRIX` の1箇所だけ**（左＝いまの値／右＝変えたい値）。
  判定は **`_renNeedsApproval()` の1箇所**で、**一度も決定していない人材（初回）は承認なし**
  - 申請は **`renewal_status_requests`**（チャット離脱の承認と同じ作り）。**理由の記入が必須**
  - 承認できるのは **`REN_APPROVERS` の1箇所**（いまは ニサ・白井）。
    管理者のマイページ【✅ 承認】にチャット離脱の承認と**並べて**出す（`renderRenewalApprovals`）。
    承認待ちの件数（`updateApproveAlerts`）は両方を足したもの
  - **承認されるとその人材のチャットに `@全員` で投稿する**（文面は `_renPostStatusChat()` の1箇所）。
    `mentions` には全員の名前を展開して入れる
- **毎月のサイクル**。日付を出すのは **`_renCycleDates(ym)` の1箇所**
  ＝ その月の最終営業日（期限）と、その `REN_CYCLE_LEAD_DAYS`(14) 日前の営業日（開始）。
  土日だけを見て祝日は見ない（ほかの平日計算と同じ）
  - 段階を決めるのは **`_renCycleInfo(ym)` の1箇所**（before／admin＝管理者が依頼をかける番／open／over）。
    `_renCycleState()` は今月ぶんを返すだけの包み
    - ⚠️ **依頼をかけたら、開始日より前でも `open` にする。**
      依頼＝担当者への合図なので、これが無いと**依頼したのにだれにもお知らせが出ない**
      （実際に 2026年8月・9月ぶんの依頼が誰にも届いていなかった）
  - **どの回を見るかは `_renOpenCycles()` の1箇所だけ**。
    依頼がかかっている回は、**まだ決まっていない人が残っているかぎり出し続ける**
    （前の月の回も消えない）。`REN_CYCLE_BACK_MONTHS`(12) か月より古い回は見ない
  - 依頼をかけられるのは **`REN_CYCLE_ADMINS` の1箇所**（ニサ・白井）。
    押した記録は `renewal_month_meta.requested_at` / `requested_by`。
    ⚠️ **書いたあとに `loadRenewalMonthMeta()` で読み直して確かめる**
    （画面のメモリだけ書き替えると、保存に失敗しても「依頼済み」に見えてしまう）
  - 📢 **依頼をかける月は「在留期限の月」で選ぶ**（更新決定の画面のいちばん上。`_renRequestPickerHtml()` の1箇所）。
    回（依頼の月）＝ 在留期限の月 − `REN_TARGET_MONTHS_AHEAD`、**読み替えは `_renCycleTargetYm()` の1箇所だけ**。
    選んでいる回は `_renReqPickYm`、既定は「今月以降で、まだ依頼していない最初の回」
    - **先の月にも前倒しで依頼できる**（今月ぶんが終わっていれば次の月へ進めるため）。
      何か月先まで選べるか・「動いている回」に入れるかは **`REN_CYCLE_FWD_MONTHS`(6) の1箇所**
      （`_renOpenCycles()` が依頼ずみの先の回も入れる）
    - 画面の見出し・モーダルのタイトル・依頼の履歴は「在留期限 ◯年◯月 ぶん（◯月の回）」で出す
      （依頼の月だけだと、どの在留期限の人材の回か分からなかった）
  - 一覧の**企業の欄は `_renCoCellHtml(w)` の1箇所**＝ 企業番号 ＋ 企業名。
    ⚠️ **`w.companies` の embed に頼らないこと**（軽いSELECTで読み込んだ人材には付いていないので
    「-」になる。実際になった）。`coOfRow()` で引き直す
  - **氏名・企業名を押すとその人材／所属機関が開く**（`renCycleOpenWorker` / `renCycleOpenCompany` の2つだけ）。
    ⚠️ 更新決定のモーダルは人材詳細より上に出るので、**先に閉じてから開く**
  - ⚠️ **名前くらべは `_renSameName()` の1箇所だけ**（担当欄が「A, B」のときは `_renHasName()`）。
    **名簿は「蛭田　裕紀」なのに所属機関の担当欄は「蛭田」**のように名字だけ／フルネームで
    食い違うので、空白を無視したうえで**前方一致でも同じ人とみなす**。
    これが無いとその人の担当が1件も当たらず、**その人にだけお知らせが出ない**
    （蛭田・白井・高村・亀谷・坂齊で実際に出なかった）。
    使うのは 🔁 更新決定・⏰ 申請依頼まわりだけ（`_renNameIn` も同じものを見る）
  - **🔴メイン／🟡サブ の判定は `_renRoleOf(w, ym, me)` の1箇所だけ**。
    自分が決めるぶんを回をまたいで1人1件にまとめるのは `_renMyCycleRows()`、
    件数の内訳（main／sub／asked）は **`_renMyCounts()` の1箇所**で、
    サイドバー・マイページ・一覧が同じ数を見る。色は `REN_ROLE_STYLE` の1箇所
  - ⚠️ **数える前に「担当（所属機関）」と「在留期限（人材）」がそろっているか確かめる**＝
    `loadRenewalCycle()` が `ensureCompaniesLoaded()` / `ensureAlertWorkersLoaded()` を待つ。
    **待たないと 0名 と数えてしまい、依頼をかけてもだれのサイドバーにも出ない**
    （実際に出なかった。起動直後は `allCompanies` がまだ空で、しかも数え直していなかった）。
    あとから届いたときも数え直す（`refreshSidebarAlerts()` の最後と、起動時の所属機関の読み込みの後）

##### 🔁 新しい在留期限が入ったら更新ステータスを空に戻す（次の更新を決め直す）

- **戻すかどうかは `_renResetDue()` の1箇所だけ**＝ 更新ステータスが `REN_RESET_STATUSES`（申請依頼済み・完了・旧ステータス3つ）／申請ステータスが【申請予定なし】か空／
  在留期限まで `REN_RESET_MIN_MONTHS`(4) か月以上／その保存で在留期限が新しくなった（か、その保存で更新ステータスを入れた）
  - ⚠️ 更新決定・更新なし・要確認は戻さない（次の回の決定かもしれないため）
- 書くのは **`_renAutoReset()` の1箇所**（`_renWriteStatus` を通す＝ `renewal_status_log.note` に `REN_RESET_NOTE`）。呼ぶのは 人材の 💾 保存（`saveWorker`）と 申請記録の書き戻し（`_vaSyncToWorker`）の2か所
- 前からあった「完了＋在留期限を変えた保存で空にする」（`_newExpiryEntered`）はこれに置き換えた
- 🗂 旧ステータス（`REN_STATUSES` の `old:true`＝ 前のスプレッドシートから取り込んだ値）は `_renewalStatusBadge()` が小さく「シート取込」と添える

##### ⏳ 期限を過ぎた前の回をまとめて決め直す（`REN_CATCHUP_DUE`）

- **期限を延ばす日は `REN_CATCHUP_DUE`（2026-11-30）の1箇所だけ**＝ `_renCycleInfo()` が、期限がこの日より前の回の期限をこの日にして `catchup:true` を付ける（この日までは【期限超過】にしない＝ 赤く点滅しない。過ぎたら今までどおり）
- 更新決定の画面では、依頼ずみの `catchup` の回を1つの帯にまとめ、在留期限の月ごとの残りを1行で出す（`renderRenewalCycle` の `catchHead`。赤い文字・左の赤い線＝ 点滅はしない）。null にすると今までどおり回ごとに出る

##### 🔽 更新決定の上の案内は最初たたむ

- 回ごとの案内（期限・対象・依頼の有無）と【担当ごとの対応状況】は `<details class="ren-fold">`＝ **最初はタイトルの1行だけ**（回は「残り ◯名」、担当ごとは「未対応 ◯名」もタイトルに出す）
- 開いているものは **`_renFoldOpen` の1箇所**（`_renFoldAttr(k)`。描き直しても閉じない／`openRenewalCycle` で空に戻す＝開くたびにたたむ）。見た目は CSS の `.ren-fold` の1行

##### 🔍 更新決定の一覧のフリー検索

- 一覧の上の検索欄（`renCycleQ`）。**探す文字を作るのは `_renCycleRowText(r)` の1箇所だけ**
  （回・管理番号・氏名・企業番号・企業名・在留資格・在留期限・更新ステータス・申請ステータス・
  メイン／サブ担当・お願いした相手・決定ずみ／未対応・繰り越し・テスト）。
  **列を足したらここに足せば、検索にもそのまま効く**
- 空白（半角・全角）で区切ると**すべてを含むもの**にしぼる（`_renCycleFilter()`）
- ⚠️ **しぼるのは一覧だけ。** 見出しの「残り ◯名」・担当ごとの内訳・サイドバーのお知らせは
  今までどおり全体で数える（検索で件数が変わって見えると、決まったかどうかが分からなくなる）。
  そのため検索中はその旨を欄の横に出す
- 打つたびに描き直すので、**フォーカスとカーソル位置を戻してから返す**（`setRenCycleQ()`）。
  戻さないと1文字ごとにフォーカスが外れて打てない
- 0件のときは「✅ この回はすべて決定済みです」と出さない（検索で消えただけなので）

##### 🙋 更新決定をサブ担当にお願いする（委任）

- メイン担当が「この決定はサブ担当にお願いしたい」ときに使う。実体は **`renewal_delegations`**
  （1回×1人材で1件。`ym` ＋ `worker_id` で一意）
- **お願いされた人は「メインと同じ赤」であつかう**（`_renRoleOf` の中で先に見る）。
  お願いした側は赤から外し、**🙋 お願い済み**として別に数える（放りっぱなしにしないため一覧には残す）
- お願いすると、**その人材のチャットに相手を @メンションして投稿する**（`_renPostDelegChat()` の1箇所）。
  `mentions` に相手の名前を入れるので通知が届く
- 入口は一覧の［🙋 サブ担当にお願いする］（`askRenDelegate` → `saveRenDelegate` ／ 取り消しは `cancelRenDelegate`）。
  相手の選択肢は `workerStaffOptionsHtml()` を共用する
- 担当ごとの残りを数える **`_renCycleStaffBreak(ym)`** も、お願いされた人をメインとして数える

##### 🚫 管理者がこの回の一覧から外す（依頼なし ／ 依頼取り下げ）

- 更新決定の一覧の行ごとに、**更新の管理者（`_renCycleIsAdmin()`）だけ**［🚫 依頼なし］／［↩ 依頼取り下げ］が出る。
  **どちらになるかは `_renExclKindNow(ym)` の1箇所**＝ その回にまだ依頼をかけていなければ「依頼なし」、依頼済みなら「依頼取り下げ」。
  言い方は `REN_EXCL_KINDS` の1箇所
- 実体は **`renewal_cycle_excludes`**（1回×1人材で1件・理由は任意・取り消しは論理削除）。
  ⚠️ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
- **外れているかの判定は `_renExclOf(ym, workerId)` の1箇所だけ**で、`_renCycleTargets()` の**先頭**で見る＝
  一覧・残りの人数・サイドバー／マイページのお知らせ・更新状況リストの月の見出しから同時に消える
- **更新ステータスは変えない**（一覧から外すだけ）
- 外した人は回の見出しと［📋 依頼の履歴と対応状況］に出す（`_renExclListHtml(ym)`）。［戻す］も管理者だけ
- 外した・戻したあとの描き直しは `_renAfterExclChange()` の1箇所。読み込みは `loadRenewalCycle()` の中の `loadRenCycleExcludes()`
- 🧪 `resetRenewalTest()` はテスト用の人材ぶんの外した記録も消す

##### 🎨 更新決定の一覧は色を使わない（絵文字も付けない）

- 「色が多くて見づらい」と言われたので、**行・枠の背景色と立場／ステータスのバッジをやめた**。色は **［未対応］（赤い文字）・期限超過・選んでいる［自分のぶん／全体］・主ボタン［決定する］・ステータスのバッジ**。
  立場は `REN_ROLE_STYLE`（白地・灰色の枠）。⚠️ **更新／申請ステータスは今までどおり色つき**（`_renewalStatusBadge()` / `_applyStatusBadge()`。そう頼まれた）。ほかは足すときも色を増やさない

##### 🌐 全体表示（更新の管理者だけ）

- 更新の管理者（`REN_CYCLE_ADMINS` ＝ ニサ・白井・アヒュ）は、**自分の担当ぶんとは別に**
  「依頼をかけたぶん全員」と対応状況（各担当者が［📝 決定する］を押したか）を見られる
- **どちらを出すかは `_renCycleView` の1箇所だけ**（`''`＝自分のぶん／`'all'`＝全体）。
  切り替えは一覧の上のボタン（`setRenCycleView`）。**管理者で自分の担当ぶんが1件も無いときは
  はじめから全体**（`openRenewalCycle(view)`）
- ❓ **【要確認】のままの人は「まだ決まっていない」あつかい＝ `REN_UNDECIDED_STATUSES` ＋ `_renIsDecidedStatus()` の1箇所**（`_renCycleUndecided` / `_renDecidedOf` が通る＝ 一覧・残り・お知らせに残る）
- ✅ **全体表示はふだん未対応の人だけを並べる＝ `_renShowDone` の1箇所**（既定 false。［決定ずみも表示（◯名）］のチェックで出す）。
  アラートの趣旨は「更新ステータスがまだ入っていない人を決めさせる」ことなので、決めた人は一覧に出さない。
  切り替えのボタンも「全体（未対応）◯名」、担当ごとの対応状況の見出しの「未対応 ◯名」も**人数**（メイン・サブで2回数えない）＝ 全体の残りと同じ数
- **決まっているかの判定は `_renDecidedOf(w)` の1箇所だけ**＝ **更新ステータスが入っているか**。
  🧪 テストだけは決め直せるよう常に「未対応」。
  ⚠️ **🔁 繰り越しを未対応あつかいにしないこと**（決めても ⏳ 未対応 のままになり、
  「決めたのに消えない」と食い違う。実際に食い違った）
- ⚠️ **対応状況の欄に更新ステータスの中身（「完了」など）を出さないこと。**
  出すと**対応状況そのものが完了に見える**（実際に「なぜ完了になっているのか」と聞かれた）。
  欄は ✅ 決定ずみ ／ ⏳ 未対応 だけにして、**中身は「更新ステータス」の列**に出す
- **決定者・日時を決めるのは `_renDecidedInfo(w)` の1箇所だけ**。上から順に
  ① `renewal_status_log` の最新1件 ② `renewal_checks` の `decided_by` / `decided_at`
  ③ `workers.updated_by` / `updated_at` ④ どれも無い、を見る
  （読むのは `loadRenCycleLog()` → `_renCycleLog` / `_renCycleChk`。
  **管理者が一覧を開いたときに裏で読み、届いたら描き直す**＝待たせない）
  - ③④ は**この回で決めたものではない**（CSV取込のときから入っている値など）ので、
    **`REN_DEC_SRC` の1箇所**が「※ 人材情報の更新」と注意書きを出す
  - `workers.updated_at` / `updated_by` は **`WORKER_ALERT_SELECT_COLS` に入れてある**
    （軽いSELECTでも読めるようにするため）
- **担当ごとに数えるのは `_renStaffTally(ym, list)` の1箇所だけ**。
  `_renCycleStaffBreak()`（残りだけ）も `_renStaffProgress()`（決定ずみ／未対応）もここを通るので、
  一覧の上の内訳と［📋 依頼の履歴と対応状況］が必ず同じ数になる
- サイドバー・マイページには、自分の担当ぶんのお知らせと**別に**
  「🌐 更新決定（全体）」を出す（`updateRenewalCycleAlerts` の中の1箇所。押すと `openRenCycleAll()`）
- ⚠️ **［📋 依頼の履歴と対応状況］は更新決定の一覧より上に出す**
  （`#renCycleHistModal` の z-index 1115。無いと一覧のうしろに開いて押せない。実際に隠れた）

##### 📋 依頼の履歴と対応状況

- `openRenCycleHistory()`。回ごとに「いつ・だれが依頼をかけたか／期限／残り・進捗／担当ごとの内訳／
  🙋 お願いの記録」を出す。**数え方は `_renCycleTargets` / `_renCycleUndecided` を使う**ので、
  お知らせの件数と必ず同じになる
- 入口は3つ＝ 更新決定の一覧の上と下のボタン、依頼をかけたあと
  - **対象の決め方は `REN_TARGET_MONTHS_AHEAD` まわりの一かたまりだけ**（`_renCycleTargets`）
    - メイン … 在留期限が「サイクル月 ＋ `REN_TARGET_MONTHS_AHEAD`(5) か月」の人材。
      **決定から在留期限まで4か月以上あける**ための5か月
    - 繰り越し … 前の `REN_CARRY_MONTHS`(1) か月ぶんのうち、**まだ申請が動いていないもの**
      （`REN_CARRY_VISA`＝特定技能1号 ／ `REN_CARRY_APPLY`＝空か「申請予定なし」）は
      次の回にも残す。判定は **`_renIsCarry()` の1箇所**で、行には `_carry` の印が付く
    - ⚠️ **繰り越しでも、決めたら「残り」から外す**（`_renCycleUndecided` ＝
      更新ステータスが入っていない人材だけ）。以前は `w._carry` を無条件で残していたので、
      **担当者が決め直しても（サブ担当にお願いして決めてもらっても）お知らせが消えなかった**
      （実際に消えなかった）。繰り越しの行は**一覧には 🔁 の印つきで残る**ので、
      申請がまだ動いていないことは見える。まだ申請が動いていないこと自体は
      ⏰ 申請依頼まちが在留期限の75日前から拾う
  - **全員決まるまでアラートは消えない**。期限を過ぎたら `.due-over` で赤く点滅
  - アラートの置き場はサイドバー `renCycleAlerts` ／ マイページ `myRenCycleAlerts`
#### ⏰ 申請依頼まち（更新決定のまま止まっている人材）

- **在留期限まで `REN_APPLY_ALERT_DAYS`(75)日を切っているのに、更新ステータスが
  【更新決定】のまま**＝まだ【申請依頼済み】になっていない人材を知らせる（依頼もれ・変えもれの防止）
- **判定は `_renApplyLate(w)` の1箇所だけ**。対象の状態は **`REN_APPLY_LATE_FROM` の1箇所**
  （更新決定（通常）／更新決定（優先度高め）だけ。申請依頼済み・完了・更新なし・要確認は出さない）。
  旧い値（`更新決定` / `優先度高め`）も `_renStatusNorm()` を通すので拾える
- 期限を過ぎているものも出す（`_renDaysToExpiry()` がマイナスを返す）。
  **30日を切っている人がいると赤く点滅する**（`.due-over`）
- 出す相手は**自分がメイン／サブ担当（または人材の担当）のぶん**（`_renApplyLateMine()`）。
  0名のときだけ、更新の管理者（`REN_APPROVERS`）に全体を出す
- 置き場はサイドバー `renApplyAlerts` ／ マイページ `myRenApplyAlerts`（`updateRenApplyAlerts()`）。
  一覧は `openRenApplyLate()`、行を押すとその人材の詳細が開く
- ブラウザ通知は `_renApplyNotify()`。**同じ日に何度も出さない**（面談記録の記入待ちと同じ作り）
- 数え直すのは 起動時（`loadRenewalCycle`）／**ステータスを書いたとき（`_renWriteStatus`）**／
  **人材を読み直したとき（`loadWorkers` の中の1箇所）**
  - ⚠️ **人材詳細の 💾保存（`saveWorker`）は `renewal_status` を直接書く**（`_renWriteStatus` を通らない）。
    `loadWorkers()` で数え直さないと、**ステータスを変えたのにお知らせが古い件数のまま残る**（実際に残った）
- ⚠️ **`_renWriteStatus` は ⏰ 申請依頼まち と 🔁 更新決定 の両方を数え直す**（開いている
  更新決定の一覧＝`renCycleBody` も描き直す）。片方だけだと、決めたのにもう片方が古いまま残る
- ⚠️ **ステータスを書いたら、手元のどの人材リストにも同じ値を入れること。
  そろえるのは `_renSyncStatusMem(workerId, to)` の1箇所だけ**
  （`allWorkers` / `_sidebarAlertData` / `filteredWorkers` / `_renCheck.w`）。
  お知らせが見るのは `_alertSourceWorkers()` ＝ **`allWorkers` が軽いSELECTのときは `_sidebarAlertData` のほう**なので、
  `allWorkers` だけ直しても**お知らせが消えない**（実際に消えなかった）
- 🧪 テスト用の人材と、辞退・支援機関変更済みの人材（`isAlertExcludedWorker`）は出さない

- 🚫 **いまは更新決定の一覧・お知らせにテスト用の人材を出さない＝ `REN_TEST_IN_CYCLE`（false）の1箇所だけ**（2026/11/24「デモをアラートに出さないで」）。
  `_renCycleTargets()` の入口で外し、一覧から外した人材の表示（`_renExclListHtml`）からも落とす。true に戻すと下の動きに戻る
- 🧪 **テスト用の人材は氏名が `TEST_WORKER_PREFIX`（`【テスト】`）で始まる行**。
  **判定は `_isTestWorker()` の1箇所だけ**で、本番にさわらずに流れを試すためのもの
  - **だれでも記入・決定できる**（`_renCheckCanEdit` の先頭）／**だれのリストにも出る**（`_renCycleMine`）
  - **在留期限・更新ステータス・在職ステータスが何であっても、いつでも一覧のいちばん上に出る**
    （`_renCycleTargets` / `_renCycleUndecided` で `_test` の行を素通しする）。
    決定しても月が変わっても、いつでも試せるようにするため
  - ⚠️ **そのぶん件数からは必ず外す**（`_renCycleRealCount()` の1箇所）。
    「残り」もアラートもこれを通すので、テストが残っていても本番が片づけばお知らせは消える
  - 承認後のチャットは **@全員 にしない**（`_renPostStatusChat` の中で宛先を申請者と承認者だけにする）
  - `resetRenewalTest()` でステータス・チェックシート・記録・申請を消して何度でも試せる。
    **消すのはテスト用の人材のぶんだけ**（`worker_id` で絞る）
  - 実体は本物の `workers` の行（`【テスト】更新テスト 太郎`／`【テスト】更新テスト社`）。
    アラートに出ないよう必須項目は埋めてある
- ⚠️ **更新決定のモーダルは人材詳細の上から開くので、z-index を上げてある**
  （`#renCycleModal` 1100 → `#renCheckModal` 1110 → `#renGuideModal` 1120）。
  **上に出すモーダルの z-index は `.modal-overlay` の下の1箇所にまとめて書く**
  （あちこちに散らすと、どれが上か分からなくなる）
- **手順の文章と図は `REN_GUIDE_STEPS` / `_renGuideSvg()` の1箇所だけ**（`openRenewalGuide`）。
  図は SVG を直に書く（ライブラリを増やさない）。仕組みを変えたらここも直すこと

### 👥 社員管理（⚙️ 設定の⑦・管理者だけ ／ 画面キー `STAFF_MGMT_KEY`＝`staff_mgmt`）

- **各ユーザーの期限超過をまとめる画面**（あとで評価に使う）。左メニューの項目 `#navStaffMgmt` は `_refreshTrashNav()` が管理者だけに出す
- **記録の実体は `staff_overdue_log`**（1行＝1人×1つの期限。`src`＋`ref`＋`user_name` で一意）。期限後に終わったら `done_at` が入るだけで**記録は消さない**。論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）
- **自動で記録するのは `_staffOverdueSync()` の1箇所だけ**＝ `REG_SCHEDULE` の `check` 付きで期限を過ぎたもの（`REG_SCHED_CHECKS` の結果）。【担当者リスト】・社員管理を開いたときに走る。ほかの期限も `REG_SCHED_CHECKS` に足せば記録される
- 🎫 **いちばん上の【入館証（ログインの安全対策）】＝ 説明（`STAFF_TOKEN_GUIDE` の1箇所）＋ だれが入館証を持っているかの一覧**（`_staffTokHtml()`・最初はたたむ＝ `_staffTokOpen`）。一覧は DB の **`kmt_session_status(p_user_id)`**（管理者だけ＝ `_kmt_admin_name`。入館証の中身・印は返さない）を `loadStaffMgmt()` が読む
- 📕 **運用要領の試験（○✕）も記録する＝ `_staffOverdueSyncYoryo()`**（src＝`yoryo`・ref＝版:章・1人×1章で1行）。だれのどの章かは **`_yoryoOverdueList(checks, atts)` の1箇所だけ**（受験必須の人で **期限（`YORYO_DEADLINE` の23:59・日本時間＝ `_yoryoDeadlineEnd()`）までに受験を提出していない章**＝ 期限までに確認・提出した章は数えない。受けて不合格でも提出していればよい。⚠️ **期限のあとに受験しても期限超過のまま**＝ 各章の `late`＝期限後に初めて提出・確認した日時 → 社員管理では「期限後に完了」（`_staffOverWrite` の want の `done`）。⚠️ 始めただけで提出していない受験（`submitted_at` が空）は数えない）。
  書くのは期限（`YORYO_DEADLINE`）の次の日から＝ 社員管理を開いたとき・運用要領の画面をだれかが開いたとき。期限の前は社員管理に「記録予定」（`_yoryoOverPreviewHtml()`）、確認状況の表に【期限超過】の列を出す。書き込みは `_staffOverWrite()` の1箇所（管理ページの記録期限と共用）
- 手で足すのは［＋ 期限超過を記録］（`src`＝`manual`）。何日遅れかは `_staffOverDays()` の1箇所
- アップデート履歴（`WHATS_NEW`）には出さない（管理者向け）

### 🎯 アラートの担当マーク（だれが処理するのか）

- アラートの**絵文字は使わない**。代わりに「丸いマークの中に担当の文字が入ったバッジ」を出す
- **区分・色・マークの文字は `ALERT_OWNERS` の1箇所だけ**

  | マーク | 色 | 意味 |
  |---|---|---|
  | （全体） | 赤 `#dc2626` | 全員が対象 |
  | （GLT） | 緑 `#16a34a` | 人材担当 |
  | （企業） | 紫 `#7c3aed` | 企業担当 |
  | （総務） | 薄いオレンジ `#fdba74` | 総務 |
  | （個人） | ピンク `#db2777` | 本人だけ（いまは支援担当者の履歴書の記入＝ `staffResume`） |

  - 🩷 **「個人（名指し）」＝ `self`（ピンク）**。本人だけに出すアラートは `ALERT_OWNER_OF` に `self` で書く

- **どのアラートがどの担当かは `ALERT_OWNER_OF` の1箇所だけ**（書いていないものは `all`＝赤）
  - 🟢 GLT … 通算期間の精査状況／【要確認】通算期間不明／パスポート期限切れ／必須項目が未入力／
    面談記録の記入待ち／報告書の日付が足りない人材／脱退一時金 転出/転入手続き／退職予定日超過
    - ⚠️ もとは青（`#2563eb`）だったが、**枠線が薄くて見逃す**と言われて緑にした。
      色を選ぶときは**枠（`line` / `soft`）がはっきり見えるか**を必ず見ること
      （地の色だけ濃くしても締まらない）
  - 🟣 企業 … 更新決定（`renCycle` / `renCycleAll`）
  - 🟠 総務 … 申請忘れ警告／更新リマインド／在留期限の更新待ち／建設業 就労管理システム報告／申請依頼まち
- **マークを作るのは `_ownerMarkHtml(kind, size)` の1箇所だけ**（`alertOwnerMark(key, size)` が
  `ALERT_OWNER_OF` を引いてから呼ぶ）。`size` は `'lg'`（大きなバナー 38px）／省略（26px）／`'sm'`（サイドバー 17px）
  - 文字が長いもの（全・個）は**丸から横長のカプセルになる**（`border-radius:999px` ＋ `min-width`）。
    無理に丸に収めると読めなくなるため
- 🎨 **背景・枠・文字の色も担当の色にそろえる。読むのは `alertOwnerStyle(key)` の1箇所だけ**
  （マークだけ分けても、地の色がバラバラだと結局どれが自分の仕事か分からないため）。
  1件ぶんの色は `face`（地）／`face2`（グラデーションの下）／`line`（枠）／`soft`（細い枠）／
  `text`（見出し）／`sub`（説明文）／`shadow` の7つ
  - ⬜ **地（`face`）は担当に関係なく白＝ `ALERT_FACE` の1箇所だけ**（白のほうが落ち着いて見やすいと言われた）。
    担当の色は 枠・左の太線・マーク・文字 で出す。期限カードの赤い点滅（`ALERT_CARD_URGENT`）の地は今までどおり薄い赤
  - 🗂 **外国人材の画面のアラートの見せ方は `ALERT_LAYOUT` の1箇所だけ**（`'cols'`＝いま／`'tiles'`＝【前の全体アラート】／`'rows'`＝もっと前の形）
    - `cols` … **担当ごとに1枚のカード（全体／総務／企業担当／GLT）を横1列**にならべ、カードの中にアラートを上下に並べる（項目名＋右に件数）。
      押すとカードの下（全幅）に一覧が開く。描くのは **`_renderAlertCols(wrap, tiles)` の1箇所**、見た目は CSS の `.awc-*`（カードの上の線は全部水色 `#8ec5ef`＝担当の色は文字だけ）。
      材料（`addTile()` の t）は tiles と同じ＝ アラートを足すときは今までどおり `addBlock` と `addTile` に足すだけ
    - 🔙 **「前の全体アラートに戻して」と言われたら `ALERT_LAYOUT = 'tiles'` にするだけ**（ver.20261028.15 までの見た目。コードはそのまま残してある）
    - `tiles` … **担当ごとに1列の枠**（全体／総務／企業担当／GLT。並びは `ALERT_OWNER_ORDER`）。
      枠の左に担当の名前＋「◯項目」、枠の中にアラートのカードを横にならべ、**何枚でも1列で幅を分け合う**
      （`grid-auto-columns:minmax(0,1fr)`）。押すとその列のすぐ下に一覧が開き、押したカードに枠が付く（`.sel`）
      - 組み立ては **`_renderAlertTiles(wrap, tiles)` の1箇所**、見た目は CSS の `.awt-*` の一かたまり。
        🎨 **色は件数の数字とカードの左の細い線だけ**（カードの地は白・枠と見出しはグレー。左の担当の箱は地が水色＝左メニューの選択中と同じ `#BBD9F5`、文字だけ担当の色）＝ 落ち着いていて数字が目立つ。⚠️ 地を担当の色で塗りつぶさない（色が多くて見づらいと言われた）
        カードの短い名前は **`ALERT_TILE_LABEL`**（長い見出しは title と一覧の説明に出る）、列の薄い地の色は `ALERT_TILE_TINT`
      - 1枚ぶんは `renderWorkerAlerts` の中で **`addTile(key, opt)`** に足す（`addBlock` の隣）。
        ⚠️ **アラートを足すときは `addBlock` と `addTile` の両方に足すこと**（片方だけだと片方の形で出ない）
      - 0件のカードと、カードが1枚も無い担当の列は出さない（通算期間の精査だけ `keepZero` で0件でも出す）
      - 建設業（配属・退職・2号変更）と通算期間（未精査・精査済み）は、押すと一覧の上に切り替えのボタン（`menuEl`）が出る
      - 急ぎの期限カード（`_cardUrgent()`）は今までどおり赤く点滅し、カードの中に理由の1行を出す
    - `rows` … 前の形（下の1行の箱＋期限カード4つ）。**コードはそのまま残してあるので、戻すときは `'rows'` にするだけ**
  - 📏 **アラートの箱は1種類だけ＝`alertRowCss(key)`（1行の細い箱）。**
    中身を作るのは **`alertRowHtml(key, 見出し, opt)` の1箇所**
    （`opt` は `sub`＝見出しの右の小さい説明／`count`＝右の大きい件数／`right`＝いちばん右）。
    右の大きい件数は **`alertRowCount(key, '14名')` の1箇所**（22px。これより大きくすると
    行の高さ48pxが変わってそろわなくなる）、右端の「クリックで一覧表示 ▼」は
    **`alertRowMore(key, text)` の1箇所**
    - ⚠️ **件数は見出しの中に「（◯名）」で書かない。** `count` に渡して**右側に大きい文字**で出す
      ＝どの行も同じ位置で件数が読める（GLTの行も総務の行も同じ）
    - ⚠️ **箱を2種類に増やさない。** 以前は「大きなバナー」（`alertBannerCss`＝2px枠＋影＋26pxの数字＋
      2段組み）があり、総務のアラートだけ背が高く・太く見えていた（実際に「GLTのサイズにそろえて」と言われた）
    - **件数は見出しの中に「（◯名）」で入れる**（GLTの行と同じ書き方）。右上に大きな数字を置かない
    - 🏗️ 建設業の3つのボタン（配属報告・退職報告・2号変更報告）は**見出しと同じ行の右端**に出す
      （下の段に置くとその箱だけ高くなる）
  - 🧹 **アラートの箱には説明文を出さない。**
    タイトルと件数だけにして、**クリックして一覧を開いたときだけ、一覧のいちばん上に説明文を出す**
    （メインのアラート欄をすっきりさせるため）。説明文を出すのは **`_alertListDescHtml(key, text)` の
    1箇所だけ**（色は `alertOwnerStyle(key)` を見るので担当の色とそろう）。
    人数など動く数字が入る説明文は、`renderWorkerAlerts` 側では計算しない＝**`toggle*AlertList()` の中で
    渡された `list` から数え直す**（バナーを消したので、そこにしか値を持たないため）
  - サイドバーのチップは `_alertChipHtml` に `owner` を渡すと**担当の色が優先される**
    （呼ぶ側が渡した bg / border / color は上書きされる）
  - ⚠️ **期限超過（`.due-over`）は透明度を点滅させるだけ**なので担当の色は消えない。
    期限超過を赤に塗り替えないこと（だれの仕事かが分からなくなる）。
    知らせるのは点滅と【期限超過】【至急】の文字で足りる
- 🗂 **並び順は `ALERT_OWNERS` に書いてある順そのもの**＝ 全体 → 総務 → 企業担当 → GLT。
  `ALERT_OWNER_ORDER = Object.keys(ALERT_OWNERS)` なので**別に持たない**（ずれない）。
  **並べ替えたいときは `ALERT_OWNERS` の並びを入れ替えるだけ**
  - 外国人材のアラートは `renderWorkerAlerts` の中で `addBlock(キー, バナー, 一覧の入れ物)` に
    ためてから、最後にこの順でまとめて並べる。**同じ担当の中は足した順のまま**
  - ⚠️ **バナーと、その下に開く一覧の入れ物は必ず1組で `addBlock` に渡す**
    （離れると開いた一覧が別の場所に出る）
  - 凡例（`alertOwnerLegendHtml()`）も同じ並びを見る
- **凡例は `alertOwnerLegendHtml()` の1箇所**（外国人材のアラート欄のいちばん上に出る）。
  マークと同じ言葉は繰り返さない（「全体 全体」にならないように）
- 📏 **マークの大きさは `ALERT_MARK_PX`(26) / `ALERT_MARK_PX_SM`(17) の1箇所だけ。全部そろえる**
  - ⚠️ **`min-width` ＋ 左右の余白にしない**。「GLT」（半角3文字）と「総務」（全角2文字）で
    幅が変わって**バラバラに見える**（実際に言われた）。**幅と高さを同じ数字で固定**し、
    余白を持たせない＝必ず同じ大きさの正円になる
- 🚫 **マークを出さないところ**＝ サイドバーの「自分の担当のアラート」の内訳（`updateMyAlertSummary`）と
  「🔔 全体アラート」。欄が小さくて読みにくいので、**担当は文字の色だけ**で分かるようにしてある
- 🔽 **「自分の担当のアラート」は開閉できる。既定はたたんだ状態**（見出しと件数だけ）。
  **判定は `_myAlertOpen()` の1箇所だけ**で、`localStorage`（`kmt_my_alert_open_<user_id>`）に覚える
  （この端末・このユーザーだけ）。切り替えは `toggleMyAlertSummary()`。
  開いたときの内訳を押すとマイページが開く（**見出しは開閉、中身はマイページ**と役割を分ける）
- サイドバーのチップは `_alertChipHtml(..., cls, owner)` の**9番目の引数**にキーを渡すとマークが付く。
  マイページ側の大きい表示は `alertOwnerMark(key)` を直接置く
- 出る場所は3つ＝ 左メニューのお知らせ ／ 外国人材の画面のアラート ／ マイページ
  （`updateMyAlertSummary` の内訳チップも同じマークを見る）

### 外国人材アラート（サイドバーと画面上部バナー）

**`computeGlobalWorkerAlerts(list)` が唯一の算出元。判定ロジックをここ以外に書かない。**

- 対象は 🚨申請忘れ警告 / 📋更新リマインド / 🪪在留期限の更新待ち / 🏗️建設業就労管理システム報告 の4種
- 🏗️ **建設業の人材かは `_wkIsConstruction(w)` の1箇所だけ**（就労管理システム報告＝配属・退職・2号変更）＝ 人材の【分野】が入っていればそれ（`KENSETSU_FIELD_RE`＝建設・土木・建築・とび）、
  **分野が空なら所属機関の業種**（アラート用の SELECT に `kco:companies(industries,industry)` を付けてある／無ければ `allCompanies`）。
  > ⚠️ 以前は分野だけを見ていたので、分野が空の人材は退職しても退職報告のアラートに出なかった（177-007 若芝。2026/11 に実際に漏れた）
  - 🗓 **退職報告に出すのは今年退職した人だけ＝ `_retiredThisYear(left_date)` の1箇所**（退職日が空の人は出ない）
  - 🧾 **【分野】が空なら「必須項目の未記入」に数える＝ 出す人は `_reqFieldTarget(s)` の1箇所だけ**（在職中〈一時帰国中も・支援なしは除く〉／今年退職した人＝ `_retiredThisYear()`。配属前などは出さない）。
    定期報告対象外・退職済でも数えるよう `REQ_ALWAYS_IDS` と `REQ_GONE_COLS`（退職済でも数える列）に `applicant_field` を入れてある。条件の材料の退職日は `_wCondState` / `_wfCondState` の `leftDate`
- 🪪在留期限の更新待ち: apply_status が APPLY_DONE_STATUSES（審査完了以降）になってから
  VISA_UPDATE_WAIT_DAYS(30)日以上たっても、visa_expiry が空欄 or VISA_UPDATE_SOON_DAYS(120)日以内のまま。
  経過日数の起点は workers.apply_status_changed_at（saveWorker がステータス変更時に記録）→ apply_date → request_date
- 📋 **更新リマインドに出さない人材は `_renRemindSkip(w)` の1箇所だけ**（中身は `_renOtherApply(w)`＝ 認定・変更の申請が動いている人）。
  在留資格が変わる（変更・認定）ので、更新の確認は要らないため。
  `computeGlobalWorkerAlerts`（外国人材の画面・サイドバー）と `computeMyWorkerAlerts`（マイページの applyCheck）の**両方がここを見る**
- サイドバーのバッジ（`updateSidebarAlerts`）と外国人材ページのバナー（`renderWorkerAlerts`）は
  同じ関数・同じデータソース（`_alertSourceWorkers()`）を使うので、必ず同じ数字になる
- これらは **一覧フィルターに追従しない**（全人材で数える）。
  退職報告アラートのように、一覧では非表示になる人材が対象のものがあるため
- 期限カード（特例期間中／1・2・3ヶ月以内）、脱退一時金、退職予定日超過、在留情報未入力は
  従来どおり一覧フィルターに追従する
- ⏳ **期限カードを赤く点滅させる条件は `ALERT_CARD_URGENT`（カードのキー → 判定 → 文章）の1箇所だけ**。
  カードを増やすときはここに1行足す。読むのは `_cardUrgent()` / `_cardUrgentText()` の2つだけ

  | カード | 判定 | 条件（申請が止まったまま残りわずか） |
  |---|---|---|
  | `a0` 特例期間中 | `_tokureiUrgent()` | **新しい在留カードをまだ受け取っていない**（`TOKUREI_URGENT_DONE`＝発行完了・入国済み **以外**）のまま、特例期間の残りが `TOKUREI_URGENT_DAYS`(15)日以下 |
  | `a1` 1ヶ月以内 | `_visaPrepUrgent()` | 申請ステータスが `VISA_PREP_URGENT_APPLY`（申請準備中）のまま、在留期限の残りが `VISA_PREP_URGENT_DAYS`(15)日**未満** |

  - 特例期間を過ぎると在留の根拠が無くなり、申請準備中のまま期限を過ぎると特例期間にも入れないため、
    どちらも**残り日数がいちばん短い人**を先に出す
  - 枠に出す文章は **`_tokureiUrgentText()` / `_visaPrepUrgentText()` の1箇所ずつ**
    （「⚠️ 特例期間 あと◯日 の人材が ◯名 います」／「⚠️ 在留期限 あと◯日 の人材が ◯名 います」）。
    点滅は既存の `.due-over`
    - ⚠️ **申請ステータスの「当たり」を並べて判定しないこと**（`['審査中','審査完了']` のように書かない）。
      > ⚠️ **過去の事故**: 審査中・審査完了のときだけ点滅させていたので、審査が終わって
      > **発行待ち** に変えた瞬間に点滅が消えた（特例期間 あと6日 の人材が静かな枠のまま並んでいた）
  - **一覧（`toggleAlertList`）も同じ `_cardUrgent()` を見る**ので、件数と中身が必ず一致する。
    対象の人材は先頭に赤枠で並べる
  - 📐 **4つのカードの一覧は「残りがいちばん短い人」から出す。並べるのは `renderWorkerAlerts` の1箇所だけ**
    （`_cardLeftDays` ＝ 特例期間中は `tokureiDays` ／ほかは `days`）。
    `toggleAlertList` は**先頭に寄せるだけ**（`sort` は安定なので並びは崩れない）。
    > ⚠️ **過去の事故**: 並べていなかったので、一覧が登録順のまま
    > 「あと52日 → あと6日 → あと30日」とバラバラに出ていた（実際に出ていた）
- `allWorkers` は画面によって軽量 select で上書きされることがある。
  判定に必要な列が無い場合は `_alertSourceWorkers()` が専用取得分（`_sidebarAlertData`）にフォールバックする
- 在職ステータスが **辞退/キャンセル** と **支援機関変更済み** の人材は全アラートの対象外。判定は `isAlertExcludedWorker(w)` の1箇所だけ。
  表記ゆれを拾うため「辞退」「キャンセル」の部分一致で見ている
  - 📦 **一覧でも【過去の人材】に入る**（`workerBucket()` は在職ステータスだけの `_isAlertExcludedStatus()` を見る。下の節）
  - 🧪 **テスト用のデータはどのアラートにも出さない＝ 判定は `_isTestRow(o)` ＋ `TEST_ROW_RE` の1箇所だけ**（名前・企業名に「テスト」／「TEST1」「◯◯ test」／企業番号 DEMO）。
    `isAlertExcludedWorker()` が人材とその所属機関を見るので外国人材のアラートは全部外れる。ほかに通すのは 面談記録の記入待ち（`loadMeetingTodos`）・電子サイン待ち（`loadSignTodos`）・
    求人・候補者アラート（`computeJobAlerts` の求人・求人登録・候補者・発注書）・通算期間の精査（`computeHistoryVerifyStats`）。
    ⚠️ **一覧には残す**＝ `workerBucket()` と更新状況リストは `_isAlertExcludedStatus()`（テストを見ない）。新しいアラートを足すときも `_isTestRow()` を通すこと
  - 呼ぶのは4か所＝ `computeGlobalWorkerAlerts` ／ `computeMyWorkerAlerts` ／
    `missingRequiredFields` ／ **`renderWorkerAlerts` の中の「一覧フィルターに追従するぶん」のループ**
  - ⚠️ **最後の1つを書き忘れていて、期限カード・脱退一時金・退職予定日超過・在留情報未入力の
    4つにだけ辞退／キャンセルの人材が出ていた**（実際に出ていた）。
    アラートを数えるループを足したら、**必ず `isAlertExcludedWorker(w)` を先頭に入れること**
- 🚫 **未記入アラートの対象にしない項目は `WORKER_REQUIRED_FIELDS` から外す**（薄い赤も同時に消える）。
  いま外してあるのは **在留カード履歴（`residence_card_history`）** と
  **大房側ドライブURL（`drive_url`）**＝ どちらも本人・KMT側だけでは埋められない欄のため
  （記入そのものは今までどおりできる）
- 10番「通算期間と過去の就労先」の**自動計算した5年満了日は、8番の `wf_tg2_expiry` に自動で入る**
  （`syncTokuteiExpiryToForm()` の1箇所。`renderTokuteiCalc` から毎回呼ぶので2つの欄がズレない）。
  モーダルを開いたときの反映はスナップショットより前に走るので、開いただけでは未保存あつかいにならない
  - ⚠️ **そのぶん、開いて閉じただけでは `tg2_expiry` がDBに書かれない。**
    以前これで一覧の「5年満了日」が「-」のままの人材が182名いた（実際に起きた）。対策は2つ:
    1. **一覧などで5年満了日を読むのは `worker5yExpiry(w)` の1箇所だけ。**
       `tg2_expiry` が空なら `tokutei_history` から同じ式で計算して返す
       （人材一覧・更新状況リスト・並べ替えが同じ値になる）
    2. モーダルを開いたとき `_fillBlankTg2Expiry()` が、**8番が空のときだけ**
       10番の計算結果をDBにも入れる。**すでに値が入っている人材は触らない**
       （手で直したものを勝手に書き替えないため）。`updated_at` / `updated_by` も書かない
- 🧾 通算期間の精査状況は `computeHistoryVerifyStats()` が算出元（`done` / `todo` の件数と両方の一覧）。
  外国人材ページは数字を押すとその一覧、マイページは `setMyHvTab()` で切り替える。
  **全員精査済みでも表示は残す**（精査済みの一覧を見られるようにするため）
- ⚠️【要確認】通算期間不明（`workers.history_unknown`）は `isHistoryUnknown(w)` の1箇所で判定し、
  一覧の「5年満了日」に `historyUnknownBadge()` を出す（人材一覧・更新状況リストの2か所）。
  アラート欄にも一覧が出る（`toggleHistoryUnknownList`）。
  **軽いSELECTでも読めるよう `WORKER_ALERT_SELECT_COLS` に列を入れてある**
- 必須項目の未入力アラートは `missingRequiredFields(w)` が唯一の算出元（パスポート期限・出入国の情報）。
  パスポート期限の必須判定は `isPassportExpiryRequired(w)`（申請種別が「認定」以外で必須）
- **判定条件を変えるときは `computeGlobalWorkerAlerts` だけを直せばよい**

### 🔐 暗証番号（ログイン・変更）は DB の関数だけ（2026/12/14 の安全点検を受けて）

- **`users.pin_code` を画面から読み書きしない。** 通信は **`_pinRpc(fn, args)` の1箇所だけ**（⚠️ `sbFetch` を通さない＝ 送った暗証番号を操作ログ `kmtLog` に残さない）
  | すること | DB の関数 | 画面 |
  |---|---|---|
  | ログイン | `verify_pin(p_user_id, p_pin)`＝ 合えばその人の行（id・name・email・role・position）／合わなければ0行。まちがいは `pin_attempts` に残り、3回続けてまちがえる（前に合った時より後・15分以内）と `too_many_attempts` | `checkPin()` |
  | 自分の変更 | `change_my_pin(p_user_id, p_old, p_new)`＝ true／false | `changePinCode()` |
  | ほかの人の変更 | `admin_set_pin(p_admin_id, p_admin_pin, p_target_id, p_new_pin)`＝ 管理者＋**管理者自身の暗証番号**が要る | `saveUser()` → `_userSetPin()`（欄は `uf_pin` ＋ `uf_my_pin`） |
- 新しいユーザーの最初の暗証番号は DB の既定（0000）。`saveUser` は `pin_code` を送らない
- 🔁 **最初の暗証番号（`PIN_DEFAULT`＝0000）のままの人は、ログインのときに新しい番号を決めるまで中に入れない**＝ `checkPin()` が 0000 で照合できたら `_pinNewMode(true)`（`#pinNewBox`）→ `submitNewPin()` が `change_my_pin` で変えてから `_pinLoginDone()`（ふつうのログインもここを通る）。
  決めさせない分かりやすい番号は **`_pinWeak()` の1箇所**（同じ数字4つ・1234 など。マイページの変更も同じ）
- 🚪 **全員に一度ログインし直してもらう日時は `PIN_RELOGIN_FROM` の1箇所**（2026-12-15 0:00。null でやめる）＝ それより前にログインしたままの人は、開いたとき（`initLogin`）と開いたままの画面（`_checkForceActions`）で一度ログアウト。判定は `_pinReloginDue()`
- **`users` を読む列は `USER_SAFE_COLS` の1箇所だけ**（`pin_code` を入れない）。select を書いていない `users` への通信（PATCH / POST の返りも）には `_sbFetchOne` が自動で付ける。
  ⚠️ **`users?select=*` と書かない**（DB で `pin_code` の列を公開キーから読めなくしてあるので、通信がまるごと落ちる）。**`users` に列を足したら `USER_SAFE_COLS` にも足す＋ DB でその列の GRANT も足す**
  - 🛡 **DB（2026/12/14 に入れた）**＝ `users` は列ごとの権限（`pin_code` だけ公開キーから読み書き不可）／`audit_trigger_func()` は `pin_code` を記録しない（前の91件も消した）／`audit_log` は更新も `trg_audit_log_guard_upd` で止める（消す・直すのは `kmt.audit_purge` を立てたときだけ）。`verify_pin` は最後にログインできた時より後のまちがいが3回で止める
- 🧹 **`INTRO_DECISION_SEED` / `JOB_PROGRESS_SEED` は空の配列**（取り込みは済んだ。公開リポジトリに実データ＝人材名・企業名・金額を置かない）。⚠️ **kmt.html に実データのシードを埋め直さない**
- 🎫 **入館証（2026/12/25〜・ver.20261225.9）**＝ 暗証番号が通った人にだけ渡す合鍵。`checkPin()` は `verify_pin` ではなく **`kmt_login(p_user_id, p_pin)`** を呼び（中で `verify_pin`）、返りの `token` を `_kmtTokenSet()` が localStorage の `kmt_session_token` に置く（読み書きは `_kmtToken()` / `_kmtTokenSet()` の1箇所だけ）
  - DB は `kmt_sessions`（sha256 だけ・60日・RLS有効でポリシーなし）。確かめるのは `kmt_session_user(p_token)`、消すのは `kmt_logout(p_token)`。0000 のままの人には渡さない。暗証番号を変えると、その人の入館証は全部使えなくなる（`trg_kmt_sessions_on_pin`）
  - **大房DBの `kmt_…` の機能を呼ぶのは `ofusaBridge(fn, args)` の1箇所だけ**（`ofusaRpc` / `ofusaInsertIntake` はここを通る）＝ 大房の Edge Function `kmt-bridge` が入館証を確かめてから返す。⚠️ `ofusaFetch('rpc/kmt_…')` と直接呼ばない（大房側で閉じる予定）
  - 入館証が無い・切れているときは `_kmtSessionLost()` がログインし直しの案内を出す
- ⚠️ まだ残っている大きな穴＝ ほぼ全部の表で RLS が無効（公開キーで読み書きできる）／ログイン済みかはブラウザの `kmt_current_user` を信じているだけ。本当に直すには Supabase Auth ＋ RLS（段階的な作り替え）

### 🔐 大事な書き込みは暗証番号つきの DB 関数だけ（セキュリティS2 ／ 2026/12/25）

- **暗証番号をたずねるのは `askMyPin(why)` / `withMyPin(why, fn)` の1組だけ**（入れた番号はメモリに `PIN_CACHE_MS`＝10分だけ覚える。localStorage には書かない）。`fn(pin)` の返りが暗証番号ちがい（`_isPinNg()`＝ err:'PIN_NG' ／ pin_ok:false ／ ok:false で err なし）なら1回だけたずね直す
- 👤 **`users` の書き込みは DB の関数だけ**＝ `admin_user_save`（追加・変更。書ける列は関数の中の一覧だけ／新しいユーザーは user_pins に 0000 を入れる）／`admin_user_delete`／`admin_users_set_team`（管理者＋暗証番号＝ `_kmt_admin_ok()`）／`my_profile_save`（本人＋暗証番号・名前とアイコンだけ）。画面からは `_adminUserRpc()` を通す。⚠️ **マイページで自分の役割は変えられない**（前は自分で管理者にできた）
- ⚙️ **`app_settings` の書き込みは `appSettingWrite()` / `appSettingSave()`（＝ DB の `app_setting_write`）の1箇所だけ**。だれでも書けるキーは `APP_SETTING_OPEN_KEYS`（DB の関数の open_keys と**必ずそろえる**）、ほかは管理者＋暗証番号。⚠️ `sbFetch('app_settings…', {method:'POST'/'DELETE'})` を書かない
- 🔑 STOCK の ID・パスワードは `stock_secret_list_v2` / `stock_secret_set_v2`（見るのも暗証番号が要る＝ カードの［🔓 表示する］＝ `stockUnlockSecrets()`。一度開いたら画面にいるあいだは取り直さない）
- 💴 返金口座は `refund_account_get_v2` / `refund_account_set_v2`（暗証番号を覚えていなければ［🔓 暗証番号を入れて開く］＝ `rdfAcctUnlock()`）
- 🔒 **2026/12/25 に閉じたもの**＝ `users` は公開キーから読むだけ（追加・変更・削除の権限なし）／`app_settings` も読むだけ／古い `stock_secret_list`・`refund_account_get`・`refund_account_set` は公開キーから呼べない（v2 が中で使う）／`stock_secret_get`・`stock_secret_set` は消した／`sync_apply_records` は毎日の自動実行だけ／**`users.pin_code` の列は消した**（暗証番号は `user_pins` のハッシュだけ。`_kmt_pin_sync` のトリガーも消した）

### 🎫 管理者用の関数は入館証で確かめる（2026/12/25）

- **Supabase に送るヘッダーは `_sbHeaders()` の1箇所だけ**（`_sbFetchOne` / `sbFetchPage` / `_pinRpc` / `_jobShareRpc` / `_refundRpc` / `_stockRpc` / `_yoryoRpc` が通す）＝ 入館証（`_kmtToken()`）があれば `x-kmt-token` を付ける
- DB は **`_kmt_req_check(p_user_id)`**＝ ヘッダーの入館証の人（`_kmt_req_uid()`＝ `kmt_session_user`）と `p_user_id` が同じでなければ `SESSION_NG`。
  入れてあるのは `_kmt_admin_name` / `_job_share_admin`（＝ `audit_archive_*` / `job_share_admin_*` / `sr_ext_admin_*`）と `kmt_system_health` / `yoryo_ext_report` / `yoryo_quiz_admin` / `yoryo_quiz2_admin` / `yoryo_quiz_save` / `yoryo_quiz2_save`
  - ⚠️ **新しく管理者用の関数を作るときは、役割を見る前に `perform public._kmt_req_check(p_user_id::text);` を書く**（職員の番号はログイン画面の一覧から見えるので、番号だけで通さない）
  - 効かせるかは `private_settings.session_enforce`（`on`／`off`）。画面が入館証を送るようになった版を出してから `on` にする
- 画面は `SESSION_NG` が返ると `_sbSessionNg()` → `_kmtSessionLost()`（ログインし直しの案内）

### 🗂 公開リポジトリから外した業務データ（セキュリティS3 ／ 2026/12/25）

- 💴 **支援委託費の実績（過去のExcel）は DB の `fee_actuals`（管理番号 × 月で1行・`amount` は jsonb＝数字か「退職」などの文字）**。RLS 有効・ポリシーなし。
  読むのは **`_loadFeeActuals()` の1箇所だけ**（DB の `fee_actuals_get(p_token)`＝ 入館証が要る）。呼ぶのは `loadFeeExcluded()` の先頭＝ 支援委託費の表・売上への同期・請求書CSV が同じものを見る。中身は今までどおり `FEE_ACTUALS`
- 📊 **O-Link 案件進捗の共有リンクは DB の `private_settings`（キー `org_view_url`）**。読むのは `_ofusaViewUrl()`（DB の `private_setting_get(p_token, p_key)`＝ 入館証が要る・読めるキーは関数の中の一覧だけ）。iframe と［別タブで開く］が通る
  - ⚠️ リンクのトークンは前の公開リポジトリに残っているので、大房（O-Link）側で作り直したら `private_settings.org_view_url` を書き替える
- 🔒 使っていない表（`apply_record_edits` / `apply_record_imports` / `apply_records` / `mail_templates_backup_20261221`）は RLS を有効にして公開キーの権限を外した（`apply_records` は毎日の `sync_apply_records` だけが使う）
- 🖼 **写真の置き場 `photos` に入れられるのは顔写真（`avatar_<有効なユーザーid>.<png|jpg|jpeg|gif|webp>`）だけ・画像だけ・2MBまで**（ポリシー `kmt_avatar_upload`＝新規／`kmt_avatar_update`＝上書き（`x-upsert`）。入れるのは `uploadMyAvatar()`）。⚠️ 名前は必ず `objects.name` と書く（2026/12/28 まで `users.name` とくらべていて、だれも顔写真を入れられなかった）。使っていない `chat-files` は非公開
- ⚠️ **kmt.html に業務データ・共有トークンを埋め直さない**。リポジトリに置いていた確認用の画像（png）も消した＝ 画面の写しはリポジトリに置かない

### 🔒 社内の画面だけが使う表を閉じる計画（2026/12/25 洗い出し・まだ閉じていない）

- 公開キーで読める表 132／154・消せる表 125（2026/12/25）。分け方は4つ
  - A 社内の画面だけ（約100）＝ 入館証（`x-kmt-token`）が無いと読めないポリシーにする。**全員が入館証を持つまで待つ**（そう決めた）
    - ✅ **読むだけで確かめる関数＝ `_kmt_req_ok()`（2026/12/27 に作った・まだどの表にも付けていない）**＝ ヘッダーの入館証が有効で、ユーザーが有効なら true（last_used_at を書かない＝ GET のポリシーで使える）。表を閉じるときは `using (public._kmt_req_ok())` のポリシーにする
    - 🎫 **ログインしているのに入館証が無い人は、開いたとき・開いたままの画面で一度ログインし直してもらう＝ 判定は `_kmtTokenMissing()` の1箇所**（言い方は `KMT_TOKEN_MISSING_MSG`）。2026/12/27 時点で有効なユーザー32名のうち入館証があるのは11名（入館証ができる前・古い画面でログインしたままの人がいた）
    - 🎫 **入館証の文字が残っていても期限切れ・暗証番号の変更で使えなくなっていれば同じくログインし直し＝ `_kmtTokenAlive()`**（`_checkForceActions` から `KMT_TOKEN_CHECK_MS`(10分) に1回 `kmt_session_user` に聞く。通信の失敗では使えるあつかい）
  - B ログインなしの外部ページ（`#candform` / `#regsign` / `#yoryoext` / `#jobform` / `#hearing`）＝ リンクの token で確かめる SECURITY DEFINER の関数に移してから閉じる
    - ✍️ `#regsign` は移した（2026/12/25）＝ 読むのは `reg_sign_open(p_token)`（見せてよい列だけ）／書くのは `reg_sign_submit(p_token, p_signature)`（画像だけ・一度だけ）。画面は `openRegSignByToken` / `regSignSubmit`（`_pinRpc`）。表はまだ閉じていない
    - 🌐 `#yoryoext` は移した（2026/12/25）＝ `yoryo_ext_open(p_token, p_taker_id)`（リンク・受験者〈そのリンクの人だけ〉・版・自分の受験の記録。最後に見た時刻もここで残す）／`yoryo_ext_register`（受験者の登録）／`yoryo_ext_pdf`（本文のPDF）。画面は `openYoryoExtByToken` / `yoryoExtRegister` / `_yoryoExtStart` / `_yoryoLoadAttempts` / `_yoryoGetPdf` の `_yoryoExt` の分岐。試験そのもの（start / submit）は前から関数
    - 📄 `#jobform` は移した（2026/12/25）＝ `job_form_open(p_token)`（リンク＋求人案件の画面に要る列だけ＝ 金額・担当・社内メモは返さない）／`job_form_draft`（一時保存）／`job_form_submit`（回答の記録＋求人案件への反映＝ 書ける列は `_job_form_write_cols()`・sheet_ext／sheet_meta／受付日／登録支援機関のコードも DB）／`job_form_orgs` / `job_form_org_add`（登録支援機関の検索・新規登録＝ 番号は DB が振る）／`job_apply_submit`（求人登録リンク＝ 案件と続きリンクを作る。進捗・登録元・受付日は DB が入れる）。画面は `openJobSheetFormByToken` / `saveJobFormDraft` / `submitJobForm` / `_jsfLoadOrgs` / `saveJsfOrgNew` / `submitJobApply`。社内の下見（token なし）は今までどおり。⚠️ **求人票の項目（`JOB_SHEET_GROUPS` の col）を足したら DB の `_job_form_sheet_cols()` にも足す**（足さないと外部の画面に出ず・保存もされない）
    - 🧑 `#candform` は移した（2026/12/25）＝ `cand_form_open(p_token)`（リンク＋候補者の本人に見せてよい列だけ＝ 社内メモ・担当・評価・状況は返さない。外に出さない列は `_cand_form_hidden_cols()` の1箇所）／`cand_form_draft` / `cand_form_submit`（履歴書リンク＝ 書くのは `_cand_form_pick()` を通した列だけ・受付日と有効期間は空のときだけ DB が入れる）／`cand_apply_dup`（募集リンクの二重登録の確認＝ 期限だけ返す）／`cand_apply_jobs`（求人サイトの求人コード → 番号・分野・職種）／`cand_apply_submit`（候補者・続きリンク・求人への紐付けを作る＝ 状況・受付日・有効期限・【テスト】は DB が入れる。期限内の同じ人は `DUP_LIVE`）。画面は `openCandFormByToken` / `saveCandFormDraft` / `submitCandForm` / `findCandDup` / `_applyPfLoadJobs` / `_submitApplyFormBody`。外部（ログインなし）では一次面接の質問（`interview_questions`）を読まない。⚠️ **候補者の表に社内だけの列を足したら `_cand_form_hidden_cols()` にも足す**（足さないと本人に見えて・書けてしまう）
    - 📝 `#hearing` は移した（2026/12/25）＝ `hearing_submit(p_row, p_line)`（token の無いリンクなので、入れられる列を決め・進捗／登録元は DB が入れ・10分に20件を超えたら `RATE_NG`。📱 LINEグループの作成依頼のチャット投稿も同じ関数）。画面は `submitHearingForm`
    - ✅ **これで外部ページ（B）は全部、表を直接読み書きしなくなった**。表を閉じるのは A（社内の画面）といっしょに
  - C 外のシステム（GAS＝ mail_inbox・workers ／ WordPress＝ candidates・job_progress・hp_* ／ 案シス ansys.gyosei-cambo.com＝ chat_rooms・chat_messages・workers）＝ 持ち主と相談してから
  - D Realtime（チャット）＝ 表を閉じると止まるので A と一緒に見直す

### 🔑 Supabase のログインへの作り替え（ルート2 ／ 段階的に）

- ① 新しい登録を止めた（Auth の設定で signup を無効。管理画面でユーザーが押した）
- ② **2026/12/29 に社員32人ぶんのログイン用の箱（`auth.users`）を作った＝ `auth.users.id` は `public.users.id` と同じ**（ひも付けの列は持たない＝ ポリシーは `auth.uid()` をそのまま `users.id` とくらべる）
  - メールは架空の `<users.id>@staff.kmt.invalid`（実のメールは入れない＝ 何も送られない）、`app_metadata.kmt_staff=true`。パスワードは GoTrue が作った乱数のハッシュだけ＝ だれも知らない＝ **この箱だけではログインできない**
  - 作ったのは Edge Function `kmt-auth-setup`（1回だけ動かして、いまは何もしない＝ 410 を返す）
  - 新しく足した社員の箱は ③ の窓口が作る／消した社員の箱は `admin_user_delete` が消す（2026/12/29。`app_metadata.kmt_staff` の箱だけ・入館証 `kmt_sessions` も一緒に消す）
- ③ **2026/12/29（ver.20261229.1）＝ 入館証と Supabase のログイン（JWT）を取りかえる Edge Function `kmt-auth-session`**（verify_jwt なし・ヘッダー `x-kmt-token` を DB の `kmt_session_user` で確かめる＝ 暗証番号はここでは受け取らない）。
  箱が無ければここで作る（新しく足した社員）→ magiclink の hashed_token を中で verifyOtp して session を返す（メールは送らない）
  - 画面は **`_kmtAuthEnsure()` の1箇所だけ**（置き場所は localStorage の `KMT_AUTH_KEY`＝`kmt_auth_session`。期限の `KMT_AUTH_EARLY_SEC` 前に `/auth/v1/token?grant_type=refresh_token` で延ばす・`onLoginSuccess` と10分ごと）。入館証が変わる・消えると `_kmtTokenSet()` が捨てて取り直す
  - ⚠️ **いまは受け取るだけ＝ `_sbHeaders()` の Authorization は今までどおり公開キー**（JWT を付けると role が authenticated になり、いまの anon の権限が効かなくなるため）。切り替えは ④ のあと
- ④ **2026/12/29（ver.20261229.2）＝ 通信の Authorization を JWT にした＝ 決めるのは `_sbBearer()` の1箇所だけ**（JWT が期限内〈60秒より先〉ならそれ、無ければ今までの公開キー。`KMT_AUTH_USE`＝false で全部公開キーに戻る）。
  通るのは `_sbFetchOne` / `sbFetchPage` / `_sbHeaders()`（rpc の5つ）＝ 送るのは **`_sbFetchAuth(url, init)` の1箇所**（JWT で 401 なら捨てて公開キーで1回送り直す）。顔写真の置き場・Realtime・外部ページ（ログイン前）は今までどおり公開キー
  - DB は調べたら `authenticated` に anon と同じ権限・ポリシーがもう付いていた（表132・関数113・置き場の3つ）＝ 権限は足していない
  - 有効な社員かを見る関数 **`_kmt_auth_staff()`**（auth.uid() が users.id で有効）を作った＝ ⑤ のポリシーで使う（いまはどこにも付けていない）
  - ⚠️ 新しく表・関数を作るときは anon に付けた権限を **authenticated にも**付ける（付けないと JWT の人だけ読めない）
- ⑤ まだ：画面が全部 ③ のログインに移ったら、anon の権限を少しずつ外す

### 🛡 XSS対策（2026/12/27）

- **`esc()` は `"` も `&quot;` にする**＝ `title="${esc(x)}"` `value="…"` から抜け出せない。⚠️ **`'` は変えない**（`esc(x).replace(/'/g,"\\'")` と書いてある onclick があるため）
- onclick の `'…'` の中に人の名前などを入れるときは **`jsq(x)`**（JS の文字列 → HTML の属性の順に守る）。新しく書くところはこれを使う
- 🧹 **保存してある書式つきの文（列名が `html` か `〜_html`）は読み込んだときに `_safeHtml()` が危ない部品を外す＝ 通すのは `_sbSanitizeRows()` の1箇所だけ**（`_sbFetchOne` / `sbFetchPage` の返り）。外すもの＝ script・iframe・object・embed・form などの要素／`on◯◯` の属性／`javascript:` などのリンク（画像の `data:image` は残す）
  - ⚠️ **書式つきの文を新しい列に持つときは、列名を `〜_html` にすること**（そうしないと読み込みで掃除されない）
  - ⚠️ `sbFetch` を通さずに `fetch` で直に読む書式つきの文は、出す前に自分で `_safeHtml()` を通す
- 🧪 **確かめ方＝ ためし文（`"q'<xss-probe>`）を全部の文字の列に入れたデータで各画面・詳細を開き、`xss-probe` の要素ができないかを見る**（2026/12/27 に全45画面＋人材・候補者・求人・要望の詳細で0件）。直したのは 所属機関の絞り込み（都道府県・担当）・申請記録の担当の絞り込み・onclick の中の名前（チームの名前・シフト管理・メンションの候補・社内チャットの相手など39か所を `jsq()` に）
- ⚠️ **`_shiftEsc()` や `esc()` を onclick の `'…'` の中に使わない**（`'` が `&#39;` のまま中に入り、押したときに文字列が切れる）＝ `jsq()` を使う

### 🔒 外から読む部品（CDN）は版を固定して中身の印を付ける（2026/12/28）

- 外のサイトから読む部品は4つだけ＝ Supabase（head の `<script>`）／JSZip・pdf.js・pdf.js のワーカー（**`CDN_LIBS` の1箇所**）。どれも jsDelivr の npm の配布ファイルを**版を固定して**読み、`integrity`（sha384）と `crossorigin="anonymous"` を付ける＝ 配信元で中身がすり替えられたら、ブラウザが読み込みを止める
  - 読むのは **`_cdnScript(key)`（script タグ）／`_cdnBlobUrl(key)`（ワーカー＝ fetch で中身を確かめてから blob の URL）の2つだけ**
  - > ⚠️ 前は Supabase を `@2`（いつでも最新）で読んでいて、しかも最新版には `supabase.min.js` が無く、jsDelivr が自動で作ったファイルが届いていた（印を付けられない）。いまは `@2.121.0/dist/umd/supabase.js`
- ⚠️ **版を上げるときは URL と印を必ず一緒に直す**（片方だけだと読み込めず、Supabase なら画面がまるごと動かない）。印の作り方＝ npm の tarball を落として `openssl dgst -sha384 -binary <file> | openssl base64 -A`、そのあと jsDelivr から直接落とした中身でも同じ印になるか確かめる
- ⚠️ **新しく外の部品を足すときも `CDN_LIBS` に入れて印を付ける**（cdnjs など別の配信元を直に書かない）

### 🗑 公開キーで消せる表はアプリが消す表だけ（2026/12/28）

- 公開キー（anon / authenticated）の DELETE は、アプリが削除に使う82の表だけに残した（43の表から外した。外した一覧は DB の `security_grant_backup_20261228`）。TRUNCATE / TRIGGER / REFERENCES は全部の表から外した
- ⚠️ **新しく行を消す（DELETE）処理を作るときは、その表に anon の DELETE があるか確かめる**（無ければ `permission denied` で断られる。要るなら `grant delete on public.<表> to anon` を個別に書く）
- 論理削除の表（`SB_SOFT_DELETE_TABLES`）はゴミ箱の完全削除で消すので、新しく足したら DELETE が付いているか確かめる

### 📣 必ず読んでもらうお知らせ（全員・確認を押すまで先へ進めない）

- **中身は `MUST_READ_NOTICES` の1箇所だけ**（`key`／`ver`＝文を借りる WHATS_NEW の版／`until`＝出す最後の日／`title`／`lead`）。文は WHATS_NEW の同じ版の items をそのまま出す（2つ持たない）
- 出すのは `showMustReadNotice()`（ログインのあと＝ `onLoginSuccess` の権限のお知らせの前／開いたままの画面＝ `_checkForceActions`）。✕・背景・Esc では閉じない＝「内容を読みました」のチェックで［確認しました］が押せる（`closeMustReadNotice()`）
- 見たかは `localStorage`（`kmt_must_read_<user_id>`）＝ その端末ごと。⚠️ 開いたままの古い画面には出ないので、すぐ全員に出したいときは `app_settings.min_app_version` を上げて読み直させる

### 👥 人材登録の二重登録チェック

- 一覧に出てこないと「まだ登録されていない」と思って何度も登録してしまうので、
  **新規登録の前に同じ氏名の人材がいないか必ず聞く**（実際に同じ人が3件できた）
- **氏名くらべは `_dupNameKey()` の1箇所だけ**（前後・途中の空白と大文字小文字を無視する）
- **探すのは `_findDupWorkers()` の1箇所**。⚠️ **手元の `allWorkers` ではなくDBに聞く**
  （画面によっては軽いSELECTで上書きされていたり、読み込みが終わっていないことがあるため）。
  取得に失敗したときの控えとして `allWorkers` も見る
- 確認の文面は **`_confirmDupWorker()` の1箇所**（管理番号・企業・在職ステータス・登録日を並べて出す）。
  ［やめる］が既定で、［それでも新しく登録する］を押したときだけ進む
- 保存したあと、**一覧に入ったかその場で確かめる**（`_justRegisteredWorkerId`）。
  出ていなければトーストで知らせる＝「登録したのに出ない」を黙って起こさない

### 🛫 一時帰国は何回分でも（`workers.temp_returns`）

- 1行＝1回の一時帰国 `{from:帰国日（出国）, to:再入国日（入国）, note}`。画面は【8. 支援情報】の `#wf_temp_ret_rows`（`renderTempReturnRows()`／足す `addTempReturnRow()`／消す `removeTempReturnRow()`／直す `updateTempReturnRow()`）
- **いちばん新しい帰国日の行が【今回】＝ 従来の `return_home_date` / `return_jp_date` にも入れる（`_tempRetSyncHidden()` の1箇所だけ）**。欄 `wf_return_home_date` / `wf_return_jp_date` は type=hidden で残してある＝ お知らせ・支援スケジュールの自動反映・必須判定は今までどおり
- ほかの画面（決定報告・更新チェック・支援スケジュール）は2つの列だけを書くので、開いたとき `initTempReturnRows()` がその組が無ければ1行足す
- 2026/12/18 に、日付が入っていた78名ぶんを1行目として入れた

### 🛫 転出・転入手続き日付の必須（脱退一時金「あり」のときだけ）

- **判定は `_reqTransferInfo()` の1箇所だけ**＝ 一時帰国の情報が要るとき（`_reqTempReturnInfo`）で、かつ【脱退一時金の予定】が「あり」。欄（`wf_lump_sum_detail`）も「あり」のときだけ出る
- > ⚠️ **過去の事故**（2026/12/18）: 一時帰国日を入れただけで必須にしていたので、「なし」の人は欄が出ないのに未記入アラートから消えなかった（ウスマン担当の4名）
- マイページの「必須情報の未入力」の行には、どの項目が未入力かを出す（`i.fields`。2つまで＋ほか◯・title に全部）

### 🏢 配属日・就労開始日の必須（配属前は外す）

- 🚫 **配属日（`joined_date`）は未記入アラートに出さない**（`WORKER_REQUIRED_FIELDS` から外した。配属前は決まっていないことが多く、ほかを全部入れても出続けたため）
- 就労開始日は在職ステータスが **`REQ_ASSIGN_SKIP_STATUS`（配属前）のあいだは必須にしない**。判定は **`_reqAssigned(s)` の1箇所**（`WORKER_REQUIRED_FIELDS` の `cond`）＝ 未記入アラート・保存時の確認・欄の薄赤が同時に追従する。在職中などに変えれば、空なら出る
- 🛂 **パスポート期限・在留カード番号は必ずアラートに出す＝ `REQ_ALWAYS_IDS` の1箇所**（パスポート番号はアラートに入れない）（定期報告対象外の人材でも数える。退職済は今までどおり数えない）。
  パスポート期限は申請種別に関係なく必須（`isPassportExpiryRequired()` は常に true）。在留カード番号だけは今までどおり `_reqResidenceInfo`（認定で入国前はカードが無いので出さない）

### 🔍 外国人材の一覧の検索（`#wSearchInput`）

- 当たるかは **`_wSearchHit(w, q)` の1箇所だけ**＝ 氏名・**フリガナ（`name_kana`）**・国籍・企業名・管理番号。くらべ方は `_navFindNorm()`（ひらがな／カタカナ・全角半角・空白の違いを無視）

### 🔢 外国人材の管理番号（自動採番）

- **番号を付けるのは DB のトリガー `workers_assign_management_no` の1箇所だけ**（`workers` の BEFORE INSERT/UPDATE）。
  **管理番号が空欄のまま保存されたとき**に「所属機関の番号(3桁)-連番(3桁)」を入れる（例 `006-016`）
  - 枝番の企業（`91-1` / `91-2` / `91-3`）は**親の番号（`091`）で通し番号**にする（YSKの実データがそうなっている）
  - 連番は**使ったことのある番号の最大＋1**＝ 削除済み・`旧◯◯-◯◯◯`・支援委託費の入力（`worker_fee_overrides` /
    `fee_excluded_workers` / `fee_kept_workers`）に残っている番号も数える。
    ⚠️ 支援委託費の入力は管理番号で結び付いているので、**番号を使い回すと前の人の入力が新しい人に付く**
  - 同時に2人が登録しても同じ番号にならないよう、企業番号ごとに `pg_advisory_xact_lock` を取る
  - 付けないもの＝ 入力済み（手で入れた番号は守る）／所属機関なし／企業番号が数字でない（`DEMO`）／削除済み／辞退・キャンセル
  - 👪 **家族滞在も付けない**（家族の番号＋「家1」で手で付ける＝ `006-001-家1`）。判定は
    **希望在留資格（`desired_visa`）に家族滞在 → 空ならいまの在留資格（`visa_status`）**。
    画面の同じ判定は **`_mnoIsFamily()` の1箇所**、欄の下の案内の文面は **`_wfMnoHintText()` の1箇所**
    （⚠️ トリガーと同じきまりにそろえること）
- ⚠️ **画面では番号を作らない。** 以前は `onWorkerCompanyChange()` が作っていたが、企業番号「6」を3桁にそろえずに
  `6-001` を作ったり、決定報告・候補者から作った人材には付かなかったりした（空欄の人材が残っていた）
- 保存したら DB が付けた番号を欄に戻すのは **`_wfShowAssignedMno()` の1箇所**（`afterManualSave` のスナップショットより前に呼ぶ＝未保存の印が付かない）。
  欄の下の案内は `_wfMnoHint()`（id は `wfMnoHint`。⚠️ `wf_` で始めない）

### 📋 外国人材の申請ステータス（選択肢）
- 💳 **支払い待ち**＝ 審査完了と発行待ちのあいだ（申請記録の `VA_STATUSES`・`APPLY_DONE_STATUSES` にも同じ並びで入れてある）
- 🔗 **②在留情報の「指定書発行日／在留カード発行日」（`workers.visa_issue_date`。項目名は `_visaIssueLabel()`＝認定・変更／更新で変わる）**＝ 入れると `_syncIssueToTokutei()` が 10. 通算期間の行（1号・特定活動＝A.／2号＝B.）に入れ、保存で `_saveIssueToApplication()` がいちばん新しい申請記録に `issue_date`・`new_visa_expiry`・`new_residence_card_no` を残す（申請記録の列「発行日→新期限」）。発行完了の欄（`panel_new_issue_date`）からも入る

- **選択肢と並びは `APPLY_STATUSES` の1箇所だけ**（人材詳細の選択欄 `wf_apply_status` と一覧の絞り込み `wFilterApplyStatus` が同時に追従する）。
  色は `APPLY_STATUS_STYLE`（アラートのバッジ）と一覧のバッジの class 表の2つに足す
- 🏢 **自社・人材申請** … 受け入れ企業や本人が自分で申請する（KMT・大房は申請しない）。
  ［申請忘れ警告］は `申請予定なし` だけを見るので、これを選べば出ない
- ⚠️ 申請記録の `VA_STATUSES` には入れていない（申請記録はKMTが出す申請の記録のため）

### ✅ 在職ステータスを変えたときの確認・記入のお願い

- 在職ステータス（`wf_status`）を変えると、**選択欄のすぐ下（`#wf_status_guide`）**に
  「そのとき確認・記入してほしい欄」を出す。押すとその欄まで移動して黄色く光る
  ＝ **人材情報にすでにある欄を使う**（記入欄を二重に持たない）
- **どの変更で何を出すかは `WORKER_STATUS_GUIDE` の1箇所だけ**

  | キー | 意味 |
  |---|---|
  | `to` | 変更後（必須。文字か配列） |
  | `from` | 変更前をしぼりたいときだけ書く（省略＝どれでも）。**`from` 付きが先に当たる** |
  | `msg` | お願いの1行 |
  | `fields` | 確認・記入してほしい欄（`id` は人材情報の入力欄／`l` は画面に出す名前） |
  | `chat:false` | 💬 チャットに送るボタンを出さない（**配属前 → 在職中 だけ**） |

  - **当てはめるのは `_wfStatusGuideOf(from, to)` の1箇所だけ**
  - ⚠️ **`id` は人材情報に実在するものだけ**を書く（無い id はふるい落とすので黙って消える）
  - ⚠️ 項目を足すときはここだけ直す（画面・自動移動・✅/⚠️ の印・チャットの文面が同時に追従する）
- **変更前は `_wfStatusOpened` の1箇所**（モーダルを開いたとき＝`_wfStatusGuideReset()` で入れ、
  💾 保存したあとは保存した値に進める）。**保存してもお願いは消さない**
  （保存してから 💬 チャットに送るため）
- ✅ / ⚠️ の印は **`_wfFieldFilled(id)` の1箇所**で見る。打った先から合わせるのは
  **`_bindWfStatusGuideFields()`（document に1回だけ付ける委任リスナー）**
- 欄まで移動して光らせるのは **`wfStatusGo(id)` の1箇所**（隠れている欄は先に出す）。
  ステータスを変えた直後は**最初の欄へ自動で移動する**
- 💬 **チャットに送るのは `sendWorkerStatusToChat()`**、文面は **`_wfStatusChatText()` の1箇所だけ**
  （氏名・企業・◯◯ → ◯◯・記入した日付・変更した人と日時）。`mentions` は全員＝ @全員
  - ⚠️ **未保存のときは先に知らせる**（画面の内容がそのまま送られるため）。
    送ったあとの［💬 チャットを開く］は `_pendingChatRoomId` → `showScreen('chat')` を通す

### 📧 外国人材【9. 連絡先】のメール

- 9. 日本語学習支援記録簿・11. 日本人との交流促進支援記録簿 で本人に連絡するため、正しいアドレスかを見る。**形式の判定は `_emailBad()`（`EMAIL_RE`）の1箇所だけ**
  （前後の空白〈全角も〉は無視、空白・「、」「,」で区切った2つ以上はどれも正しければよい）
- 欄の下の案内は `_wfEmailHintHtml()` / `_wfEmailHint()`（未記入＝赤／形式が正しくない＝赤枠＋赤／正しい＝緑）
- 形式が正しくないものも未記入アラートに `EMAIL_BAD_LABEL`（メール（形式が正しくない））で出す＝ `missingRequiredFields` / `missingRequiredFieldsFromForm`。数えるきまり（退職済・定期報告対象外）は空のときと同じ
- 📋 **［📧 メール未記入・要確認］の一覧＝ 出す様式は `REG_EMAIL_TASKS`（9・11）の1箇所**、開くのは `openEmailFixList()`（🤝 支援人材＝ `workerBucket()`・定期報告対象外とテストは除く）。
  欄で直すと **`saveEmailFix()` の1箇所**が `workers.email` に書き、手元の人材リストにも入れる。氏名＝ `emailFixOpenWorker()`（人材情報のメール欄を開く）
- 🔔 **外国人材の画面のアラート（GLT）に【メール未記入・要確認】**＝ 数えるのは一覧と同じ **`_emailFixTarget(w)` の1箇所だけ**（`ALERT_OWNER_OF.emailFix`＝glt）。押すと `openEmailFixList()`。一覧で保存すると `renderWorkerAlerts()` を呼んで数え直す。上の🔔アラートにも出す（`#emailFixAlerts` ＝ `updateEmailFixAlerts()`。`updateSidebarAlerts()` から呼ぶ・全体の人数）
- 🚫 **配属前の人材は対象外（在職中から）**＝ `_emailFixKind()` の先頭と、必須情報の `wf_email`（`cond:_reqAssigned`）・形式が正しくないの判定（`missingRequiredFields` / `missingRequiredFieldsFromForm`）が同じ `REQ_ASSIGN_SKIP_STATUS` を見る（2026/12/25）
- 👤 一覧は**所属機関のメイン・サブ・チーム内担当でそれぞれ名前を選んでしぼれる**（3つの欄・組み合わせ可）＝ 役割は `EMAIL_FIX_ROLES` の1箇所、担当を引くのは `_emailFixStaffOf(w, role)`、しぼるのは `_emailFixList()`（残りの人数もこれを数える）
- 🔁 **ほかの人材と同じメールも要確認**＝ 種類（未記入／形式が正しくない／重複）は `EMAIL_FIX_KINDS`、決めるのは `_emailFixKind(w, dup)` の1箇所（`dup`＝`_emailDupMap(全人材)`。退職者もくらべる・大文字小文字と前後の空白は無視）。一覧で同じメールを保存しようとすると1回たずねる
  - 👤 **同じ人の別登録（転職などで管理番号が2つ）は重複に数えない＝ 同じ人かは `_emailPersonKey()` の1箇所**（氏名から（ニックネーム）【２号】を落とし、空白・大文字小文字を無視）。
    ほかの人で同じメールの人材を引くのは `_emailSameOthers()`（一覧の保存・人材詳細の保存が共用）
  - 💾 **人材詳細の保存でも、メールを変えたときだけ DB に聞いて1回たずねる＝ `_confirmEmailUnique()`**（`saveWorker` の管理番号の確認の次。止めはしない＝ 家族で同じものを使うこともある）
  - > ⚠️ 2026/11/24 に調べた重複（110-002/110-003・139-003/139-004）は、操作ログで**担当者がメールの欄だけを数分おきに手で入れていた**（システムが写したものではない）。
    > どちらも同じ寮・同じ住所の人どうし＝ 1人のメールを2人に入れたもの。正しいメールはご本人に確かめてもらうしかない
- ⏳ **期限は `EMAIL_FIX_DUE`（2026-11-26）の1箇所**＝ 一覧のいちばん上（`_emailFixDueHtml()`）・🔔のチップ・外国人材のアラートに出す。過ぎたら赤く点滅。空にすると期限の表示だけ消える
- ⛶ 一覧は見出しの［⛶ 全画面］（`toggleModalMax('emailFixModal')`）で広げられる。全画面のときは一覧を画面の下まで伸ばす（CSS の `#emailFixModal .modal-box-max #emailFixBody` の1箇所）

### 🗂 外国人材【8. 支援情報】の「定期報告対象」（`workers.periodic_report`）

- KMT支援区分のすぐ下。**選択肢は `PERIODIC_REPORT_OPTS` の1箇所だけ**（空欄／対象＝1号の時はKMT支援／対象外＝1号の時はKMT支援ではない）。
  **基本は空欄でよく、必須ではなく、未記入リスト（`WORKER_REQUIRED_FIELDS`）にも入れない**
- 🚫 **【対象外】のときは、登録支援機関業務のすべての様式の「未記入」に数えない。判定は `_regPeriodicOut(w)` の1箇所だけ**
  （記録簿の一覧の `stateOf()`＝`none`（対象外）／`missOf()`＝必要な欄なし）。**すでに記録がある行は今までどおり**
- 🚫 **人材情報の 6. 人材情報〜9. 連絡先の未記入アラートも件数に数えない**（`missingRequiredFields` の中。対象は `PERIODIC_OUT_SKIP_IDS`＝`WORKER_REQUIRED_FIELDS` の `wf_name_kana` から後ろ全部）。
  ⚠️ **欄の薄赤はそのまま出す**（保存時の確認 `missingRequiredFieldsFromForm` も変えていない）。1〜4 と 10. 通算期間は今までどおり数える
- 🚫 **登録支援機関業務のお知らせからも外す**（どれも `_regPeriodicOut()` を通す）＝ 📅 定期面談報告書の日付が足りない人材（`loadMeetDateTodos` / `_meetReportNeedFix`）／
  定期面談報告書の対象人材（`_meetReportWorkers`）／⏰ 面談記録の記入待ち（`loadMeetingTodos`）／✍️ 電子サイン待ち（`loadSignTodos`）。
  ⚠️ embed で人材を読むところは `periodic_report` を select に入れること（入れないと外れない）
- ⚠️ 読む列は `REG_WORKER_SELECT_COLS` と `WORKER_ALERT_SELECT_COLS` に入れてある

### 🚪 外国人材の退職理由（`workers.leave_reason` ＋ `leave_reason_detail`）

- 7. 所属機関・受け入れ情報の退職日の隣（`leaveReasonFieldHtml()`）。上＝理由（`LEAVE_REASONS`＝転職／本帰国／その他）、下＝詳細（担当が書く）
- **在職ステータス → 理由の自動反映は `LEAVE_REASON_BY_STATUS` の1箇所だけ**（退職済(転職)＝転職／退職済(帰国)＝本帰国。`onWorkerStatusChange()` が入れる）。
  詳細はステータスを変えたときのお願い（`WORKER_STATUS_GUIDE` の退職済の2つ）に出す
- 登録支援機関業務 3. 支援対象者管理簿の【終了理由】は **`leaveReasonText(w)` の1箇所**（1行目＝理由／2行目＝詳細。詳細が空なら理由だけ。理由が空なら在職ステータスから）。読む列は `REG_WORKER_SELECT_COLS` に入れてある。
  保存ずみの記録を開いたときも、欄に `fillOnOpen:true` を付けたもの（支援終了日・終了理由）は空なら入れる（`openRegTaskForm` の1箇所）
  人材を 💾 保存したときも、管理簿の記録の空いている支援終了日・終了理由を埋める（`_syncWorkerToReg3` の1箇所。手で書いたものは上書きしない）。
  2026/11/27 に退職済みの人材273名の `leave_reason` を在職ステータスから入れた（転職36・本帰国237。詳細は空）

### 📦 外国人材の3区分（🤝 支援人材 ／ ➖ 支援外人材 ／ 📦 過去の人材）

- **どの枠かを決めるのは `workerBucket(w)` の1箇所だけ**（タブの人数も一覧の絞り込みも同じものを見る）
- 📦 過去に入るのは **`WORKER_PAST_STATUSES` の1箇所**（退職済(帰国)／退職済(転職)／
  支援機関変更済み／**辞退/キャンセル**）＋ **`isAlertExcludedWorker(w)` が true のぶん**
  （「辞退」「キャンセル」の**表記ゆれ**もまとめて拾う）。
  **アラートの対象外と必ず同じ顔ぶれ**になる＝「アラートに出ないのに支援人材に居る」が起きない
- ➖ 支援外は `status === '在職中（支援なし）'` か `kmt_support === 'KMT支援外'`
- **人材そのものは消えない**（枠が変わるだけ）。上のタブで 📦 を選べば今までどおり見られる

### 🏷️ 人材情報の【分野】と【職種】（検索できる選択式）

- **分野と職種の一覧は `SSW_FIELDS` の1箇所だけ**（特定技能の19分野 → その分野の業務区分）。
  分野を選ぶと**その分野の職種だけ**が出る（`sswJobOptions(field)`。分野が空なら全部＋分野名を添える）
- ⚠️ 制度の見直しで分野・業務区分は増える。**足すときは `SSW_FIELDS` だけ直す**
- 欄は **`swPickHtml(id, value, ph, cfg)` の1組**（検索できる自前のパネル。
  `<select>` の中には検索欄を置けないため）。`swPickOpen` / `swPickRender` / `swPickSet` / `swPickFree`
  - **選んだ値は隠しの `<input id="wf_applicant_field">` に入れる**ので、
    保存（`saveWorker`）も未保存判定（スナップショット）も今までどおり
  - **一覧に無い値（前から入っている値）は消さない**＝ パネルの先頭に「いまの値」として残る。
    ［✏️ 一覧にない値を入れる］で手入力もできる（移行は不要）
  - ⚠️ ボタンの class は **`.sw-pick-btn`**（`.form-input` にしない）。
    `.form-input` にすると `markEmptyField()` が薄赤を勝手に外す
  - 未記入の薄赤は `swPickSet()` が `field-empty` を付け外しする（`cfg.req` のときだけ）

### 🪪 詳細のいちばん上の基本情報（外国人材・所属機関）

- 外国人材＝ **`_wInfoCardHtml(w)` の1箇所**（3列×3段＝ 左 会社名・会社の電話番号・会社の住所 ／ まん中 分野・職種・本人住所 ／ 右 生年月日・在留期限・申請ステータス〈`INFO_CARD_HIDE_APPLY`＝空・申請予定なしは空のマス〉。列の幅は `.ic-grid3`）。タブと一緒に `#wModalTop` に入れて貼り付ける
- 所属機関＝ **`renderCoInfoCard(id)` の1箇所**（業種・職種〈その会社の人材の `job_category`〉・人材数〈過去の人材を除く・支援／支援外＝ `workerBucket()`〉・電話番号・住所）。`#coInfoCard`＝ `.modal-body` の外なのでもともと動かない
- 所属機関の見出し（企業名の右）のステータス（アクティブ／過去／見込み）＝ **`_coStatusBadgeHtml()` ＋ `CO_STATUS_BADGE` の1箇所**（`co_status` を選び直すとその場で変わる＝ `#coTitleStatus`）
- 見た目は CSS の `.info-card` の1かたまり。⚠️ 一覧の名前のセルには `_feAttr` を付けない（押すと名前の欄でなく、いちばん上で開くため）

### 📌 人材詳細のタブと［保存］の行は貼り付ける

- 項目をスクロールしても、上のタブ（`#wModalTabs`）と下の［💾 保存／チャット開始／閉じる／削除］の行（`.wm-foot`）は見えたまま。
  **CSS の1かたまりだけ**（`.modal-body{…}` のすぐ下）＝ `position:sticky` で、`.modal-body` の余白 20px ぶんを top／bottom の負の値と margin で埋める。⚠️ 透けないよう必ず背景を付ける

### 📁 人材詳細の見出しの「📁 KMTドライブ」

- 人材詳細（`#workerModal`）の**見出しの右**に、その人材のKMTドライブを開くボタンを出す
  （【4. ドライブリンク】まで下げないと開けなかったため）
- **置き場所はモーダル共通の `#<modalId>HeadExtra` の1箇所**（`ensureModals` がヘッダーに用意する）。
  ⚠️ **モーダルは使い回すので `showGenModal` が開くたびに空にする**＝
  入れ直すのは開いた側（人材は `renderWorkerHeadDrive()`）。ほかのモーダルに残らない
- **URLを読むのは `_wkKmtDriveUrl()` の1箇所だけ**＝ 入力欄（`wf_drive_url_kmt`）が開いていればその値、
  無ければ人材の行（`drive_url_kmt`）。開いたまま貼り替えても、そのまま開ける
  （欄の `oninput` で `renderWorkerHeadDrive()` を呼ぶので表示もすぐ変わる）
- ⚠️ **欄には URL 以外の文字（`なし` `-` など）が入っている**ので、開けるかどうかは
  **`_driveFolderId()`**（チャットの添付と同じ見方）＋ `http(s)` で始まるかで見る。
  開けないときは**「📁 KMTドライブ 未設定」**と出し、押すと基本情報タブの
  その欄まで移動して光らせる（`wfStatusGo()` を共用）
- 押したときの動きは **`openWorkerKmtDrive()` の1箇所だけ**

### 🏠 外国人材【6. 人材情報】の日本住所（複数行）

- 実体は **`workers.jp_addresses`**（jsonb の `[{address, from, to}]`）。**終了日が空の行が現住所**で、
  従来の `jp_address` にも写す（`_jpAddrSyncHidden()`。決定報告・履歴書などが今までどおり `jp_address` を見るため）
- 画面の行は **`_jpAddrRows` の1箇所**に持ち、描くのは `renderJpAddrRows()` の1箇所
- ↕ **並び順は行の左の ⠿ をつかんで上下に引っぱって変える**（`jpAddrDragStart` → `jpAddrDragMove` → `jpAddrDragEnd` の1組）。
  **並べた順のまま `jp_addresses` に入る**（保存は人材詳細の 💾 保存）
  - ⚠️ **`pointer` イベントで書く**（マウスも指も同じ処理）。つかめるのは ⠿（`.jpaddr-grip`＝`touch-action:none`）だけ＝
    入力欄の中はつかめない（文字を選べなくなるため）
  - 動かしている行は `translateY` でついてくるだけ。**`_jpAddrRows` を書き替えるのは指を離したときの1回だけ**
    （途中で描き直すとつかんでいる行が作り直されて離れる）。落とす位置は青い線（`#jpAddrDropLine`）
  - ▲▼ ボタンと［📅 新しい順に並べる］は**外した**（⠿ だけにしてと言われた）。増やし直さないこと

### 👤 外国人材【8. 支援情報】の担当を選ぶ欄

- 事前ガイダンス実施担当名／オリエンテーション実施担当／入国・出国の担当者名は**選択式**。
  **選択肢を作るのは `workerStaffOptionsHtml(cur, w)` の1箇所だけ**
  ① その人材の所属機関の **メイン → サブ → チーム担当**（名簿にいない名前でも先頭に出す）
  ② 続けて **GLT と 営業** のユーザー（①に出したぶんは重ねない）。大房チーム・総務は出さない
- **いまの値が①②のどちらにも無いときは、その値も選択肢に残す**（担当が変わっても消えないように）。
  名前の**全角／半角スペースの違いは同じもの**としてあつかう
- 面談記録の `meetingStaffOptionsHtml()` と考え方は同じだが、**チーム担当まで見るのはこちらだけ**
  （面談記録の対応者はメイン・サブだけ）

#### 🛫 出国：担当者名（KMT担当＋その他）

- 出国の対応も**登録支援機関の業務**なので、**KMT担当を選ばずに「その他」だけにはできない**。
  判定は `_departStaffOk()` の1箇所で、`saveWorker` の先頭で止める（欄の下の注記も赤くする）
- **保存先は今までどおり `workers.departure_staff` の1列**。KMT担当とその他を
  `DEPART_STAFF_SEP`（`／`）でつないで入れる。読み書きは
  **`_departStaffParts(v)` / `_departStaffValue()` の2つだけ**を通す
- 入国：担当者名は今までどおり選択だけ（その他の欄は出国だけ）

### 📅 10. 通算期間と過去の就労先

#### 🛫 母国滞在（中断）と 5年満了日

- 特定技能1号の途中で本帰国し、あとから在留資格認定で入り直した場合、
  **母国にいた期間は通算期間に入れない**。入れ方は2つあり、**どちらでも結果は同じ**
  1. **🛫 母国滞在の行を足す** … 在留資格に `TOKUTEI_ABSENT`（`（母国滞在・不在）`）を選び、
     日付に**帰国した日**を入れる。`_isTokuteiCountVisa()` が false なので通算に足されない
     - **使うのは【本帰国】のときだけ**（日本の住所＝住民票を抜いて帰国し、あとから認定で入り直した場合）。
       一時帰国（再入国許可）は通算に入るので、こちらではなく「一時帰国」の欄に日付を入れる
     - 取り違えないよう、**記入する前に確認を出す**。文章は **`TOKUTEI_ABSENT_CONFIRM` の1箇所だけ**で、
       ［🛫 母国滞在を追加］と在留資格の欄から選んだときの**両方**が同じものを通る
  2. **その行に終了日（`end`）を入れる** … そこで打ち切り、次の指定書発行日までが空白になる
- **計算は `calcTokuteiSummary()` の1箇所だけ**。1行の期間は「発行日 → 次の行の発行日」で、
  `end` があればそこで打ち切る。`days`＝通算に入る日数／`gapDays`＝入らない日数

##### 🧮 どの行を通算に入れるか（`_isTokuteiCountVisa` / `_tkCounted`）

- **通算に入れる在留資格は `_isTokuteiCountVisa()` の1箇所だけ**＝ **特定技能1号・2号 ＋ 特定活動**。
  ⚠️ **特定活動（特定技能への移行準備）も入管庁は通算に含める**ので入れる
  （画面の注意書きどおり、ここに入力するのは会社名の記載がある指定書のぶんだけ）
  - ⚠️ **`_isTokuteiVisa()`（特定技能だけ）と混ぜないこと。** あちらは「特定技能の行か」を
    見るところ（`認定` の警告など）で使う。通算に入れるかは必ず `_isTokuteiCountVisa()` を見る
- **行ごとの最終判定は `_tkCounted()` の1箇所**＝ 🍼 休業の行だけは「含む／除外」（`r.count`）で決まり、
  **既定は「含む」**。それ以外の行は `_isTokuteiCountVisa()` を見る
  - 🍼 **産前産後休業・育児休業は通算に入る**（入管に申立書を出して許可された行だけ「除外」にする）
- ⚠️ **起点（`startDate`）より前の行はどこにも数えない**（通算にも空白にも）。
  技能実習のころの古い特定活動が残っている人材がいて、数えると**その空白ぶん満了日が何年も後ろへ飛ぶ**
  （実際に満了日が 2045年 と出ていた人材がいた）。`calcTokuteiSummary` の中の
  `if (from < startDate) return;` の1箇所
  - そのため **起点は「初回」チェックの行が最優先**（チェックが無いときだけ通算に入る最初の行）。
    ⚠️ 「通算に入る一番早い行」を起点にすると、古い特定活動に引っぱられて**満了日が2012年になる人材が出た**ので採らない

> ⚠️ **入管の実際の許可とはまだ差がある（未解決）。**
> 在留期限が短く切られている（＝入管が5年上限に当てた）46名で突き合わせたところ、
> **入管は「初回＋5年（暦）」で切っていて、空白日数ぶん後ろにずらしていない**。
> 空白0日の人はシステムと入管が −1〜−24日でほぼ一致し、空白がある人だけシステムが空白ぶん後ろにずれる。
> 残る 0〜30日 のずれは、**入れてある「指定書発行日」が入管の在留期間の開始日より数日〜1ヶ月早い**
> ためと思われる（原本で確認待ち）。ずらしをやめるかどうかは**未決**。

#### 🍼 休業等（通算に含めないことができる期間）

- 入管庁の規定（<https://www.moj.go.jp/isa/10_00233.html>）で通算在留期間に含めないことが
  できる期間。**選択肢は `TOKUTEI_LEAVE_KINDS` の1箇所だけ**＝
  産前産後休業／育児休業／病気・怪我による休業／再入国できなかった期間
- ⚠️ **除外されるのは在留諸申請で申立書・疎明資料を出して許可されたときだけ**なので、
  **行ごとに「含む／除外」を選ぶ**（`r.count`。**既定は `'in'`＝含む**。安全側）。
  切り替えは `toggleTokuteiCount()`、判定は **`_tkCounted(r)` の1箇所**
- **含む → 除外 のときだけ `openTokuteiApv()` を開き、申立書の状況とメモを入れてもらう**
  （除外 → 含む はそのまま戻す。状況とメモは消さずに残す）
  - 状況の選択肢は **`TOKUTEI_APV` の1箇所だけ**（`done`＝承認済み／`yet`＝まだ）。
    行に `r.apv` / `r.apvNote` で持つ（`tokutei_history` の中）
  - **承認がまだのまま除外している行は `_tokuteiWarnings()` が注意を出す**
  - 入れた内容は **`_tokuteiLeaveListHtml()` の1箇所**が計算結果の下に一覧で出す
    （行のボタンの title と同じ内容）
- **休業が終わった（`end` を入れた）あとは、直前の就労（特定技能）の続きとして計算する**。
  復職では指定書が出ないので行が増えないため。休業が続いているときは
  `_isTokuteiLeave` の行を遡って、その前の就労先を見る
- 入口は2つ（［🍼 休業期間を追加］／在留資格の欄から選ぶ）。**どちらも
  `TOKUTEI_LEAVE_CONFIRM` の案内を出してから**入る（母国滞在と同じ作り）
- **入管庁のリンクは `TOKUTEI_LINKS` の1箇所だけ**（`renderTokuteiLinks()` が
  入力欄のすぐ下に並べる）

#### ⭐ 通算在留期間 6年（特定技能2号評価試験等に不合格）

- **年数は `TOKUTEI_YEARS`(5) / `TOKUTEI_YEARS_SIX`(6) の1箇所だけ**。
  `calcTokuteiSummary(rows, { sixYear })` が満了日の計算に使い、`s.years` を画面のラベルに出す
- **満了日は5年ぶんと6年ぶんを両方返す**（`s.byYear[5]` / `s.byYear[6]`。作るのは `mk()` の1箇所）。
  画面では2つ並べて、いま効いているほうに【★いまの設定】、もう一方に（参考）を付ける
  ＝ 5年と6年の違いがその場で分かる。`s.expiry5` / `s.over` / `s.remain` は**効いているほう**の値
- 保存先は **`workers.tokutei_six_year`**（boolean）。読むのは **`isTokutei6y(w)` の1箇所**で、
  `worker5yExpiry(w)` と一覧のバッジ（`tokutei6yBadge()`）が同じものを見る。
  軽いSELECTでも読めるよう `WORKER_ALERT_SELECT_COLS` に列を入れてある
- チェックを**入れるときだけ** `TOKUTEI_SIX_CONFIRM` の案内を出す（許可された人だけに付けるため）
- **入口は就労先の行の「6年」（`r.six`）だけ**。「初回」と同じで**1行だけ**選べる。
  書き込むのは **`setTokuteiSix()` の1箇所**、読むのは **`_tokutei6yOn()` の1箇所**
  （＝どれかの行に `six` があるか）。保存は `tokutei_six_year` の1列
  - ⚠️ 以前は計算結果の下にもチェック欄（`wf_tokutei_6y`）があったが、**同じものが2つあって
    分かりにくかったので外した**。増やし直さないこと
- ⚠️ 行の「6年」は **`.tk-row` の列を増やさず、「初回」と同じ列に縦2段**で置く
  （列を1つ足しただけで横スクロールしないと見えなくなった）
- 一覧の列名は「5年満了日」のままで、6年の人には日付の隣に【6年】の印を出す（列名を増やさない）

#### ✅ 精査のチェックは2つ（担当精査 ／ 指定書チェック）

- **一覧は `TK_VERIFY_CHECKS` の1箇所だけ**（列・絞り込みのチェック・件数チップが同時に追従する）

  | キー | 列 | 画面の名前 | 誰が押すか |
  |---|---|---|---|
  | `hv` | `history_verified` | 経歴内容を担当が精査済み | その人材の担当 |
  | `sv` | `shitei_verified` | 📄 指定書チェック済み | **別の担当**（指定書の原本を見る人） |

- どちらも **チェックすると日時（`*_at`）とユーザー名（`*_by`）が入る**（`onHistoryVerifiedChange` /
- 🔒 **押し間違い防止は `_tkVerifyGuard(on, el, label)` の1箇所だけ**＝ 入れるときは先に確認／**外せるのは管理者だけ**（`isAdminUser()`。管理者以外は外れずに「管理者に依頼してください」）。確認の前に元の状態へ戻しておき、OKのときだけ切り替える（✕で閉じても元のまま）
  `onShiteiVerifiedChange`。保存で確定）。置き場は 10番の計算結果の下に**横に2つ並べる**
- 🚫 **指定書チェックはアラートに出さない**（別の担当が確認するものなので）＝
  `missingRequiredFields()` にも `computeGlobalWorkerAlerts()` にも**足さないこと**。
  見るのは 📅 通算期間リストの絞り込みだけ
- 軽いSELECTでも読めるよう **`WORKER_ALERT_SELECT_COLS` に列を入れてある**

### 🛂 認定・変更状況（外国人材の③タブ ／ ②更新状況のとなり・申請記録は④）

- 更新状況の一覧の「認定・変更」版。**対象は `apply_type` が `CV_TYPES`（認定・変更）の人材**（退職済・辞退・KMT支援外・テストは出さない＝ `_cvBase()` の1箇所）。中身は `workers` の行
- **進行中かは `_cvActive(w)` の1箇所**（`CV_DONE_STATUSES`＝申請予定なし・取り下げ・不許可・発行完了・入国済み 以外）。開くたびに［進行中だけ］［申請ステータスごと］が入った状態から始める
- 列＝ 管理番号・写真・氏名・企業・申請種別・希望在留資格・在留資格(現)・申請依頼日・申請日・**申請ステータス**・在籍ステータス・**メイン担当/サブ**（`coOfRow()`）・**確認担当**・現在の段階・申請メモ。描くのは `renderCvList()`
- 確認担当＝ **`workers.apply_check_staff`**（一覧の選択欄でその場で保存＝ `cvSetCheckStaff()` の1箇所。選択肢は `cvCheckStaffOptionsHtml()`＝ 更新の企業確認担当と同じ並び `CV_CHECK_STAFF_FIXED` ＋ 名簿）、現在の段階＝ **`workers.apply_stage`**。人材詳細の【1. 申請情報】にも同じ2欄（`wf_apply_check_staff` / `wf_apply_stage`）
- ⚠️ 更新の確認担当（`renewal_check_staff`）・現在の段階（`renewal_stage`）とは**別の列**
- 📝 **雇用条件書の修正（あり／なし＋修正内容＋だれが・いつ）＝ 更新ぶん `workers.ren_doc_fix*`／認定・変更ぶん `workers.apply_doc_fix*` の別々の列。違いは `EMP_FIX_KINDS` の1箇所だけ**（ラベル・選択肢は `EMP_FIX_LABEL` / `EMP_FIX_OPTS`）。
  一覧の欄は `empFixCellHtml(w, k)`（その場で保存＝ 書くのは `empFixSet()` / `empFixSaveNote()` の2つだけ。「なし」・未選択にすると修正内容は空にする）、
  一覧の修正内容の欄の右上の［⤢］＝ `openEmpFixNoteBig(k, id)`（大きな欄で書く。保存は `empFixBigSave()` → `empFixSaveNote()` の1箇所＝ 成否を返す）。
  人材詳細の欄は `empFixFieldHtml(w, k)`（💾保存で `empFixFormValues(k)`＝ 値を変えたときだけ だれが・いつ を入れ直す。開いたときの値は隠しの欄の `data-orig`）
- 🧹 **【現在の段階】の列は、いま出ている人のだれにも書かれていなければ列ごと出さない**（`renderCvList` の `showStage`）
- 🔍 **更新状況・認定・変更状況の一覧の［表示の大きさ］つまみ・［幅に合わせる］・↔ 左右に動かすバー（◀ ▶）＝ 2つの違いは `WS_LIST_ZOOM` の1箇所だけ**（範囲は求人管理と同じ `JP_LIST_ZOOM`）。
  つまみの行は `_wsListToolHtml(k)`（絞り込みの行の下・貼り付けの中）、zoom を掛けるのは一覧の中身の `data-minw` の箱（＝ `_gridMinW()` の幅）、描いたあとは `_wsListAfterRender(k)`、動かすのは `setWsListZoom()` / `wsListZoomFit()`。
  ％は `localStorage`（`kmt_ws_zoom_<k>_<user_id>`）。⚠️ 2つの一覧の枠は `data-full-nozoom`＝ ⛶ 全画面の自動縮小（`_fullFit`）とぶつからないよう、全画面でも［幅に合わせる］で合わせる
- 🔤 **更新状況・認定・変更状況の見出しを押すと並べ替え（1回目 A→Z ／ もう一度で Z→A）＝ 状態は `_wsSort[k]` の1つ、列の値は `WS_SORT_COLS[k]`（見出しの文字 → 値。null は並べ替えなし）、見出しは `_wsSortHeadHtml()`、くらべるのは `_wsSortCmp()` の1箇所だけ**。空欄は必ず最後。月ごと・申請ステータスごとの表示ではまとまりの中で並べる。認定・変更の［並び順］の選択欄を変えると見出しの並べ替えは外れる。⚠️ 列を足したら `WS_SORT_COLS` にも足す
- 📐 **更新状況・認定・変更状況の一覧は、中身を「列の幅の合計」の min-width の箱に入れる＝ 幅を出すのは `_gridMinW(cols, gap, padX)` の1箇所だけ**（入れないと右端の列が色の帯・行からはみ出して切れる。2026/12/01 に実際に切れた）

### 📖 外国人材の【⑥ 使い方】タブ（`wsTab_guide`）

- 各タブの役割・手入力と自動反映・データのつながりの図・正常／エラーの見分け方。**文章は `WK_GUIDE_TABS` / `WK_GUIDE_AUTO` / `WK_GUIDE_OK` / `WK_GUIDE_NG`、図は `_wkGuideSvg()`、描くのは `renderWorkersGuide()` の1箇所だけ**。
  ⚠️ 人材情報 ⇄ 申請記録の反映のきまり・自動で【申請予定なし】に戻る月数（`APPLY_RESET_MIN_MONTHS`＝8）を変えたらここも直すこと
- 外国人材のタブの一覧は **`WS_TABS` の1箇所**（`switchWorkersScreenTab`）
- 🔘 **タブはボタンの形（白地＋水色の枠・番号と名前だけ＝ アイコンは CSS で隠している）。見た目は CSS の `#wsTabsBar .ws-tab` の1かたまりだけ**、開いているタブは `.on`（薄い水色の地）を `switchWorkersScreenTab` が付け外しするだけ
- ⚠️ **【使い方】は①〜⑤とは別枠**＝ 番号を付けず（CSS の `#wsTabsBar > button.ws-guide-tab::before{content:none}`）、`margin-left:auto` で右端に離して置く（そう頼まれた）
- 「3. 自動で反映されるもの」の流れ図（A. 人材情報で変えたとき／B. 申請記録で直したとき）は **`_wkGuideSyncSvg()` の1箇所**。`_vaSyncToWorker` / `_saveWorkerStatusToApplication` / `_vaWorkerGuard` のきまりを変えたらここも直すこと

### 📅 通算期間リスト（外国人材の4つめのタブ）

- 📋 一覧／📅 更新状況／📄 申請記録 のとなり。**中身は人材一覧と同じ `workers` の行**
  （別テーブルを作らない）。**通算期間の長い順**にならべて、精査の進みぐあいをまとめて見る画面
- **通算期間を出すのは `calcTokuteiSummary()` の1箇所**（10番の計算とまったく同じ）。
  5年満了日も `worker5yExpiry()` を通すので、**人材一覧・更新リストと必ず同じ値**になる
- **列は `TK_LIST_COLS_DEF()` の1箇所だけ**（`k`＝並べ替えのキー／`l`＝見出し／`v`＝表示／`s`＝くらべる値）。
  **列を足せば見出しを押したときの並べ替えもそのまま付いてくる**
  - 並べ替えは `setTkListSort()`（1回目 A→Z ／ もう一度で Z→A）。
    **空欄は向きにかかわらず必ず最後**（空が上に来ると何も見えないページができる）
  - 既定は **通算期間の長い順**（`_tkList.sort` の初期値）＝ 5年満了に近い人を先に出す
- **絞り込みは `_tkListFilter()` の1箇所だけ**＝ 検索（管理番号・氏名・国籍・企業・担当・在留資格・期限）／
  国籍／担当／**`TK_VERIFY_CHECKS` の 済み・未 のチェック4つ**。
  選択肢（国籍・担当）は**表に出しうる人材から作る**ので、いない値は出ない
- ⚠️ **この画面は `tokutei_history` と精査の列が要る**ので、軽いSELECTで上書きされていたら
  `_ensureTokuteiDataLoaded()` が取り直す（`_ensureRenewalDataLoaded()` と同じ作り）
- ⚠️ 検索は打つたびに描き直すので、**フォーカスとカーソル位置を戻してから返す**（`setTkListQ()`）
- 🧪 テスト用の人材（`_isTestWorker()`）は出さない

### 🔍 外国人材【基本情報】タブの項目検索

- タブのすぐ下の `#wfFindBox` に項目名を打つと候補が出て、選ぶとその欄まで動いて黄色く光る
- **探す対象は `.section-title` と `.form-label` の2つだけ**（`_wfFindCollect()` の1箇所）。
  項目名を別に持たないので、欄を足せば検索にも自動で出る
- 見るのは **`#wtab_basic_panel` の中だけ**。光らせ方は `wfFindGo()` の1箇所
- ⚠️ 検索欄の id は **`wf_` で始めない**（`wf_*` は保存対象・未保存判定の対象になるため）
- 📋 **［📋 候補者から自動入力］（`wf_candidate_src` ＋ `fillWorkerFromCandidate()`）は
  この検索欄と同じ行**（タブのすぐ下）に置く。以前は「6. 人材情報」の途中にあって見つけにくかった
  ＝ **新しく登録するときに最初に使うもの**なので上に出してある（中身は変えていない）
- **5年満了日は「通算が5年に達する日」**＝ `今日 ＋（起点＋5年 − 通算ぶんを積んだ仮の到達日）`。
  中断があるとそのぶん後ろにずれる。**中断が1日も無ければ「起点＋5年」と同じ日**になるので、
  いままでのデータは値が変わらない（特定活動をはさむ人だけ後ろにずれる＝正しくなる）
- **入力の食い違いを知らせるのは `_tokuteiWarnings()` の1箇所**。
  2行目以降の［認定］は「いったん出て入り直した」合図なので、直前に空白が無ければ注意を出す
- **就労先の行の「申請」が未記入だと薄赤になり、必須項目のアラートにも出る。**
  数えるのは **`tokuteiApplyMissing(rows)` の1箇所だけ**（一覧のアラート `missingRequiredFields` ／
  保存時の確認 `missingRequiredFieldsFromForm` ／ 欄の薄赤 が同じものを見る）。
  🛫 母国滞在・🍼 休業の行と、指定書発行日が空の行は数えない
  - ⚠️ 薄赤は class を直に書いても `markEmptyField()` に消される。
    **id を持たない欄は `data-req="1"` を付ける**（`_wfIsRequiredField()` がこれも見る）
- 行の列の定義は **`.tk-row` のCSS 1箇所だけ**（見出しと行が必ずそろう）。
  欄が多いので狭い画面では横スクロールになる（モーダルの ⛶ 全画面で広くできる）
- **この節だけ、基本情報タブの2段組み（左＝青／右＝緑）をまたいで「全幅」に出している。**
  右カラム（442px）の中に入れていたときは会社名が数文字しか見えなかったため。
  右カラムを10番の手前でいったん閉じ、`grid-column:1/-1` の箱に入れてある
- ⚠️ **日付の欄（指定書発行日・終了日）は 116px 以上にすること。**
  狭いと Chrome が年の欄を2桁に縮めてしまい、**西暦を4桁で入れられなくなる**
  （月・日は入るのに年だけ入らない状態になった。100px でそうなっていた）。
  ほかの日付の欄にも効くよう **`input[type="date"].form-input{min-width:112px}` の1箇所**で下限を決めてある
  - 全幅にしたので、1行に 初回/6年・会社名・申請・在留資格・日付2つ・詳細・✕ が全部おさまる
    （横スクロールの下限は `min-width:672px` の1箇所）

#### 🔤 サブ項目の見出し（A／B／C）

- 10番は3つに分けて見出しを付けてある＝ **A. 特定技能１号の経歴**（特定技能１号と移行準備の特定活動＝就労先の行・計算結果・精査のチェック）／
  **B. 特定技能２号の経歴**（`tokutei2_history`）／**C. その他在留資格の経歴**（`past_employment`）
- **見出しを作るのは `_tkSubHead(letter, title, note, color, bg)` の1箇所だけ**（3つとも同じ形）
  - ⚠️ `.section-title` / `.form-label` にしない＝【基本情報】の項目検索（`_wfFindCollect()`）に拾われないように
  - ⚠️ この見出しは人材モーダルの**テンプレート文字列の中**にあるので、そこのHTMLコメントに**バッククォートを書かない**
    （文字列がそこで終わって壊れる。実際に壊れかけた）

#### 🏢 在留歴の2つの枠（特定技能2号 ／ 特定技能以外）

- セクションの下に枠が2つ。**入力する項目は同じ**で、在留資格の欄が出るかどうかだけが違う
  | 枠 | 列 | 在留資格の欄 |
  |---|---|---|
  | 🏢 特定技能2号の履歴 | `workers.tokutei2_history` | なし（2号と分かっているため） |
  | 🏢 過去の所属又は勤務先（特定技能以外） | `workers.past_employment` | あり（`PAST_EMP_VISA_OPTS`。先頭は技能実習１号） |
- **枠の定義は `EMP_HISTORY_KINDS` の1箇所だけ**（入れ物・見出し・placeholder・在留資格の有無）。
  描く・足す・消す・直す・詳細を開くのは `renderEmpRows(kind)` ほか **kind を受け取る関数1組だけ**
- `renderPastEmpRows()` などの旧い名前は `'past'` を渡すだけの包みとして残してある
- **どちらの枠も通算期間の計算には入らない**（10番の就労先の行だけが計算対象）

#### 並び順

- 就労先の行は**指定書発行日の古い順に上から**並ぶ。**並べ替えは `_tokuteiSortRows()` の1箇所**で、
  `renderTokuteiRows()` が毎回呼ぶのでバラバラの順で入れても自動でそろう
- **日付が空の行は末尾**（＋追加した直後の行が上に飛ばないように）。
  同じ日付なら入れた順のまま（`sort` が安定なので）
- **並べ直すのは日付を直したときだけ**（`updateTokuteiRow` の `key === 'date'`）。
  会社名は `oninput` で入ってくるので、そこで描き直すとフォーカスが飛んで打てなくなる

### 👥 担当一覧の検索

- 絞り込みの行の［🔍 検索］（`#staffListQ`）。**しぼり方は `_staffListSearch()` の1箇所だけ**＝
  企業名・都道府県・市区町村・企業番号・メイン／サブ／チーム担当の名前（空白・大文字小文字は無視）。
  担当者の名前に当たったらその人の担当企業は全部出し、当たる企業が無い担当者は出さない
- カード・横並び・テーブルのどれも `renderStaffList()` を通るので、同じしぼり方になる
- ⚠️ 検索欄は `#staffListWrap` の**外**に置く（打つたびに描き直しても入力が切れないように）
- 🎨 **担当者のカード・横並びの帯は全員同じ水色（`STAFF_HEAD_BG`＝`--bar-grad`）、人数などの文字は `STAFF_TXT_COLOR` の1箇所だけ**（`getStaffColor()` はこれを返すだけ）。⚠️ 人ごとに色を変えない（うるさいと言われた）

### 🟢 だれがいま使っているか（在席／プレゼンス）

- 実体は **`user_presence`**（`user_id` ＋ `user_name` ／ `status`＝`active`/`away` ／ `last_seen_at`）。
  `startPresenceHeartbeat()` が**60秒ごと**に自分の状態を upsert し、`loadAllPresence()` が全員ぶんを
  `userPresence`（`user_id` → 行）に入れる。**`last_seen_at` が5分より古いものは `offline` に読み替える**
- 出る場所は2つ＝ 💬 チャットの相手の丸い印（`renderChatMessages` の中）と、
  ⚙️ ユーザー設定の一覧の印（`renderTeamUsers`）
- **ユーザー設定の印を作るのは `_userPresenceBadgeHtml(u, isMe)` ＋ `USER_PRESENCE_BADGE` の1箇所だけ**
  （🟢 オンライン／🟡 離席。自分の行は「🟢 ログイン中」）
  - ⚠️ **オフラインの人には何も出さない。** 全員に灰色の印を出すと、かえって誰がいるのか分からなくなる
  - `loadUsers()` は画面を描く前に `loadAllPresence()` を待ち、`loadAllPresence()` は
    ユーザー設定を開いていれば描き直す＝**60秒ごとに自動で最新になる**

### ⛶ 全画面（どの一覧も同じ ／ `setKmtFull()`）

- **入口は上の帯のいちばん右の［⛶ 全画面］だけ**（`_fullBtnHtml()` を `updateTopbarButtons` が足す）＝ 画面ごとにボタンを持たない。
  **状態は `_kmtFull` の1つ**。画面を移ったら戻す（`showScreen` の中）／Esc でも閉じる（モーダルが開いているときはそちらが先）
- 隠すもの（サイドバー・アップデートの帯・上の数字 `#statsRow`・外国人材のアラート・**［← 戻る］`#navBackBtn`**＝紛らわしいので閉じるのは［✕ 全画面を閉じる］だけ）は **CSS の `body.kmt-full` の1箇所**。
  ほかに隠したいものは要素に **`data-full-hide`** を付けるだけ
  - ⚠️ **この CSS の規則（`body.kmt-full .sidebar,…{display:none}`）のあいだにほかの規則を入れない**＝ 2026/12/23 に別の1行がはさまっていて、全画面でもサイドバー・上の数字が消えていなかった
  - 売上管理は全画面のとき一覧だけにする＝ 年度・項目の行／月のタブ／売上見込みの案件の切り替え・まとめ・現在／過去のボタンに `data-full-hide`（絞り込みの行と一覧は残す）
- 📐 **横にはみ出す一覧は縮めて横幅に全部入れる＝ `_fullFit()` の1箇所**。`.content-wrap` の中で横スクロールしている枠
  （`overflow-x:auto/scroll` で `scrollWidth > clientWidth`）を探し、**その中身（子要素）に `zoom`** を掛ける（入れ子は外側だけ）。
  ⚠️ 枠そのものには掛けない（`max-height` まで縮んで下が空く）。掛けた印は `data-full-zoom`（戻すときにこれだけ外す）
  - 描き直しても合わせ直す＝ `.content-wrap` を **MutationObserver（childList だけ）**で見る。⚠️ style は見ない（zoom を書くたびに呼び直してしまう）
  - 縮める下限は **`FULL_ZOOM_MIN`(0.6)**。支援委託費の表（月が36列）のように入りきらないものは、下限で止めて残りは横スクロール
  - 合わせたあと、表の上の横スクロールのつまみ（`bindHScrollBar`）も測り直す（全部入れば消える）
- 📏 **画面の下まで伸ばしたい枠には `data-full-fill` を付けるだけ**（`_fullFit()` の中の1箇所）＝ 全画面のときだけ高さを「画面の下 − `FULL_FILL_GAP`」にする
  （いちばん低い高さは `FULL_FILL_MIN`）。もとの `max-height` は `data-fill-mh` に控えて、閉じたら戻す。いまは支援スケジュールのカレンダー（`#scheduleCalArea`）
- 🚫 **縮めたくない枠は `data-full-nozoom`**＝ `_fullFit()` の zoom の対象から外す（横スクロールのまま）。
  支援スケジュールの［🏢 企業×月］だけ付ける（`renderScheduleCalendar` の中の1箇所。縮めると字が読めないため）
- 出さない画面は **`FULL_OFF_SCREENS` の1箇所**（チャット・求人チャット・社内チャット・社内ノート・大房の画面＝もとから画面いっぱいのもの）

### 🖱️ 一覧のセルを押すと、その項目の編集欄まで開く（外国人材・所属機関・求人管理・候補者）

- セルに付ける印は **`_feAttr(入力欄id, 項目名)` の1箇所だけ**（`data-fe` ＋ title）。行の onclick が
  **`_feOf(event)`** で押したセルの印を拾い、開く関数の2つめの引数に渡す。印の無いところは今までどおり開くだけ
  | 一覧 | 行の onclick | 欄まで動かすのは |
  |---|---|---|
  | 外国人材 | `workerRowClick(event, id)` → `openWorkerModal(id, 入力欄id)` | `wfStatusGo()`（基本情報タブに切り替えてから） |
  | 所属機関 | `openCompanyModal(id, 入力欄id)` | **`_coFocusField()`**（欄の入れ物 `.tab-panel` からタブを見て切り替える＝対応表を持たない） |
  | 求人管理 | `openJobProgressDetail(src_row, 入力欄id)` | `_jpFocusField()`（国籍はチェックの並びの最初を光らせる） |
  | 候補者 | `openCandidateModal(id, 入力欄id)` | `_cndFocusField()` |
  - `tab:<タブ>` … タブを開くだけ（所属機関の「人材」の人数）／`co:<入力欄id>` … **所属機関の欄**
    （外国人材の一覧の「担当」＝所属機関のメイン担当。人材の画面では読むだけなので所属機関を開く）
  - セルの中に2つ入っているもの（在職／申請ステータス、分野／職種、パスポート番号／期限）は、
    **中の `<span>` にも印を付ける**（`closest` で内側が先に当たる）
  - ⚠️ **列を足したら `_feAttr()` も付けること**（付けないとその列だけ今までどおり開くだけになる）
  - 見た目は CSS の `[data-fe]` の1箇所（押せるところだけ薄い黄色）
  - 求人管理の「募集／見込／初期費用」のセルは前からある `_jpCountCell()` / `_jpFeeCell()` のまま

### 🚫 モーダルは［閉じる］か ✕ でだけ閉じる（背景を押しても閉じない）

- **止めるのは `_isBackdropEl()` ＋ window の capture の click の1箇所だけ**＝ 画面の9割以上をおおう position:fixed/absolute の要素そのもの（背景）を押した click を、どの閉じる処理にも届く前に止める
  - > ⚠️ **過去の事故**: 文字を選んだまま枠の外でマウスを離すと、ブラウザは背景への click として扱うので、書いている途中のモーダルが勝手に閉じていた
  - 各モーダルの「背景を押したら閉じる」の処理（`ensureModals` / `companyModal` / `whatsNewModalBg` / 画像ビューアなど）は残してあるが、ここで止まるので動かない。
    背景で閉じてよいものを作るときだけ、その要素に `data-bg-close="1"` を付ける
  - Esc で閉じる動きは変えていない

### ⏸ 待機申請（決定報告が来たときに、ほかの申請が動いている人材）

- 実体は **`workers.pending_apply`**（jsonb ＝ `apply_type` / `apply_status` / `request_date` / `apply_memo` / `desired_visa` ＋ `at` / `by` / `from` / `prev_status` / `prev_type`）
- 決定報告の既存人材の更新（`saveDecisionAsWorker`）が **`_drHoldApply()` の1箇所**を通る＝ いまの申請ステータスが動いていれば
  （判定は **`_drApplyBusy()`**＝ 空・`DR_APPLY_FREE_STATUSES`（申請予定なし・取り下げ・不許可・発行完了・入国済み）以外）、
  **`DR_APPLY_HOLD_COLS` の項目は人材に書かずに `pending_apply` に入れる**（ほかの項目＝国籍・在留期限などは今までどおり書く）
  - > ⚠️ **過去の事故**: 1号の更新が【審査中】の人材に2号への変更の決定報告を送ると、申請ステータスが【申請準備中】に戻っていた
- 人材詳細の申請ステータスの下に枠（`#wfPendingApply` ＝ `renderWfPendingApply()`。開くたびに `pending_apply` の1列だけ引く）。
  見た目は水色（`#e6f2fc` / `#8ec5ef`）の1行だけ＝ 待機申請・申請種別（希望在留資格）・日付と人＋ボタン2つ（シンプルにと言われた）。
  ［この申請に変更］＝ `applyPendingApply()`（待機の中身を人材に書いて `pending_apply` を空に。画面の欄にも入れて控えを取り直す）／［取消］＝ `discardPendingApply()`

### フッターのボタン配置（統一ルール）

`最終更新 → 💾保存 → （チャット開始）→ 閉じる │ 余白 │ 🗑削除`

## 8. 機能とコードの場所

| 機能 | 主な関数 |
|---|---|
| 所属機関一覧・詳細 | `renderTable` / `openCompanyModal` / `fillCoForm` / `getCoFormData` / `saveCompany` |
| 業種（複数選択） | `getCompanyIndustries` / `industryOptionList` / `renderIndustryChips` / `commitNewIndustry` |
| 外国人材詳細 | `openWorkerModal` / `buildWorkerModalBody` / `saveWorker` |
| 人材の二重登録チェック | `_dupNameKey` / `_findDupWorkers` / `_confirmDupWorker` |
| 申請記録タブ | `renderApplyRecords` / `loadApplyRecords` / `saveApplyRecord` / `sortApplyRecords` |
| 求人進捗 | `buildJobsScreen` / `loadJobProgress` / `renderJobProgress` / `saveJobProgress` |
| 決定報告（KMT案件） | `sendKmtDecisionAll`（入口）/ `buildKmtReportText` / `getDrOrgChange` / `copyKmtReport` / `submitDecisionReport` |
| 売上管理 | `renderSaleMonthTable` / `openSaleModal` / `saveSale` |
| チャット | `openChatRoom` / `loadChatMessages` / `sendChatMessage` / `_ensureWorkerRoomId` |

### データ構造のメモ

- `companies.industries`（jsonb）が業種の配列。旧 `industry`（単一）との互換は
  `getCompanyIndustries()` が吸収する。選択肢マスタは `industry_options` テーブル（全社共有）
- 申請記録は Googleシート直読み（gviz CSV）＋編集値を `apply_record_edits` に upsert
- 履歴書の保有資格は `candidates.licenses`（jsonb）。いまの形は
  `{ items:[{name, has}], other:'…' }` で、**項目名も候補者ごとに変えられる**（最大 `RESUME_LIC_MAX`=10・2列）。
  旧データ（`{career_up_card:true,…}` の決め打ち6項目）との互換は **`_licItems()` の1箇所**が吸収する。
  入力欄は `renderResumeLicInputs` / `addResumeLic` / `removeResumeLic` / `updateResumeLic`。
  **入力中に一覧を作り直さない**（`updateResumeLic` は値だけ更新してプレビューを描き直す。
  作り直すとフォーカスが飛んで文字が打てなくなる）。
  **名前が空の項目も消さずに残す**（履歴書に空の枠として出て、手書きで足せるようにするため）。
  🏆 **履歴書では「無」の資格を資格名ごと薄くする**＝ ✓ 有 のものだけが黒で残り、
  持っている資格がひと目で分かる。**付けるのは `.resume-lic-item.off` の1箇所**
  （`li.name && !li.has` の行だけ。空の枠は今までどおり）。
  ⚠️ **CSSは画面用と書類用の2つあるので必ず両方そろえること**。
  ⚠️ **このCSSは `buildResumeHTML` のテンプレート文字列の中にある**＝
  コメントにバッククォートを書くと、そこで文字列が終わって壊れる（実際に壊れた）
- 他画面から人材チャットへ飛ぶときは `_pendingChatRoomId` に入れて `showScreen('chat')`。
  チャット画面の初期化完了後に自動で `openChatRoom()` される
  （`showScreen` → `openChatRoom` を直接続けて呼ぶと初期化に上書きされるので注意）

### 📱 スマホでの見え方（全体 ／ CSS の「📱 スマホ全体の見やすさ」の1かたまり）

- **全画面に効くスマホ用の見た目は `@media(max-width:768px)` の1かたまり（`.tc-mob-back{display:none;}` のすぐ下）だけ**。
  前からある `/* ===== MOBILE ===== */`（サイドバーを隠す・モーダルを全幅・💬 チャットの1画面ずつ）と、社内ノートの `#gnWrap` のかたまりはそのまま
  - 上の帯＝ 1段目に「☰ ← 画面名」（画面名は … で切る）、2段目にアイコンと画面のボタン。⛶ 全画面（`#kmtFullBtn`）は出さない
  - 🪟 **モーダル**＝ 外枠の余白0（`.modal-overlay`）／タブ（`.modal-tabs` / `#wModalTabs`）は1行で横スクロール／
    **左右2列の inline grid（`1fr 1fr`・`repeat(2,1fr)`・`repeat(3,1fr)`）は1列に倒す**（写真の `minmax(...)` は対象外）／
    `flex-wrap:nowrap` の行は折り返す／下のボタン行（`.wm-foot` / `.modal-footer`）は折り返して文字は1行。
    ⚠️ `.modal-body` の余白を 14px 12px にしたので、**貼り付けのタブと下のボタン行の負の margin・top/bottom もここで同じ値にそろえてある**（片方だけ変えるとずれる）
  - 入力欄は 16px（iPhone がタップしたときに勝手に拡大しないため）
  - **左右に分かれた画面は根っこの div に `class="split-stack"` を付けるだけで縦に積む**（いまは 求人票作成・履歴書作成）
  - 🏠 社内チャット＝ `#tcWrap` に `.tc-room-open`（`renderTcPane` が部屋の有無で付け外し）。一覧の列は `.tc-list-col`、
    部屋の見出しの［←］は `tcMobileBack()`（編集中なら `_tcEditLeaveOk()` を通してから部屋を閉じる）
  - 確かめるときは Playwright の `devices['iPhone 13']` で全画面（`Object.keys(SCREENS)`）を開き、`document.documentElement.scrollWidth` が 390 を超えないことを見る

### ⬅️ 前の画面に戻る（← 戻る ／ ブラウザ・スマホの戻る）

- **通った画面を覚えるのは `_navStack` の1箇所だけ**（画面キーの配列。新しいものが末尾）。
  `showScreen()` が画面を変えるたびに、**変える前の画面**を `_navPush()` で1つ積む
  （上限は `NAV_STACK_MAX`(50)）
- 🪜 **画面の中の切り替え（タブ・最初の画面 → 様式 など）も戻れる。** `_navStack` には
  画面キーの文字（画面ごと移った）と `{ screen, label, restore }`（同じ画面の中で切り替えた）の2種類が積まれる
  - **画面の中の切り替えを積むのは `navPushSub(label, restore)` の1箇所だけ**＝ 切り替える**前**に呼ぶ。
    `restore` は前の状態に戻す関数で、**false を返すと戻るのを取り消す**（未保存のときなど）
  - 1つの操作で何度呼ばれても積むのは1回（`NAV_SUB_MERGE_MS` 以内の同じ画面はまとめる）。
    **画面を開いた直後（`_navScreenAt` から `NAV_SUB_MERGE_MS` 以内）の切り替えは積まない**＝ 画面の初期化はその画面への移動と1つ
  - 戻すときは `_navGoPrev()` が `restore()` を呼ぶ（その画面にいなければ先に開く）。戻している間は `_navPopping` で積まない
  - いまつないでいるのは＝ 随時届出の書類生成（`_zgNavMark()`＝最初の画面・様式・人材リスト／書類を作る・タブ。
    `_zg` を丸ごと控えるので入力中の中身も戻る）／外国人材のタブ（`switchWorkersScreenTab`）／
    求人管理の表示（`setJobView`）／候補者の表示（`setCandView`）／社内共有事項のタブ（`switchNoticeTab`）／
    記録簿の【記録の一覧／作成済みの書類／署名リンク】（`setRegView`）／随時届出のQ&Aのタブ（`setZjTab`）。
    **ほかの画面の中の切り替えも、切り替える前に `navPushSub()` を1行足すだけで戻れるようになる**
- ⚠️ **URL は変えない**＝ `history.pushState` に `location.href` をそのまま渡す。
  ハッシュを使うと `#jobform=` / `#candform=` / `#regsign=` / `#hearing` の外部リンクが壊れる
- ⚠️ **［← 戻る］は `history.back()` を呼ぶだけ**にして、実際の切り替えは **`popstate` の1箇所**でやる
  ＝ ボタンでもブラウザの戻るでもスマホの戻る操作でも**必ず同じ動き**になる
  （`pushState` が使えない環境＝`file://` などでは `_navHistoryOk` が false になり、
  ボタンが `_navGoPrev()` を直接呼ぶ）
- 🪟 **モーダルが開いているときは、まずそれを閉じる**（`_topOpenModalId()` の1箇所で
  いちばん上のものを探し、`closeGenModal()` に渡す＝✕ を押したのと同じ道なので未保存の確認も出る）。
  このとき**画面は変えず、履歴も減らさない**（押した戻るをその場で積み直す）
- ⚠️ **未保存のリマインドで `showScreen` が止まったときも履歴を積み直す**
  （`_navGoPrev()` が false を返す）。減らしっぱなしにすると次の戻るがずれる
- 🔁 **戻っている最中は積まない**（`_navPopping`）／**ログイン直後の1回目も積まない**
  （`_navStarted`。戻り先が無いため）
- ボタンの出し入れは **`renderNavBack()` の1箇所**（戻り先が無いときは出さない＝押せないボタンを置かない）。
  見た目は **`.nav-back-btn` の1箇所**で、スマホでは「戻る」の文字を消して ← だけにする
  - ⚠️ スマホでは ← のぶん狭くなるので、**画面の名前は折り返さず … にする**
    （`.topbar .page-title`。2行になるとヘッダーの高さが変わって下がずれる）

### 🎨 全体の色（水色→白のグラデーション）

- **色はCSSの「🎨 全体の色」の1かたまりだけ**（`#kmtHeadIcons` の CSS の直前。前に書いた `.sidebar` / `.sidebar-section` / `.logo-head` などの色を、あとから上書きしている）
- 画面の地＝ 水色（`#DCEBFA`）→ 白のグラデーション ／ 左メニュー＝ 白に近い色（`#f9fbfd`）
- 🟦 **紺色だったバーも全部この水色のグラデーション（`--bar-grad`）＝ 左→右ではなく上下の「半グラデーション」（まん中がいちばん濃く、上下が少しだけ薄い。`--bar-grad-v` も同じ）**。左メニューの見出し（`--half-grad`）とチャットは別＝ モーダルの見出し（`.modal-header`）・面談記録の年度（`.mt-y`）・`.jc-group-head` / `.ren-mhead` / `.extform-head`、それに inline で紺（`var(--navy)` / `#0f2040` / `#1e3a5f`）を書いてある div・summary・見出しの行（th / tr＝縦のグラデーション `--bar-grad-v`）を属性セレクターで上書きする（同じかたまりの中）。
  ⚠️ ボタンの「選んでいる」紺・丸い番号・ログイン画面・書類（求人票 `.jobsheet-page`・履歴書）の中は外してある。新しくバーを作るときは紺を書かず `var(--bar-grad)` を使う
- 🟦 **青いボタンも同じグラデーション**＝ `.btn-primary`・外国人材の人数（`#wResultCount`）・inline で青（`var(--blue)` / `#2563eb` / `#1a73e8` / `#1d4ed8` / `#3b82f6` / `#1a56db`）を書いた button / a を同じかたまりで上書きする（丸いものは外す）。新しいボタンも青を書かず `btn-primary` を使う
- ✏️ **黒い文字の色は `--txt`（#1e3a5f＝左メニューの項目と同じ紺）の1箇所だけ**＝ body・入力欄と、inline で黒（#202124 / #111 / var(--navy) など）を書いた文字を同じかたまりで塗り替える。**タイトル（`.page-title`・h1〜h4・`.section-title`）と書類のプレビュー（求人票・履歴書・記録簿・送り状など）は外す**。新しく文字を書くときは黒を書かず色を省くか `var(--txt)`
- 🟦 **案内・注意の淡い箱（緑・黄・紫・水色・オレンジなど）は全部 `--box-grad`（青白グラデーション）＋ `--txt`（黒い紺）**＝ CSS の1かたまりが inline の `background:#fffbeb` などを塗り替える（箱の中の `<b>` / `<span>` の茶・紫・緑などの文字色も黒に戻す）。
  **赤系の箱（#fef2f2 / #fff7f7 / #fff5f5）だけは今の色のまま**＝ エラー・期限超過・要確認。**色が意味を持つ所（支援カレンダー・支援委託費の表・アラートのカード・書類のプレビュー）は `:not()` で外してある**＝ 外す所を足すときはこの `:not()` の並びに足す。新しく箱を作るときは淡い色を書かず `var(--box-grad)` を使う
- 🔢 **外国人材【10. 通算期間】の色は `TK_BOX_BG` / `TK_BOX_LINE` / `TK_BOX_EDGE` / `TK_DATE_COLOR`（日付・期間の文字）/ `TK_WARN_COLOR`（【要確認】・超過）の1箇所**。A／B／C のアイコンだけ色違い（`TK_SUB_ICON`・それもグラデーション）。文字は黒で、色が付くのは日付・期間と【要確認】だけ
- 📢 **アップデートのお知らせ（右上のトースト `.whats-new-toast`・一覧のモーダルの見出し `.whats-new-head`・［確認しました］）も `--bar-grad`**（紫・濃紺は使わない）。ボタンは白地＋水色の文字
- 🔔 **求人・候補者アラート（`renderJobAlerts` の `sec()`）の帯は水色のグラデーション**＝ 色は見出しの文字・件数・左の細い線だけ（帯を色で塗りつぶさない）
- 見出し（`.sidebar-section`）・ロゴの箱（`.logo-head`）＝ 一覧の帯と同じ上下の半グラデーション（`--bar-grad`。マウスを乗せると少し濃い `--bar-grad-h`）・白い文字に薄い影。**青いボタンも同じ `--bar-grad`**（ver.20261030.4。前は左→右の `--half-grad`＝いまは使っていない）。⬛ **黒・紺の印（選んでいるボタン・バッジ）も全体で `--bar-grad`**（ver.20261030.5。赤・緑は意味のある色なのでそのまま）＝ inline の黒・紺は CSS の1かたまり（`.btn-primary:hover` のすぐ下）、JS で塗る小さな印は **`_softGradIsDark()` の1箇所**（暗くて赤・緑でない色 → `--bar-grad`）。求人票の種類ボタンの選択中は `_jsKindPickerHtml()` で直接 `--bar-grad`（書類のテーマ色 `JOB_SHEET_KINDS.theme` は書類用なので変えない）

### 🎨 色つきのチップ・バッジ・選択欄（落ち着いたグラデーション）

- **見た目を作るのは `_softGradStyle(色)` / `_softGradSet(el, 色)` の1箇所だけ**＝ くすませて薄くし（`SOFT_GRAD_MUTE` / `SOFT_GRAD_PALE`）、上を明るく（`SOFT_GRAD_TOP`）、同じ色のふんわりした縁。地が明るい色（黄色など）は黒文字（`SOFT_GRAD_DARK_TXT`）
- **当てるのは `_softGradApply()`（MutationObserver）**＝ style に直接べた塗りの色を書いた小さな印（実際の文字 13px 以下・角丸 4px 以上・40文字以内）と色を塗った `<select>`。色を書くだけで新しい印も追従する
- 外す所は `SOFT_GRAD_SKIP` の1箇所（支援カレンダー・支援委託費の表・書類・左メニュー・モーダルの見出し など）
- チャットのアイコンの数字は `_chatBadgeSkin()` が `CHAT_BADGE_BASE` の色で `_softGradSet()` を通す
- ⚠️ あとから JS で背景色を書き替える印は拾い直さない（`data-sg` で1回だけ）。そういう印は書き替えるところで `_softGradSet()` を呼ぶ
- 💬 **チャットの自分の発言の吹き出しは `_mineBubbleCss()` の1箇所**（`MINE_BUBBLE_BASE`＝#1a73e8 を `_softGradStyle()` に通した落ち着いたグラデーション。💬 チャット・🏠 社内チャット共通＝ 長い吹き出しも短い吹き出しも同じ見た目）。⚠️ `_softBarApply()` と `SOFT_GRAD_SKIP` は `.chat-bubble-wrap` と `[data-no-softgrad]` を飛ばす（短い吹き出しが帯とみなされて水色→白の --bar-grad になり、読みにくかった）
- 📏 **白い文字の横長の色の帯（グループの見出しなど）は `_softBarApply()` の1箇所が `--bar-grad` にする**（同じ MutationObserver）。対象は青・紫・青緑・灰色だけ（赤・橙・黄・緑はそのまま）、幅 `SOFT_BAR_MIN_W` 以上・高さ `SOFT_BAR_MAX_H` 以下。マイページの担当リストの見出し（`coGroup`）は直接 `--bar-grad`＋左の線で区分の色

### 🔄 いま開いているページだけを読み込み直す（上の帯の［🔄 更新］）

- ブラウザのリロード（F5）はサイト全体が最初の画面に戻って作業が止まるので、**どの画面にも上の帯（［⛶ 全画面］の左）に［🔄 更新］を出す**＝ 画面は移動せず、**データだけ取り直す**（開いているタブ・絞り込み・開いているチャットは残る）
- **足すのは `updateTopbarButtons` の1箇所**（`btnMap` の中身に「更新」が入っている画面には足さない＝ 二重にならない）。ボタンは `_refreshBtnHtml()`、押したときは **`refreshCurrentScreen()` の1箇所**
- **画面ごとの読み込み方は `SCREEN_REFRESH` の1箇所だけ**（書いていない画面は `SCREENS[name].init()`、登録支援機関の記録簿 `reg_task_N` は `loadRegTaskRecords(N)`）。**画面を足したらここも見ること**
  - マイページは画面ごと作り直さず `refreshMyAccount()`（中の読み込みだけ）／求人チャットは `chatRooms=[]` にして部屋ごと取り直す／💬 チャットは開いている部屋の発言も取り直す
- ⚠️ **入力フォームの画面（`SCREEN_FORM_RELOAD`＝履歴書作成・決定報告・求人票作成・社内書類生成）は作り直すので、入力中の内容が消える**＝ 先に1回たずねる（選んでいる候補者・求人は引き継ぐ）
- ⚠️ `ofusa_view` は別サイト（iframe）の画面で、もとの［🔄 更新］が iframe を読み直すので足さない
- 2026/10/28 に全画面を確かめた（ボタンが無かったのは shift_kanri・doc_gen・chat_teams・team_chat・notices・decision_report・resume・job_flyer・chat・reg_audit・reg_zuiji_qa／doc。本文の中にだけあった画面＝ fees・sales・job_alerts・job_chat・my_account・audit_log・trash・ai_knowledge・登録支援機関の記録簿 も上の帯にそろえた）

### 🔝 上のアイコン（アラート・チャット ／ `#kmtHeadIcons`）

- 画面の上の帯（`.topbar` の右、`.topbar-actions` の左）に 🔔 アラート／💬 チャット／💼 求人チャット／🏠 社内チャット を並べる。
  **もとは左メニューにあったもの。位置を移しただけ**。⚠️ **［📝 システムの修正・依頼・要望等の記入リスト］のボタンだけは左メニュー（マイページの下）に残す**（そう頼まれた）
- ⚠️ **中身の要素は同じ id のまま移してある**＝ アラートの入れ物（`KH_ALERT_IDS`＝ myAlertSummary 〜 signAlerts）は `#khAlertPanel` の中、
  チャットのバッジ（`chatMentionDirectBadge` / `chatMentionAllBadge` / `chatMentionGroupBadge` / `chatUnreadBadge` /
  `jobChatScDirectBadge` / `jobChatScGroupBadge` / `teamChatScDirectBadge` / `teamChatScAllBadge`）は各アイコンの `.kh-badges` の中。
  **書き替える関数は変えていない**（`updateSidebarAlerts` / `loadChatUnread` / `updateJobChatShortcut` / `updateTeamChatShortcut` …）。
  ⚠️ **左メニューに戻したり複製したりしないこと**（同じ id が2つになる）
- 🔔 を押すと `#khAlertPanel` が開く（`khToggle()`）。閉じるのは外を押したとき・画面を移ったとき（`showScreen` の先頭の `khClosePanel()`）。
  🔔 の数字は **随時きたアラートの種類の数**＝ `_khRecount()` の1箇所（パネルの中を MutationObserver で見て数え直す）。⚠️ **いつも出ている［自分の担当のアラート］（`myAlertSummary`）と［全体アラート］（`sidebarAlerts`）は数えない**（数えるのは `KH_ALERT_COUNT_IDS`。パネルには `KH_ALERT_IDS` の全部を出す）。0のときは数字を消す（パネルの「いま出ているアラートはありません」は、数えない2つも含めて何も出ていないときだけ）
- 🎨 **パネルの中のカードは水色のグラデーション・黒い細字・左端に担当の色の線**＝ CSS の `.kh-panel :is(#myAlertSummary,…)` の1かたまり（担当マークと件数バッジの色はそのまま・バッジだけ太字）。
  線の色は `_alertChipHtml()` が style に入れる **`--acc`**（担当があれば `alertOwnerStyle().line`、無ければ文字の色）。全体アラートも `--acc` を持つ。
  「自分の担当のアラート」の内訳の件数も担当の色のバッジ（`updateMyAlertSummary` の `chip`）
- 🚫 **パネルの中は点滅させない**＝ CSS の `.kh-panel, .kh-panel *{animation:none !important;}` の1行（`.due-over` などの点滅を止める。左メニュー・マイページの点滅はそのまま）
- 💬 / 💼 / 🏠 は押すとその画面（`data-nav`）。開いている画面のアイコンに色を付けるのは `_khMark()`（showScreen から呼ぶ）。左メニューの検索にも出る（`_navFindIndex` が `#kmtHeadIcons .kh-item[data-nav]` も拾う）
- 求人チャット・社内チャットのショートカット行（`#jobChatShortcut` / `#teamChatShortcut`）は CSS で隠したまま残してある（関数が見るので消さない）
- 見た目は CSS の `#kmtHeadIcons` / `.kh-panel` の1かたまり（900px 以下は文字を消してアイコンだけ）。
  **アイコンは絵文字ではなく白黒の線の SVG**（`stroke="currentColor"`。assist の見た目にそろえた）
- 📏 **上の帯に入りきらない画面（ボタンの多い求人管理など）は文字を消してアイコンだけにする＝ `_khFit()` の1箇所**
  （`updateTopbarButtons` の最後と resize で呼ぶ。`.topbar` が横にはみ出すかで見る）。
  それでも入らないときは右のボタンを2段目に送る（`.topbar.kh-wrap`）＝ ボタンの文字が折れて縦に伸びないように

### 🔍 左メニューの検索（チャットの下 ／ `#navFindQ`）

- メニューの名前だけでなく、**画面の中のタブ・ボタンの名前でも探せる**（「ラベル」→ 社内書類生成のラベル作成／「現金小口」→ 立替管理）
- **探す相手を集めるのは `_navFindIndex()` の1箇所だけ**
  ① 左メニューの項目（画面に並んでいるものをそのまま拾う＝ **項目を足せば検索にも出る**。権限で隠しているものは出さない）
  ② 画面の中のタブ・ボタン＝ **`NAV_FIND_ITEMS` の1箇所**（社内書類生成の道具 `DOC_GEN_TOOLS`・月報のタブ `MR_TABS` は定義から自動）
  - 1件＝ `{ s:画面キー, t:出す名前, w:ほかの言い方, path:[押す・光らせる文字…], click, go }`。
    `path` は前から順に押して、最後の1つは光らせるだけ（`click:true` なら押す）。`go` があればそれを呼ぶ
  - ⚠️ **画面の中にボタン・タブを足したら、ここにも1行足すこと**（足さないと検索に出ない）
- くらべ方は **`_navFindNorm()` の1箇所**（全角半角・大文字小文字・空白・ひらがな／カタカナの違いを無視）。空白で区切ると全部を含むもの
- 画面の中で文字から要素を見つけるのは **`_navFindEl()` の1箇所**（その文字を含むいちばん短いタブ・ボタン・見出し）
- ⚠️ **画面を開いたら描き直しが止まるまで待ってから押す**（`_navFindSettle()`＝ `NAV_FIND_QUIET_MS` のあいだ変化が無くなるまで）。
  先に押すと、あとから届いた読み込みで描き直されて元のタブに戻る（売上管理で実際に戻った）
- 見つけた要素は `_navFindFlash()` で黄色く光らせる。↑↓ で選んで Enter／Esc で閉じる（`navFindKey()`）

### ①② 左メニューの見出しの中の項目の番号

- **振るのは CSS の1かたまりだけ**（`@counter-style kmt-circled` ＋ `.sidebar-section ~ .nav-item::before`）＝
  画面に出ている順そのまま。**隠れている項目（権限・開閉）は数えない**ので、手で番号を書かないこと
- 見出しのすぐ後ろに並ぶ `.nav-item` だけが対象＝ チャットのショートカットと
  登録支援機関業務（`#regSupportNav` の中＝もとから番号つき）には付かない
- すき間の狭い行（`gap:4px` の社内チャット・STOCK共有など）は `[style*="gap:4px"]::before` で番号のうしろの空きをそろえる
- 🚫 **画面の見出し（`#pageTitle`）にも頭の絵文字を出さない**＝ `showScreen` が `_noLeadEmoji()` を通す（`SCREENS` の title はそのまま）。マイページ・要望のボタン・システム要望リストのタブにも絵文字を付けない（✅ 🚫 ✕ などの印は残す）
- 🚫 **タブ・「この画面のアップデート」の見出しの頭の絵文字も出さない**＝ 落とすのは **`TAB_NOEMOJI_SEL` ＋ `_stripTabEmoji()`（MutationObserver）の1箇所だけ**。タブを足したら対象のセレクターに入るか確かめる（`.modal-tab` / `.sale-tab` / `.zg-tab` / `#wsTabsBar button` など。入らない形のタブは TAB_NOEMOJI_SEL に足す）。落とすのは文字の頭の絵文字だけ
- 🚫 **左メニューの項目（`.nav-item`）には絵文字を付けない**＝ ①②の番号と名前だけ（そう頼まれた。長い名前も1行に収まる）。
  ⚠️ **ただし【登録支援機関業務】の中（`renderRegSupportNav`）の 📄（参考様式）だけは残す**（記録簿との見分けに使う）。🔍 監査関連・📘 記録簿 の絵文字は外した（そう頼まれた）。
  ショートカットの ↗ と、見出し（📮 随時届出・マイページなど）もそのまま。
  ⚠️ **項目を足すときも絵文字を書かないこと**

### ①② 画面のタブの番号（外国人材の画面・人材詳細・所属機関詳細）／求人管理の絞り込み

- タブの番号は **CSS の1かたまり**（`#wsTabsBar` / `#wModalTabs` / `#coModalTabs` の `counter-reset:tabno`）＝ 見えているタブに左から通し。手で書かない
- 人材詳細のタブ（`#wModalTabs > button`）の絵文字は `TAB_NOEMOJI_SEL` で落とす
- 求人管理の絞り込み（案件区分ごと・国籍ごと…）の番号は `_jpRenderFilterPanel` の中で `JP_FILTER_DIMS` の並び順から振る

### 🔢 左メニューの見出しの通し番号

- 見出し（`.sidebar-section`）に **1. 2. 3. …** の通し番号を出す。
  **振るのは `initSidebarSections()` の1箇所だけ**で、**画面に並んでいる順そのまま**
  （見出しを足すと自動でずれる。**番号を手で書かないこと**）
- **番号を付けないのは `SIDEBAR_NO_NUM` の1箇所だけ**（いまは `設定`）。
  ⚙️ 設定は場所が決まっていて常にいちばん下なので、順番の番号にはしない
- ⚠️ **`data-section` に入れる名前（開閉の記憶やほかからの検索に使う）は番号なしのまま。**
  番号は見た目だけ（`.sidebar-section-no`）

## 9. やってはいけないこと

- **アプリのファイルは `kmt.html` だけ**（単一ファイル構成を維持）。
  例外は開発ツール用の設定ファイルのみ = `CLAUDE.md` / `.gitignore` / `.claude/settings.json`。
  アプリのコード・アセットを別ファイルに切り出さない
- `.gitignore` は `README.md` と `CLAUDE.md` 以外の `*.md` を除外している。
  作業メモや引継ぎファイルをリポジトリに置いても**コミットされない**。この状態を維持する
- トークン等の秘密情報をリポジトリ内のファイルに書かない

### `.claude/settings.json` について（毎回の許可クリックを消す設定）

- 新しいチャットで毎回「許可しますか？」が出るのを防ぐための**権限の事前許可リスト**。
  git 管理下なので、clone した時点でどのチャットにも効く
- `.claude/settings.local.json` は**git管理外**（グローバル gitignore で除外）なので、
  そこに溜まった許可は新チャットに引き継がれない。**恒久的な許可はこの `settings.json` に書く**
- 中身: git 系コマンド・`node`/`python3`（構文チェック用）・ファイル閲覧系・`add_repo` を allow。
  `defaultMode: acceptEdits` で kmt.html の編集も毎回確認しない
- 危険な操作（`git push --force` / `git reset --hard` / `rm`）は `ask` に入れてあるので**必ず確認が出る**。
  ここは外さないこと
- 許可を追加したいときは `allow` に足して**コミット＆プッシュ**する（プッシュしないと新チャットに効かない）

### 🌐 外部フォームの翻訳（履歴書作成リンク）

- 本人が読む画面なので、**日本語を消さずに下へ訳を並べる**（担当者も確認できるように）
- **言語の一覧は `EXT_FORM_LANGS`、文言の対応表は `EXT_FORM_I18N` の1箇所だけ**
  （英・インドネシア・ベトナム・タイ・クメール・ミャンマー・中国語）。
  **対応表のキーは画面に出ている日本語そのまま。文言を変えたらキーも直すこと**
- 通信もAPIキーも使わない**ただの置き換え**（外に出す画面なので、キーを置けない）。
  社内の求人票翻訳（`translateFlyer`）はAnthropic APIを使うが、あれは社内画面だけ
- `applyExtFormLang()` が1箇所で全部やる
  - ふつうの文字 … テキストノードの後ろに `.i18n-tr` を1行足す
  - `option` / `placeholder` … 行を足せないので「日本語 / 訳」にする
    - ⚠️ **`value` 属性が無い `option` は、見た目を変えると `value` まで変わる。**
      訳を足す前に `o.setAttribute('value', o.value)` で固定しておくこと。
      これを外すと「男 / Male」がそのまま保存される（実際に起きていた）
  - 案内文のように**1文にまとめたいところは `data-i18n`** を付ける（中の `<b>` で分断されないように）
  - `.i18n-inline` … **小さな印**（［必須］［任意］のバッジ・タブの中）は `option` と同じで行を足せないので
    「必須 / Wajib」にその場で書き替える。**この1箇所だけ**
  - `_extJa(ja)` … 画面に足せない文字（`confirm` / `alert` / その場の知らせ）を「日本語 / 訳」にする。**この1箇所だけ**
- ⚠️ **`.form-label` を flex にしない。** 訳（`.i18n-tr`）が flex の1項目になって**横にならぶ**ので、
  バッジは**ラベルの前に置いたふつうの1行**にする（訳はラベルの下に改行して出る）
- ⚠️ **タブの見出しを `nowrap` / `ellipsis` にしない**（訳が切れて読めなくなる）
- 📣 募集リンクの応募フォームは**画面の日本語をひとつ残らず**対応表に入れてある
  （項目名・記入のしかたの説明・記入例の placeholder・印・タブ・ボタン・確認のメッセージ）。
  **新しい文字を足したら必ず `EXT_FORM_I18N` にも足すこと**
- 職歴・資格・資料の欄を描き直したあとは `reapplyExtFormLang()` で付け直す
  （`renderWorkHistoryInputs` などの末尾から呼んでいる）
- 選んだ言語は `localStorage`（`kmt_extform_lang`）に覚える
- 紺色の見出しと青いボタンの中だけ、訳の色をCSSで白系にしている（青のままだと読めない）

### 🪪 希望在留期間（決定報告・新規依頼・発注書で共通）

- **選択肢は `STAY_PERIODS_3Y` / `STAY_PERIODS_5Y` / `STAY_PERIODS_BY_VISA` の1箇所だけ**。
  特定技能1号・2号・特定活動＝3ヶ月〜3年／技人国・家族滞在＝3ヶ月〜5年。
  在留資格が未選択のときは広いほう（5年まで）を出す（`stayPeriodsFor()`）
- 欄を作るのは **`stayPeriodFieldHtml(id, visaId, num)` の1箇所**。置き場所は
  **「5.【A区分】希望在留資格」のすぐ下**（KMT案件・新規依頼は番号つきで `6.`。
  以降の番号はそのぶん繰り下げてある）
- **選択肢を作り直すのは欄を開いたとき（`onfocus` → `syncStayPeriod()`）**。
  在留資格の `<select>` のほうに onchange を足して回ると、直す場所が増えてズレるため。
  いま入っている値がその資格でも選べるならそのまま残す
- 保存先は大房の **`intake_requests.hoped_stay_period`**（「1年」のように文字のまま）。
  KMT案件はスプレッドシート送信なので `getDecisionData().stay_period` に入れ、
  **コメント欄にも「希望在留期間: 〇〇」を足す**（シート側に列が無くても届くように）

### 📥 決定報告の必須の欄（大房 O-Link の新規案件依頼と同じきまり／ver.20261120.1）

- **どの条件で必須かは `_drIsChgUpd()`（変更・更新か）／`_drIsSsw()`（特定技能か）／`_drNeedSendOrg()`（認定＋受入経験 無）／`_drFeeOk()`（支援委託費が数字か。カンマ・円は許す）の4つだけ**
  - すべて＝ 申請内容・企業名・人材名・国籍・希望在留資格・希望在留期間・受入経験・交付方法・支援委託費（無い場合は 0）
  - 特定技能＝ 申請分野 ／ 変更・更新＝ 在留期限・現在の在留資格・現在の在留期間（⚠️ 認定は要らない＝ `drCurStayRequire()` も認定では止めない）
  - 認定＋受入経験なし＝ 送り出し機関
- KMT案件＝ `DR_KMT_REQUIRED`（`when` / `ok` 付き）→ `drKmtRequire()`。支援委託費は欄が出ているときだけ（申請費用のとき＝支援なしは `getDecisionData()` が `'0'` で送る）
- 他社支援・企業単独＝［📥 大房側へ依頼］の入口で `drOfusaRequire(kind)`（［📋 決定報告を作成］は今までどおり止めない）
- 赤く囲んで知らせるのは `drRequireRun(list, msg)` の1箇所（ラベルの印は `DR_REQ_ALL` / `DR_REQ_CHG` / `DR_REQ_SSW`）
- 💴 **金額の欄に「.」（。．も）が入っていたら送信を止める＝ `drMoneyDotRequire(kind)` の1箇所だけ**（3フォームの送信の入口＝ `sendKmtDecisionAll` / `sendIntroDecisionAll` / `sendDecisionFormToOfusa`）。
  見るのはそのフォーム（`DR_MONEY_DOT_PREFIX`）の見えている金額の欄（`_moneyOn` か id が `MONEY_ID_RE`）。万円で入れる欄（`sl_initial_fee`）は小数がありうるので `DR_MONEY_DOT_SKIP` で外す
  - > ⚠️ **過去の事故**（2026/12/03）: 「50,000円」を「50.000円」と入れていて、`parseInt` で 50円として売上に入った
- 🌏 **送り出し機関の欄は `sendOrgFieldHtml(prefix)`、読むのは `sendOrgValue(prefix)` の1箇所**（`{name,country,address,tel}`／使わない＝ `{not_used:true}`／空＝ null）。
  他社支援・企業単独は大房の `intake_requests.senddashi_org` に、KMT案件はスプレッドシートに列が無いのでコメントに入れる（`sendOrgText()`）
- 他社支援・企業単独は `intake_requests.current_stay_period` にも現在の在留期間を入れる（2026/11/20 に大房DBで列の実在を確かめた）

### 📥 大房の「＋新規案件依頼」に必要な項目

他社支援・企業単独の送信セクション（**`ofusaSendSectionHtml` / `ofusaSectionValues` の1箇所**）に、
大房のモーダルの必要項目をひととおり入れてある。

| 大房の項目 | こちらの欄 | 列 |
|---|---|---|
| 希望在留資格 | 希望在留資格 | `desired_status` |
| 希望在留期間 | 希望在留期間 | `hoped_stay_period` |
| 現在の在留資格 | 現在の在留資格 | `residence_status` |
| 案件担当者① | 案件担当者①（企業側） | `client_staff` |
| 案件担当者② | 案件担当者②（登録支援機関側） | `support_staff` |
| 人材紹介手数料 | 紹介料／初期費用＋申請費用 | `intro_fee` |

- `agency_office` / `aidem_branch` / `toritsugisha` は**アイデム等の他社ぶんの列なので使わない**
- 他社支援は人材名が複数行になるが、**国籍・在留期限・現在の在留資格・希望在留期間は
  フォーム全体で1つ**（1名ずつ変えたいときは行を分けて送る）

### 👤 候補者 → 決定報告

- 決定報告の3フォーム（KMT案件／他社支援／企業単独）に「👤 候補者から自動入力」を出す。
  **出る候補者は `DR_CAND_PICK_STATUSES`（結果待ち・内定）だけ**
- **どの欄に何を入れるかは `DR_CAND_FILL` の1箇所だけ**（フォームが増えたらここに足す）。
  すでに値が入っている欄は上書きしない（氏名だけは必ず入れる）
- 企業名・分野・登録支援機関は、その候補者に紐付いた求人案件（`_drJobOfCandidate()`）から取る。
  登録支援機関は `job_progress.org_code` → `allIntroRegOrgs` で名前を引く（名前の列は無い）
- **選択肢の全角／半角の数字違いは同じものとして扱う**（`_drMatchOption()`）。
  候補者は「技能実習２号」、決定報告は「技能実習2号」で表記がそろっていないため
- **決定報告の行き先は `_drProceed()` の1箇所**（①KMT案件／②紹介案件の並びは `DR_ROUTES`）。
  内定の案内ダイアログからも、候補者のステータス欄に残るボタンからも同じものを通す
- **「あとで」を押しても、①②のボタンは候補者情報タブのステータスの下に残る**
  （`_cndRenderDrPanel()`。ステータスが内定のあいだはずっと出る）。
  ボタンの隣の（済）は `candidates.dr_done`（jsonb `{kmt:{done,at,by}, intro:{...}}`）に
  **押したその場で** `setDrDone()` が書く（モーダルの保存は要らない）。
  軽いSELECTで開いたときは `dr_done` が無いので、その1行だけ取り直してから描き直す
- ステータスが**内定になった瞬間**に `offerDecisionReport()` が案内を出す
  （①KMT案件の決定報告へ ②（紹）決定者リストに入れてから紹介案件の決定報告へ）。
  入口は `onCandidateStatusChange` / `cjSetLinkStatus` / `jpUpdateLinkStatus` の3つで、
  判定は `_maybeOfferDecisionReport()`（前の値が内定なら出さない）
- （紹）決定者リストには「📋 決定報告に進む」がある。**保存だけ押されたときは
  `saveIntroDecision` が1回たずねる**（進む／進まない）。進む先は他社支援か企業単独を選ぶ
- 画面を移ってから流し込むので、`goDecisionReport(type, candId)` が `_drPendingType/_drPendingCand`
  に入れ、`loadDecisionReport()` の最後で `pickDrCandidate()` する
- 2〜3択のダイアログは **`askChoice()` の1箇所**（Promiseで押したキーが返る）。
  ⚠️ **出す前に必ず `showLoading(false)` を呼ぶ**（`askChoice` の先頭でやっている）。
  さらに **`#choiceModal` の z-index は「読み込み中」の覆い（9999）より上**にしてある
  （下だと、覆いが残っているあいだボタンが押せず、リロードするしかなくなる。実際になった）
- **「読み込み中」の覆いは `LOADING_MAX_MS`(20秒) で自動的に消える**（`showLoading` の1箇所）。
  どこかで消し忘れても画面が固まったままにならないための保険。
  ほかのモーダルの上に出すため `#choiceModal` だけ z-index を上げてある

### 📤 決定報告（KMT案件）は **ボタン1つで全部やる**

- **入口は `sendKmtDecisionAll()` の1箇所だけ**（画面は［📤 決定報告を送信（全部まとめて）］の1つ）。
  **押すと先に「何がどこに反映されるか」の確認が出て、［✅ OK・送信する］のときだけ進む**
  - **確認の文面を作るのは `_kmtDecisionPlanHtml(data)` の1箇所だけ**（`askChoice()` で出す）。
    ⚠️ **実際に走る処理と同じ値・同じ条件から作ること**（画面と結果が食い違わないように）＝
    売上に入れない理由（**`_drSaleSkipReason()`**）も、請求条件のモード（**`_drBillingMode()`**）も、
    金額も請求月も、`submitDecisionReport` / `saveDecisionInitialFeeToSales` と同じ見方をする
  - ⚠️ **企業名が `companies.name` に無いときは赤で知らせる**（誤字のまま送ると売上が企業に紐づかない）。
    人材名が空のときも③⑤が行われないことを出す
  - やることは5つで、**順番を変えないこと**

  | | すること | 関数 |
  |---|---|---|
  | ① | 依頼スプレッドシートへ送信（→ 大房の受信トレイ） | `submitDecisionReport()` |
  | ② | 決定報告の控えを `decision_report_log` に保存 | ①の中 |
  | ③ | 「外国人材に追加しますか？」→ 人材を登録／更新 | ①の中（`saveDecisionAsWorker`。聞き方は `_drWorkerConfirmText()`） |
  | ④ | 売上管理に「初期費用」／「申請費用」を登録 | ①の中（`saveDecisionInitialFeeToSales`） |
  | ⑤ | 文面をコピー ＋ その人材のチャットに投稿 | `copyKmtReport()` |

- > ⚠️ **過去の事故**: 以前は［📋 テキストコピー＆チャット送信］と［📤 スプレッドシートに送信］の
  > **2つのボタンに分かれていて、コピーだけ押して終わっていた**ため、
  > **スプレッドシートにも売上にも入っていない決定報告**が出た
  > （2026/09/14 に2件。`decision_report_log` も `sales_forecast` も0件だったので押されていないと分かった）。
  > **押し分けを無くすためにボタンを1つにした。増やし直さないこと**
- ⚠️ **⑤を①より先にやってはいけない。** ⑤の `_ensureWorkerFromDecision()` が人材を作り、
  そのあと③が【認定】のとき**重複を見ずにもう1件登録する**ので、**同じ人材が2件できる**。
  いまの順番なら③が先に作り、⑤は名前で探して見つけるだけなので二重にならない
- ⚠️ **①が失敗したら②〜⑤はやらない**（送っていないのにチャットへ「送りました」と流れるため）。
  ただし**文面のコピーだけはする**＝書いたものを絶対に捨てない
- ⚠️ **`submitDecisionReport()` は成否（`sentOk`）を必ず返すこと**（`sendKmtDecisionAll` が見ている）
- 📸 **送信は押した時点の控え（`_drKmtSnapshot()`）だけを見る。画面を読み直さない**
  （`data`＝`getDecisionData()` ／ `text`＝`buildKmtReportText()` ／ `workerId`＝⚡既存人材 ／ `joinDate`）。
  `submitDecisionReport(snap)` / `copyKmtReport(snap)` / `_ensureWorkerFromDecision(snap)` に同じものを渡す
  - > ⚠️ **過去の事故**: 以前は送信のあとで画面を読み直していた。スプレッドシート送信（GAS）は時間がかかり、
    > 読み込み中の覆いは `LOADING_MAX_MS`(20秒) で消えるので、**そのあいだに画面を移ると
    > 見出しだけの空の文面がコピーされ、スプレッドシートにも入らなかった**（2026/09/24 に実際に起きた）
  - ⚠️ **送れなかったときはトーストだけで終わらせない**＝ `_drKmtSendFailed(snap)` が理由・文面を出したままにして、
    ［🔁 もう一度送信する］でやり直せる。返事が返ってこなかっただけ（`snap.noReply`＝時間切れ・`_chatDriveNoReply()`）のときは
    **届いていることがある**ので、2件にならないよう先にスプレッドシートを確かめてもらう
  - GAS を待つのは `DR_GAS_TIMEOUT_MS`(60秒) まで。二重に押しても `_drKmtSending` が止める
  - ⚠️ **入社希望日は「許可おり次第」という文字のことがある**＝ 人材の `joined_date`（date の列）には
    **YYYY-MM-DD のときだけ**入れる（そのまま送ると人材の自動登録がまるごと落ちていた）
- 🚫 **同じ決定報告を二重に送らない。もう送ったかを見るのは `_drKmtFindSent(data)` の1箇所だけ**
  （`submitDecisionReport` が POST の直前に毎回呼ぶ＝🔁 もう一度送信 のときも見る）
  - 見る先は3つ＝ ① `decision_report_log`（kind=kmt）② 大房の `intake_requests`（`agency_name`＝`OFUSA_AGENCY_NAME`）
    ③ 依頼スプレッドシート（②の `sheet_url` を gviz で読み直す。⚠️ 返事が返らなかったとき①に控えが無いのでここで拾う）
  - くらべ方は **人材名（空白・大文字小文字を無視）＋ 依頼受領日**（①②は企業名も `_drCoNorm()` でくらべる）。
    依頼受領日が空なら `DR_SENT_DAYS`(45)日さかのぼる。**どれかが読めなくても送信は止めない**
  - 見つかったら `_drKmtAskSent()` がたずねる＝［やめる］（`snap.canceled`）／［送らずに続ける］（POSTせずに②〜⑤だけ）／［それでも送信する］
  - > ⚠️ **なぜ要るか**: 大房の受信トレイに KMT の同じ人材が**シートの別々の行**で2件ずつ入っていた
    > （送り直し・二重押し・手書きの重ね。2026/10/06 に調べた）。同じ行の重複取込は大房DBの
    > `trg_zz_intake_dedupe` が止めるが、**別の行は KMT 側でしか止められない**
- 🚫 **売上に入れない理由を決めるのは `_drSaleSkipReason()` の1箇所だけ**
  （トーストで「◯◯のため登録していません」と知らせる）＝
  フルサポートプラン ／ 初期費用のとき（`init`）の【B区分】更新・1-6修正。
  ⚠️ **特定技能2号はここでは止めない**（「申請費用」のほうに回るため。もとは止めていた）
- ⚠️ **大房への経路は①の `KMT_REQUEST_GAS_URL` への POST のまま**（依頼スプレッドシート → 大房のGASが巡回）。
  紹介案件の `ofusaFetch()`（`intake_requests` に直接入れるほう）とは**別物**で、ここでは触っていない
- 🏢 **決定報告の企業名 → 所属機関を引くのは `_drCompanyOf(name)` の1箇所だけ**
  （送信前の確認・`_drFindExistingWorker`・`saveDecisionAsWorker`・`saveDecisionInitialFeeToSales`）。
  ①ぴったり同じ名前 ②無ければ `_drCoNorm()` でならして**1社だけに決まるとき**だけ拾う
  （「（株）英光」→「株式会社英光」）。確認の画面には「◯◯ として登録」と出す
  - ⚠️ **誤字（「栄光」と「英光」）は拾わない**＝ 確認の画面に赤で「所属機関に見つかりません」と出る
- 💰 **`saveDecisionInitialFeeToSales()` は成否を返す**。落ちたときは `alert` で残す（トーストだけだと消えて気づけない）。
  **同じ人材・同じ項目・同じ企業がもう入っていれば作らない**（送り直しで2件にしない）
- > ⚠️ **過去の事故（2026/09/14 受領の（株）英光 2名）**: 決定報告をシステムから送信せず、
  > 依頼スプレッドシートに**手で書き込んで**いた（コメント欄が「確認中」だけ＝アプリが書く形ではない）。
  > そのため `decision_report_log` も売上も0件で、**9月の売上に出なかった**。
  > 2026/09/25 に 9月の「初期費用（未定）」として売上に後から入れた（金額は決定報告に無かったため空）

#### 💴 請求条件は【A区分】希望在留資格で中身が変わる（init ／ full ／ apply）

- **どのモードかを決めるのは `_drBillingMode()` の1箇所だけ**

  | 希望在留資格 | モード | 出す項目 | 売上 |
  |---|---|---|---|
  | 特定技能1号・特定活動・未選択 | `init` | 初期費用／請求タイミング（決定時・配属後）／支援委託費／請求書 ＝ **従来どおり** | 初期費用（更新・1-6修正は入れない） |
  | 特定技能2号 ＋【2号移行後の支援】＝支援あり（フルサポートプラン） | `full` | 支援委託費（変更なし／あり）と収入印紙代・メモ**だけ** | **入れない** |
  | 特定技能2号 ＋【2号移行後の支援】＝支援なし・技人国・家族滞在 | `apply` | **申請費用**・請求先（企業／人材）・請求タイミング（決定時・**許可後**）・請求書（送付方法／送付先／担当＝既定 `DR_INVOICE_STAFF_APPLY`） | 申請費用（**申請種別を問わず入れる**） |

- 欄の出し入れは **`updateDrBillingFields()` の1箇所**（`dr_wrap_*` の id を出し入れするだけ）。
- 🔘 **特定技能2号の【2号移行後の支援】は必須の2択**（ラジオ `dr_2go_support`。以前のチェック `dr_full_support` は外した）。
  **選択肢と言い方は `DR_2GO_SUPPORT_OPTS` の1箇所**（なし＝`apply`／あり＝`full`）、読むのは **`_dr2goSupport()` の1箇所**
  （特定技能2号以外は常に空）。選んだほうは `getDecisionData().support_2go` に入り、文面（`_drBillingLines`）と送信前の確認に出る
  - 文面の1行は **`_dr2goLine()` の1箇所**＝「2号移行後の支援: なし」／「2号移行後の支援: あり（フルサポートプラン）」
  - ⚠️ **選ぶまでは請求条件の欄を出さない**（`updateDrBillingFields()` の `pick`）＝ 先に申請費用を書いてから「あり」に変えて消える、を防ぐ
  - ⚠️ **未選択なら `sendKmtDecisionAll()` の先頭で止める**（その欄まで動かして赤枠で知らせる）
  請求書の送付先の欄（メール／その他）は **`updateDrInvoiceMethod()` の1箇所**で、**`apply` のときだけ**出す
- **■請求条件の行を作るのは `_drBillingLines(d, withInvoice)` の1箇所だけ**＝
  文面（`buildKmtReportText`）も大房へ送るコメント（`getDecisionData` の `comment`）も同じものを通る。
  ⚠️ **同じ行を2か所で組み立てないこと**
- ⚠️ **出さないモードの値は `getDecisionData()` で空にして渡す**
  （大房のシートに前のモードの金額が残らないようにするため）
- 💰 **申請費用は大房行政書士法人に入るお金なので、KMTの売上として数えない。
  対象は `SALE_ITEMS_OFF_TOTAL` の1箇所だけ**（下の「売上管理 月別シートの合計行」も参照）＝
  ［全項目］（項目を何も選んでいないとき）にも薄い字で出すが、合計・件数・売上内訳・目標の人数には足さない（判定は `renderSaleMonthTable` の `_saleOffRow()` の1箇所）。［項目：申請費用］を選んだときはその合計が出る
  - ⚠️ 内・申請費用（`app_fee`＝5万円）は**初期費用のときだけ**。申請費用の行には付けない
  - 請求タイミングが **配属後請求（その他）／許可後請求**のときは請求月を空にして📦配属後請求ページへ

#### 👤 ③「外国人材に追加しますか？」＝ 新規登録か既存人材の更新か

- **決めるのは「氏名＋企業名がそろって一致する人材がいるか」だけ。⚠️ 申請種別では決めない**。
  探すのは **`_drFindExistingWorker(data)` の1箇所だけ**（`{worker, why}` を返す）
  - ⚠️ **【認定】でも、同じ企業に同じ氏名の人材がいればその人の更新**（同じ人を2件作らない）
  - ⚠️ **【変更・更新】でも、その企業に同じ氏名がいなければ新規登録**
    （他社から移ってきた人など、まだKMTに登録されていないことがある）
  - ⚠️ **氏名が同じでも企業が違えば別人**（＝新規登録）。同姓同名が実際にいるため
  - ⚠️ 企業名が `companies.name` に無いときは照合できないので新規登録。
    **`why` に理由を持たせて確認ダイアログに出す**（企業名の誤字がそのまま新しい人材になるため）
  - > ⚠️ **過去の事故**: 以前は申請種別だけで決めていた（`_drWorkerIsNew()`）。
    > **認定なら重複を見ずに必ず新規登録**していたので、候補者から人材登録ずみの人で
    > **同じ人が2件できる**状態だった。逆に変更・更新で未登録の人は、
    > 「既存人材の更新」と聞いておきながら見つからず、もう一度たずね直していた
- **確認ダイアログの文面は `_drWorkerConfirmText(data, hit)` の1箇所だけ**。
  ⚠️ **呼ぶ側（`submitDecisionReport`）が先に探して、その結果を文面にも
  `saveDecisionAsWorker(data, hit)` にもそのまま渡す**＝ 聞いた内容と実際の動きが必ず一致し、二重に引かない
  - ⚠️ **「追加しますか？」とだけ聞かないこと。** 既存人材のときに**新しく増える**と誤解される（実際に言われた）。
    見出しを【新規登録】／【既存人材の更新】で変え、**氏名・企業**と、
    既存のときは**該当した人の管理番号・氏名・在職ステータス**（本人か確かめられる）、
    新規のときは**なぜ新規になるのか**を出す
- ⚠️ **更新のときに送る項目を作るのは `_drWorkerPatch()` の1箇所だけ。**
  対象は `name` / `nationality` / `visa_status` / `visa_expiry` / `applicant_field` / `staff` / `company_id` /
  `return_home_date` / `desired_visa` / `apply_type` / `request_date` / `apply_memo` / `apply_status`
  - 🚫 **空の項目（`null` / 空文字 / `undefined`）は送らない**＝
    **決定報告に書かなかった欄で、人材に入っている値を消さないため**。
    入るのは**書いた項目だけ**で、書いた項目は上書きする
    - > ⚠️ **過去の事故**: 以前は空欄をそのまま `null` で送っていたので、
      > 決定報告に書かなかった**国籍・分野・一時帰国日などが黙って消えていた**
  - 🚫 **触らない列は `DR_WORKER_KEEP_COLS` の1箇所だけ**
    - `memo`（【5. メモ】の備考）… 決定報告に対応する欄が無く、**担当者の申し送りが消える**ため。
      以前は `memo: null` を送っていて実際に消えていた
    - `status`（在職ステータス）… `配属前` で上書きしないため
  - **1-6修正のときは `apply_type` をキーごと送らない**（書類の修正なので申請種別を書き換えない）
  - **`apply_status` は必ず `申請準備中` にする**（`_drWorkerPatch()` の最後の1行）

### 🤝 決定報告 →（紹）決定者リスト ＋ 売上（紹介案件）

- ⚠️ **KMT案件だけが売上に入り、紹介案件（他社支援・企業単独）は大房に送るだけだった**＝
  🤝（紹）決定者リストにも 💰 売上にも入っていなかった（実際に入っていなかった）。
  いまは紹介案件も自動で入る

  | 決定報告 | 送り先 | 決定者リスト | 売上 |
  |---|---|---|---|
  | 🏢 KMT案件 | 依頼スプレッドシート | （入れない） | `saveDecisionInitialFeeToSales()`＝初期費用 |
  | 🤝 他社支援（紹介） | 大房 `intake_requests` | ✅ | ✅ 人材紹介料 |
  | 🏛️ 企業単独（人材紹介） | 大房 `intake_requests` | ✅ | ✅ 初期費用（内・申請費用5万円） |

- **フォーム → 行を作るのは `_drIntroRowsOf(kind)` の1箇所だけ**（1名につき1件。
  他社支援は人材名が複数行なので人数ぶん作る）
- **書き込むのは `linkIntroDecisionFromReport(kind)` の1箇所だけ**。入口は2つ＝
  ① ［📥 大房の受信トレイへ送信］の成功後（自動・`quiet`）
  ② フォームの［🤝 決定者リスト＋売上に登録］（テキストだけコピーして使うとき）
- **項目名・単位・内申請費用は `DR_INTRO_SALE` の1箇所だけ**＝
  他社支援＝`人材紹介料`／紹介料の欄は**円**、企業単独＝`初期費用`／初期費用の欄は**万円**（×10000）
  - ⚠️ **`人材紹介料` は `soshiki`（登録支援機関）が必須**（`saveSale` が止める）ので、
    他社支援は `ot_support_org` を必ず入れる
  - 💰 **売上の【請求先】は決定報告の登録支援機関**（紹介料を払うのは登録支援機関のため）。
    **受け入れ企業と人材名は備考**（「受入企業: ◯◯ ／ 人材: ◯◯ / 紹介案件の決定報告から自動登録」）。
    **決めるのは `_drIntroBillTo(r)` / `_drIntroSaleNote(r)` の2つだけ**（確認の画面の④も同じものを見る）
    - 企業単独（登録支援機関＝`DR_INTRO_SOLO_ORG`）や登録支援機関が空のときは、受け入れ企業のまま
    - 請求先が所属機関に無ければ **`company_name_custom` に名前を入れる**（`company_id` は null）
    - ⚠️ 自動登録の印（`DR_INTRO_NOTE`）は備考の**うしろ**に置く＝ 一覧の備考（`saleNoteDisplay`）はこれを落として出す
- 🧾 **【請求書送付担当】は選択式＝ `DR_INVOICE_SENDERS` の1箇所だけ**（KMT（白井）／大房側。欄は `ot_invoice_staff` / `sl_invoice_staff`、
  作るのは `drInvoiceSenderHtml()`、読むのは `_drInvoiceSender(id)`、文面の1行は `_drInvoiceLine()`）
  - **大房側**＝ 大房が請求するので **KMTの請求金額には入れない**。売上は**人数だけ**（数量1・単価／金額は空）、
    備考の頭に **`DR_OFUSA_BILL_HEAD`（`大房側請求（人数のみ`）**＝ 売上の行がそれかの判定は **`_saleIsOfusaBill(s)` の1箇所だけ**
    （⚠️ 頭の印まで見る＝ 手で「大房側請求」と書いてあった今までの売上の行を巻き込まない）
    （一覧の金額の欄に「🏢 大房側請求」・未作成／未請求／未入金の絞り込みには出さない）。
    決定者リストは `bill_amount` を空・`bill_timing` に `DR_OFUSA_BILL_MARK`・`doc_staff`＝大房側（人数＝月報の紹介には今までどおり数える）
  - ⚠️ **案件の金額は捨てない**＝ 決定報告の控え（`decision_report_log.data`）に `{bill_by, ofusa_bill, contrib_amount, item}` を残す
    （KMT側のときも残す）。**個人がいくらの案件に貢献したかを出すときはここを見る**
  - ⚠️ **KMT（白井）のときは今までの流れを1文字も変えない**（2026/10/06 に旧版と送信内容をくらべて確かめた）＝
    文面「メール @KMT白井　お願いいたします。」／大房への備考「請求書送付担当: 白井」（`_drInvoiceSender().staff`）／
    決定者リスト（`doc_staff`＝白井・`bill_amount`＝金額）／売上 がすべて同じ。増えたのは控えの `data` だけ
  - ⚠️ 列は足していない（2026/10/06 は Supabase の接続が使えなかった）＝ 既存の列（`notes` / `bill_timing` / `doc_staff` / `data`）だけで持つ
- 💰 **売上は決定者リストとは別に「もう入っているか」を見る。判定は `_drIntroSaleHas()` の1箇所だけ**＝
  ①人材名の列が同じ（`_drIntroSaleKey()`＝空白・大文字小文字を無視＋項目）②同じ項目の行の備考に人材名が書いてある
  （手で何名かを1行にまとめた行）。どちらかに当たれば入れない＝ 手で入れた売上と二重にしない
  > ⚠️ **過去の事故**: 以前は決定者リストに入っていたら売上も飛ばしていたので、決定者リストに先に手で入れた人材は
  > **売上に入らなかった**（2026/10/16 東和インテックの3名。白井が NGUYEN THI HONG TRA の行を数量4にまとめて手で補っていたので、そのままにした）
- **すでに同じ人材・同じ企業が決定者リストに入っていれば作らない**（二重登録の防止）。
  くらべ方は `worker_name` ＋ `_drCoNorm(company_name)`（企業名の表記ゆれを吸収）。
  押すたびに `intro_decisions` を取り直してから見る（別の人が先に入れていることがある）
- 請求月度・年度（4月はじまり）・請求月・決定日付を作るのは **`_drIntroPeriod()` の1箇所**
  （もとは 📥 依頼受領日。空なら今日）。国内／国外は **`_drIntroDomestic()` の1箇所**
  ＝ 認定→国外／変更・更新→国内
- 同じ名前の候補者が**1人だけ**いれば `candidate_id` に結び付ける（`_drIntroCandId()`）

#### 🤝（紹）決定者リストの取り込み（`intro_decisions`）

- 埋め込みシード `INTRO_DECISION_SEED`（362件）を初回アクセス時にDBへ入れる
- ⚠️ **取り込みに失敗したことを黙って隠さない。** 以前は失敗すると埋め込みデータを
  そのまま画面に出すだけだったので、**DBは0件なのに画面には362名出ている**状態に
  気づけなかった（実際に気づけず、9月の決定が入らないという形で表に出た）。
  そのとき新しく決定者を足すと、次に開いたときに362名と入れ替わって**消えたように見える**
  - **保存されていない理由は `_idNotSaved` の1箇所**に持ち、`renderIntroDecisions()` が
    一覧の上に赤い帯と［🔄 取り込み直す］（`retryIntroDecisionSeed()`）を出す
- ⚠️ **PostgREST は1回のPOSTで全部の行が同じ列でないと落とす（All object keys must match）**。シードは行ごとに列がまちまちなので、
  `seedIntroDecisions()` が全部の列をそろえて（無い列は null）から送る（これが無くて 2026/10 まで取り込めていなかった）
- **取り込みは `seedIntroDecisions()` の1箇所**。**`ID_SEED_CHUNK`(20) 件ずつ**入れ、
  **1つのかたまりが失敗しても次へ進む**（何件入って何が失敗したかを出す）
  - すでに入っている `sort_order` は飛ばすので、**途中で止まっても続きから入れ直せる**
    ／何度押しても二重にならない
  - 全部入ったら **`app_settings.intro_decisions_seed = 'done'`** の印を付けて、
    次からは走らせない（**消した決定者が復活しないようにするため**）。
    判定は `_idSeedDone()`、印を付けるのは `_idSeedMark()`

### ⚖️ 求職管理簿（候補者一覧の中の表示切り替え）

- 候補者一覧の**件数チップの右側**にある「表示」で `📋 候補者一覧` ⇄ `⚖️ 労働局 求職管理簿`
  を切り替える（`setCandView`）。求人管理の管理簿と同じ置き方。上のタブには出さない
- **上の検索・ステータス・国籍の絞り込みにそのまま追従する**（`_candLedgerRows()` は
  `filteredCandidates` を見る）。管理簿だけの検索欄は持たない。
  印刷・Excel出力も**いま絞り込んでいるぶん**だけ出す
- 労働局に出す様式そのままの一覧。**中身は候補者一覧と同じ `candidates` の行**なので、
  どちらで直しても両方に出る（別テーブルを作らない）
- 列順は様式なので**勝手に変えない**（①②③氏名・住所・生年月日／④希望職種／⑤受付年月日／
  ⑥有効期間／⑦職業紹介の取扱状況／備考）
- **セルをクリックするとその項目の編集画面が開く。** 対応表は **`CAND_LEDGER_EDIT` の1箇所だけ**。
  入口は `candLedgerEdit(candId, col)` →`openCandidateModal(id, focusId)` →`_cndFocusField()`
  （`rf_` 始まりなら履歴書タブを開く）。文字を選んでいる間は開かない
- ⑦は `candidate_job_progress` から作る（`_candLedgerJobRows`）。紐付けが複数あれば行が分かれ、
  左側は rowspan でまとめる。**採否結果は候補者のステータスから決める**
  （内定＝採用／見送り・辞退＝不採用。`_candLedgerResult()` の1箇所）
- **求人管理の「⚖️ 労働局 求人管理簿」と行き来できる。**
  求職管理簿の求人受理番号・企業名 → その求人案件（`candLedgerOpenJob`）／
  求人管理簿の求職者氏名 → その候補者（`_ledgerCandLink`）
- **⑦の「雇用期間」も押すと編集できる**（`candLedgerOpenJob(j.src_row, 'jsf_employment_period_type')`）。
  実体は求人案件の `job_progress.employment_period_type`（候補者側の列ではない）なので、
  求人管理簿の⑨雇用期間と必ず同じ値になる。**新しく選ぶときの既定は【有期】**
  （`JOB_SHEET_GROUPS` の `opts` の1箇所＝先頭を `有期` にしてあるだけ。選び直せば変えられる）
- **見出しを押すと並べ替えができる（もう一度押すと逆順）。** 持つのは `_candLedgerSort.key`/`.dir` の1組だけで、
  値の取り方は **`CAND_LEDGER_SORT_VALUE` の1箇所**（候補者の列＝`name`/`address`/`birthdate`/
  `job_category`/`reception_date`/`valid_until`/`memo`、⑦の求人ぶん＝`j_date`/`j_code`/`j_company`/
  `j_result`/`j_hired`/`j_period`。⑦は**1件目の求人**で見る。日付は生の値（`date_raw`/`hired_raw`）で
  くらべる＝令和表記の文字列だと月の大小が逆転するため）
- 転職勧奨禁止期間・6か月以内の離職状況は**手書き用の空欄**（DBに列を持たせていない）
- 印刷（A4横）と Excel出力あり（`printCandLedger` / `exportCandLedgerExcel`）

### 💰 手数料管理簿（求人管理の「表示」の3つ目）

- 求人管理の右上「表示」で `KMT管理リスト` / `労働局 求人管理簿` / `手数料管理簿` を切り替える（`setJobView`）
- **元データは売上リスト（`sales_forecast`）**。1行＝1件の手数料で、行を押すと
  その売上の編集画面（`openSaleModal`）が開く＝売上リストとどちらで直しても同じ
- **② 徴収年月日は売上リストの「請求」チェックの日（`billed_date`）。**
  チェックが無い行は「まだ徴収していない」ので既定では出さない（チップで出せる）
- **既定は「請求チェックが入っている売上を全部」出す。** 実際の売上は
  支援委託費・初期費用などの名前で入っていて、紹介手数料の名前（`FEE_LEDGER_ITEMS`
  ＝人材紹介料・紹介手数料・求人受付手数料）だけに絞ると**1件も出なくなる**（実際に0件になった）。
  紹介手数料だけ見たいときは「手数料の項目だけに絞る」（`_feeLedgerFeeOnly`）
- 請求月の絞り込みは `_feeLedgerMonth`。選択肢は取得したデータから作る（`_feeLedgerMonths()`）
- ⑤ 算出根拠は上から **「賃金総額 × 料率 ＝ 金額」**（`sales_forecast.wage_total` / `fee_rate`）→
  「単価 × 数量」→ 対象者・登録支援機関。さらに同じ企業の求人案件の
  手数料管理（単価・見込人数・金額）を `_feeLedgerJobBasis()` が1行足す
- **賃金総額・料率を入れる欄は売上の編集画面**（`saf_wage_total` / `saf_fee_rate`）。
  賃金総額を入れると `calcSaleFeeRate()` が「金額（税抜）÷ 賃金総額」のめやすを下に出し、
  **料率が空のときだけ**自動で入れる（手で直した値は上書きしない）
- 「第二種特別加入保険料」と「備考」の空欄は**手書き用**（DBに列を持たせていない）
- 列順は様式なので**勝手に変えない**。印刷（A4横）と Excel出力あり

### 📅 タスクカード → Googleカレンダー

マイページ【✅ タスク・担当リスト】のカードを開いたモーダルの
［📅 Googleカレンダーに追加］。**Googleの「予定を作る画面」を、値を入れた状態で開くだけ**。

- **URLを作るのは `_gcalTaskUrl()` の1箇所**（`GCAL_RENDER_URL` ＋ `action=TEMPLATE`）。
  **認証もAPIも使わない**（外に出るのはこのURLだけ。トークンを持たなくて済む）
- 期限の日の**終日予定**にする。Googleは終了日を「翌日」で渡す決まりなので `_gcalYmd(ymd, 1)`
  （月またぎ・うるう年も `Date` に任せる）
- **期限が空のときは開かない**（終日予定の日付が決められないため。トーストで知らせる）
- 値は**開いているフォーム（`mtf_*`）を優先**する＝保存前に押してもそのまま出る
- **1件ずつ入れる方式なので、あとから期限を直してもカレンダー側は変わらない**。
  自動で追従させるなら別途 ICS の購読リンク（GAS で配信）が要る

### ✉️ メール送信（テンプレート・印刷）

- **テンプレートの並び順は `MAIL_TPL_SORTS` の1箇所だけ**（🕘 新しい順／古い順／🔤 名前 あ→ん／ん→あ）。
  既定は「新しい順」＝いちばん最近つくったものが一番上。選んだ並びは `localStorage`
  （`kmt_mail_tpl_sort`）に覚える。**並べ替えも検索も `renderMailTemplateOptions()` の1箇所**
  （検索は名前・件名・本文から。本文はタグを落としてから見る）
- ☑ **選んでいる企業は `_mailSel` の1箇所だけ**（読むのは `_mailSelIds()`＝ 送信・プレビュー・印刷・件数が通る）＝ 検索・絞り込みで一覧を描き直してもチェックが残る。［全選択］［解除］（`mailCheckAll`）は いま一覧に出ている企業だけ。⚠️ `.mail-co-cb:checked` を読んで選択を決めない（一覧に出ていない企業が落ちる）
- ✉️ **本文の先頭に入る宛名の敬称は送信画面で選ぶ（御中／様／入れない・1回の送信は全社同じ）＝ 選択肢は `MAIL_HONORIFICS`、読むのは `_mailHonorific()` / `_mailToLine()` の1箇所だけ**（送信・プレビュー・印刷が同じものを見る）。テンプレートには入れない
- 📝 **本文は見た目のまま（innerHTML＝ `getMailBody()`）で保存する**＝ 新規保存（`saveMailTemplate`）も上書き保存（`overwriteMailTemplate`）も同じ。⚠️ innerText で保存すると1行ごとに改行が2つ・空行が4つになり、呼び出すと無駄な改行が入っていた（2026/12/21。年末年始休業のテンプレは DB で直した＝ 控え `mail_templates_backup_20261221`）
- 📎 **添付はテンプレートにも保存する**（`mail_templates.attachments` ＝ `[{name,url}]`）。
  入れ物は2つ＝ `_mailAttachSaved`（すでに Drive にあるぶん。**上げ直さない**）と
  `<input type="file">`（これから選んだぶん）。
  `uploadMailAttachments()` が両方を返し、保存は `_mailTplAttachments()` の1箇所を通る
- 🖨️ **印刷は `_mailPrintDocHtml()` の1箇所だけ**が組み立てる（プレビューと実際の印刷が
  必ず同じになる）。**1社＝1ページ**で、送信時と同じ「〇〇 御中」を差し込む。
  用紙の余白は `@page{margin:0}` ＋ `.mp-page` の padding
  （こうしないとブラウザが上下にURL・日付・ページ番号を刷り込む）

### ✅ 権限のお知らせ（その人だけに1回出る）

- **中身は `ROLE_GRANT_NOTICES` の1箇所だけ**（`key` / `users` / `title` / `lead` / `items` / `note`）。
  ログインの少しあとに `showRoleGrantNotice()` がモーダルで出す
- **全員が見るアップデート履歴（`WHATS_NEW`）には、だれに何を許可したかを書かない。**
  「⚙️ 承認まわりの権限を更新しました」程度にとどめ、中身は本人だけに出す
- **できないことは書かない**（できるようになったことだけを並べる）
- あて先は `_renNameIn()` で判定するので、名字だけ／フルネームのどちらでも合う
- 「見た」は `localStorage`（`kmt_role_notice_seen_<user_id>`）に `key` ごとに覚える。
  **新しいお知らせを出したいときは `key` を変えて足すだけ**

### 📂 マイページ【📝 自分のノート】＝ 📒 社内ノートの「👤 個人ノート」

- ⚠️ **ノートの実体は社内ノート（`group_note_folders` / `group_notes`）だけ。マイページは入口と一覧だけ**
  （自分がメンバーで、メンバーが自分1人＝`_gnIsMember(f) && _gnIsSolo(f)` の入れ物）。
  読み込みは社内ノートと同じ `loadGroupNoteFolders()` を通す＝ 見てよいか・個人かの判定を2つ持たない
- 🔐 **万が一のときは管理者も確認できる**＝ 社内ノートの管理者の仕組みそのまま（`_gnCanSee()` / `gnOpenFolder()`）。
  ⚠️ **マイページには「管理者が開いた」記録も案内も出さない**（いらないと言われた）
- 📂 **マイページの見た目は別の社員の見本（`notes_folder_view.js`）どおり**＝ カテゴリーごとのフォルダ（件数つき）→ 押すとそのフォルダのメモ一覧
  （パンくずで戻る・検索はフォルダの中／すべてのフォルダから）。メモを押すと社内ノートでそのノートが開く
  - **フォルダ＝ `NOTICE_CATEGORIES` の名前の個人ノート**（無くても0件で出し、［＋ 新規メモ］のときに `_myGnEnsureFolder()` が作る）＋
    それ以外の名前の個人ノート（社内ノートで自分で作ったもの）。**一覧を作るのは `_myNoteFolders()` の1箇所だけ**、色・アイコンは `MY_NOTE_FOLDERS`
  - 開いているフォルダは `_myNoteOpen`（`c:<カテゴリー>` ／ `f:<入れ物のid>`）。［＋ 新規メモ］は `myNoteNew()`＝ フォルダの中ならそこ、一覧ならフォルダを選ぶ（`openMyNoteCatPick()`）
  - `renderMyNotes()` は入れ物だけ、中身は `_renderMyNoteBody()`（⚠️ **検索は中身だけ描き直す**＝ 日本語入力が切れないように）
- **社内ノートへ移る入口は `myGnGo(fid, nid, isNew, addNote)` の1箇所だけ**＝ `_gnPendingFolderId` / `_gnPendingNoteId` / `_gnPendingNew` / `_gnPendingAddNote` に入れて
  `showScreen(GN_SCREEN_KEY)`。`loadGroupNotes()` がその入れ物・ノートを開く／`addNote` ならノートを1件足す／`isNew` なら作成のモーダル（既定は 👤 個人）
- 🚚 **以前の `my_notes`（マイページの自分メモ）は 2026/10/06 に社内ノートへ写した**（3人・8件 → カテゴリーごとの個人ノート5つ。
  入れ物の説明に「マイページの自分メモから移しました（2026/10/06）」）。`my_notes` の行は消していないが、**もう読み書きしない**
  （別の社員の見本 `notes_folder_view.js`＝自分メモのフォルダ表示は、この形に置き換えた）

### 🗒️ MTG議事録（社内共有事項の【🗒️ MTG議事録】タブ）

- 画面は **📋 共有事項 → 🗒️ MTG議事録 → 📢 アナウンス** の3タブ（`switchNoticeTab`）。
  実体は **`meeting_minutes`** テーブル（1件＝1回のMTG）
- **選択肢は2つの1箇所だけ**
  - `MTG_KINDS` … 週次MTG／随時MTG／緊急MTG／全体MTG／チームMTG／その他（アイコンと色もここ）
  - `MTG_TARGETS` … KMT全体／GLT／総務／各チーム／グループ全体。
    **`team:true` を付けたものを選んだときだけ**下に `MTG_TEAMS`（国名）の欄が出る
    （出し入れは `_mtgNeedsTeam()` の1箇所。共有事項の「グループ → カテゴリー」と同じ考え方）
- **メモと添付は共有事項と同じ**（textarea ＋ ドラッグ＆ドロップ／貼り付け／クリックの入れ物）。
  実ファイルはチャット・ノートと同じ Drive フォルダーへ GAS 経由で入れる
- **ToDo は `todos`（jsonb）**＝ `[{text, who, due, done}]`。
  残っている件数を数えるのは **`_mtgTodoLeft()` の1箇所**で、一覧のバッジと
  「☑️ ToDoが残っているものだけ」の絞り込みが同じ数を見る
- 絞り込みは5つ＝ 検索／MTG種類／対象（＋チーム）／開催日の期間／ToDoが残っているものだけ。
  **ふるいは `renderMinutes()` の1箇所**
- 🔗 **共有リンク＝ `#minute=<id>`**（`#notice=` と同じ仕組み・ログインしている人だけが開ける）。議事録の見出しの右の［🔗 共有リンク］（`_mtgHeadLinkRender()` の1箇所。開いたときと新規を保存したときに描く）＝ `copyMinuteLink(id)`／作るのは `minuteShareUrl()`／開くのは起動時の `openMinuteFromShareLink()`（社内共有事項の【MTG議事録】タブへ移って `openMinuteModal(id)`）。⚠️ 新規は保存して id ができるまでリンクを作れない
- 「各チーム」以外を選んだときは **保存で `target_team` を null にする**（前の値が残らないように）
- 削除は**論理削除**（`is_deleted`）で、消す前に `_confirmDeleteTwice()` で2回たずねる

### 📋 社内共有事項のカテゴリー（分野ごと・国籍ごと）とたたみ

- **2段目を選ぶカテゴリーは `NOTICE_SUB_CATS` の1箇所だけ**（`分野ごと`＝`SSW_FIELD_LIST`／`国籍ごと`＝`CAND_NATIONALITIES`＋その他）。
  絞り込み・登録画面（`nm_`）・自分のメモ（`mn_`）が同時に追従する。欄を作り直すのは `_noticeSubcatSync(prefix)`、
  選択肢は `_noticeSubOptionsHtml()`（一覧に無い古い値は「（旧）」を付けて先頭に残す）
  - ⚠️ **分野の一覧を別に持たない**＝ 人材情報の【分野】と同じ `SSW_FIELDS` を見る（特定技能の分野が増えたらそこだけ直す）
  - 旧 `NOTICE_FIELDS_19`（古い名前・重複あり）はやめた。提携先の「主な職種」だけは前の一覧のまま（`IRO_MAIN_INDUSTRY_OPTS`）
- 🔽 **1件ずつたためる。既定は開いたまま**。たたんだものは `localStorage`（`kmt_notice_min_<user_id>`）に覚える
  （**判定は `_noticeMinSet()` の1箇所**、たたんだ1行＝タイトル・投稿者・日付は `_noticeMinCardHtml()`）。
  ［▾ すべて開く］／［▸ すべてたたむ］（`setAllNoticeMin`）は**いま一覧に出ているぶんだけ**（`_noticeVisibleIds`）

- ✏️ **共有事項の【内容】はアナウンスと同じリッチエディタ**（`#nmEditorBody`＝`.jn-body`。大きさ・太字・色・背景・表・箇条書き）。
  保存は **`company_notices.content_html`（書式つき）＋ `content`（文字だけの写し）の2列**＝ 検索は `content` を見る。
  **本文を出すのは `_noticeBodyHtml(n)` の1箇所**（`content_html` が無い古いものは `content` を改行・リンクつきでHTMLに直す＝移行不要。編集して保存すると書式つきになる）。
  アナウンスにするときも同じ関数を通す。画面の表は `.jn-table` の見た目だけ使い、**表示側は `.jn-body` にしない**（行・列の＋／−の道具が出てしまう）。ツールは `nmExec()` / `nmInsertTable()`、保存画面を開くとき `_jnInitResize()` を呼ぶ

### 📝 システムに依頼・要望等の記入シート

- サイドバーの**全体アラート（`sidebarAlerts`）とアナウンス確認（`announcementAlerts`）の間**のボタン。
  押すと **📝 システム要望リストがそのまま開く**（`openRequestSheetChoice()`）。
  ⚠️ スプレッドシートからの移行は済んだので、**もうシートには飛ばさない**（2択もやめた）。`openRequestSheet()` は残してあるだけ
- **リンクは `REQUEST_SHEET_URL` の1箇所だけ。** シートを差し替えるときはここを直す
  （現金小口の `PETTY_CASH_SHEET_URL` と同じ考え方）
- だれでも押せる（権限のチェックはしない）。シート自体の閲覧・編集権限は Google 側で決まる

#### 📋 システム要望リスト（画面キー `SR_SCREEN_KEY`＝`sys_requests` ／ 実体 `system_requests`）

- スプレッドシートの【要望等】【実装完了】と同じ列（番号／優先度／日付／依頼者／具体的にどんな機能か／
  なにが解決されるか？／改善状況／着手日／コメント／いつまでに）＋ 📎 添付（`attachments`）・担当（`assignee`）・✅ 実装完了
- **書くのは「どんな機能か」「なにが解決されるか」の2つだけ**＝ 番号は DB が採番（KMTシステム＝`system_requests_no_seq`／求人サイト＝`system_requests_site_no_seq`＝ 1から別の番号。振り分けるのはトリガー `trg_sr_assign_no`（`_sr_assign_no()`）の1箇所＝ 区分を変えるとその区分の次の番号になる。
  ⚠️ クライアントから `no` を送らない）、日付・依頼者は自動。新規で作った id は `_srEditId` に覚える（二重に登録しない）
- 📎 写真は **Ctrl+V の貼り付け（入力欄に書いている途中でも）／ドラッグ／ファイル選択**＝ 入れるのは `srAddFiles()` の1箇所。
  上げるのは保存のとき（`_srUploadFiles()`＝チャットの添付と同じ GAS → チャット用フォルダー）。
  ⚠️ **1件も入らなかったときだけ「文章だけ保存しますか？」とたずねる**（書いた文を捨てない）
- 🗂 **区分（KMTシステム／求人サイト）＝ `system_requests.category`（既定 system）。選択肢は `SR_CATS` / `SR_SITE_SCREENS` / `SR_KMT_FIELDS` の一かたまりだけ**＝ 一覧のいちばん上のタブ（`#srCats`・数字はその区分の未完了）、選んでいる区分は `_srUI.cat`（`_srInTab()` の先頭で見る）。
  求人サイトのときだけ【画面】（`site_screen`）【KMTシステム項目】（`kmt_field`・有／無／未確認）の列と画面の絞り込み（`_srUI.screen`・`#srScreenChips`）。要望を書く画面の区分は `srf_category`（`srCatChange()` が欄を出し入れ）。
  求人サイトの必須＝ 画面・具体的にどんな機能か・なにが解決されるか（`saveSysReq` の先頭）。番号・通知・アラート・マイページの数え方は区分を問わず今までどおり。管理者用のタブは KMTシステムだけ
  - 🖊 **【画面】の選択肢は社内のユーザーならだれでも直せる＝ `app_settings.sr_site_screens`（文字の配列）。読むのは `srSiteScreens()` の1箇所だけ**（既定は `SR_SITE_SCREENS`。外部ページは `sr_ext_list` の `screens` で受け取る）。
    編集は `openSrScreenEdit()` → `srSaveScreens()`（名前を直すと、その名前の要望の `site_screen` も一緒に書き替える。外した名前の要望はそのまま残る）。外部の方は直せない
  - 📥 2026/12/22 に求人サイトの要望9件を入れた（`source`＝`job_site_init`・No.1〜9。依頼者はあとで全部ナディにした。戻すときは source で消す）
- 🌐 **求人サイトの要望リストの外部用リンク（`#srext=<token>`・ログインなし・パスワードあり）**＝ リンクは `sr_ext_links`（RLS 有効・ポリシーなし）、発行・停止・パスワードは管理者だけ＝ `sr_ext_admin_create` / `_list` / `_close` / `_set_pass`（画面は求人サイトのタブの［外部用リンク］＝ `openSrExtLinks()`・案内文は `SR_EXT_MSG`）。
  🔑 **1本のリンク＝1人のユーザー**＝ 発行するとき名前（`label`）が必須で、それがユーザー名（`_srExt.name`）。DB の `sr_ext_save` も記録する名前を label から取る（「（外部）」は付けない＝ 社内のユーザーと同じ形で残る）。
  外部ページは `openSrExtByToken()`＝ パスワードだけ（この端末に覚える）→ 社内と同じ `buildSysReqScreen()` / `renderSysReqList()` / `openSysReqModal()` を **`_srExt`** を立てて使う（区分は求人サイトに固定・削除なし・お願い先なし）。
  読み書きは DB の `sr_ext_list` / `sr_ext_save`（`_srExtSave()` の1箇所。`_srPatch` と新規の保存が通る）＝ 区分が求人サイトで管理者リストでない要望だけ・書ける列は関数が決める（区分は変えられない）。外部から直した印は `updated_ext`=true だけ
- 🔐 **タブ【管理者用】は別のリスト＝ `system_requests.admin_list`（`admin_list_at` / `admin_list_by`）が true の未完了だけ**（依頼者・なにが解決されるか・コメントの列なし。列の出し入れは `adm` の1つ）。
  **見えるのも・移すのも・戻すのも管理者だけ＝ `_srIsAdmin()` の1箇所**（⚠️ 管理者でない人には、`admin_list` の要望は【すべて】や検索にも出さない＝ `_srInTab` の先頭）。
  移す・戻すのは **`srBulkMove(toAdmin)` の1箇所**（未完了／管理者用のタブで行を選ぶ → ［🔐 管理者リストへ移動］／［↩ 未完了リストへ戻す］）。移した要望は【📋 未完了】から消える
- 🔐 **詳細の下の［管理者リストに移動］／［未完了リストへ戻す］と［すぐやる］（管理者だけ＝`_srAdminBoxHtml()`）**＝ 押したその場で保存（書くのは **`_srAdminPatch()` の1箇所**。移す／戻すは `srToggleAdminList()`）。
  **［すぐやる］は `system_requests.urgent_at` / `urgent_by`**（空＝通常）＝ 管理者の一覧では**先頭に上がり、その中は番号の古い順**（`renderSysReqList` の並べ替えの先頭）。管理者以外の並びは変えない。一覧の番号の下に赤字で「すぐやる」。一覧にも［すぐやる］の列（管理者だけ＝`_srUrgentBtnHtml()`。押すと詳細と同じ `srToggleUrgent()`）
- ☑ **まとめて実装完了／不要**＝ 未完了・管理者用のタブで、行の左のチェック（`_srSel`）＋［すべて選択］→［✅ 実装完了にする］［🚫 不要にする］。**書くのは `srBulkDone(kind)` の1箇所**（1回のPATCH・確認1回・`_srCanDone()` の人だけ）
- 🖱️ **一覧の項目を押すと、その項目の編集欄が開く**（他の一覧と同じ `_feAttr()`／`_feOf()`。開いたあと欄まで動かして光らせるのは `_srFocusField()` の1箇所）
- 🎨 **優先度の色は【優先度】の欄（バッジ）だけ**（`SR_PRIORITIES` の `bg` / `fg`）。行全体の色は変えない（そう頼まれた）
- 📝 **一覧の【依頼】は 記入日＋依頼者 を1つの欄にまとめたもの**（日付の下に名前。管理者用タブは日付だけ）。ボタン［📝 依頼］は日付・依頼者のどちらかが空のときだけ出る
- 📊 **【統計】（区分のタブの右・`openSrStats()`）＝ ユーザーごとの記入件数ランキング／実装完了の件数・割合ランキング。数えるのは `_srStatRows()` の1箇所だけ**（元は `_srRows`・名前は `staffFullName()`・実装完了＝ `_srDoneKind()` が done）。外す人は `SR_STAT_EXCLUDE`（ニサ・白井＝そう頼まれた）、割合のランキングは 記入件数の多い順 → 同じ件数なら割合の高い順（割合だけだと1件で100%の人が上に来るため）。③ 記入件数と文字数＝ 文字数は `_srStatChars()` の1箇所（content＋solves・空白は数えない）。名前のゆれは `SR_STAT_ALIAS`（ナデイ → ナディ。2026/12/25 に DB の10件も直した）。全体／区分で切り替え（`_srStatCat`）
- 📝 **記入日・依頼者・着手日はワンクリックで「今日＋自分の名前」を記録**＝ `srStamp(id, 'req'|'start')` の1箇所（記入日＝`req_date`＋`requester`／着手日＝`started_at`＋`started_by`）。
  空のときだけ一覧にボタンが出る。着手日に名前が入るので一覧の【担当】の列は無い（🙋 お願い＝`assignee` は詳細の中だけ。通知の行き先に使う）
- 改善状況は `SR_STATUSES` の1箇所（**「完了」は無い**＝ ✅ 実装完了のチェックに置き換えた）。優先度は `SR_PRIORITIES`
  - 📈 **一覧は【改善状況】と【着手日】を1つの欄【進み具合】にまとめた＝ `_srProgressCellHtml()` の1箇所**（状況のバッジ＋その下に「日付 担当」）。
    まだ何も無い行は［未着手］のボタン（押すと「着手中」。⚠️ 表示は「着手」にしない＝ 着手中と見分けにくい）。バッジを押すと `srStatusPick()` が選択肢を開き、選ぶと **`srSetStatus()` → `_srStatusPatch()` の1組だけ**が
    `status` ＋ `status_at`（今日）＋ `status_by`（自分）を書き、`status_log`（jsonb `[{from,to,at,by}]`）に1行足す。着手中にしたとき `started_at` / `started_by` が空なら一緒に入れる。
    モーダルで状況を変えて保存したときも `_srStatusPatch()` を通る（履歴は詳細の「進み具合の履歴」＝ `_srStatusLogHtml()`）。変えられるのは `_srCanManage()` の人だけ。
    取り込んだ古い行は `status_at` が空なので `started_at` / `started_by` を代わりに出す
    - ✅ **依頼者確認で依頼者が［✅ 確認しました］を押したら（返信が無くても）、同じ欄に「✅ ◯◯ 確認済み 10/30」**（`confirmed_by` / `confirmed_at`。`_srProgressCellHtml()` の中）
- ✅ **完了／不要は改善状況とは別の2択のチェック**（`SR_DONE_KINDS`＝実装完了／不要。`done` ＋ `done_kind`（`done`／`unneeded`。空の古い行は `done` あつかい＝`_srDoneKind()`）／`done_at` / `done_by`）。
  **チェックできるのは `SR_DONE_USERS`（ニサ・白井・大房・多尾）だけ＝ `_srCanDone()` の1箇所**。書き込むのは `srSetDone()` の1箇所。チェックすると今日の日付が入り、その場で直せる。
  チェックしたものは【✅ 完了・不要】タブへ移る。改善状況・着手日・コメントを直せるのも同じ人＋管理者（`_srCanManage()`）
- 🔽 **画面はふだんたたんである**＝ 出ているのは［▾ 絞り込み・まとめて操作］・いま見ているタブと件数の1行（`#srSummary`）・［＋ 要望を書く］・一覧だけ。
  タブ・検索・改善状況のチップ・依頼者／優先度・自分あて・まとめて操作（チェックの列も）は `#srMenu` の中＝ **開閉は `_srUI.menu` ＋ `toggleSrMenu()` の1箇所**（既定はたたむ・覚えない）。
  効いている絞り込みはたたんでいてもボタンの数字と1行に出す（見えない絞り込みで件数が減って見えないように）。画面右上の［📊 スプレッドシートを開く］は外した
- 🧾 **［📮 送信］も［💾 保存］も、うまくいったら閉じる（失敗したときだけ残す）**＝ ほかのモーダルと同じ（`closeModalAfterSave`）。🛠 対応欄（`manageBox`）は一覧から開いたとき、`_srCanManage()` の人だけに出す
- 🙋 ［白井にお願いする］＝ `srAssign()`（`assignee`＝`SR_SUB`）。お願いした要望の通知は白井だけに届く
  - 🙋 **お願いしたら【進み具合】の下に「◯◯ に依頼 12/15（依頼した人）」＝ `_srAssignLineHtml()` の1箇所**（`assignee` / `assigned_at` / `assigned_by`。`_srProgressCellHtml()` から呼ぶ＝ 未着手の行にも出る）
- 🔔 **だれに知らせるかは `_srAlertKinds(r)` の1箇所だけ**（サイドバー `sysReqAlerts`・ブラウザ通知・一覧の🔔・「自分あてだけ」が同じものを見る）
  - `pri` … 優先度が付いた要望 → `SR_OWNER`（ニサ）。白井にお願い済みなら白井
  - `ask` … 白井にお願いした要望（優先度なし）→ 白井
  - `confirm` … 改善状況が「依頼者確認」→ 依頼者。［✅ 確認しました］（`confirmed_at`）で消える。
    ⚠️ 状況を「依頼者確認」に変えて保存するたびに `confirmed_at` を空に戻す（もう一度知らせる）
  - 担当への通知は 実装完了／`SR_QUIET_STATUSES`（依頼者確認・保留・システム内対応済み）で消える
  - 🔕 **優先度つきの依頼（`pri`）だけは `SR_PRI_QUIET_STATUSES`（検討中）でも消える**（お願いだけ＝`ask` はそのまま）
  - `reply` … 依頼者からの返信（`requester_reply` / `reply_at` / `reply_by`）が届いた → **`_srReplyTo(r)` の1箇所**（依頼者確認にした人＝`status_by` → お願い先 → `SR_OWNER`）。
    相手が詳細を開くと `reply_seen_at` / `reply_seen_by` が入って消える（`_srMarkReplySeen()`。未読かは `_srReplyUnseen()`）。一覧の進み具合の下に「💬 返信あり」
  - ⚠️ 実装完了・不要（`r.done`）にしたものはどの通知も出さない（`_srAlertKinds` の先頭）＝【完了・不要】タブへ移る
- 👀 **管理者以外の依頼者には【依頼者確認】のときだけ「対応者記入欄」を見せる（見るだけ）＝ `_srManageViewHtml()` の1箇所**（コメントは全文・［✅ 確認しました］もここ）。
  管理者側の見出しも「対応者記入欄」（「🛠 対応（◯◯が記入）」はやめた）
- 💬 **依頼者からの返信の欄は `_srReplyBoxHtml()` の1箇所**（依頼者確認のとき・返信があるとき）。書けるのは依頼者だけ（完了・不要は不可）、
  保存は［💬 返信を保存］＝ `srSaveReply()`／［💾 保存］でも一緒に入る（どちらも `_srReplyPatch()` を通る）
  - 読み直しは起動時と `SR_POLL_MS`(2分) ごと（`startSysReqAlerts()`）。ブラウザ通知は同じ要望・同じ種類・同じ更新で1回だけ
- 名前くらべは `_renSameName()`（「白井」と「白井　美紗」を同じ人とみなす）
- 🗑 削除は論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある）
- 📥 **2026/10/26 にスプレッドシートから取り込み済み**（`source`＝`sheet_import:要望等` 38件 / `sheet_import:実装完了` 312件。
  DBが gviz の JSON を直接読んで入れた＝ `source_row` は空行を詰めた番号なので、シートの行番号とはずれる）。シートの「実装完了」タブは同じ行のコピーが何百行もあったので、内容が同じものは1件にした。
  シートの「優先順位」欄は `rank_text` に残してある（画面ではコメントの下に小さく出す）。シートの中の画像は移していない

### 📢 アナウンスの出る場所

- **ログイン時のお知らせ**（`showAnnouncementLoginNotice`）は、［✅ 確認しました］を押した
  アナウンスを `localStorage`（`kmt_ann_notice_seen_<user_id>`）に覚えて、**次からは出さない**。
  新しいアナウンスが来たときだけまた出る（覚えるのは `_annNoticeMarkSeen()` の1箇所）
- **バッジは完了にするまで出続ける**（`renderAnnouncementAlerts` の4か所）＝
  サイドバー `announcementAlerts` ／ 💬 チャットの上 `announcementBanner` ／
  💬 求人チャットの上 `announcementBannerJob` ／ マイページ `myAnnouncementAlerts`

### 📢 アナウンスの「自分の確認状況」

- **どこまでやってもらうかは `ANN_STEP_PRESETS` ＋ `announcements.required_steps` の1箇所**
  （☑️ 確認だけ ／ ☑️ 確認 → 🏁 完了 ／ ☑️ 確認 → 🔧 対応中 → 🏁 完了）。
  段階を読むのは `_annSteps(a)`、いまの状態を決めるのは **`_annStateOf(c, a)` の1箇所だけ**で、
  **書いた段階を全部終えたときだけ `done`＝お知らせから消える**（社内共有事項の一覧には残る）。
  ⚠️ 「開いてすぐ確認だけ押される」のを防ぎたいアナウンスは `['confirmed','done']` にする
  （確認を押しただけではお知らせが消えない）
- 確認 → 対応中 → 完了 は **押した時点では画面だけ**変わり、［💾 保存］で書き込む
  （未保存ぶんは `_annPending`。表示は保存済みと重ねた `_annMyConfirm()` を見る）
- 保存先は `announcement_confirmations`（`announcement_id` ＋ `user_id` で1行）。
  **必ず upsert（`resolution=merge-duplicates`）で書く。**
  以前は PATCH だけだったので、行が無い人（あとから対象に足した人・
  SQLで作ったアナウンス）は押しても保存されず、開き直すと未確認に戻っていた
- 未保存のまま**画面を移る／詳細を閉じる／リロードする**とリマインドが出る
  （`annUnsavedPrompt()` ／ `showScreen` の中の `annHasUnsaved()` ／ `beforeunload`）
- 詳細を開き直す `_annRefresh()` は **await して返す**（閉じる処理と重なると、
  閉じたあとに開き直しが走ってモーダルが残るため）

### 📢 アナウンスから自分のテスト候補者へ飛ぶ

- アナウンス本文（`announcements.content_html`）は `innerHTML` で挿し込むので、**中に `onclick` を書ける**
- テスト用のページは2つ。**探し方は同じ**（`【テスト】<ログイン中の名前>用`）
  | ボタン | 関数 | 実体 | 担当の列 |
  |---|---|---|---|
  | 👉 自分のテスト候補者を開く | `openMyTestCandidate()` | `candidates.name` | `staff`（人材担当） |
  | 👉 自分のテスト求人案件を開く | `openMyTestJob()` | `job_progress.company_name` | `sales_staff` / `glt_staff` |
  見つからないときは、その一覧を開いて「【テスト】」で検索した状態にする
- 「👉 自分のテスト候補者を開く」は `openMyTestCandidate()` の1箇所。
  ログイン中のユーザー名から「`【テスト】<名前>用`」（接頭辞は `TEST_CAND_PREFIX`）を探して
  `openCandidateModal()` を開く。見つからなければ候補者一覧を開いて「【テスト】」で検索した状態にする
- アナウンス詳細（`#annDetailModal`）は生DOMなので、閉じるのは `remove()`（`closeGenModal` ではない）

### 📛 ユーザー名とフルネーム

- `users.name` ＝ **ユーザー名**（チャット・各一覧・入力欄はすべてこれ。今までどおり）
- `users.full_name` ＝ **フルネーム**（**書類を作るときだけ**使う。空ならユーザー名のまま出る）
- **引くのは `fullNameOf(name)` の1箇所だけ**。`allUsers` に `full_name` が無い画面でも引けるよう、
  `loadFullNames()` が `name → full_name` の対応表を別に持つ（1回だけ読む）
- ⚠️ **所属機関の担当欄には「蛭田」「白井」のように名字だけが入っている**。
  名前からユーザーを引くのは **`_userByName()` の1箇所だけ**で、ぴったり合わなければ
  **1人だけに絞れるときに限って**前方一致・部分一致でも拾う（2人以上に当たるときは拾わない）。
  `fullNameOf()` / `_meetTeamOf()`（GLT・営業の判定）/ `_meetStaffRole()` は全部これを通す
- 書類でフルネームにする欄は **`REG_DOC_FULLNAME_KEYS` の1箇所**（担当者名・説明者名が入る欄）。
  `staff` は 6・8・9・12・14・15 が共通で使うキーなので、**1つ書けば全部の様式に効く**
  - 🧾 **行（`type:'rows'`）の中の担当者は `REG_DOC_FULLNAME_ROW_KEYS` の1箇所**
    （フィールドのキー → 列のキー。相談記録書 5-4号の「対応者の氏名」など）
  - ⚠️ **人材・企業の名前が入る欄は入れない**（`org_name`＝機関名／`members[].name`＝外国人材／
    `sv_name`＝企業側の監督者／`co_rep`・`org_rep`・`agent_name`＝代表者／
    no.1 の `staff[].name`＝概要書の支援担当者〈ローマ字の列を別に持っている〉）。
    `fullNameOf()` は名字だけでも1人に絞れれば拾うので、社名や外国人材名を通すと取り違える
  - ⚠️ **`REG_DOC_FULLNAME_KEYS` は文字の欄だけ変える**（1. 支援実施体制管理簿の `staff` は行＝配列。通すと文字に化けて書類が作れなくなった）
  差し替えるのは **`_regDocData()` の中の `_regApplyFullNames()` の1回だけ**
  ＝ 👁 プレビューも 🖨️ 出力も同じ `_regDocData()` を通るので**必ず同じ名前が出る**
  - ⚠️ 以前は出力（`regRunDocExport`）の中だけで差し替えていたので、
    **プレビューにはユーザー名のまま出ていた**（5-8号の説明者が「アヒュ」のまま。実際に指摘された）。
    差し替えを出力側に戻さないこと
  - 名簿（`name → full_name`）は `loadFullNames()` が持つ。`_regDocData()` は同期なので、
    呼ぶ側（`regDocPreview` / `openRegDocExport`）が**先に `await loadFullNames()` する**
    （読めていなくてもユーザー名のまま出るだけで、書類は作れる）
- ⚠️ **`openRegDocExport` は記録の `data` をコピーしてから使う**（そのまま使うと、
  書類用の書き替え（フルネーム・署名画像）が記録に残ってしまう）
- ⚠️ **フルネームはリポジトリに書かない**（個人情報）。DBの `users.full_name` にだけ持つ

#### 🟨 書類の未記入は黄色で出す

- **どの様式でも同じ**（`buildRegTaskDocHtml` の中の `blank()` / `val()` の1箇所で塗る）。
  色は **`REG_DOC_BLANK_BG` の1箇所**
- **class ではなく style を直に書く**。Word は外部CSSを落とすことがあるので、
  こうしないと Word だけ色が出ない（Word・Excel・PDF・印刷で同じ見た目にするため）
- 値のある欄はそのまま。**「あれば書く」欄は黄色くしない**
  （5-9号の実施日時は1行目だけ／別紙や記録簿の空行はそのまま）

### 📮 随時届出（登録支援機関業務のいちばん上・番号なし）

- サイドバーは「📮 随時届出」の見出しの下に **随時届出の書類生成**（`ZUIJI_DOC_KEY`＝`reg_zuiji_doc`）の**1つだけ**。
  並べるのは `renderRegSupportNav()` の先頭（00 監査関連・記録簿の番号には数えない）
- 💬 **登録支援機関業務・届出Q&A（旧・随時届出のQ&A／名前は `ZUIJI_QA_NAME` の1箇所／`ZUIJI_QA_KEY`＝`reg_zuiji_qa`）は左メニューに出さない**＝
  書類生成の最初の画面の**「何がありましたか？」の左のチャットボット風のカード**（`renderZgHome` の `.zh-bot`。狭い画面では上に積む）から開く。
  「何がありましたか？」の各カードは絵文字ではなく **①② の番号**（`_zgPurposeNo()`＝ `ZG_PURPOSES` の並び順。案内の見出し・帯も同じ番号）。
  中身の画面は今までどおり（`renderZuijiQaScreen`）。［← 戻る］で最初の画面に戻る。
  Q&Aの画面の右上の［🖨️ 書類生成画面へ］（`showScreen(ZUIJI_DOC_KEY)`）でも書類生成に移れる。
  開いているあいだは左メニューの「随時届出の書類生成」を光らせる（`showScreen` の nav active の `navName` の1箇所）
- **Q&Aの中身は `ZUIJI_SECS` / `ZUIJI_FAQ` の1箇所だけ**＝ 入管庁「特定技能所属機関からの随時届出に関連して
  お問い合わせの多い事項について（Ｑ＆Ａ）」令和7年6月版の全100問を**そのまま**写したもの（要約しない）。
  入管庁が改訂したらここだけ差し替える（出典は `ZUIJI_SRC`）。番号 `n` は「2-37」の形
  - Q1-9 の表（提出先）はPDFから崩れて取れたので **`ZUIJI_OFFICES` に分けて持つ**（Q1-9 を開くと下に表が出る）
- **届出の種類と様式の早見表は `ZUIJI_KINDS` の1箇所だけ**（Q&Aの記載から作ったもの）。参考リンクは **`ZUIJI_LINKS`**
  - ⚠️ 入管庁の「必要書類」のページ（10_00020.html）は**こちらの環境から読めなかった**ので中身は入れていない（リンクだけ）
- 💬 **チャットは2段構え**
  - 探すのは **`_zjSearch()` の1箇所**（通信なし。2文字ずつに切って、質問文に当たれば重く・答えに当たれば軽く数える。
    言い換えは **`ZUIJI_SYNONYMS`**）＝ APIキーが無い人はQ&Aのカードをそのまま出す
  - ⚙️ 設定に Anthropic APIキー（`ofusa_apiKey`）がある人は **`_zjAskAi()`** が Q&A全文を渡して文章で答える。
    **AIに渡す資料は `_zjKnowledgeText()` の1箇所**（資料は `cache_control` で使い回す）。型番は `ZUIJI_AI_MODELS` の先頭から試す
  - 答えの中の「Q2-37」は押すと `openZjQa()` でその1問が開く（`_zjRich()` の1箇所でリンクにする）
  - 🤖 **答えの組み立ては system の文の1箇所**＝【結論】【資料から答えられること】【資料では答えられないこと】【確認先】（問いが複数なら問いごと）。
    **AIに渡す資料（`_zjKnowledgeText()`）には Q&A全文のほか、入管の連絡先・`ZUIJI_JURIS`・`ZG_GUIDES`（出来事ごとの案内）・`ZG_CHG_ROWS`（第３－１－１号の変更事由ごとの添付）も入れる**
  - ⚠️ **いまの型番は考える過程（thinking）を必ず持つ**＝ `max_tokens` が小さいと考える過程だけで使い切って本文が空で返る（1,500 で実際に「答えが空でした」になった）。
    上限は `ZUIJI_AI_MAX_TOKENS`、深さは `ZUIJI_AI_EFFORT`、本文は `type:'text'` のブロックだけ読む。空のときは `stop_reason`（refusal／max_tokens）を言い換えて出す。
    安全の判定で断られたときに別の型番へ回す `fallbacks:'default'`（ベータ `server-side-fallback-2026-07-01`）を付けてある
  - 🧭 **「どこに聞けばいいか」は `ZUIJI_JURIS` の1箇所だけ**（AIの資料／APIキーが無いときの答えの下の「確認先」＝ `_zjJurisHits()` の `kw`／☎️ 連絡先のタブ）
  - ☎️ **［☎️ 連絡先・問い合わせ先］のタブ**＝ `_zjContactsHtml()`。各局の代表番号は `ZUIJI_OFFICES` の `tel`、総合窓口は `ZUIJI_INFO_CENTER`。
    探すのは `_zjOfficeHit()`（⚠️ 検索欄は作り直さず `#zjOffList` だけ描き直す）。電話は変わることがあるので、画面に「かける前に入管庁のページで確かめる」を必ず出す
  - 会話はメモリだけ（`_zjChat`）。DBには何も書かない
  - 📕 **AIは「特定技能外国人受入れに関する運用要領」も資料にする**（範囲は届出だけでなく登録支援機関業務・制度全般）
    - PDF は 0. 運用要領と同じ `ops_manual_files`（いちばん新しい版）。**1ページずつ文字にするのは `_zjYrLoad()` の1箇所だけ**（pdf.js・メモリだけ・はじめの質問のとき1回）。
      ページの下に刷ってある番号（`pr`）・章（`chapter_pages`）・節の見出し（「第◯節」）を1ページずつ持つ。**新しい版は 0. 運用要領の［PDFを取り込む］で入れ替える**（ここは何も直さなくてよい）
    - 全部は大きすぎるので、**質問に近いページを選ぶのは `_zjYrPick()` の1箇所だけ**（`ZJ_YR_PICK` ページ・2文字ずつ＋どこにでも出る言葉は軽く）。目次はいつも渡す。抜き出しは `_zjYrExcerptText()`（質問ごとに変わるので、`cache_control` を付けたQ&Aのうしろに置く）
    - ページの印は【運用要領 p.◯｜第◯章…｜第◯節…】。**答えには必ず「運用要領 第◯章第◯節〈見出し〉 p.◯」と条文（本文に書いてあれば）を付け、大事なところは原文のまま「」で引用**させる（system の文の【出典の書き方】）。最後に【出典】のまとめ
    - 答えの中の「運用要領 p.◯」は `_zjRich()` が押せるリンクにし、`openZjYrPage()` がそのPDFのページを開く（刷ってある番号 → PDFのページは `_zjYr.byPr`）
    - APIキーが無いときも、運用要領の近いページ（4つ）をリンクで出す
- Q&A一覧の検索は**一覧の中身だけ**描き直す（`setZjListQ` → `_zjRenderListItems`。検索欄を作り直すと日本語入力が切れる）
- 📄 **2. の様式一覧は `ZUIJI_FORMS`（名前が分かっている様式）＋ 取り込んだファイルの2つから作る（`_zjFormList()` の1箇所）**
  ＝ 知らない様式の Excel を取り込むと、その Excel の中の様式名でそのまま一覧に足される
  - **ファイルの実体は `zuiji_form_files`**（`form_no` × `kind`〈`xlsx`＝様式／`sample`＝記載例〉で1行・中身は `data_b64`）。
    ⚠️ **kmt.html に埋めない**（重くなるため）。一意は `(form_no, kind)`＝`SB_UPSERT_KEYS` に入れてある＝入れ直すと上書き
  - 一覧は中身なしで読む（`loadZuijiFiles()`）。中身は開くときだけ1件引く（`zjOpenFile()`。Excel はダウンロード／記載例は新しいタブ。
    ⚠️ 記載例の窓は**先に開いてから**中身を待つ＝ポップアップを止められないように）
  - **取り込みは管理者だけ**（`openZjImport()` → `requireAdmin()`）。zip のまま入れてよい＝ JSZip を `CDN_LIBS.jszip`（jsDelivr・版を固定・中身の印つき）からそのときだけ読む。
    zip の中のファイル名は Shift_JIS のことがあるので `_zjZipName()` で読む
  - **ファイル → 様式番号を見分けるのは `_zjDetectFile()` の1箇所だけ**＝ ① 入管庁のファイル名（数字）→ `ZUIJI_FILE_IDS`
    ② Excel の中の「参考様式第◯－◯号」（⚠️ ふりがな `<rPh>` を落としてから読む）③ どちらも無ければ画面で選ぶ（記載例のPDFはこれ）
  - 📘 **登録支援機関業務にすでに書類生成がある様式は `ZUIJI_FORMS` に `reg:<記録簿の番号>` を書くだけ**＝ 新しく作らず、
    一覧に［📘 登録支援機関業務 ◯. で作る］を出してそのページへ飛ぶ（`_zjRegLinkHtml()` の1箇所）。いまは 5-4→10／5-5・5-6→13／5-8→7／5-9→4／5-10→2
  - 📥 **Word の様式（.docx）も取り込める**（第４－４号・第５－１〜４号）。種類は `xlsx`（＝様式の原本）のまま入れ、Excel か Word かは `file_name` の拡張子で見る（`_zjIsWord()`）。
    同じファイルを2回ダウンロードした「(1)」付きは取り込み一覧で1つにする
  - 🖨️ **［🖨️ 書類を作る］タブ（O-Link と同じ3ペイン）**＝ 左＝様式の一覧／まん中＝入力欄／右＝様式どおりの紙面（未記入は黄色）＋印刷・PDF
    - **作れる様式の定義は `ZG_FORMS` の1箇所だけ**（`secs`＝入力欄／`pages(d)`＝紙面のページHTMLの配列／`wk`＝①の人材を選ぶ／`rows`＝別紙の行／`init`）。
      左の一覧の並びは `ZG_ORDER`。いま作れるのは 3-1-2・3-1別紙・3-3-2・3-3別紙・3-4・3-4別紙・5-11・5-14・5-15（3-4の添付）・3-6（＋別紙１・２）。
      ほかの様式の中で一緒に作るもの（3-6別紙1・2）は `ZG_INSIDE` に書く＝ 左の「原本だけ」に出さない
    - 様式を移っても選んでいた所属機関・人材はそのまま（`_zgStart()` の `keep`）＝ 3-4 → 5-11 で選び直さなくてよい
    - 📥 取り込みで同じ様式・種類が Excel と Word の2つある（第５－１１号）ときは Excel を残す（`zjImportPick` の `extRank`）
    - **文言は入管庁の Excel（参考様式）のとおり**（`soffice` で PDF にして文字を写した）。勝手に要約しない。
      選択肢（終了の事由・措置内容など）とプルダウンの連動は Excel の Sheet2 の名前つき範囲どおり（`ZG_31B_CHG` / `ZG_34_MAP` / `ZG_332_SMALL_OF` …）
    - 入力の値は **`_zg.d` の1つ**。所属機関・人材を選んだときに入れるのは **`_zgFillCo()` / `_zgFillWk()`**（選び直したら入れ直す）、
      登録支援機関（KMT）は **`_zgFillKmt()`**＝ **登録支援機関概要書（`reg_org_profiles` のいちばん新しい版）から引く**（空いている欄だけ）。
      法人番号は概要書の会社法人等番号（12桁）から `_zgCorpNo13()` で13桁にする
    - 人材の【分野】→ 様式の分野名は `_zgFieldOf()`、業務区分は `_zgJobOf()`（記載要領の対応表 `ZG_SSW`）
    - 3-6 は所属機関と年度を選ぶと `_zg36Auto()` が、その年度に在籍した特定技能の人材を別紙１に並べ、1号・2号の人数・いちばん多い分野を入れる
    - 🟨 **1枚に収まらないページは文字を少しずつ小さくして収める＝ `_zgPagesHtml()` の1箇所**（下限 `ZG_FIT_MIN_PT`）。
      ⚠️ **測るのは印刷と同じ標準モードの見えない iframe（`#zgMeasure`）の中**＝ アプリの画面の中で測ると
      全体の `tbody td{font-size:13px}` が効いて表が縮まず、印刷で下が大きく空いた（実際に空いた）。
      紙面のCSS（`_zgDocCss()`）の先頭でも td/th の文字の大きさ・余白を親に合わせてある
    - 用紙は `_zgPage(h, 'ls'|'a3')`＝ A4縦／A4横（`ls`）／A3横（class は `pa3`）。印刷は名前つきページ（`@page ls` / `@page pa3`）
    - 保存は **`zuiji_docs`**（1件＝1通。中身は `data`）。論理削除なので `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
  - 🔍 **様式の検索は `_zjFormHit(f, q)` の1箇所だけ**（様式番号＝「3-4」「第３－４号」「34」のどれでも／様式名・届出の種類・メモ。空白区切りは全部を含むもの）。
    ［📋 様式一覧］の表の上（`#zjFormQ` → `setZjFormQ()` → **`_zjRenderFormRows()` が `#zjFormRows` だけ描き直す**）と、
    ［🖨️ 書類を作る］の左の一覧のいちばん上（`#zgLeftQ` → `setZgLeftQ()` → `#zgLeftList` だけ描き直す。別紙で当たったら中で作る親の様式も出す）。
    ⚠️ どちらも検索欄は作り直さない（日本語入力が切れる）
  - 🖨️ **［📋 様式一覧］で原本が未取り込みでも、ここで作れる様式（`ZG_FORMS` ／ `ZG_INSIDE` の親）は「様式」の欄に［🖨️ 書類を作る］**＝ `zjGoGen(no)`
    （判定は `_zjGenOf(no)` の1箇所。`setZgTab()` は描き終わりを待てるよう Promise を返す）
  - 📅📮 **定期届出／随時届出／記録・そのほか の分け方は `_zjFormCat(f)` の1箇所だけ**（`cat` を書いた様式 → メモに「定期届出」 → 第３・４号か `kinds` のある添付＝随時 → それ以外）。
    絞り込みのチップ（`ZJ_CATS` ／ 選んでいるのは `_zjCatSel`＝2つのタブで共通）は［📋 様式一覧］の検索の右と［🖨️ 書類を作る］の左の検索の下。各様式の印は `_zjCatBadge()`
  - 📘 **登録支援機関業務へ移るときは必ず `zjGoReg(reg)` を通す**＝ 移る前に「別のページで作ります」と1回たずねる（いきなり移ると驚くため。保存していない書類があればそれも出す）
  - 👤 **［🖨️ 書類を作る］は人材でも探せる**＝ 探すのは `_zgRenderWkHits()`（`#zgWkHits` だけ描き直す。全人材は `_zgLoadAllWks()` で1回だけ読む）、
    入れるのは `zgPickWkAny(id)` の1箇所（所属機関が違えば切り替える／`wk` の様式は ① の人材に、別紙（`rows`）は1行足す）。人材の列は `ZG_WK_COLS`
  - 🏠 **［🖨️ 書類を作る］を開くと、まず「何がありましたか？」の画面**（`renderZgHome()`。出し入れは `_zg.home` ＋ `_zgApplyHome()` の1箇所）
    - **出来事 → 様式の対応は `ZG_PURPOSES` の1箇所だけ**（`forms` の先頭がはじめに開く様式）。カードを押す＝ `zgPickPurpose(k)`
    - 📖 **カードを押したら、すぐ入力画面にしない。まず案内（説明・届出がいらないとき・必要な書類・添付・期限・提出先・出し方・気をつけること）を挟む**。
      **案内の文章は `ZG_GUIDES`（出来事ごと）＋ `ZG_GUIDE_COMMON`（期限・提出先・出し方）の1箇所だけ**＝ 入管庁のQ&A（令和7年6月版）から。
      文中の「Q4-2」は `_zjRich()` が押せるリンクにする。出すかどうかは `_zg.guide`（`_zg.home` が true のときだけ見る＝ `_zgApplyHome()`）、描くのは `renderZgGuide()`
    - 案内から進む先は **`zgGuideGo(k, mode, no)` の1箇所だけ**（`list`＝人材リスト／`doc`＝書類を作る／`no`＝その様式から）。入力画面の上の［📖 案内を見る］で戻れる
      - ここで作れない様式（`ZG_FORMS` に無い＝第３－１－１号・第３－２号など）は、案内のボタンが **原本（Excel）／記載例** に変わる（`zgOpenOriginal()` / `zgOpenSample()`）。
        入力画面の上の「この届出で使う様式」には作れる様式だけ並べる（`_zgPurposeStripHtml()`）
      - 案内の部品は `steps`（①②の出す順番と時期）／`table` ＋ `tableHead` / `tableTitle` / `tableNote`（変更した項目ごとの添付書類。第３－１－１号の表は `ZG_CHG_ROWS`）／`src`（根拠の資料のキー）
    - 📚 **根拠の資料（入管庁の「随時届出 提出資料一覧表」001361526.pdf・001361527.pdf）は `ZUIJI_LEAFLETS` の1箇所だけ**＝
      最初の画面・各案内（`src`）・Q&Aの画面の参考リンク（`ZUIJI_LINKS`）が同時に追従する。ボタンは `_zjLeafletsHtml()`。
      ⚠️ こちら（Claude）の環境からは moj.go.jp を読めないので、中身はユーザーの画面の写しから書いた
    - 🔎 **大房（O-Link）の「随時届出チェッカー」をまるごと移してある＝ 状況（8カテゴリ・43項目）は `ZG_CHECK` の1箇所だけ**（文言は O-Link のとおり。要約しない）。
      出す場所は2つ＝ 最初の画面のいちばん上の自由文検索（`setZgChkQ` → `#zgChkHits` だけ描き直す）／案内の画面の［🔎 状況から確かめる］（`_zgChkSecHtml(k)`）。
      どのカードに出すかはカテゴリの `pk`（状況ごとに変えたいときは状況の `pk`）。判定の見た目は `ZG_CHECK_V`（要／不要／条件）、結果は `_zgChkResultHtml()`、
      様式のボタンは **`_zgChkFormBtns()` の1箇所**（ここで作れる → 🖨️ ／ `reg` → 📘 ／ 取り込んだ原本・記載例 → 📥📝 ／ 無ければ「原本は未取り込み」）。
      チェッカーにしか無かった3つ（支援計画の変更＝`plan`／基準不適合＝`kijun`／支援計画の実施困難＝`jisshi`）はカードと `ZG_GUIDES` に足した。
      ⚠️ O-Link の様式ファイル（`youshiki/`）は kmt.html に埋めない＝ 原本は今までどおり `zuiji_form_files` から開く
    - 選んだ出来事は `_zg.purpose`。入力画面・人材リストの上に「この届出で使う様式」を出す（`_zgPurposeStripHtml()`。押すと `zgOpenForm`＝所属機関・人材はそのまま）
    - 最初の画面には 人材リストの進み具合（`list` のある様式）・様式番号で探す（`_zjFormHit`。⚠️ 検索欄は作り直さず `#zgHomeHits` だけ）・📜 作成履歴 も置く。左上の［🏠 何がありましたか？］＝ `zgGoHome()`
  - 📋 **人材リストで管理（届出状況）＝ `ZG_FORMS[no].list` を書いた様式だけ**（いまは 3-3-2＝`{ bucket:'out' }`）。
    その様式を開くとまず【📋 人材リスト】（`_zg.view`＝`list`／`doc`。出し分けは **`_zgApplyView()` の1箇所**、切り替えは `setZgView()`）
    - 列は `ZG_LIST_COLS`（所属機関／外国人材／ステータス／担当＝所属機関のメイン・サブ（`coOfRow`）／届出状況／書類）。見出しを押すと並べ替え
    - 人材の枠は `workerBucket()` をそのまま使う（`ZG_LIST_BUCKETS`。最初は `list.bucket`＝➖ 支援外人材、🤝 支援・📦 過去・🗂 すべて にも切り替えられる）
    - **届出状況の選択肢は `ZG_FILE_STATUSES` の1箇所だけ**（⬜ 未提出（既定）→ 📝 作成中 → ✅ 提出済み）。
      実体は **`zuiji_filings`**（様式 × 人材で1行・一意は `form_no,worker_id`＝`SB_UPSERT_KEYS`）。**書くのは `zgSetFiling()` の1箇所だけ**＝
      作成中は `made_at` / `made_by`、提出済みは `filed_at` / `filed_by` を入れ、変えるたびに `log` に1行足す（🕘 履歴＝`openZgFilingLog()`）
    - 行の［🖨️ 書類を作る］＝ `zgListMake()`（その人材で新しく作る）／［📄 保存した書類］＝ その人材のいちばん新しい `zuiji_docs`
    - **書類を保存すると、未提出の人は自動で作成中に進む**（`zgSave` の中の1箇所）
    - 見た目は **登録支援機関業務の 2. 支援委託契約書（5-10号）の一覧にそろえてある**（CSS は `.zl-*` の1かたまり）。
      タブは 📝 人材リスト ／ 📄 作成済みの書類（`_zgListDocAll[no]`＝この様式の `zuiji_docs`）。人材の枠・届出状況は選択欄でしぼる
    - ⚠️ 検索欄・選択欄は作り直さない（中身の `#zgListBody` と選択欄の option だけ描き直す＝ `_zgRenderListBody()`）
  - 🏢→👤 **書類を作るときの選び方は「① 所属機関 → ② その所属機関の人材」の順**（`_zgRenderMid` の1箇所）。
    所属機関を選んだあとの人材の検索（`_zgRenderWkHits()`）は**その所属機関の人だけ**を探す。所属機関がまだのときだけ全人材から探せる
  - 🎨 **画面の色はアプリのメイン（水色 `#DCEBFA` と白）にそろえる**（`ZG_UI_CSS`）。濃い紺・濃いグレーは目が疲れると言われた
  - 様式番号は「3-1-1」「3-1別紙」「3-6別紙1」の形。画面の言い方（第３－１－１号（別紙））は `_zjFormLabel()`、並び順は `_zjFormSortKey()`
  - ⚠️ こちら（Claude）の環境からは Supabase に直接書けなかったので、ファイルは**画面から取り込む**作りにしてある

### 📕 0. 特定技能外国人受入れに関する運用要領（登録支援機関業務・1. の上 ／ 画面キー `YORYO_KEY`＝`reg_youryo`）

- 章ごとに【要約】→【重要キーワード】→【この章の項目】→［📖 本文を読む］。**要約・キーワード（`kw`＝`{k, d}`）・項目は `YORYO_CHAPTERS` の1箇所だけ**。
  要約の文の中のキーワードは `_yoryoBold()` が太字にする（`kw` の `k` と同じ文字だけ）（令和８年８月版から書いた。版が変わったら見直すこと）
- 🌐 **見出しの右の［入管HP（更新情報）］＝ 入管庁の更新情報（新着）のページを新しいタブで開くだけ。リンクは `ISA_NEWS_URL` の1箇所だけ**（自動の取り込みはまだしていない）
- 📖 **本文は文字に起こさず、PDF のそのページを pdf.js（`CDN_LIBS.pdfjs`・jsDelivr・版を固定・中身の印つき）で描く**＝ 表も原本どおり。描くのは `_yoryoRenderBody()`、章のページは `_yoryoChPages()`
  - PDF の実体は **`ops_manual_files`**（版 `ver` で一意・中身は `data_b64`）。⚠️ kmt.html に埋めない
  - **取り込みは管理者だけ**＝［📥 PDFを取り込む（管理者）］（`openYoryoImport()` → `yoryoImportRun()`）。
    版は表紙の「令和◯年◯月」、章のはじまりは各ページの先頭の「第◯章」から `_yoryoFindChapters()` が見つける（見つからなければ `YORYO_PAGES_DEF`）
  - ⚠️ こちら（Claude）の環境からは Supabase に直接書けなかったので、PDF は画面から取り込む（随時届出の様式と同じ）
- ✅ **確認完了は営業・GLTのメンバーだけ**（`YORYO_CHECK_TEAMS` ／ 判定は `_yoryoCanCheck()` の1箇所）。
- 📋 **受験は【必須】と【任意】に分ける。任意の人は `YORYO_OPTIONAL_USERS` の1箇所だけ**（支援担当者ではない人＝ レシカ・シスカ・リアン・チュオン・アウン・新宅・高橋・えな。判定は `_yoryoIsOptional()`＝ `_renNameIn` で名字だけでも合う）。
  それ以外の営業・GLTのメンバー＝必須（`_yoryoMeRequired()`）。任意の人はチームが営業・GLTでなくても受けられる（`_yoryoCanCheck()` に入れてある）。
  期限のお知らせ（`loadYoryoAlert` / `updateYoryoAlerts`）と期限の帯は必須の人だけ（任意の人には「受験は任意です」の1行）。
  一覧（確認状況・管理者の受験の状況／レベルアップ・確認署名リスト）は **`_yoryoTestUsers()`（必須 → 任意の順）＋ `_yoryoGroupRows()`（見出しの行をはさむ）の1組**を通す。確認署名リストの未署名の赤は必須の人だけ実体は **`ops_manual_checks`**（版 × 章 × 人で一意）＝
  版を差し替えると確認はやり直し。押すのは `toggleYoryoCheck()`、［👥 確認状況］（メンバー × 章）は `openYoryoStatus()`
- 📝 **章ごとの確認は○✕の試験に合格してから**（ver.20261104.12〜）。**出題・採点・合否は DB の関数だけ**（画面に答えは届かない）
  | 実体 | 中身 |
  |---|---|
  | `ops_manual_quiz` | 問題（章・問題文・答え・解説・節）。**RLS有効・ポリシーなし＝公開キーから直接は読めない**。250問（1〜10章 220＋監査関連 30。短い章も最低15問は持つ＝出題10問が毎回同じにならないように）＝ 運用要領のPDF（`pdftotext`）と `AUDIT_OVERVIEW` から Claude が作った |
  | `ops_manual_quiz_attempts` | 受験1回＝1行（出した問題の id・答え・1問ごとの秒数・別画面へ移った回数・点数・合否）。読むだけは公開キーでできる。書くのは関数だけ |
  | `yoryo_quiz_rules()` | **きまりの1箇所**＝ 1問 60秒／合格 80%（画面の文字は `YORYO_QUIZ_SEC` / `YORYO_QUIZ_PASS_RATE` をそろえる）／再試験まで 10分／出題数＝その章の問題数の半分（**最低10問**〜15問。問題がそれより少ない章は全部） |
  | `yoryo_quiz_start(ver, 章, user_id, name)` | ランダムに出題して受験の行を作る（答えは返さない）。**合格した人も任意で受け直せる**（合格の記録は消えない。画面は［もう一度受ける（任意）］）。待ち時間は直前の回が不合格のときだけ。制限時間内の途中の受験は同じ問題で続ける／時間切れは不合格で閉じる／待ち時間中は `COOLDOWN:n` |
  | `yoryo_quiz_submit(attempt, user_id, answers, times, blur)` | 採点。返すのは点数と合否だけ（**不合格の回にどれが間違いかは返さない**＝○✕は2択なので、見せると次は満点になる。合格したら `yoryo_quiz_review` で見られる） |
  | `yoryo_quiz_review(attempt, user_id)` | **合格した本人だけ**：その合格した回の問題・正しい答え・解説・自分の答え（合格していない回は `NOT_PASSED`）。画面は `openYoryoReview(attemptId, no)`＝ 章の試験の欄と合格の結果画面の［答えと解説を見る］ |
  | `yoryo_quiz_admin(user_id)` / `yoryo_quiz_save(user_id, row)` | 管理者（`users.role='管理者'`）だけ：全問題と答え・解説／問題を直す・外す（`is_active`） |
  - > ⚠️ **過去の事故**（2026/12/18）: 途中で閉じた受験（答えを出していない回）が時間切れのまま残っていると、次に始めたとき関数がその回を「不合格」で閉じ、
    > その回を見て「再試験まで10分」の例外を出していた。例外で閉じたことも取り消されるので、**何度押しても・何日待っても始められなかった**（ウスマン 5択 第2章・ファウザン ○✕ 第5章）。
    > いまは `yoryo_quiz_start` / `yoryo_quiz2_start` が、いま閉じた回（`v_closed`）を10分の待ちに数えない
  - **`ops_manual_checks` には BEFORE INSERT のトリガー `ops_manual_checks_require_pass`**＝ その版・章に合格した受験が無いと `QUIZ_NG`（画面の外からも押せない）
  - 画面は `openYoryoQuiz(no)`（はじめる前に `askChoice` できまりを出す）→ `_yoryoQuizRender()`（1問ずつ・残り秒の帯・○✕）→ `_yoryoQuizSubmit()`。
    状態は **`_yoryoQuiz` の1つ**（モーダルを閉じても時間は進む＝開き直せば続き）。
    別画面へ移った回数は `_yoryoQuizBindBlur()`（blur と visibilitychange の両方が来るので1秒の中は1回）。問題文は `user-select:none`
  - 🔐 **要約と重要キーワードは確認ずみの章だけ出す＝ `_yoryoShowSummary(no)` の1箇所**（試験の対象でない人＝営業・GLT以外は今までどおり全部読める）
  - 🔐 ［🔐 管理者］＝ `openYoryoAdmin(tab)`＝ 受験の状況（メンバー × 章の 合／否／回数／✓ と、全受験の一覧＝所要・別画面の回数・1問ごとの秒数。半分以上が3秒未満なら ⚡）／問題と答え（［外す］＝ `yoryoQuizToggleActive`）／要約・キーワードの控え（`YORYO_CHAPTERS` の sum/kw をそのまま）
  - 📄 **11番目の章＝監査関連（`audit:true`）**＝ 00 監査関連の「01 概要」が本文。PDFのページは無い（`_yoryoChPages()` は null、`YORYO_PDF_CHAPTERS`＝PDFの章の数10 で `chapter_pages` を見る）
  - ⚠️ 問題を足す・直すときは管理者の画面か `yoryo_quiz_save`。**kmt.html に問題・答えを書かない**（公開リポジトリ）。問題を作り直したら `is_active=false` で外す（受験の記録が `q_ids` で結び付いているため行は消さない）
  - 📥 管理者の「問題と答え」は**全問題の控え**＝［控えを保存（Excel）］（`yoryoQuizExportCsv()`＝UTF-8 BOM つき CSV）／［印刷・PDF］（`yoryoQuizPrint()`）／［読み直す］。
    行を作るのは **`_yoryoQuizRows()` の1箇所**（全章＋デモ。外した問題も「外した」で残す）。デモの問題も同じタブのいちばん下に出す
  - 画面の上のボタン（デモ試験・確認状況・管理者・PDFを取り込む）は**絵文字なしで ①②… を左から通し**（`_circledNo()`。管理者だけのボタンも数える）
  - ⏳ **全章の試験の期限は `YORYO_DEADLINE`（2026-11-27）の1箇所**（null にすれば全部消える）。何日かは `_yoryoDaysLeft()`、残りの章（合格して［確認しました］まで済んでいない章）は `_yoryoRemainCount()`。
    出す場所は3つ＝ 上の🔔アラート（`#yoryoAlerts`）／マイページのアラート（`#myYoryoAlerts`）＝ どちらも `updateYoryoAlerts()`（読み込みは `loadYoryoAlert()`＝起動時・マイページ）／
    運用要領の画面のいちばん上の帯（`_yoryoDeadlineBarHtml()`）。対象は営業・GLT（`_yoryoCanCheck()`）、全章終わると消える。期限の3日前から赤く点滅（`.due-over`）
  - 🧪 **デモ試験＝ だれでも・記録なし**（［🧪 デモ試験（練習）］＝ `openYoryoDemo()`）。問題は **`YORYO_DEMO_QS` の1箇所**（10問・kmt.html に書いてよいのはこれだけ）。
    本番と同じ `_yoryoQuiz` / `_yoryoQuizRender` / `_yoryoQuizTick` を通し（`demo:true`）、採点は `_yoryoDemoResultHtml()` が手元でやって答えと解説も出す。DBには何も書かない
  - 🎓 **レベルアップ試験（5択・国家試験の形）＝ ○✕に合格した章だけ受けられる**（ver.20261104.24〜）。問題ごとに「正しいもの」「誤っているもの」を1つ選ぶ（`kind`）
    | 実体 | 中身 |
    |---|---|
    | `ops_manual_quiz2` | 問題（章・kind・問題文・`choices`＝5つ・`a`＝1〜5・解説・節）。RLS有効・ポリシーなし＝ 公開キーから読めない。476問（1〜11章。2026/11/06 に159問から3倍に増やした）|
    | `ops_manual_quiz2_attempts` | 受験1回＝1行（形は `ops_manual_quiz_attempts` と同じ） |
    | `yoryo_quiz2_rules()` | 1問 120秒／合格 80%／再試験まで10分／10問（画面の文字は `YORYO_LV2_SEC`） |
    | `yoryo_quiz2_start` / `_submit` / `_review` / `_admin` / `_save` | ○✕と同じ作り。start は ○✕に合格していないと `NEED_LV1`。**再試験では別の問題**＝ 直前の回の問題を最後に回し、その人にまだ出ていない問題を先に出す（足りなければ出たことのある問題で埋める） |
    - **期限は `YORYO_LV2_DEADLINE`（2026-12-25）の1箇所**。**お知らせ（🔔・マイページ・画面のいちばん上の帯）に出す試験は `_yoryoStage()` の1箇所だけ**＝ ○✕の期限（`YORYO_DEADLINE`）を過ぎたら lv2（2026/12/18 に頼まれた）。
      期限は `_yoryoStageDeadline()`、残りの章は `_yoryoRemainCount()`（lv2＝ 画面移動のない合格の章・`_yoryoAlertLv2`）
    - 📊 **画面のいちばん上の帯（`_yoryoDeadlineBarHtml()`）は 5択と ○✕ の2段**＝ いまの段階（`_yoryoStage()`）のほうを上に大きく「いまはこちら」。自分の数字のチップも「5択 合格 ◯/11」「○✕ 確認 ◯/11」の2つ。
      ［確認状況］は［レベルアップ試験（5択）］［確認試験（○✕）］の切り替え（`_yoryoStatusKind`・既定は 5択＝ `_openYoryoStatus2()`）。確認署名リストも 5択 から開く
    - 🗄 **試験の結果と署名の控え＝ `ops_manual_archives`**（版・kind・label・`data`＝{users, checks, attempts, signs} を保存した時点のまま。論理削除＝ 両方のリストに入れてある）。
      確認署名リストの［控えを保存］（`saveYoryoArchive()`）／［保存した控え］（`openYoryoArchives()`）＝ 管理者だけ。見せるのは `_yoryoArchHtml()`＝ いまの記録を控えの中身に入れ替えて `_yoryoSignListHtml()` を描き、必ず戻す。
      2026/12/18 に ○✕（lv1）の控えを1件 DB から入れた（外部の受験者は入れていない）
    - 画面は ○✕と同じ `_yoryoQuiz`（`lv:2`）。入口 `openYoryoQuiz2(no)`、1問の画面 `_yoryoLv2QHtml()`、答えと解説 `openYoryoReview2()`（`_yoryoLv2AnsHtml()` は管理者の控えと共用）。管理者は［🔐 管理者］の【レベルアップ（5択）】タブ
    - 🧪 **レベルアップのデモ（5択）**＝ ［デモ試験（レベルアップ・5択）］（上のボタンの②。だれでも・記録なし）。問題は **`YORYO_DEMO_QS2` の1箇所**（10問・本番の問題は書かない）、入口 `openYoryoDemo2()`、結果 `_yoryoDemoResultHtml2()`（答えと解説は `_yoryoLv2AnsHtml()` を共用）
    - 合格は ［この章を確認しました］ には関係しない（○✕の合格だけで押せる）
  - 🖥 **試験中の画面のきまり（○✕・5択・デモ共通）**＝ **閉じてもらうのは同じブラウザのほかのタブだけ。ほかのアプリは開いたままでよい**（そう決めた）。はじめる前の確認は **`_yoryoPreCheck()` の1箇所**（ほかのタブのKMT＝ `kmtCountOtherTabs()`〈BroadcastChannel `kmt_tabs`〉／「このブラウザのほかのタブを閉じました」の自分でのチェック／`screen.isExtended`）。全画面にはしない。
    ⚠️ ブラウザの決まりで、KMT以外のタブが開いているかは自動では分からない（だから自分でチェック）。
    **「画面を離れた」に数えるのは `_yoryoAway(kind)` の1箇所だけ**＝ 試験の画面の外をクリックした（window の blur＝ もう1つの画面・ほかのアプリ）／ほかのタブに移った（`visibilitychange` で隠れた）／**マウスを試験の画面の外に `YORYO_MOUSE_OUT_SEC`(3)秒以上出した**（Windows はクリックせずにもう1つの画面のPDFをホイールで読めるため＝ それをふさぐ）。短く何回も出したときは**合計が `YORYO_MOUSE_SUM_SEC`(8)秒を超えたら1回**（`mouse_sum`）／**ブラウザを最大化から小さくした**（`resize` → `_yoryoWinFull()` が false＝ `size`）。数えた種類の言い方は **`YORYO_AWAY_KINDS` の1箇所**（`_yoryoKindsText()` が警告・結果・管理者の一覧に出す）。離れたらその場で警告（`_yoryoAwayShow()`）。
    はじめる前の確認（`_yoryoPreCheck()`）は ほかのKMTタブ0／自分でのチェック／**ブラウザが最大化（`_yoryoWinFull()`）**／**`screen.isExtended` が false でなければ「もう1つの画面に参考になるものを出していません」のチェック（`self2`）**の全部がそろったら始められる。⚠️ 目だけでもう1つの画面を読むのは機械では分からない＝ 約束（チェック）と、1問ごとの秒数・マウスの記録を管理者に見せる
    画面の様子は `ops_manual_quiz(2)_attempts.env`（extended／mouse_out／mouse_sec／away_sec／kinds）＝ 採点の `p_env`。デモは［ダメな例］（ほかのKMTタブ＝ `yoryoPreFake()`／最大化していない＝ `yoryoPreFakeSize()`／画面を離れたとき＝ `_yoryoAway('demo')`）
  - ✅ **合格とみなすのは「画面移動のない合格」（`blur_count`＝0）だけ＝ `_yoryoCleanPass()` の1箇所**（`_yoryoPassed()` / `_yoryoPassed2()` もこれ）。画面移動ありの合格は記録に残し「要再試験」（`_yoryoBlurOnly()`）。
    DB も同じ＝ ［この章を確認しました］のトリガー・レベルアップの開始（`NEED_LV1`）・答えと解説（`NOT_CLEAN`）は blur_count=0 の合格を見る
  - ❌ **不合格のとき＝ 間違えた問題の文章と自分の答えだけ（正しい答え・解説は出さない）**＝ DB の `yoryo_quiz_wrong` / `yoryo_quiz2_wrong`、画面は `_yoryoWrongFill()`。
    節ごとにまとめ、**本文のページは `_yoryoSecPagesOf()`（PDFの文字から節の見出しのページを探す・章ごとに1回）＋ `_yoryoSecRange()`**（見つからなければ章のページ）。［このページを開く］＝ `openYoryoPages()`。監査関連は 00 監査関連へ
  - 📘 **合格したら、その章で受けた全部の回の問題を答えと解説つきで（同じ問題は1つ）**＝ DB の `yoryo_quiz_review_all` / `yoryo_quiz2_review_all`（`rounds`＝出た回／`oks`＝正解した回）、画面は `openYoryoReviewAll(no, lv)`
  - 🔀 ○✕も5択と同じく、再試験では前の回の問題を後回し・まだ出ていない問題を先に出す（`yoryo_quiz_start`）
  - 🌐 **外部用リンク（`#yoryoext=<token>`・ログインなし）＝ 社外の人も試験を受けられる**。発行・止める・消すは管理者だけ（上のボタン［外部用リンク（管理者）］＝ `openYoryoExtLinks()`）
    | 実体 | 中身 |
    |---|---|
    | `yoryo_ext_links` | 1本＝1行（token・label・status open/closed）。論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方） |
    | `yoryo_ext_takers` | 受験者（名前・会社名・メールアドレスが必須・どのリンクから来たか） |
    | `yoryo_user_ok(p_user_id)` | 試験を始めてよい人か＝ 有効な社内ユーザー ／ `ext:<受験者のid>` でリンクが受付中。**`yoryo_quiz_start` / `yoryo_quiz2_start` はこれだけを見る** |
    - 外部ページは `openYoryoExtByToken()` → 登録（`_yoryoExtRegForm` / `yoryoExtRegister`。この端末には `kmt_yoryo_ext_<token>` に受験者のidを覚える）→ `_yoryoExtStart()`
    - ⚠️ **試験の部品は社内と同じものを使う**＝ `currentUser` を `{id:'ext:<id>'}` にメモリだけで入れる（**`kmt_current_user` には書かない**）。外部かは **`_yoryoExt` の1つ**で見る
      （`_yoryoCanCheck` は true ／ 受験の記録は自分のぶんだけ読む＝ `_yoryoExtOnly()` ／ 00 監査関連・［この章を確認しました］・確認の人数・期限の帯は出さない ／ 合格した章は要約と重要キーワードが出る）
    - 外部の受験者と結果（章ごとの ○✕・5択の 合／否と受験回数）は管理者の同じ画面の下（`_yoryoExtAdmRender()`）
    - 🔒 **外部の受験者に出すのは合格／不合格だけ**（点数・間違えた問題・答えと解説・要約は出さない＝ `_yoryoExtBoxHtml()` / `_yoryoQuizSubmit` の ext の分岐）。
      ⚠️ DB でも止めてある＝ `yoryo_quiz*_submit` は `ext:` には合否だけを返し、`yoryo_quiz*_review` / `_review_all` / `_wrong` は `ext:` なら `EXT_NG`
    - 📄 **結果と解説は管理者だけ**＝ 受験者の行の［結果・解説（PDF）］（`openYoryoExtReport()`）。中身は DB の **`yoryo_ext_report(管理者のid, 受験者のid)`**（管理者でなければ `ADMIN_NG`）、
      表は `_yoryoExtReportHtml()` の1箇所（章ごとの合否の表＋各回の問題・回答・正解・解説。既定は章ごとに最後の回だけ）、［PDFで出力］＝ `yoryoExtReportPdf()`＝ そのPDFを外部に渡す
  - ✍️ **読了の確認と署名（入管の質問票「支援担当者ごとにいつ・どの版を読んだかの記録」のため）＝ `ops_manual_signs`**（版 × 種類 × 人で1件・論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）
    - **○✕（`lv1`）とレベルアップ（`lv2`）は別々の書類・別々の署名。題名・言い方・確認の一文は `YORYO_SIGN_KINDS` の1箇所だけ**（lv1＝運用要領 読了確認書／lv2＝運用要領 理解度確認書）
    - 署名できるのは **`_yoryoSignReady(kind)` の1箇所**（章ごとは `_yoryoSignChDone()`）＝ **全章でその種類の試験を受けていればよい（不合格でもよい。2026/11/26 に頼まれた）**。合格の無い章は確認書・リストに「不合格（いちばん新しい回の点数・日付・受験回数＝ `fail_*`）」、一覧は「否」。文言は全章合格なら `decl`、そうでなければ `declTried`。画面の上の枠は `_yoryoSignBoxHtml()`（🔽 **ふだんはたたんだ1行【研修・受験確認書】＋2つの署名の状態**＝ `<details class="ys-fold">`。まだ署名していないものがあるあいだは薄い赤）、押すと `yoryoSignStart()` → `openRegSignFull({title, ghost, onDecide})`（4. 事前ガイダンスと同じ署名の画面。opt を渡さなければ今までどおり）→ `_yoryoSignSave()`
    - 署名した時点の章ごとの記録（確認日・合格のいちばん早い回の点数と日付・**何回目の受験で合格したか＝ `tries_n`**）は `snapshot.rows` に固定する（`_yoryoSignRows()`）。
      受験回数を数えるのは **`_yoryoTriesUpTo()` の1箇所だけ**（合格した回までの受験の数）＝ 確認書に「受験◯回目で合格」。`tries_n` の無い前の署名は、表示のときにいまの受験の記録から数える＝ あとで受け直しても書類は変わらない。1人1回だけ（取り消しは管理者＝ `cancelYoryoSign()`。取り消すと書き直せる）
    - **支援責任者の確認欄はシステム承認で自動＝ `_yoryoSignApprover()` の1箇所**（確認者は **`YORYO_SIGN_APPROVER`（大房　明良）の1箇所**＝ `fullNameOf()` を通す。確認日＝署名日・`approve_kind`＝system）。本人が入れるのは自分の署名だけ
    - 書類は `_yoryoSignDocHtml()`（A4縦・`openYoryoSignDoc()`）、全員の一覧は `_yoryoSignListHtml(kind)`（A4横・上のボタン［確認署名リスト］＝ `openYoryoSignList()`。対象は確認状況と同じ営業・GLT＝ `_yoryoSignUsers()`。署名の画像を出すのは管理者だけ）。印刷は `_yoryoPrint()`（`printNoBrowserHead` を通す）
    - 📄 **確認署名リストの【書類】の列（印刷には出さない）から1人ずつ確認書を開ける**＝ 署名済みはその確認書、署名前は **`_yoryoSignDraft(kind, userId)`**（いまの記録で組んだ下書き・赤い注意つき・取り消しは出さない）。［確認書をまとめて印刷（署名済み）］＝ `printYoryoSignDocsAll()`（1人1枚）。
      ⚠️ 確認書のモーダル（`#yoryoSignDocModal`）はリストの上に出す＝ z-index 1135（`.modal-overlay` の下の1箇所）
  - 不正の対策はこの組み合わせ＝ ランダム出題・1問60秒・結果は点数だけ・再試験まで10分・別画面の回数と秒数を管理者に見せる（同時実施はしない）。
    完全には止められないので「やりにくくする＋やったら分かる」

### 🔍 00 監査関連（全員が見られる）

- 入管の実地調査（報告徴収・立入検査）にそなえるための読みものと書類のリンク。
  サイドバー「登録支援機関業務」の**いちばん上**（`renderRegSupportNav` の1箇所）
- **全員が見られる**（読みものと書類のリンクだけなので、権限で止めていない）。
  もとは管理者だけだった
- 🚫 **この画面にはアップデートのお知らせを出さない**（画面上部のバナーも、
  左メニューの赤い●も）。読みもの中心で「新着」を知らせる意味がないため。
  **出さない画面の一覧は `UPDATE_NO_BANNER_SCREENS` の1箇所だけ**で、
  `_updHitsScreen()` が必ず通るので **`screens:'all'` のエントリもここで止まる**
- **中身は `AUDIT_META` / `AUDIT_OVERVIEW` / `AUDIT_FOOTER`（01 概要）と
  `AUDIT_DOCS`（02 書類）の1かたまりだけ**。文章もリンクもここだけを直せば画面が追従する
  - `AUDIT_OVERVIEW` … 入管庁の「質問票」に沿った 00〜07 の節。
    `parts` に**出す順**で入っていて、種類は次の6つ
    | `t` | 中身 |
    |---|---|
    | `q` | 質問（`id` / `q` / `ans` / `blocks`。`blocks` は `items`＝箇条書き／`text`／`links`） |
    | `warn` | 赤い注意書き ／ `note` … 青い補足（`links` を付けられる） |
    | `flow` | 処分の流れ（`steps`。`bad:true` は赤） |
    | `table` | 表（`cols` / `rows`） ／ `linkgroups` … リンク集（`groups`） |
  - ⚠️ **文中で使ってよいタグは `<b>` と `<a href>` だけ**（そのまま `innerHTML` に入れる）
  - 出すのは `_auditPartHtml(p)` の1箇所（`t` で振り分ける）。目次の飛び先は `auditGo(n)`
  - `AUDIT_DOCS` … `{ name, url }`。新しいタブで開くだけ（閲覧権限は Google 側）
- 🔍 **タブの行の右の検索欄（`#auditQ`）＝ 3つのタブで共通。入れ物は `_auditQ` の1つだけ**（打つと `setAuditQ()` → 180ms 待って `_auditApplyQ()`）
  - 01 概要＝ 当たった文字を黄色くする（`_auditHilite()` の1箇所＝ `#auditOvBody` の中の文字を `<mark class="aud-hit">` で包む。練習問題の枠は除く）。件数と［▲］［▼］／Enter（Shift+Enter で戻る）で順に飛ぶ＝ `auditHitGo()`
  - 02 書類＝ 名前でしぼる（`_auditRenderDocs()`＝ `#auditDocList` だけ描き直す）／03 監査記録＝ `_auditRecQ` に渡して `_renderAuditRecList()`（記録の画面の中の検索欄はやめた）
  - ⚠️ 検索欄は作り直さない（タブを切り替えたときだけ作り直し、入っている文字はそのまま引き継ぐ）。アップデートのお知らせには出さない（この画面は `UPDATE_NO_BANNER_SCREENS`）
- 📝 **01 概要の練習問題（合格ラインなし・時間なし・1回 `AUDIT_PRAC_N`(20)問・何回でも）**＝ 見出しの箱のすぐ下の `#auditPracBox`（`renderAuditPracBox()`）
  - 問題は **`audit_practice_qs`**（答えも見えてよいので公開キーで読める・書くのはDBから）。**本番の試験（`ops_manual_quiz` の監査関連）とは別**で、本番と同じ内容は入れていない
  - 出す問題は **`_auditPracPick()` の1箇所**＝ まだ出していない問題を先に選ぶ（出したものは `localStorage` の `kmt_audit_prac_seen_<user_id>`、一巡したら最初から）。結果の履歴も `kmt_audit_prac_hist_<user_id>`（この端末だけ・DBに残さない）
  - 画面は運用要領の試験と同じ `_yoryoQuiz`（`practice:true`＝時間の帯を出さない）。結果と解説は `_auditPracResultHtml()`（節ごとの正解数も出す）
  - アップデートのお知らせ（`WHATS_NEW`）には出さない（そう頼まれた。運用要領の試験まわりの ver.20261104.12〜16 のエントリも消した）
- 📝 **03 監査記録（3つめのタブ）＝ `audit_records`**（1件＝1回の監査。種別・監査日・タイトル・対応者名・監査官名）
  - **種別は `AUDIT_REC_KINDS` の1箇所だけ**（🧪 模擬監査／🏛️ 本番監査。一覧のチップ・選択欄・色が追従する）
  - ノートの中は左右2つの枠＝ **左＝⚠️ 指摘内容（`findings_html`）／右＝📝 監査記録（`record_html`）**。
    **枠の見出し・色・説明は `AUDIT_REC_PANES` の1箇所だけ**（書式は `arExec()`＝アナウンスと同じ execCommand）
  - 💾 保存先の列は **`findings_html` / `record_html`**（⚠️ 最初は表に `findings` / `record` しか無く、保存がまるごと落ちていた。2026/10/29 に列を足した。古い2列は空のまま残してある）
  - 番号・箇条書きの頭が左で切れないよう `.ar-body ol/ul` の左の余白を強めに戻す（貼り付けた文が padding:0 を持ってくるため）。
    指摘内容の見出しは `grad`（赤のグラデーション）。**はじめは全画面で開く**（`_modalMaxState.auditRecModal`）＝ 枠は画面の下まで伸びる
  - だれでも書ける・直せる。**手動保存**（`_manualSave.auditRecModal` ／ 接頭辞 `ar_` ／ `sm_audit`）。
    新規は作った id を `_editingAuditRecId` に覚える（続けて保存しても二重に作らない）
  - 一覧の検索は `#auditRecList` だけ描き直す（`setAuditRecQ` → `_renderAuditRecList`。検索欄を作り直さない）
  - 🔗 **共有リンク＝ `#audit=<id>`**（社内共有事項の `#notice=`・求人の `#job=` と同じ仕組み。**ログインしている人だけが開ける**）。
    作るのは `auditShareUrl()`、コピーは `copyAuditLink()`（モーダルのフッターの［🔗 共有リンクをコピー］＝保存後だけ出す／一覧のカードの［🔗 共有リンク］）、
    開いたときは起動時に `openAuditFromShareLink()` が【03 監査記録】を開いてその記録を出す
  - 削除は論理削除（`_confirmDeleteTwice()`）。`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
- 🛠 **監査の指摘 → 登録支援機関業務の各項目の【改善】＝ `reg_improvements`**（1行＝1つの指摘。`audit_id`／`task_nos`＝記録簿の番号の配列・複数可／
  `topic` 項目名／`finding` 指摘／`policy` 対応方針／`action` 具体的なアクション／`assignees` 担当の名前の配列（選択式・複数）／`status`／`due_date`／`memo`）
  - 出す場所は2つ＝ 監査記録のモーダルの【📘 登録支援機関業務への反映】（`_auditImpSectionHtml()`＝項目ごとの直通リンク＋指摘のカード）／
    各項目の ② 管理ページの【監査の改善】（`renderRegImpBox()`。指摘があるときだけ出す。`loadRegTaskRecords()` の先頭で読む）。**どちらも `_regImps` の1つを見る**
  - 1件のカードは `_regImpCardHtml()`、記入フォームは `openRegImpModal()` → `saveRegImp()`、項目へ移るのは `regImpGoTask()`（監査記録が未保存ならたずねる）
  - 状況は `REG_IMP_STATUSES` の1箇所。論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
  - 🗂 **記入フォームは2タブ＝【指摘・対応】／【改善計画】（`setRegImpTab()`）**。改善計画＝ 大枠のフリーノート（`reg_improvements.plan_html`・`#ri_plan`）＋ タスクボード（`renderRiTaskBoard()`）
    - ボードのカードは **マイページのタスクボードと同じ `task_requests`**（`reg_imp_id` でこの改善に結び付く）＝ 担当（`assigned_to`）の人のマイページにそのまま出る。列は `TASK_ST_LABEL`
    - 追加・編集は `openRiTaskModal()` → `saveRiTask()`、ドラッグは `riTaskDrop()`。開いているマイページのボードは `_riSyncMyBoard()` がそろえる。タスクは改善を保存してから足せる
  - 2026/10/29 に 第１回模擬監査（2026/09/11）の10件を紐づけて入れた（`created_by`＝システム取込。支援記録全般＝1・3・5・6・8・9・11・12／質問対応＝4・7・10／運用要領・責任者資料＝1）
- 画面キーは **`AUDIT_KEY`（`reg_audit`）**。`SCREENS` への登録・`renderScreenContent` の
  振り分け・サイドバーの3箇所がこの定数を見る

### 👤 登録支援機関業務の項目担当（1〜16 ／ `reg_task_owners`）

- 各項目のページのいちばん上（🛠 改善の上）の【項目担当】＝ `regOwnBoxHtml()` / `renderRegOwnBox()`（`loadRegTaskRecords()` の先頭で `loadRegOwnBox()`）。監査の指摘（`reg_improvements`）とは別もの
- 🗂 **各項目のページは2つのタブ＝ ① 管理リスト（項目名・今までの一覧）／ ② 管理ページ**（`regPageTabsHtml()`。切り替えは **`setRegPageTab(no, k)` の1箇所**、状態は `_regPageTab`＝既定は ①）。
  ② の中は上から 項目担当（`renderRegOwnHead()`）→ **その項目の概要（`summary_html`。担当と管理者が書ける）** → **監査の改善（`regImpBox_<no>`＝指摘があるときだけ出る）** → ①〜④ → ［保存］→ タスクボード（`renderRegOwnBoard()`）
  - 全体を作るのは `renderRegOwnBox()`。⚠️ **あとからの描き直しは見出し・ボードだけ**（`_regOwnAfterChange()`）＝ 書きかけの欄を消さない
  - 欄は**押してそのまま書ける**（`_regOwnPaneHtml()`＝ contenteditable `rto_<番号>_<列>`）。保存は **`saveRegOwnInline(no)` の1箇所**（①〜④は担当と管理者／概要は管理者だけを書く）。
    未保存は `_regOwnDirty`＝ 画面を移る・閉じるときにたずねる（`regOwnHasUnsaved()`）。`arExec()` は `rto_` の欄なら管理ページの未保存にする
  - 監査の改善へ飛ぶ（`regImpGoTask`）・担当一覧から開く（`regOwnGoTask`）ときは ② を開く
- 1項目＝1行（`task_no` が主キー）。`owners`（名前の配列・複数可）＋ 概要（`summary_html`）＋ 4つの欄。**記入は概要＋①〜④の5つが必須＝ 数えるのは `_regOwnFilledN(no)` / 表示は `_regOwnFillHtml(no)` の1箇所（足りないとき記入済みの数が赤。項目ページの見出しと【担当者リスト】の［記入］の列）**。**欄の定義は `REG_OWN_SECS` の1箇所だけ**（① あるべき姿 `ideal_html` ／ ② いまのKMTの対応 `current_html` ／ ③ 改善の計画 `improve_html` ／ ④ 具体的な動き `action_html`）
- **担当を決めるのはだれでも。すでに担当がいる項目を変えるのは管理者の承認のあと**（判定は `_regOwnNeedApprove()` の1箇所。管理者は直接変えられる）
  - 申請は `reg_task_owner_requests`（`from_owners` / `to_owners` / `reason` 必須 / `status`＝pending・approved・rejected）。1項目に申請中は1件だけ（申請中はボタンを出さない）
  - 承認・却下は `decideRegOwnReq()`（`requireAdmin()`）。**担当を書くのは `_regOwnWrite()` の1箇所だけ**
  - 管理者には上の🔔に承認待ちの件数（`#regOwnerAlerts` ＝ `updateRegOwnerAlerts()`。読み込みは起動時・マイページの `loadRegOwners()`）
- 📊 **項目全体の状況（未着手／対応中／完了）＝ `reg_task_owners.status`（＋ `status_at` / `status_by`）**。見出しの行（項目担当・［担当一覧］の左）の選択欄（ドロップダウン）＝ `_regOwnStatusBtnsHtml(no)`。**まだ決めていない項目（DBが空）は【未着手】としてあつかう＝ 読むのは `_regOwnStatus(no)` の1箇所だけ**。【担当者リスト】の［状況］の列（**同じ選択欄 `_regOwnStatusSelectHtml(no)` を表の中にも出す＝ そこからも変えられる**。やめた・失敗したときは `_regOwnStatusRedraw(no)` で元に戻す）といちばん上の集計（未着手／対応中／完了の項目数＝ `renderRegOwnerList`）も同じものを見る、**書くのは `regOwnSetStatus(no, v)` の1箇所だけ**（担当と管理者）。選択肢・色は監査の改善と同じ `REG_IMP_STATUSES`
  - 🕘 【担当者リスト】の［最終更新］は **記入（`updated_at`）と状況の変更（`status_at`）の新しいほう＝ `_regOwnLastUpd(r)` の1箇所**
  - 🔗 **変えると、その項目に入っている監査の改善（`reg_improvements.task_nos` にその番号がある行）の状況も同じにする**＝ 変わる件数を1回たずねる（ほかの項目にも入っている指摘はそちらのページでも同じ状況になる）。逆向き（改善 → 項目）は連携しない
- **書けるのは担当と管理者だけ（`_regOwnCanEdit()` の1箇所）**。ほかの人は見るだけ
- タスクは **マイページのタスクボードと同じ `task_requests`**（`reg_task_no` で項目に結び付く）＝ 担当のマイページにも出る（`_riSyncMyBoard()` を共用）
- 📅 **【担当者リスト】のいちばん上の「スケジュール（11月〜12月）」＝ 中身は `REG_SCHEDULE` の1箇所だけ**（2026/11/06 の社内ミーティング資料どおり。`from` があれば期間）。描くのは `_regScheduleHtml()`、状態（あと◯日／今日が期限／期限超過／完了）は `_regSchedState()`
  - **`check` を書いた予定は、期限を過ぎても終わっていない担当者を「期限超過」で出し続ける**＝ だれが残っているかは **`REG_SCHED_CHECKS` の1箇所**（いまは `regPage`＝管理ページの記録 概要＋①〜④ がそろっていない項目の担当者）。⚠️ 期限超過の人も消さない（記録するまで出す）
  - 期限超過の本人には上の🔔にも出す（`updateRegOwnerAlerts()` → `_regSchedMyOver()`）。表の【記入】にも「期限超過」
  - ほかの期限（データ整理・社内試験など）も、元のデータが取れるものは `REG_SCHED_CHECKS` に1つ足して `check` を書くだけで同じ動きになる
- 👤 **【担当者リスト】＝ 画面キー `REG_OWNERS_KEY`（`reg_owners`）**。左メニューの 0. 運用要領 と 1. のあいだ（番号なし・【】付きの名前。`renderRegSupportNav()` の `owners`）。
  ［担当一覧］・承認待ちのお知らせ（`openRegOwnerList()`）もこの画面へ移る。読み込みは `loadRegOwnerListScreen()`、描くのは `renderRegOwnerList()`＝ ① 項目ごとの担当者（表）＋ ② 担当者ごとの担当項目（`_regOwnPersonCardsHtml()`＝担当一覧の横並びの形。名前の表記ゆれは `_renSameName()` でまとめる・担当未設定のカードも出す）。項目を押すと `regOwnGoTask(no)`＝その項目の管理ページ

### 📘 登録支援機関業務の記録簿 ← 人材情報の反映

- 様式の定義は **`REG_FORM_DEFS` の1箇所**（項目の一覧は `REG_SUPPORT_TASKS`）
- ⚠️ **`no` は記録（`reg_support_records.task_no`）と結びついた内部の番号。振り直さないこと**
  （過去の記録が迷子になる）。項目を足すときは**使っていない番号を足して、並びだけ変える**
- **参考様式（`form`）も記録簿と同じ「1つの項目」として並べる**（入れ子にしない）。
  並びは**入管庁の様式一覧と同じ 1〜14**＋KMTで足したぶん（15＝支援経費収支記録簿）。
  `kind` はアイコン（📄 / 📘）とサイドバーの色分けにだけ使う
- **画面に出す通し番号は `regTaskDispNo()` の1箇所**＝ `REG_SUPPORT_TASKS` の並び順そのもの
  （参考様式も数える）。見出しは `regTaskLabel()`（サイドバー・画面の見出し・
  `SCREENS` のタイトルが同時に追従する）
- `regSupportFormsOf()` は**常に空を返す**（以前は直前の記録簿にぶら下げていた名残。
  ページ下の「この帳票で使う参考様式」の欄はこれで出ない）
- **自動で入る欄は、フィールド定義の3つのキーの1箇所だけ**で決める

  | キー | 入る値 | 例 |
  |---|---|---|
  | `from` | `workers` の列 | 支援対象者管理簿（no.3）の 支援開始日＝`joined_date`（配属日）／支援終了日＝`left_date`（退職日）、出入国送迎記録簿（no.5）の `entry_date` など |
  | `fromCo` | `companies` の列（`from` と両方なら人材が空のときの控え） | 5-10号の委託料＝`fee_per_person` |
  | `fromFn(w, co, d)` | 計算して入れる | 5-10号の契約期間（終了）＝就労開始日の1年後 |

  - 📝 **全案件で同じ定型文を最初から入れたいときも `fromFn`**（人材を見ずに定数を返すだけ）。
    文章は**定数の1箇所だけ**に置く＝ 住居確保・生活契約支援記録簿（no.6）の「保証人契約の内容」＝
    `REG_6_GUARANTEE_TEXT` ／ 同「支援した契約の内容」＝ `REG_6_CONTRACTS_TEXT` ／
    関係機関同行等支援記録簿（no.8）の「実施内容」＝ `REG_8_CONTENT_TEXT`。
    入るのは**空の欄だけ**なので、案件ごとの事情はそのまま書き替えられる
    - ⚠️ **記録簿の定型文は必ず過去形（「〜しました。」）にそろえる。**
      実際に行った支援の記録なので、「〜を行う」だと予定に読める
  - 🔘 **選択式（`type:'select'`）の既定値も `fromFn`**。選択欄には必ず「-- 選択 --」が先頭に付くので、
    `opts` の並びでは既定にならない＝ **`fromFn:() => REG_8_METHODS[0]` のように値で入れる**
    （no.8 の実施方法＝訪問・同行／オンライン案内。**選択肢と既定は `REG_8_METHODS` の1箇所**で、先頭が既定）
  - 📍 **住所の一部を入れたいときは `_prefCity()` を通す**（no.8 の実施場所＝日本住所の都道府県＋市区町村）。
    「四日市市」のような地名も正しく切れる（自前で正規表現を書かない）

  `fromL` / `fromCoL` / `fromNote` は欄の下の注記に出す文字。
  `syncTo` を書くと、その欄を直したとき相手の欄（1年後）も付いてくる（`onRegPeriodFromChange`）
- **1年後の計算と裁判所の既定値は `_regPlusOneYear()` / `REG_DEFAULT_COURT` の1箇所**
- 読む列は `REG_WORKER_SELECT_COLS`（`from`）と `REG_COMPANY_SELECT_COLS`（`fromCo`）が
  定義から自動で作る。**キーを足すだけで取得も追従する**
- `from` を書くと3つが同時に付いてくる
  1. 記入フォームで人材を選んだとき自動で入る（`_regApplyWorkerFill()`。
     **すでに入っている欄は上書きしない**。［📥 人材情報から取り込む］＝`regFillFromWorker()` のときだけ入れ直す）
  2. 一覧の**未記入の行にもその値が出る**（緑文字＋「人材情報あり」の印）
  3. 画面上の［📥 人材情報から一括反映］（`regBulkFillFromWorkers()`）でまとめて記録を作れる。
     **すでにある記録には触らない**／いま絞り込んでいる範囲だけが対象
- 🛂 **人材ごとの記録簿の一覧に出すのは支援の対象の人だけ＝ `REG_SUPPORT_VISAS`（特定活動・特定技能1号・特定技能2号）＋ `_regSupportTarget(w)` の1箇所**（在留資格か希望在留資格のどちらかが当てはまる・両方空は出す／支援外＝ `workerBucket()` が 'out' は出さない）。記録があっても出さない。［対象外の人材も表示］（`regAllVisa_<no>`＝ `ui.allVisa`）で全員（2026/12/18）
- **「未記入」かどうかは在職ステータスで変わる。** 判定は様式定義の `needFields(人材)` の1箇所で、
  中身は人材情報の必須判定（`_reqEntryInfo` / `_reqDepartureInfo`）をそのまま使う
  - 在職中・在職中(一時帰国中) … 出迎え日＋入国の担当者（**見送り日は空でも未記入にしない**）
  - 退職済(帰国) … 見送り日＋出国の担当者
  - どちらでもないステータス（配属前・退職済(転職)など）＝「対象外」（数に入れない）
- **一覧の「所属機関」の列には企業番号を頭に付ける**（`_regCoNoHtml()` の1箇所。
  企業ごとの様式は `x.ent` が企業／人材ごとの様式はその人材の所属機関を引く）
- **行の所属機関を引くのは `_regCoRow(x, mode)` の1箇所だけ**（企業ごとの様式＝`x.ent` ／
  人材ごとの様式＝その人材の所属機関 ／ どちらも無ければ記録の `company_id` から探す）。
  企業番号（`_regCoNoHtml`）も名前も同じものを見るので、番号と名前が食い違わない
  - ⚠️ **記録の中に企業名（`data.company_name`）を持っていない様式がある**（5・6・11・12・14 など）。
    `cell()` は `_company` の値が空のときに `_regCoRow()` から引き直す。
    これが無いと、**記入済みの行だけ所属機関が空**で出る（未記入の行には出るので余計に分かりにくい）
  - **`listCols` の先頭に `['_company','所属機関']` を足すだけ**でその様式に列が付く
    （いま付けてあるのは 2・3・4・5・6・7・9・10・11・12・13・14・15・16。
     付いていないのは 1〈記録のみ〉・8 だけ）
- **一覧の名前を押すとその画面が開く**（`entLink(x, txt, 列のキー)` の1箇所）。
  **どちらが開くかは「行の単位」ではなく「列」で決める**＝ `_worker` の列は人材の【基本情報】、
  `_company` の列は所属機関。人材ごとの様式でも `_company` の列があるので
  （5-10号の `listCols` は 所属機関／外国人／月額）、行の単位で決めると両方とも人材が開いてしまう
- 🖱️ **名前以外の項目を押すと、その記録の編集画面が開いて押した欄まで動いて光る**
  （記録簿の一覧・支援実施体制管理簿の「項目ごとの管理簿リスト」・外国人材の【その他支援】タブ）
  - **入口は `regCellEdit(no, id, workerId, companyId, key)` の1箇所だけ**。セルに付ける属性は
    **`_regCellHitAttr()` の1箇所**（`class="reg-cell-hit"`。ホバーの色はこのクラスのCSS1箇所）
  - 記録がある行＝その記録／**未記入の行＝その人材・所属機関を入れた新規の記入フォーム**（［＋ 記入］と同じ）
  - `openRegTaskForm` の5つめの引数 `focusKey` を渡すと、最後に **`_regFocusField()`** が
    タブ（`sec`）を切り替えてその欄まで動かす
  - 列のキーと欄のキーが違うものは **`REG_CELL_FIELD` の1箇所だけ**
    （`_s0`→`sessions` ／ `_r0`・`_total`→`rows` ／ `_members`→`members`）。
    **`listCols` に足した列が欄のキーと同じなら何も書かなくてよい**
  - ⚠️ **文字を選んでいる間は開かない**（一覧はコピーして使うため。労働局の管理簿と同じ）
  - ⚠️ 名前の列（`_worker` / `_company`）には付けない＝今までどおり人材・所属機関が開く
- **一覧の検索でひっかける文字は `_regSearchText(ent, rec)` の1箇所だけ**
  （人材ごと＝氏名・国籍・管理番号・所属機関名／企業ごと＝企業名）。
  一覧の絞り込みも［📥 人材情報から一括反映］の対象も同じものを見る
- **人材ごとの様式で「所属機関」の列に出すのは、その人材の所属機関名**（`_regCoName(w)` の1箇所。
  記入フォームの `company_name` も同じものを通す）。
  記録がまだ無い行の `x.ent` は**人材**なので、`x.ent.name` をそのまま出すと人材名が2列に並ぶ（実際に並んだ）
- 一覧に出す値は
  **記入フォームの欄に入るのと同じ値**（`_regFillValue`。担当者は人材情報が空なら
  所属機関のメイン担当）＝一覧と［＋ 記入］で違う名前が出ないようにする
- 行の状態は `stateOf()` の1箇所（`done` 記録あり／`ok` 人材情報でそろい／`none` 対象外／`blank` 未記入）。
  記録があっても必要な欄が抜けていれば「記入もれ」を出す（`missOf()`）
- 一覧・フォームで読む人材の列は **`REG_WORKER_SELECT_COLS`**（`from` の列を自動で含める）。
  1つでも欠けていたら `loadRegTaskRecords()` が取り直すので、`from` を足すだけでよい

#### ①② 記入フォームのタブと欄の見出し（全様式）

- **タブ（`sec`）は ①② の番号つき**（頭の絵文字は落とす）。**欄のまとまりの見出しは欄に `grp:'…'` を書くだけ**＝ その欄の手前に `_jpSec(番号, 見出し)`（求人の【求人進捗 情報】と同じ形）
- **番号を振るのは `openRegTaskForm` の中の `_grpNo` の1箇所だけ**（タブごとに①から。タブが無い様式は通し）。番号を手で書かない
- 契約書の状況の見出し（所属機関ごと／外国人ごと）は `REG_CONTRACT_FIELDS` が `scope` の切れ目に自動で付ける

#### 📐 画面の幅

- 記録簿の画面（`buildRegSupportTaskScreen`）は**幅を制限しない**（`max-width` を付けない）。
  ⚠️ 以前は `max-width:1000px` だったので、列の多い様式（出入国送迎記録簿など）は
  **右側に余白があるのに一覧が切れていた**（実際に言われた）。
  表は `width:100%` ＋ `overflow-x:auto` なので、狭い画面では今までどおり横スクロールになる

#### 🔗 様式ごとのドライブ直通ボタン

- 一覧の上のボタン行に出す「その資料を開くだけ」のリンク。
  **足すのは `REG_TASK_LINKS` の1箇所だけ**（様式番号 → `[{ label, url, title, icon }]`）で、
  出すのは `_regTaskLinksHtml(no)` の1箇所。新しいタブで開くだけ（閲覧権限は Google 側）
  - `icon` は**省略すると 📁**（フォルダー）。スプレッドシートなど中身が違うものは
    `icon:'📊'` のように書き分ける（ドライブのフォルダーでないものに 📁 を出さない）
- いま入っているのは2つ
  | 様式 | ボタン |
  |---|---|
  | 2. 支援委託契約書（5-10号） | 📊 原本管理シート（Google スプレッドシート） |
  | 9. 日本語学習支援記録簿 | 📁 日本語学習連携合意書・実施報告書 |
- 全様式ぶんで1つの［📁 保存先フォルダー］（`REG_DOC_FOLDER_TASK`＝13）とは別もの。
  **様式ごとの資料はこちらに足す**

#### 🖨️ 一覧をそのまま書類にする（5. 出入国送迎記録簿 ／ `def.listDoc`）

- 🛬🛫 **出迎え（入国）と見送り（出国）は別々の書類**＝［🖨️ 出迎え（入国）の書類］／［🖨️ 見送り（出国）の書類］＝ `regListDocExport(no, 'in'|'out')`。**分け方・題名・列は `REG_5_DOC_KINDS` の1箇所だけ**（その欄が要る人か値がある人だけ載せる）。⚠️ 見送りは退職した人が対象なので、画面の「未記入は在職中系のみ」のときは「未記入は全員」でいったん組み直して行を取り、画面は元に戻す。記録1件の書類は2つを続けて出す
- 一覧の上のボタン＝ `regListDocExport(no, kind)`。**書類の行を作るのは `_regListDocRows(no)` の1箇所だけ**＝ `renderRegTaskList` が覚えた、いま出ている行（絞り込み・並べ替えのあと＝ `_regListLast[no]`）を `cell()` の値そのままで使う（記録の無い「人材情報でそろい」の人も入る）。対象外（`_st==='none'`）は入れない
- 出力は記録1件と同じ `openRegDocExport(no, null, pre)`（3つめの引数＝一覧から作った中身）。履歴の対象期間は `d._period`、ファイル名は `d._who`
- 🔢 管理番号・国籍は人材の `workers.management_no` / `nationality`。1名の記録の書類は `_reg5EnsureWorker()` が手元に無ければその1名を読み直してから作る（`openRegDocExport` / `regDocPreview`）
- ✍️ 表の下の「上記のとおり、◯◯の送迎支援を実施しました。」と 日付・実施担当者（署名）の欄は `buildRegTaskDocHtml` の no===5 の `sign()` の1箇所＝ 署名は載っている担当者のフルネーム（自動）、日付は記録1件ならその実施日・一覧なら作成日
- 📛 担当者の列は一覧でもフルネーム＝ 様式の定義の `fullNameCols`（いまは 5 の `arrive_staff` / `depart_staff`）。`renderRegTaskList` の `cell()` が `fullNameOf()` を通す（並べ替え・書類も同じ値）
- 書類の表は `buildRegTaskDocHtml` の `no === 5`（一覧でも記録1件でも同じ表）。必要な欄（`needFields`）が空なら黄色、要らない欄は「—」。向きは横（`REG_DOC_ORIENT`）

#### 🖨️ 専用の書類が無い記録簿の書類（3・6・8・9・11・12・14 ／ 汎用）

- **どの様式かは `REG_GENERIC_DOC_TASKS` の1箇所だけ**（判定は `_regGenericDocOn()`）。どれも `doc:true` ＋ `listDoc:true`
- 記録1件＝ `_regGenericDocHtml()`＝ 対象者（所属機関・管理番号・氏名・国籍・生年月日・在留カード番号＝人材情報から）→ 欄を `grp` ごとの表 → `rows` の欄は表 → 表の下の一文と日付・実施担当者（署名）。
  署名欄は担当者の欄（`REG_DOC_FULLNAME_KEYS`）がある様式だけ（3. 管理簿には出さない）。一文は `REG_GENERIC_SIGN_TEXT`（書いていない様式は「支援を実施しました」）、作るのは `_regGenericSignHtml()` の1箇所
- 一覧＝ ［🖨️ 一覧を書類出力］＝ `regListDocExportGeneric()` → `_regGenericListDocHtml()`＝ 一覧の列（`listCols`）そのまま＋管理番号・国籍。行の値は `_regListDocRows()` の `cells`。A4横（`d._orient`＝ 出力の向きを覚えない）
- 人材は `_reg5EnsureWorker()` が手元に無ければ読み直す（名前は 5. のときのまま）

#### 🔤 一覧の並べ替えと 🗂 表示の切り替え（記録の一覧）

- **見出しを押すと並べ替え**（1回目 A→Z ／ もう一度で Z→A）。人材リストと同じ動き
  - 🏢 **開いたときの並びは企業番号順＝ `REG_LIST_DEFAULT_SORT`（`_company`）の1箇所**（所属機関の列がある様式だけ。`_regUI()` の既定。列が無い 1・8 は元の順）
  - 持つのは **`ui.sortKey` / `ui.sortDir` の1組だけ**（`_regUI(no)` の中）。切り替えは `setRegListSort(no, key)`、
    矢印は `_regSortArrow()`、見出しを作るのは `renderRegTaskList` の中の **`th()` の1箇所だけ**
    ＝ **`listCols` に列を足せば並べ替えもそのまま付いてくる**
  - **くらべる値は表に出しているもの（`cell()`）そのまま**なので、見えている文字の順にならぶ。
    ⚠️ そのため **`entLink` / `cell` の定義は件数チップより前に置いてある**（並べ替えが `cell` を使うため）
  - 所属機関の列は**企業番号を頭に付けて**くらべる（画面も番号から出しているので、見た目と必ず同じ順になる）
  - 状態の列（`_state`）は **`REG_STATE_RANK` の1箇所**の順（記入済 → 人材情報でそろい → 未記入 → 対象外）
    ＋ 最終更新。空欄は**向きにかかわらず必ず最後**（空が上に来ると何も見えないページができる）
- **🗂 表示するものは `REG_VIEW_KINDS` の1箇所だけ**（🗂 全体表示／✅ 記入済だけ／🟡 未記入だけ）。
  もとの「未記入も表示」のチェックはこれに置き換えた
  - ⚠️ **件数チップ（記入済 ◯件 / 未記入 ◯名）は 🗂 表示するもの でしぼる前の数を出す**（しぼると全体で何件あるのか
    分からなくなるため）。ただし担当者・国籍・支援区分・在留資格・優先順位・金額のしぼり込みには合わせる（頭に「絞り込み中：」。2026/12/18）。そのため **`ui.showBlank` は常に true** にして未記入の行をいったん作り、
    そのあとでしぼる。作らないようにすると「未記入 0名」と出て、**片づいたように見える**
  - 0件のときは「＋ 新規作成から登録してください」ではなく、しぼった結果であることを出す

#### 📘 支援実施体制管理簿（no.1 ／ 表示も「1.」）

- ⚠️ **1件＝登録支援機関概要書の「1つの版」**（例「2026.1.29ver」）。人材にも企業にもひも付かない
  （`_regListMode` は `none`）。**作った管理簿は日付ごとに一覧に残る**
- **元データは `reg_org_profiles`**（1行＝1つの版。**読むのは `loadRegOrgProfiles()` の1箇所だけ**）＝
  参考様式第２－２号 登録支援機関概要書の中身。`ver`（版の日付）／`label`（版の名前）／`data`（中身）
  - 概要書 → 管理簿の中身に直すのは **`_reg1DataOf(p)` の1箇所**
    （`data.extra` の「5〜8欄」は「項目｜内容」の行＝`notes_rows` に直す）
  - 🏢 月次支援実績の【所属機関社数】（`monthly[].co`）は、概要書の
    **`REG_1_CO_COUNT_KEY`（`支援委託契約を締結している特定技能所属機関`）**から数字だけを取って入れる。
    **入れるのは `_reg1DataOf()` の1箇所だけ**で、**空いている行だけ**（手で直した数は残す）。
    ⚠️ 概要書の項目名を変えたら `REG_1_CO_COUNT_KEY` も直すこと
  - 📋 項目ごとの管理簿リスト（`renderReg1Panel`）も書類（`buildRegTaskDocHtml` の `no===1`）も、
    **`type:'rows'` の `cols` をそのまま並べる**ので、**列を足すのは `REG_FORM_DEFS[1]` の1箇所だけ**
    （画面・記入フォーム・書類が同時に追従する）
  - フォームに流し込むのは **`_reg1Apply(data, force)` の1箇所**（`force` 無しなら**空いている欄だけ**）
  - 🙋 支援責任者・支援担当者の列は 区分／氏名／**氏名（ローマ字）**／役職・住所／**役職（英語）**（就任日は未使用のため列から外した）。
    ⚠️ **氏名は `reg_support_records` と `reg_org_profiles` にだけ持ち、`kmt.html` には書かない**（個人情報）。
    ⚠️ **直すときは概要書（`reg_org_profiles`）のほうもそろえること**＝
    ［📥 登録支援機関概要書から取り込む］で作り直すと概要書の中身で上書きされるため
- **版の名前は `_regVerLabel(日付)` の1箇所**（`2026-01-29` →「2026.1.29ver」）。
  版の日付を直すと `reg1SyncVerLabel()` が名前の空欄に入れる
- 入口は画面の上の2つ
  | ボタン | すること |
  |---|---|
  | 📥 登録支援機関概要書から取り込む（`openRegOrgImport`） | 概要書の版を選ぶ → その版の管理簿を作る（**同じ版がすでにあれば開く**＝二重に作らない） |
  | 📋 新しい版を作る（`reg1NewVersion`） | いちばん新しい版をコピーして、今日の日付で新規（次の概要書を作るときの下地） |
- 【記録の一覧】は2段。**上＝📋 項目ごとの管理簿リスト**（`renderReg1Panel`。
  **出す項目は `REG_1_SECTIONS` の1箇所だけ**。上の `<select>` で版を選べる）／
  **下＝📄 書類作成の一覧（版ごと）**（ふつうの記録の一覧。列は `listCols`）
- 書類は版（作成日）を右上に出す。`_regDocPeriodLabel()` も版の名前を返すので、
  【📄 作成済みの書類】の「対象期間」に版が並ぶ
- いま入っている版は **2026.1.29ver ／ 2026.9.10ver** の2つ。
  新しい版を足すときは **`reg_org_profiles` に1行 ＋ `reg_support_records`（`task_no=1`）に1行**の2つを作る
  （管理簿の `data` は概要書の `data` から `extra` を `notes_rows` に直したもの＝`_reg1DataOf()` と同じ形）
- 📝 **【支援責任者・支援担当者】の右の【履歴書】の列＝ 本人の履歴書（支援担当者＝参考様式第１－２２号／支援責任者＝第１－２０号）**
  - **様式の違いは `STAFF_RESUME_FORMS` の1箇所だけ**（様式番号・題名・署名欄・`alert`）。実体は **`staff_resumes`**（1人＝1行・
    `person_key`＝管理簿の氏名から空白を抜いたもの＝ `_srsKey()`。`SB_UPSERT_KEYS` に入れてある）。紙面は `_srsDocHtml()` の1箇所（表示・印刷・Word）
  - 👤 **本人の代わりに書ける人は `app_settings.staff_resume_proxy`（{ ユーザー名: [管理簿の氏名…] }）＝ 判定は `_srsIsProxy()` の1箇所**（いまは蛭田が2名ぶん。⚠️ 氏名は kmt.html に書かない＝ DB だけ）
  - 🔒 **作成・編集・表示は本人と管理者だけ＝ `_srsCanEdit()` の1箇所**（＋代わりに書ける人）（ほかの人には表に状態だけ）。本人かは `_srsIsMe()`
    （ユーザー名・フルネームと管理簿の氏名／ローマ字を `_renSameName()` でくらべる）。
    ⚠️ アプリの中での制限＝ 公開キーで `staff_resumes` を読めば中身は見える（STOCK の暗証番号と同じ注意）
  - 必須は `STAFF_RESUME_REQ`（ふりがな・氏名・性別・生年月日・学歴職歴1行以上・資格免許〈無ければ「なし」〉）＝ `_srsMissing()`
  - 🔔 **支援担当者だけ本人にアラート**（上の🔔 `#staffResumeAlerts`／マイページ `#myStaffResumeAlerts`＝ `updateStaffResumeAlerts()`。
    元は いちばん新しい版の管理簿の staff 行＝ `loadStaffResumes()`）。**支援責任者は管理者が記入するので出さない**（そう頼まれた）
  - はじめに入れるのは `_srsPrefill()`＝ 氏名・ふりがなだけ（外国籍の方は管理簿の氏名がカタカナなので 氏名＝ローマ字／ふりがな＝カタカナ）。
    ⚠️ 性別・生年月日は users に列が無いので空（2026/11/24 に調べた）
  - 📅 **生年月日・作成日は打って入れる欄（📅 でカレンダーも）＝ 読み方は `_srsParseDate()` の1箇所だけ**（1990/4/5・19900405・1990年4月5日・全角も可。読めなければ赤で知らせて保存しない）。欄は `_srsDateInputHtml()`、離れたら `_srsDateBlur()` が「1990/04/05」にそろえる
  - ✓ 記入済みの印は ✓ だけ（文字は title。列の幅を取らないため）
  - 📜 **右隣の【就任承諾書】＝ 支援担当者＝参考様式第２－５号／支援責任者＝第２－３号。文言は `STAFF_SHODAKU_FORMS` の1箇所だけ**（入管庁の様式のとおり）。
    紙面は `_shoDocHtml()`、開くのは `viewStaffShodaku(name, recId)`、出力は `staffShodakuOut()`。中身＝ 氏名・ふりがな・性別・生年月日は履歴書（`_srsData()`）／
    登録支援機関の名称・事業所＝その版の管理簿（`corp_name` / `office_name`）／役職＝行の `role_addr`（「役職なし」は空＝ `_shoTitleOf()`）。作成日・事業所及び部署・役職は画面で直せる（保存しない）。見られるのは履歴書と同じ本人と管理者だけ
    **支援責任者は責任者（２－３号）と担当者（２－５号）の両方**＝ 出す種類は `_shoKindsOf()` の1箇所、`viewStaffShodaku(name, recId, kind)` の3つめで選ぶ
  - 📝 **記入例は `STAFF_RESUME_SAMPLE` の1箇所だけ**（入管庁の記載例＝法務 花子）。［📝 記入例を見る］＝ `viewStaffResumeSample()` が紙面に赤字で出す（`_srsDocHtml` の `_sample`）

#### 📑 2. 支援委託契約書（5-10号）の【契約書の状況】

記入フォームは2つの**タブ**に分かれている。分けるのは **欄の定義に書く `sec` の1箇所だけ**
（`sec` を書いた欄から次のかたまりが始まる。ほかの様式でも同じように使える）。
**`sec` が2つ以上あるときだけタブになる**（1つも無い様式は今までどおり1枚のまま）。
切り替えは `switchRegFormSec(i)` の1箇所。
⚠️ **開いていないタブの欄も DOM には残す**（`display:none`）＝ `_regCollect()` が `rgf_*` を
そのまま読むので、**どちらのタブの内容も 💾 保存で一緒に保存される**（空で上書きされない）。

| タブ | 中身 |
|---|---|
| 📄 書類作成 | これまでの欄（甲乙丙・委託料・契約期間・別紙 …） |
| 📑 契約書の状況 | 企業・人材書類チェックリストから入れる5項目＋メモ |

- **項目は `REG_CONTRACT_ITEMS` の1箇所だけ**（記入フォームの欄・保存・一覧の列が同時に追従する）
- 1項目＝**2つの値**＝ 有／無し（`REG_CONTRACT_STATES`）と ☑ ドライブ格納有
  （キーは `REG_CONTRACT_DRV(k)`＝`<k>_drv`）。例: 新しい委任契約書（有）☑
- ⚠️ **`scope` で持ち場所が変わる。混ぜないこと**

  | scope | 項目 | 単位 | 保存先 |
  |---|---|---|---|
  | `co` | 新しい委任契約書／古い委任契約書／大房側の契約 ＋ メモ（`ct_co_memo`） | 所属機関ごと | `companies.contract_status`（jsonb） |
  | `wk` | (5-10) 支援委託契約書／(1-18) 支援委託契約書 ＋ メモ（`ct_memo`） | 外国人ごと | `workers.contract_status`（jsonb） |

  - ⚠️ **記録（`reg_support_records.data`）には持たせない**
    ① 所属機関ごとのぶんが人材の数だけ散らばって、どれが正か分からなくなる
    ② **5-10号の記録が無い人材にも状況は入る**（チェックリストから取り込んだ755名ぶん）。
       記録に持たせると、状況を入れただけで「記入済」に数えられてしまう
    **抜き出すのは `_regContractSplit()` の1箇所だけ**（`saveRegTaskRecord` が `companies` / `workers` に PATCH。
    いま入っているもの＝`imported_at` などは残して、欄のぶんだけ上書きする）
  - **読むのは `_regContractOf(x, mode)` の1箇所だけ**＝ 記入フォームも一覧も同じものを見るので必ずそろう。
    外国人の行を引くのは `_regWkRow(x, mode)`（人材ごとの様式＝`x.ent`／無ければ記録の `worker_id`）
  - 値は 有／無し／**△**（`REG_CONTRACT_STATES`）。△はチェックリストで使われていた「要確認・一部あり」の印
  - 📮 **(5-10) 支援委託契約書だけは選択肢が別＝ 郵送準備中／郵送済み／訪問待ち／企業返送待ち／有／無（`REG_S510_STATES`。項目の `states`）**。
    選択肢を決めるのは `_regContractStatesOf(k)`、欄の中身は `_regContractOptsHtml()`（前の「無し」は「無」として出す＝ `REG_CONTRACT_STATE_ALIAS`／一覧に無い前の値＝△は先頭に残す）
  - 🕘 **変えた人・日時は `contract_status` の `<k>_at` / `<k>_by` ＋ `<k>_log`（[{from,to,at,by}]・新しい順・`REG_CONTRACT_LOG_MAX` 件）＝ 付けるのは `_regContractStamp()` の1箇所だけ**
    （保存のとき DB から読み直した前の値とくらべる）。欄の下に「最終変更 … 変更履歴」（`_regContractLogHtml()`）、一覧は状態の下に小さく「11/30 14:05 白井」（`o[k+'_short']`）＋ マウスを乗せると全文
  - 🔴 **郵送準備中・郵送済み・訪問待ち・企業返送待ちは一覧で赤い文字＝ `REG_CONTRACT_RED_STATES` の1箇所**
- 欄に入れ直すのは `reg2FillContract()` の1箇所。
  ⚠️ **同じ企業・同じ人材のままなら入れ直さない**（`_reg2CtCoId` / `_reg2CtWkId`）＝
  保存のときも `onRegCompanyPick` / `onRegWorkerPick` を通るので、入れ直すと打った内容が消える
- 一覧の1つぶんの見た目は `_regContractCellHtml()` の1箇所（有＝緑／無し＝グレー／△＝黄 ＋ ☑）。
  `listCols` に入れてあるので**見出しを押した並べ替えもそのまま効く**
- ⚠️ `contract_status` は **`REG_COMPANY_SELECT_COLS` / `REG_WORKER_SELECT_COLS` の両方に入れてある**
  （入れないと一覧で読めない）
- 📥 **2026/09/19 に Google スプレッドシート「企業・人材書類チェックリスト」（G〜K列）から取り込み済み**
  （189社・755名。`companies.folder_no` / `workers.management_no` で突き合わせ、`imported_at` を残してある）。
  シートは以後メンテしない＝**システムが正**。もう一度取り込むときは `folder_no` / `management_no` で
  UPDATE するだけ（`reg_support_records` は作らない）

#### 👥 5-10号の ② 外国人ごとの契約書を同じ企業のほかの人材にもまとめて入れる

- 記入フォームの ② のいちばん下（`REG_CT_COPY_AFTER`＝外国人ごとの最後の項目の下）の［同じ企業のほかの人材にも同じ内容を入れる］＝ 描くのは `renderRegCtCopy()`（`reg2FillContract()` の最後で呼ぶ）
- 出す人材は **`_regCtCopyWorkers()` の1箇所だけ**（その企業の人材・開いている人は除く・最初は🤝支援人材だけ＝ `workerBucket()`／［過去の人材・支援外も表示］で全員）。選んだ人・入れる項目（(5-10)・(1-18)＝既定でチェック／メモ＝外す）は **`_regCtCopy` の1つだけ**（開くたび・企業が変わるたびに空に戻す）
- 書くのは保存（`saveRegTaskRecord`）＝ 先に1回たずね（やめたら本人のぶんも保存しない）、本人と同じ `put('workers', …)` で1人ずつ＝ 一人ひとりに変更履歴（`_regContractStamp`）が残る。入れる中身は `_regCtCopyPatch()`。記録（`reg_support_records`）は作らない

#### 📁 5-10号の一覧の【フォルダー】と列の詰め方

- 「1-18」の右の【フォルダー】（`listCols` の `_codrive`）＝ その所属機関の契約書フォルダー（`companies.contract_drive_url`。記入画面の【契約書の状況】のいちばん上で入れるもの）。**一覧の1つぶんは `_regCoDriveLinkHtml(co)` の1箇所だけ**（入っていてURLとして開けるときだけ 📁 のマークだけ。文字は付けない）。セルのほかの所を押すと記入画面の【契約書の状況】が開く（`REG_CELL_FIELD._codrive`）
- 📐 様式の定義に `compact:true`（いまは no.2）を書くと、あまった幅を【状態／最終更新】の列に寄せる（その見出しだけ `width:100%`）＝ ほかの列は中身の幅に詰まる

#### 🔺 5-10号の一覧の【優先順位】と 🟢【金額入力済み】

- 優先順位＝ 記録の `data.priority`（記入フォームのいちばん上の選択欄）。**選択肢・色は `REG_PRIORITIES` の1箇所だけ**（超高（1日以内）／高（3日以内）／中（5日以内））。
  一覧の列は `listCols` の `priority`（印は `_regPriHtml()`）、見出しで並べると `_regPriRank()` の順（急ぎが先・未設定は最後）、上の選択欄（`regPri_<no>`＝ `ui.pri`）でしぼる
- 金額入力済み＝ **`_reg510AmtDone(rec)` の1箇所だけ**（別紙の中身のある行が1つ以上で、その全部に金額がある）。一覧の月額の左に緑の○（`REG_AMT_OK_MARK`）、上の選択欄（`regAmt_<no>`＝ `ui.amt`）でしぼる
- どちらも様式の定義の `priority:true` / `amtCheck:<関数>` で出す（いまは no.2 だけ）。ほかの様式に付けるときはそこに書くだけ
- 🤝 **支援区分・🛂 在留資格の列としぼり込み＝ 様式の定義の `wkFilter:true`**（いまは no.2 だけ）。列は `listCols` の `_bk` / `_visa`（人材情報からそのまま＝ `cell()` の中）、
  支援区分は `workerBucket()` の値（言い方は `REG_BK_LABEL`）、上の選択欄は `regBk_<no>` / `regVisa_<no>`（＝ `ui.bk` / `ui.visa`。在留資格の選択肢はいる人材の値から作る）。読む列は `REG_WORKER_SELECT_COLS` の `kmt_support` / `visa_status`

#### 🤝 11. 日本人との交流促進支援記録簿の KMT の支援（`data.kmt11`）

- 9. と同じ作り（実施団体・実施内容・案内の方法・担当者＋日付つきの行）。**文言・日付は `REG_11_*` の一かたまりだけ**、**行を作るのは `_reg11RowsOf()` の1箇所だけ**（支援期間・最初の平日・企業だけの面談・行のまとめ方は 9. の `_reg9InSupport` / `_reg9FirstWeekday` / `_reg9CoMeetings` / `_reg9Merge` を共用）
  - ① KMT FUTSAL TOURNAMENT＝ `REG_11_FUTSAL`（2024/5/5・9/22・2025/5/4・9/14）。その日に支援していた人だけ。会場＝ `REG_11_FUTSAL_PLACE`（行の実施場所に入る）／ `REG_11_FUTSAL_URL`
  - 文は記録簿なので「〜しました」の形（2026/11/30 に直した）。前の言い方は `REG_11_OLD_TEXTS`（［📥 入れ直す］で自動の行と見分けるためだけ）
  - ② 2026年〜 各地域のボランティア情報を3か月に1回（`REG_11_GUIDE_MONTHS`＝1・4・7・10月の最初の平日・今日まで）メール・人材グループで案内。`REG_11_SYS_FROM`（2027）からは「システムで在住地域の交流イベント・ボランティア情報をメールで案内」の文になる
  - ③ 2026年〜（`REG_11_MEET_FROM`）定期面談で参加状況を口頭で案内・確認
- 一斉記録は一覧の上の［📥 KMTの交流促進支援を一斉記録］＝ `reg11BulkFill()`、記入フォームは `reg11FillRows()`
- 2026/11/30 に DB から 801名ぶん入れた（`updated_by`＝システム取込。担当者は 9. の記録の担当 → 無ければ同じ企業・同じ国籍の担当。17名は空）。同じ日に文の書き方と会場（フットサルの行の実施場所）も DB で直した

#### 📘 9. 日本語学習支援記録簿の KMT の支援（`data.kmt9`）

- KMT の日本語学習支援＝ ① 毎年 `REG_9_GUIDE_MONTHS`（3月・8月。`REG_9_GUIDE_FROM_YEAR`＝2019 から〈2026/11/30 にさかのぼった〉・その月の最初の平日）に日本語能力試験の日程と無料教材（日本語の森）を案内／依頼があれば試験の申込 ② 定期面談で日本語学習の進捗確認。文言は `REG_9_*` の一かたまりだけ
- 日付つきの行は記録の `rows`（実施日・実施内容・実施方法・実施担当者）。**行を作るのは `_reg9RowsOf(w, co, meetings, scheds)` の1箇所だけ**＝ 案内は支援期間（`_reg9InSupport()`＝配属日→就労開始日→入国日 〜 退職日）の中の月だけ／定期面談は `company_meetings`（kind＝定期面談）＋ 記録のない `support_schedules`（periodic_meeting）の今年の12月まで。⚠️ **人材が入っていない（企業だけの）定期面談の記録も、その日に支援していた人材のぶんとして入れる**（`_reg9NoWorker()` / `_reg9CoMeetings()`。定期面談の記録の約1/3が企業だけだった）。実施担当者＝ `_regGltStaffOf()`（面談は記録の対応者を先に）
- KMT のぶんの記録は `data.kmt9`（実施団体＝ `REG_9_PROVIDER`）で見分ける＝ UNJ などほかの団体の記録には触らない。一斉記録は一覧の上の［📥 KMTの日本語学習支援を一斉記録］＝ `reg9BulkFill()`（無い行だけ足す・`_reg9Merge()`）、記入フォームは `reg9FillRows()`
- 2026/11/27 に DB から 651名ぶん入れた（`updated_by`＝システム取込。案内 1,095行・定期面談 683行）。GLT の担当がいない企業（有限会社大一など6名）は実施担当者が空

#### 🌸 交流・日本語の案内（左メニュー【1. 支援】／画面キー `LS_KEY`＝`local_support`）＝ **いまは管理者だけ**
- 人材の**住居地**の市区町村の交流イベント・ボランティア・地域行事・日本語教室の情報を毎日自動で集め、人材ごとに案内メールを作って記録する。見られるかは **`_lsOn()` の1箇所**（全員に出すときはここだけ直す）
- 表は3つ＝ `local_info_sources`（情報源。`kind`＝rss／list／link、`support_type`＝exchange／japanese／both、`org_kind`＝city／intl／tourism／other。都道府県が空＝全員共通・市区町村が空＝都道府県全体。URL の `{YYYYMM}` は当月・翌月）／`local_info_items`（地域情報。`review`＝new 未確認／ok 掲載OK／ng 対象外）／`support_guide_mails`（送った案内の記録。**公開キーは select・insert だけ**＝ 直す・消すはできない）
- 集めるのは Edge Function **`local-info-crawl`**（AI なし・verify_jwt なし・全部読むのは5分に1回まで）。毎日 pg_cron から呼ぶ。キーワード・除外語は `app_settings.local_info_rules`（画面の ③ で直せる）、BCC は `local_support_bcc`
- 住居地 → 市区町村は **`_lsAreaOf()` の1箇所**（「神奈川横浜市」のような県の抜け・政令市・郡・名前に市町村が入る市を見る）。出してよい情報かは **`_lsItemLive()`**（対象外でない・終わっていない・開催日不明は見つけてから `LS_KEEP_DAYS` 日まで）
- 人材の【🌸 交流・日本語】タブ（`loadWorkerLocal`）＝ 情報を選ぶ → 文面は **`_lsComposeFill()` の1箇所** → ［📧 Gmailで作成］→ ［✅ 送信したので記録する］（`lsRecordSent`）。記録すると **11.（`data.kmt11`）／9.（`data.kmt9`）の記録簿にその日の行が入る**＝ `_lsAppendLedger()`（無ければ記録を作る・行の重なりは `_reg9Merge`）
- 所属機関の【🌸 交流・日本語】タブ（`loadCompanyLocal`）＝ 人材の住居地ごとに、いま案内できる情報と最後の案内日
- 案内の目安は `LS_GUIDE_MONTHS`（3か月）、数えはじめは `LS_COUNT_FROM`（2027-01-01＝ `REG_11_SYS_FROM` と同じ年）

#### 👤 4・7 の一覧の【担当者】【国籍】のしぼり込み

- **様式の定義に `staffNatFilter:<担当者の列のキー>` を書くだけ**（いまは 4・7＝ `explainer`）。担当者は一覧に出ている値（`cell()`）そのまま＝ 未記入の行も人材情報から入る名前でしぼれる、国籍は人材の `nationality`
- 選択欄は `regStaff_<no>` / `regNat_<no>`（＝ `ui.staff` / `ui.nat`）。選択肢はしぼる前の行から作る（`renderRegTaskList` の中の1箇所）

#### 📄 参考様式第５－１０号（支援委託契約書）の書類

- **条文は `REG_5_10_TASKS`（第１条の１〜11号）＋ `REG_5_10_SUB4`（４の（１）〜（６））の1箇所だけ**。
  入管庁の様式そのままの文言なので、勝手に要約しない
- 第１条11号の「●●分野」は入力欄 `field_name`（人材の `applicant_field` から自動反映）。
  **未記入のときは様式どおり `●●` のまま出す**
- 別紙の費用内訳は **`REG_5_10_ROWS`(10) 項＋合計**（様式どおり。1項につき「金額」「徴収時期」の2行）。
  徴収時期は `REG_FEE_TIMINGS`（随時／定期）で ☑ を出す
- **別紙に最初から入れる内容は `REG_5_10_BREAKDOWN_SEED` ＋ `REG_5_10_INIT_FEE` の1箇所だけ**
  - 項1（随時）＝全企業とも同じ金額（`REG_5_10_INIT_FEE`）／項2（定期）＝**その企業の委託料**（`fee_month`）
  - 入れるのは **空の欄だけ**（`reg510FillBreakdown(false)`）。手で直したものは開き直しても上書きしない。
    元に戻すのは［📥 既定の内容を入れ直す］＝ `reg510FillBreakdown(true)`
  - 呼ぶのは2か所（フォームを開いた最後／`onRegWorkerPick` で委託料が入ったあと）
- `rows` 型の列に **`multi:true`** を書くと textarea になり、改行がそのまま書類に出る（別紙の「名目」）
- 書類の合計欄は **定期／随時／合計（税別）の3行**（様式の記入例と同じ）
- **署名欄は「住所 → 会社名 → （甲/乙）代表者　㊞」の3段**を左右に並べる
  - 甲＝所属機関の `pref+city+address` と `rep_title+rep_name`（**引くのは `_regCoAddr()` / `_regCoRep()` の1箇所**）。
    この列は **`REG_COMPANY_SELECT_COLS` に明示で入れてある**（`fromFn` で組み立てるので自動では入らない）
  - 乙＝**`REG_ORG_INFO` の1箇所**（機関名 → 住所・代表者）。`reg510FillOrg()` が入れる。
    **手で書いたものは残す**（空のとき／ほかの機関の既定値のままのときだけ入れ替える）
- 🖋️ **乙の電子印は管理者だけ**。保存先は `app_settings.reg_org_seals`（機関名 → `{img, at, by}`、img は data URI）
  - `loadRegOrgSeals()` は**管理者以外では読み込まない**ので、画像が手元に届かない＝画面にも書類にも出ない
  - 出すのは `_regSealImgHtml()` の1箇所（管理者以外には空を返す）。設定は `openRegSealModal()`（`requireAdmin`）
  - ⚠️ これはアプリの中での制限。DBは公開キーで読めるつくりなので、
    **絶対に他の人の手に渡ってはいけない画像はここに置かない**

#### 📄 事前ガイダンスの確認書（5-9号 ／ no.4 ／ 表示も「4.」）

- 参考様式だが、**企業と人材の一覧＋書類生成を持つ独立した項目**（ほかの様式と同じ扱い）
- 本文は **`REG_5_9_ITEMS` の1箇所**（入管庁の様式そのまま。要約しない）
- 書類の見た目も様式どおり。部品は **`_reg59Cell` / `_reg59SessionsHtml` / `_reg59Label` の3つだけ**
  - 日付・時刻は「　年　月　日　時　分から　時　分まで」の**マス目**（空欄はそのまま空ける）
  - 実施日時は様式どおり **`REG_59_SESSION_ROWS`(3) 行**出す（入力が1件でも空行を2行足す）
  - 機関名・説明者は**表にしない**（見出し → 下線の上に中央ぞろえ）
- 自動で入るもの
  - 実施日時 … 年月日＝人材の `pre_guidance_date`／時刻＝**全員一律**（`REG_59_TIME_FROM`〜`REG_59_TIME_TO`）。
    入れるのは `reg59FillSession()` で、**空の欄だけ**（［📥 既定の内容を入れ直す］で入れ直せる）
  - 説明者 … **5-9号も5-8号も人材情報の【オリエンテーション実施担当】**（**`_regExplainerOf()` の1箇所**）。
    業務委託のメンバー（**`REG_DOC_OUTSOURCED`**＝レシカ・シスカ・リアン・チュオン・アウン）と空のときは、その企業のメイン→サブ担当のうち **GLTのユーザー**（`_regGltStaffOf()`。営業は入れない）。
    ⚠️ すでに業務委託のメンバーで保存した記録も、書類を作るとき（`_regDocData()`）に GLT の担当へ差し替える
  - 署名日 … `from:'pre_guidance_date'`（事前ガイダンス実施日と同じ）

#### 👤 書類の人材担当は人材の国籍に合わせる（`_regWorkerStaffOf()`）

- **決めるのは `_regWorkerStaffOf(w, co, pref)` の1箇所だけ**＝ ① 所属機関のメイン → サブ担当の GLT（`_regGltStaffOf()`）→ ② その人が人材と違う国籍の担当なら、メイン・サブの中の同じ国籍の担当 → いなければ **`REG_NAT_STAFF`**（国籍 → 担当の一覧）の先頭。国籍が一覧に無い人材は ① のまま
- `pref`（人材情報の【オリエンテーション実施担当】など）は、業務委託のメンバーでなく国籍も合っていればそのまま使う。名前くらべは `_regNameMatch()`（ユーザー名でもフルネームでも合う）
- 使うところ＝ 4・7 の説明者（`_regExplainerOf()`。書類を作るときは保存ずみの記録も `_regDocData()` でそろえる）／5 の入国の担当（空のとき＝ `fromStaff`）／6・8 の実施担当者／9 の KMT の行（`_reg9RowsOf` / `_reg9Summary`）／13 第５－５号の対応者（`_meetStaff55(co, members)`＝ 国籍が分かれれば「、」で並べる）
- 書類にはフルネーム（`_regApplyFullNames()`）。担当の顔ぶれが変わったら `REG_NAT_STAFF` だけ直す（フィリピン・ネパール・バングラデシュ＝ガイ）

#### 📄 生活オリエンテーションの確認書（5-8号 ／ no.7 ／ 表示も「7.」）

- **5-9号とまったく同じつくり**（企業と人材の一覧＋書類生成＋本人の電子署名）。
  書類を組み立てるのも `buildRegTaskDocHtml` の **`no === 4 || no === 7` の1箇所**で、
  部品（`_reg59Cell` / `_reg59SessionsHtml` / `_reg59Label`）も共用する。
  **見た目を直すときは両方に効くので、片方だけ直したいときは分岐を足すこと**
- 本文は **`REG_5_8_ITEMS` の1箇所**（入管庁の様式そのまま。要約しない）。
  タイトルは「生 活 オ リ エ ン テ ー シ ョ ン の 確 認 書」。
  **「また、４について〜」の一文は 5-9号だけ**（5-8号には出さない）
- 自動で入るもの
  - 実施日時 … 年月日＝人材の `orientation_date`／時刻＝**全員一律**
    （`REG_58_TIME_FROM`〜`REG_58_TIME_TO` ＝ 09:00〜18:00）。入れるのは `reg58FillSession()` で、
    **空の欄だけ**（［📥 既定の内容を入れ直す］で入れ直せる）。呼ぶのは
    `openRegTaskForm`（開いた最後）と `onRegWorkerPick`（人材を選んだあと）の2か所
  - 機関名・説明者・署名日は 5-9号と同じ（説明者＝`_regExplainerOf()`、署名日＝`orientation_date`）

#### 🧪 テストページ（4. 事前ガイダンス ／ 7. 生活オリエンテーション）

本番の人材にさわらずに、**記入 → ✍️ 署名リンク → ご本人の署名 → 📄 書類生成**まで
ひととおり試すためのもの。画面の見出しの下に紫の案内と2つのボタンが出る。

- **試せる様式は `REG_TEST_TASKS`（いまは `[4, 7]`）の1箇所だけ**。判定は `_regTestOn(no)`、
  案内を出すのは `_regTestBannerHtml(no)`（`buildRegSupportTaskScreen` の見出しの直後に1回）
- **使う人材は 🧪 テスト用の人材1名**（`TEST_WORKER_PREFIX`＝`【テスト】` で始まる行）。
  **🔁 更新決定のテストと同じ人材**を使う＝テスト用のデータを増やさない。
  引くのは **`_regTestWorker()` の1箇所**（`allWorkers` に無ければDBから1件だけ取り直す）
- 一覧では 🧪 の印が付く（`renderRegTaskList` の `entLink` の中。`_isTestWorker()` を通す）
- ［🧪 テストを始める］（`startRegTest`）… その様式のテスト用の記録があれば開き、無ければ
  人材を入れた新規の記入フォームを開く
- ［🔄 テストをやり直す］（`resetRegTest`）… **消すのは「その様式 × その人材」ぶんだけ**
  （`reg_sign_links` / `reg_doc_history` / `reg_support_records` を
  `?task_no=eq.<no>&worker_id=eq.<id>` で DELETE）。
  **ほかの様式・本番の人材には触らない**。消す前に確認を出す

#### 📄 相談記録書（5-4号 ／ no.10 ／ 表示も「10.」）

- **企業と人材の一覧＋書類生成**（`type:'worker'` の欄があるので一覧は人材ごと）
- **相談記録の行は面談記録（`company_meetings`）から作る**＝ `reg54FillRows(force)` の1箇所
  （相談受理日＝面談日／相談内容＝`memo`／対応結果＝`result_memo`／対応者＝`staff_name`）。
  氏名・性別・国籍・地域・生年月日・在留カード番号は**人材の基本情報**から入れる
  - 呼ぶのは2か所（`onRegWorkerPick` で人材を選んだとき／［📥 面談記録から入れ直す］）。
    **人材を選んだときは空のときだけ**入れる（手で直したものを消さない）
  - **定期面談・随時相談・その他を分けずに全部入れる**（所属機関の【面談記録】から入れても
    外国人材の【面談記録】から入れても同じ `company_meetings` なので、どちらもここに出る）。
    ⚠️ **`limit` を書かない**＝ `sbFetch` が最後まで読む（以前は `limit=50` で打ち切っていた）
  - 📝 **相談内容も対応結果も空の記録は入れない**（予定だけの枠が日付だけの行になって並ぶため）。
    **1件も書かれていないときだけ**、今までどおり日付のある記録を全部入れる（空にしない）
  - **項目名を頭に付けるのは `_reg54Content(m)` の1箇所だけ**＝ 随時相談は【随時相談】、
    その他は【電話】のように `kind_other` を出す。**定期面談には付けない**
    （いちばん件数が多く、全行が同じ印で埋まるため）
- **見出しの期間は `_reg54Period()` の1箇所**＝ 相談受理日の**いちばん早い月の1日 〜
  いちばん遅い月の末日**（様式の記入例が「1/30・2/1・3/5 → 1月1日から3月31日まで」なので月まるごと）。
  入れるのは `reg54FillPeriod()` で、あとから手で直せる
- 書類は様式どおり。**1ページ目が `REG_5_4_ROWS_P1`(4) 行、2ページ目が5〜`REG_5_4_ROWS_P2`(9) 行**
  （足りない行は空の枠のまま出す）。性別は「男・女」を出して入っているほうに○を付ける
- **「記載上の留意点」のページは `REG_5_4_NOTES` の1箇所**（★1＝相談受理日／★2＝対応結果）。
  ★は書類の見出しにも黄色で出す
- **用紙の向きは「横」が既定**（表が横に長いため）。決めるのは **`REG_DOC_ORIENT` の1箇所**
  （様式番号 → `landscape`）。Word・Excel・PDF・印刷のどれも同じ向きで出る
  - 出力設定の画面でその回だけ縦に変えられる。
    **向きが決まっている様式は、選んだ向きを `localStorage` に覚えない**
    （覚えると、ほかの様式まで横向きで開いてしまう）

#### 📄 定期面談報告書（5-5号・5-6号 ／ no.13）

- ⚠️ **記録は「所属機関 × 四半期」で1件**（人材ごとではない）。届出が四半期ごとで、
  1社ぶんをまとめて出す運用のため。`def.period:true` の様式はこれだけ
- **届出の四半期は `MEET_REPORT_QUARTERS` の1箇所**（暦の3か月区切り。
  面談記録の「年度（4月はじまり）」とは呼び方が違うだけで、区切る3か月は同じ）。
  保存してある文字（「第3四半期（7〜9月）」）→番号は **`_meetQOf()` の1箇所**
- **その四半期に在籍していた人材と区分（在職中／新規配属／退職）は
  `_meetReportWorkers()` の1箇所**。はじまり＝`joined_date`（無ければ `work_start_date`）、
  おわり＝`left_date`（無ければ `expected_leave_date` / `departure_date`）
  - ⚠️ **退職済みなのに退職日が空の人材は、対象に入れない**（いつ辞めたか分からないため。
    入れると過去の四半期すべてに出てしまう）。**足りない人材は `_meetReportNeedFix()` の1箇所**が出し、
    一覧の「対象人材」に ⚠️日付なし◯名 と付く。人材情報に退職日（または配属日）を入れれば出るようになる
- **面談事項（18項目）は `REG_MEET_GROUPS` の1箇所だけ**（入管庁の様式そのまま）。
  `w`＝5-5号の言い方（本人に聞く）／`s`＝5-6号の言い方（監督者に聞く）。
  **並びと数は同じ**なので、書類を作るときに `_regMeetItemText()` の1箇所で入れ替える
- **原則はすべて「問題（無）」＝ `MEET_NO_PROBLEM` の1箇所**。
  「有」にするのはその場で選び直したときだけ（有りのときは個別に手で対応する運用）
- 見出し・面談対象者の欄・記載要領のリンクの違いは **`REG_MEET_FORMS` の1箇所**。
  書類の下に出すリンクは `_regMeetLinksHtml()`（両方の様式ぶんを出す）
- **書類は面談日ごとに分けて出す**（`buildRegTaskDocHtml` の no===13 の1箇所）。
  その日の対象者が **1名なら氏名をそのまま／2名以上なら「別紙参照」＋別紙**（様式に1つしか
  氏名欄が無いため）。第５－６号（監督者用）も同じ日付でセットにする
- **別紙は「１号特定技能外国人支援対象者名簿」**（参考様式第４－３号 別紙と同じ形）＝
  氏名（ローマ字）・性別・生年月日・国籍地域・在留カード番号・住居地・支援実施状況
  - **記録に入っていない項目は人材情報から引く**（**`_meetMemberInfo(m)` の1箇所だけ**）。
    氏名と在留カード番号しか入っていない古い記録でも、開き直さずに正しく出る
  - 🧑 **人材を探すのは `_meetWorkerOfMember(o)` の1箇所だけ。**
    見る順番は **① `id` ② 在留カード番号 ③ その名前の人材が1人だけのときだけ名前**
    - ⚠️ **名前だけで探してはいけない。同姓同名が実際にいる**（8組）。
      > **過去の事故**: ［＋ 行を追加］で手で足した行は **氏名とカード番号しか持たない**
      > （`regAddRow` が `{}` を積むため）。`id` が無いので名前で探しており、
      > **同じ氏名の別人の生年月日・住居地が別紙に出ていた**（2026/09/03 に指摘された）
    - ⚠️ **見つからないときは空のまま返す**（別人の値を借りない）。
      空欄なら気づけるが、別人の値は気づけない
  - 📥 **保存のときに人材情報の中身を記録へ書き戻す**（**`_reg13FixMembers(d)` の1箇所**。
    `saveRegTaskRecord` の `no===13` から呼ぶ）＝ そのあとは人材が消えても・同姓同名が増えても、
    **記録だけで別紙が正しく出る**
  - ⚠️ 人材情報に当たらない行は、記入フォームに黄色の注意を出す
    （**`_reg13MemberWarnHtml()` の1箇所**。`regRenderRows` の末尾から呼ぶ）
  - 住居地は `workers.jp_address` ＋ 電話（`phone` → `cel_phone`）。
    読む列は `REG_WORKER_SELECT_COLS` に入れてある
- 🙋 **２① 対応者の氏名は複数書ける**（国籍ごとに担当が分かれている企業があるため。
  例: インドネシアとタイの人材がいる企業 → 「アヒュ、ガイ」）。
  **区切り方も、書類のフルネームにするのも `MEET_STAFF_SEP` / `_meetStaffFull()` の1箇所だけ**
  （書類では「・」でつなぐ）。⚠️ **空白では区切らない**（「神出　紘陽」のように氏名に空白が入る）
  - **支援実施状況の選択肢は `MEET_SUPPORT_STATUSES` の1箇所だけ**で、
    **既定は `MEET_SUPPORT_DEFAULT`（問題なし）**。「未実施の支援項目がある」は別のチェック
    （`MEET_UNIMPL_OPTS`）。どちらも記入フォームの【対象の外国人材】の行で変えられる
  - **別紙のページだけ横向きにする**（表が横に長いため）。囲むのは
    **`REG_DOC_LS_START` / `REG_DOC_LS_END` の印の1箇所だけ**で、出力ごとに置き換える
    | 出力 | やり方 |
    |---|---|
    | Word | `buildRegWordHtml()` が `WordSection2`（もう一方の向き）に切り替える |
    | 印刷・PDF | **名前つきページ**＝ `_regDocPrintHtml()` が `.reg-ls` の入れ物にし、`_regLsPrintCss()` が `@page ls{size:…}` ＋ `.reg-ls{page:ls;}` を出す |
    - ⚠️ **Excel だけは、ページごとに向きを変えられない**ので書類全体が
      `REG_DOC_ORIENT` / 出力設定で選んだ向きのまま出る。
      **no.13 の既定は Excel（`REG_DOC_FMT`）なので、別紙を横で出したいときは PDF か Word にする**
    - 印（`<!--REG_LS_...-->`）はコメントなので、置き換えない出力では**そのまま消える**
      （画面・Excel に文字として出ない）
- 自動で入るもの（**きまりは `REG_MEET_ROLES` の下の1かたまり**にまとめてある）
  - 対象の人材 … `reg13FillMembers()`（`_meetReportWorkers` の結果）
  - **面談日** … 面談記録があればその日。無ければ **`_meetAssignDates()` の1箇所**が
    「**四半期の最後の月の平日**」から割り当てる（足りなければ真ん中の月も使う）。
    **同じ担当者が同じ日に別の都道府県へ行かない**ように選ぶ（同じ都道府県なら同じ日に何社でも可）。
    並べ替えは年・四半期を種にしているので、**何度やっても同じ結果**になる
    - **`MEET_RANDOM_UNTIL`（2026年 第3四半期）までの四半期だけ**。それ以降は実際の記録の日を使う
    - 空いているぶんだけ入れ直すのは `autoMeetDateBulk()`（［🎲 空いている面談日を自動で入れる］）
    - **1社ぶんを引くときは `_meetAutoDateFor()` の1箇所**（その四半期の対象企業ぜんぶで計算してから
      1社を取り出す。1社だけで計算すると、まとめて作成したときと食い違う）。
      記入フォームを開いたときと書類を作るときの両方がこれを見るので、**空のままの記録でも同じ日が出る**
  - **①監督者の氏名及び役職**（5-6号）… **`_meetSvOf()` の1箇所**が氏名と役職を決める。上から順に
    ①`companies.supervisor_name` ／②`rep_name` ／③`contact_name`・`contact_persons[0]`。
    **役職はどれも無ければ `MEET_SV_TITLE_DEF`（代表取締役）**（③は `dept` があればそれ）。
    書類は「氏名　（役職）」に組み立てる（古い記録は氏名の欄に（役職）まで入っているので、そのときは足さない）。
    **代表者名が入っている企業が少ない**ので、担当者まで見る（223社中203社が埋まる）。所属部署は空でよい。
    **記録が空でも書類を作るときに所属機関から引き直す**（きまりを入れる前に作った記録のため）
  - **②① 対応者の氏名は様式ごとに違う。出し分けは `_meetStaff55()` / `_meetStaff56()` の2つだけ**
    - 第５－５号 … サブ担当（GLT）。サブが営業ならメイン（GLT）
    - 第５－６号 … メイン担当（営業）。メインがGLTならサブ（営業）。どちらもGLTならメインのまま
    - **書類にはフルネーム**で出す（`buildRegTaskDocHtml` の中で `fullNameOf()` を通すので、
      `REG_DOC_FULLNAME_KEYS` には入れない＝二重に変換しない）
  - 役職＝`MEET_STAFF_ROLE_DEF`（支援担当者）／役職名＝`MEET_STAFF_TITLE_DEF`（役職なし）／
    方式＝`MEET_METHOD_DEF`（対面。面談記録があればその実施方法）
  - **作成年月日＝面談日の `MEET_MADE_AFTER_DAYS`(14)日後の平日**（`_meetMadeDate()` の1箇所）。
    **面談実施者の氏名は、その様式の対応者と同じ**（欄は持たせていない）
  - 原則の値を入れるのは `reg13FillDefaults()`。**空の欄だけ**に入れる
- **📅 面談日をまとめて入れる画面は `openMeetDateBulk(no)` の1箇所**
  （その四半期の記録を企業一覧の形で並べ、面談日・実施方法・対応者を入れて `saveMeetDateBulk()` が
  **直した企業ぶんだけ**書く）。**面談日を入れると、人ごとの面談日が空の人にも同じ日を入れる**
  （別紙にそのまま出るように）。まだ作られていない企業があるときは件数と［まとめて作成する］を出す
- **⚠️ 日付が足りない人材を直す画面は `openMeetDateFix(companyId)` の1箇所**
  （企業ごとに並べて配属日・退職日を入れ、`saveMeetDateFix()` が**直した欄だけ**を workers に書く）。
  入口は2つ＝画面の［⚠️ 日付が足りない人材］（全体）と、一覧の「⚠️日付なし◯名」（その企業だけ）
- **［📥 この四半期をまとめて作成］は `reg13BulkCreate()` の1箇所**。
  その四半期に在籍していた人材がいる企業ぶんを一度に作る。**すでにある記録には触らない**
  （過去の四半期をそろえるための入口）
- **出力の既定は Excel**（様式が Excel のため）。決めるのは **`REG_DOC_FMT` の1箇所**
  （`REG_DOC_ORIENT` と同じつくり。**選んだ形式は `localStorage` に覚えない**＝ほかの様式に移らない）
- ４ 基準不適合等への対応は「あったときだけ書く」欄なので、
  **⑥が「なし」のときは黄色くしない**
- 選択欄に `on:'関数()'` を書くと、選び直したときにその関数を呼べる

#### 📄 作成済みの書類（生成履歴 ／ `reg_doc_history`）

- 書類を作れる様式（`def.doc` があるもの）の画面は **📝 記録の一覧 ／ 📄 作成済みの書類** の2タブ。
  切り替えは `setRegView(no, 'list'|'docs')`、いま見ているほうは `_regViewOf(no)`
- 出力設定のフッターのボタンは2つ＝ **［📄 書類生成のみ］／［💾 書類生成＋履歴保存］**。
  どちらも `regRunDocExport(saveHistory)` の1箇所を通り、**どちらも `_regSaveDocHistory()` で一覧に1行残す**
  （いつ・だれが出したか）。違いはドライブに入れるかどうかだけ
  - ［📄 書類生成のみ］の行は **`reg_doc_history.output_only = true`**（ドライブには入れない）。
    一覧では「📄 生成のみ」と出し、`_regDocNeedsRemake()` の ⚠️［作り直す］は出さない。トーストも出さない
- 🖨️ **印刷・PDFでブラウザが刷り込む「日時・書類名・URL・ページ数」は出さない。やるのは `printNoBrowserHead(html, 余白)` の1箇所だけ**
  （履歴書の `printResume` と記録簿の `buildRegPrintHtml` がここを通す）。
  `@page` の余白を0にして置き場をなくし、余白は**ページごとにくり返す表の thead / tfoot（上下）と body の左右の padding** で作る
  - ⚠️ **body の padding だけにしないこと**＝ 2ページ目以降の上下の余白が消える
  - 名前つきページ（`@page ls`＝5-5号の別紙の横向き）も表の中で効くことを確かめてある
  - **いつ・だれが出したかは紙に出さず、【📄 作成済みの書類】の一覧に残す**
- **履歴を残せる様式かどうかは `_regDocHistoryOn(no)` の1箇所**
  （`REG_DOC_HISTORY_TASKS` が `null` のあいだは `def.doc` があるものすべて）
- **「何年何期分か」を作るのは `_regDocPeriodLabel(no, d)` の1箇所**＝
  年＋四半期（no.13）→ 対象年月（no.15）→ 記録の主な日付、の順に見る
- 残すのは `reg_doc_history`（様式番号・記録id・企業／人材・対象期間・形式／用紙／向き・
  ファイル名・**Driveのリンク（`file_url`）**・生成日時・生成した人）
- **実ファイルは Google ドライブに入れる**（チャットの添付・領収書と同じ GAS 経由）。
  **置き場は `REG_DOC_DRIVE_URL` の1箇所だけ**、入れるのは `_regUploadDocToDrive()` の1箇所だけ
  - 📁 **［保存先フォルダー］のボタンを出す様式は `REG_DOC_FOLDER_TASK`（13）の1箇所だけ**＝
    **13. 定期面談報告書のメインページ**（画面のいちばん上のボタン行）。
    フォルダーは全様式ぶんで1つなので、各様式の【📄 作成済みの書類】には置かない
  - **どの形で残すかは `REG_DOC_SAVE_KIND` の1箇所**（拡張子・MIME・中身の作り方）＝
    Excel は `.xls`、**それ以外は `.doc`（Word）**
    - ⚠️ PDF・印刷はブラウザの印刷ダイアログが作るので、こちらでファイルを取り出せない。
      **`.html` で入れてはいけない**（ドライブのプレビューがHTMLのソースをそのまま出す。実際に出た）。
      Word なら中身がそのまま見え、開いてPDFにもできる
  - 印刷・PDF用のHTMLは **`buildRegPrintHtml()` の1箇所**（画面の印刷に使う）
  - **Driveに入らなくても履歴は残す**（`file_url` が空になるだけ）。黙って消えないようトーストで知らせる
  - 一覧・記入フォームの**ファイル名を押すと開く**。作るのは `_regDocFileLink(r)` の1箇所
  - ⚠️ **ドライブのURLは `driveFileViewUrl()` を必ず通す（直すのはこの1箇所だけ）。**
    `.doc` / `.xls` を入れると `docs.google.com/document/d/<id>/edit?…rtpof=true` が返ることがあり、
    これは**Googleドキュメントの編集画面**のURLなので、中身が変換されていない生のファイルは
    「現在、ファイルを開くことができません。」になる（実際になった）。
    `drive.google.com/file/d/<id>/view` に直せば開ける。入れたときと出すときの両方で通すので、
    すでに入っている古い記録もそのまま開ける
  - **作り直したほうがよい行かは `_regDocNeedsRemake(r)` の1箇所**
    （ドライブに入っていない／`.html` で入っている古いぶん）。⚠️ を付けて［📄 作り直す］を出す
- 一覧は `renderRegDocHistory(no)`（検索は `regDocQ_<no>`）。行を押すと元の記録が開き
  （`regDocHistoryOpen`）、🗑 は**論理削除**（`is_deleted`）
- **記入フォームの中にも「📄 この記録で作成済みの書類」を出す**（`renderRegDocRecPanel()`。
  いま開いているフォームは `_regDocRecFor` の1箇所に持つ）。**見るのは同じ `_regDocHist`** なので
  一覧と必ず同じ内容になる。**保存前（新規）のときは出さない**（記録に結び付けられないため）
- 読み込みは `loadRegDocHistory(no)`。`loadRegTaskRecords(no)` の先頭から呼ぶので、
  画面を開けばタブの件数までそろう

#### 👁 書類のプレビュー（ダウンロードしない）

- **書類に流し込む中身を作るのは `_regDocData(no, id)` の1箇所だけ**。
  出力（`openRegDocExport` → `regRunDocExport`）もプレビュー（`regDocPreview`）も同じものを見るので、
  **画面で見たものと出したものが必ず同じ**になる
  - ⚠️ 記録の `data` は**必ずコピーしてから使う**（書類用の書き替え＝フルネーム・署名画像が
    記録に残ってしまうため）。`sign:true` の様式は `_regSignOf()` から署名画像を `_sign_img` に載せる
- **見せるのは `regDocPreview(no, id)` の1箇所**。`buildRegTaskDocHtml(no, d)` を
  `#regDocPreviewBody` に描いて、A4風の白い紙面（縦780px／横1000px）に出す。
  **z-index は 10070**（出力設定のモーダルより上）。フッターから［🖨️ 書類を出力］でそのまま出力へ進める
- 入口は3か所＝ **【📝 記録の一覧】の各行**（🖨️書類の左）／
  **【📄 作成済みの書類】の各行**（`r.record_id` があるとき）／
  **記入フォームの中の「この記録で作成済みの書類」**
- ⚠️ **これが要る理由**: ドライブに入れている `.doc` は**中身がHTMLのWordファイル**なので、
  Wordでは開けるが**ドライブのプレビューでは開けない**（「ファイルをプレビューできませんでした」）。
  GASは変えられないので、**同じ中身をアプリの中で組み立てて見せる**ことにした

#### 📜 委任状（オンライン申請の代理 ／ no.16）

- **所属機関ごとに1件**。委任者＝その企業（機関名・所在地・代表者の氏名・連絡先を
  `reg16FillDefaults()` が所属機関から入れる）、受任者＝**`POA_AGENT` の1箇所**
- **本文は `POA_GROUPS` / `POA_LEAD` の1箇所**（これまで Excel で作っていたひな形と同じ文言）
- 一覧は **`def.poaOnly` が付いているので「委任状が必要な企業だけ」に絞れる**（既定はON）。
  必要かどうかは **`companies.needs_poa`**（過去の資料の「委任状がいるところ」から取り込み済み）

#### ✍️ 本人の電子署名（`sign:true` の様式）

- 実体は **`reg_sign_links`**。1記録＝1リンクで、`record_id` で結び付ける
- **`#regsign=<token>` でログインなしに開ける**（`initLogin` の先頭で分岐）
- 署名の画像（data URI）は**リンクの行だけ**に持つ。`reg_support_records` は書き替えない
  （外に出るページが触るのは自分の1行だけになる）
- 書類に載せるのは `openRegDocExport` で `d._sign_img` に入れるところの1箇所。
  一覧の ✍️署名済み／⏳署名待ち は `_regSignOf(record.id)` を見る
- **署名ページに出す確認事項は `REG_SIGN_ITEMS` の1箇所**（`{4:REG_5_9_ITEMS, 7:REG_5_8_ITEMS}`）。
  `link.task_no` で選ぶ。**`sign:true` の様式を足したらここにも足すこと**
  （足さないと、別の様式の確認事項が出たまま署名させてしまう。実際に出た）
- ✍️ **署名は全画面の「署名の画面」で書く**（大房の署名書類と同じ考え方）。ページには先に「署名のしかた（日本語・英語）」を出す（`_regSignHowHtml()`）。
  **文言は `REG_SIGN_HOW` の1箇所だけ**（例の名前は `REG_SIGN_NAME_EX`）
  - ［✍️ 署名する］＝ `openRegSignFull()`。Android などは全画面＋横向きに固定を試す（できなければ何もしない）。
    **スマホを縦に持っているあいだは「横向きにしてください」を出す＝ 判定は `_regSignPortrait()` の1箇所**（［このまま縦で書く］で消せる）
  - 線は 0〜1 の割合で `_regSignStrokes` に持つ＝ 向きを変えて枠の大きさが変わっても `_regSignLayout()` が描き直す（消えない）。pointer イベントなのでマウスも指も同じ
  - ［✅ この署名で決定］＝ `regSignDecide()` → **送る画像は線のまわりだけ切り取る（`_regSignExport()`。背景は透明）**＝ 書類（高さ34px）で名前が小さくならない。
    決めた画像は `_regSignImg`、ページのプレビューは `_regSignRenderPreview()`（決めるまで［✅ 送信する］は押せない）
  - 発行ずみのリンクもページが同じ関数で開くので、そのまま新しい画面になる（署名ずみのリンクは今までどおり「ありがとうございました」）
- 🖼 **記録の一覧の【本人の署名】の欄（`sign:true` の様式だけ・状態の右）＝ 届いた署名の画像を小さく出す＝ `_regSignThumbHtml(recordId)` の1箇所**。
  押すと `regSignView()` が白地にのせて `openImgView()` で大きく出す（署名は背景が透明で、拡大の画面は暗いため）。画像は `_regSignLinks`（`select=*`）にもう入っているので取り直さない
- **`sign:true` の様式には3つめのタブ【✍️ 署名リンク】が出る**
  （`regPanel_signs_<no>` ／ `renderRegSignList(no)`）。1行で
  **① リンクの発行（いつ・だれが）→ ② ご本人の回答（署名の画像と日時）→ ③ 回答のあとに作った書類**
  まで追える。行を押すとその記録が開く
  - **状態を決めるのは `_regSignState(l)` の1箇所**（`REG_SIGN_STATES` ＝ 署名済み／署名待ち／無効）。
    タブの数字は**署名待ちの件数**
  - **「回答後の書類」は `_regSignDocs(no, l)` の1箇所**＝ その記録の `reg_doc_history` のうち、
    **`signed_at` 以降に作ったものだけ**（署名前に作ったぶんは数えない）。
    ［📄 書類］を押すと出力設定が開くので、署名入りで作り直して履歴に残せる
  - 元データは `reg_sign_links` と `reg_doc_history` の2つだけ。
    リンクを出す・止めるたび（`createRegSignLink` / `closeRegSignLink`）と
    書類の履歴を読み直すたびに描き直す

#### 🧾 支援経費収支記録簿（no.15 ／ 表示も「15.」）

- **所属機関 × 対象年月で1枚**（`type:'company'` の欄があるので一覧は企業ごと）
- **収支区分の選択肢は `REG_IE_KINDS` の1箇所だけ**（1つめが収入・2つめが支出）。
  `rows` 型の列に `opts` を書くと選択式になる（`regRenderRows` の1箇所）
- **合計は入力させない＝行から計算する。数えるのは `_regIeTotals()` の1箇所**
  （収入計・支出計・差引。一覧の「差引（円）」も書類の「合計」も同じものを見る）。
  **合計＝収入−支出**で、内訳（収入計／支出計）は書類の注記に出す
- 📥 **自動で入る行を作るのは `_reg15AutoRows(coId, ym)` の1箇所だけ**＝ 収入＝ 売上管理の `REG_15_IN_ITEMS`（支援委託費だけ。税込・取り消し済みは除く・枝番の企業は `feeParentNo()` で親とまとめる）／
  支出＝ カード決済報告（`uses` にその企業。何社かで使ったら社数で割る）。⚠️ **立替費用（立替管理・売上の【立替費用】）は収入にも支出にも入れない**（そう頼まれた）。
  所属機関・対象年月を選ぶと、行が空のときだけ `reg15FillRows(false)` が入れる（`onRegCompanyPick` と対象年月の `on`）。［📥 入れ直す］＝ `reg15FillRows(true)`＝ 自動の行（`_auto:1`）だけ作り直し、手で足した行は残す
  - 🗓 **1枚＝ 所属機関 × 四半期**（`year` ＋ `quarter`＝定期面談報告書と同じ `MEET_REPORT_QUARTERS` の言い方。2026/11/29 に月ごとから変えた）。対象期間の見た目は `_reg15PeriodText()`、3か月の YYYY-MM は `_reg15Months()` の1箇所。前の月ごとの記録（`ym`）もそのまま読める
  - 🚗 **訪問のガソリン代（支出）は `_reg15GasRows()` の1箇所だけ**＝ 実際の給油額ではなく **訪問1回 ＝ 片道 km × 2 × `GAS_YEN_PER_KM`(20円)**（車・ガソリンカードが何台もあるため）。
    訪問＝ 面談記録の【訪問】／実施方法が空の【定期面談】（`_reg15GasVisitMtg()`。⚠️ 記録の実施方法は書き替えない）＋ 人材の配属日（配属には毎回行く）。同じ企業・同じ日は1回、先の日付は入れない。
    対象は **`companies.visit_by_car`（車で訪問）で `visit_km`（KMTからの片道 km）が入っている企業だけ**（2026/11/29 に 関東1都6県・山梨・静岡・長野＋164・165・181 の157社に印を付けた）。
    設定は 15. の画面の［🚗 訪問のガソリン代の設定］＝ `openGasSettings()`（車のチェック・km をその場で保存＝ `_gasSave()`）。距離の自動計算は **`_gasRouteKm()` の1箇所**＝ 国土地理院の住所検索 → OSRM の道のり（どちらもキーなし。`visit_km_src`＝auto／manual）
  - 📥 **2026/11/29 に 2026年1月〜11月ぶんを DB からまとめて作った**（四半期ごとに 528件・`updated_by`＝システム取込）。1件＝ 企業（枝番は親にまとめた代表の企業）× 四半期、収入か支出が1行でもあるところだけ。担当者＝メイン担当、登録支援機関名＝請求法人（一般社団法人KMT 以外は株式会社KMT）
- 対象年月の見た目（`2026-08` →「2026年8月」）は **`_regYmText()` の1箇所**
- 書類は様式そのまま。行が少なくても `REG_IE_MIN_ROWS`(15) 行ぶんの空の枠を出す（手書きで足せるように）

#### 🤝 外国人材の【その他支援】タブ（基本情報のとなり）

- 出すのは **`WORKER_OTHER_TASKS` の1箇所**（住居確保・生活契約支援＝no.6／関係機関同行等支援＝no.8／
  日本語学習支援＝no.9／日本人との交流促進支援＝no.11／転職支援＝no.12。
  `label` が見出し、`no` が記録簿の番号）。**タブの上の案内文もここから作る**（ベタ書きしない）
- **入力する項目は記録簿と同じ**＝ `REG_FORM_DEFS` が唯一の元。項目を足すときは記録簿の定義だけを直す
- **記録の実体も同じ `reg_support_records`**（別テーブルを作らない）。
  人材から入れても記録簿から入れても同じ行なので、どちらで直しても両方に出る
- 📥 **保存した記録が無くても、人材情報・定型文から自動で入る内容があれば点線の枠でそのまま出す**（`renderWorkerOtherSupport` の中）。
  中身を作るのは **`_regAutoData(no, w)` の1箇所だけ**（記録簿の［📥 人材情報から一括反映］も同じものを通す）。
  ［💾 この内容で記録する］＝ `saveWorkerOtherAuto(no)`（その様式の記録がもう1件でもあれば作らない）
  > ⚠️ 以前は記録0件だと「まだ記録がありません」と出るのに、［＋ 記入］を開くと住居住所・保証人契約などが入っていて、「入っているのに記録が無い」に見えていた
- 記入・編集は記録簿と同じ `openRegTaskForm()` を開く（入力欄を二重に持たない）。
  保存・削除のあとの読み直しは `_regAfterChange()` の1箇所（開いているほうを取り直す）
- 記録を2か所から開くので、`_regFindRec()` が記録簿の読み込み分と人材タブの読み込み分の両方から引く

#### 担当者名の既定値（所属機関のメイン担当）

- フィールド定義に `fromCo` を書くと、**人材情報が空のときだけ**その人材の所属機関の欄を使う
  （出入国送迎記録簿の「実施担当者の氏名・役職（入国）」＝ `companies.main_staff`）。
  値を決めるのは `_regFillValue()` の1箇所、注記は `_regFillNote()` の1箇所
- 🧑 **フルネームで入れたいときは `fromFn` に `fullNameOf()` を通す**
  （住居確保・生活契約支援記録簿（no.6）の「実施担当者氏名・役職」＝
  `fromFn:(w, co) => fullNameOf(co?.main_staff)`）。
  所属機関の担当欄は「白井」のように**名字だけ**のことがあるが、`_userByName()` が1人に絞れるときだけ拾う。
  ⚠️ `fullNameOf()` は**フルネームを渡しても同じ値を返す**ので、`REG_DOC_FULLNAME_KEYS` に入っている欄
  （`staff` など）に使っても二重変換にはならない
- **一覧の「人材情報あり」の印と［📥 一括反映］の対象は、人材自身に値があるときだけ**
  （メイン担当まで数えると、担当者がいる企業の人材が全員そうなってしまう）

### 📍 住所（所属機関の本社所在地・就業場所）

- **入力欄は「郵便番号」と「住所」の2つだけ**（都道府県・市区町村・番地には分けない）。
  分けても正しく入っていることがほとんど無く、出張の行き先を調べるときに何度もコピーが要ったため
- **DBは今までどおり `pref` / `city` / `address` の3列**。ただし `pref` と `city` は
  **住所の文字列から自動で切り出した「おまけ」**で、手では入れない
  （一覧の都道府県の絞り込み・並べ替え・面談日の都道府県判定が今までどおり効くようにするため）
  - 切り出すのは **`splitAddress(addr)` の1箇所だけ**（`_addrPref()` と既存の `_prefCity()` を使う）。
    `address` には**都道府県から建物名まで全文**を入れる
  - 読むのは **`joinAddress(o)` の1箇所だけ**。`address` が都道府県で始まっていればそれが全文、
    始まっていなければ旧データなので `pref + city + address` をつなぐ。
    **`[co.pref, co.city, co.address].join('')` と書かない**（新形式で都道府県が二重になる）
  - 移行は不要。開いて保存すればその企業だけ1本にそろう
- **Googleマップのリンクは `_addrMapHtml(v)` の1箇所**。出すのは
  `isMappableAddress()` が true のとき（都道府県＋市区町村があり、そのあとに番地が続く）だけで、
  足りないときは「都道府県から市区町村・番地まで入れると地図のリンクが出ます」と出す
  - リンクは2つ＝ 🗺️ Googleマップで開く（`mapsUrl`）／🚗 KMTからの経路（`mapsRouteUrl`）。
    **経路の出発地＝KMTの本社は `KMT_OFFICE_ADDRESS` の1箇所だけ**
    （いまは `東京都大田区蒲田5-11-10 FUNDES蒲田8階`。**移転したらここだけ直せば全部の経路が変わる**）
  - 描き直すのは `updateAddrMap(id)`（本社・就業場所）と `updateAddrMapEl(el)`（追加の就業場所。
    id を振れないので入力欄の隣の `.addr-map` を見る）

### 🏢 提携先登録支援機関の詳細（2タブ）

| タブ | 中身 | 保存 |
|---|---|---|
| 🏢 提携先情報 | 登録した項目をその場で直せる入力欄 | `saveIntroRegOrg`（フッターの💾保存） |
| 🔖 求人・コード管理 | コード管理（最後に使ったコード・次の候補・重複）＋そのコードの求人一覧 | 読むだけ |

- 🟢 **ステータス（🟢 アクティブ／📦 過去）は `intro_reg_orgs.status`**（既定・空はアクティブ。2026/10/06 に全57件をアクティブで入れた）。
  **選択肢・色は `IRO_STATUSES` の1箇所だけ**、値を読むのは **`_iroStatusOf(o)` の1箇所だけ**。
  【提携先情報】のいちばん上の欄（`intro_reg_org_fields` に `status`・sort_order 5 で入れてある）で切り替える＝ **空にはできない**（保存で必ず値を入れる）。
  一覧の上のタブ（🟢 アクティブ／📦 過去／🗂 すべて）は `_iroListBucket`（`setIroListBucket()`）で、**既定はアクティブ**。
  件数は検索・絞り込みのあとで数える。⚠️ 求人の登録支援機関検索・決定報告の提携先ピッカーは**ステータスでしぼっていない**（過去の提携先も選べる）
- **項目の一覧は `IRO_FIELD_SEED` の1箇所**（ラベル・並び・入力の種類 `ftype`）。
  ラベルと並びは `intro_reg_org_fields` テーブルにも入れて、管理者が変えられるようにしてある
  （初回アクセス時に自動投入）。`col` が保存先
- `ftype` は text / textarea / url / select / multi / contacts / fstaff / request
  - `multi`（区分・主な職種）… 複数選択。値は「、」でつないで既存のテキスト列に入れる。
    もともと入っている値で選択肢に無いものは「その他（記入）」の欄に残す（`_iroSplit` / `_iroMultiValue`）
  - `contacts`（担当者）… 1名ずつ（担当者名・メール・電話・その他連絡ツール）を
    `intro_reg_orgs.contacts`（jsonb）へ。**contacts が空のときは `contact_name` を1名ずつに分けて出す**。
    保存時は一覧・検索用に `contact_name` にも名前を並べて書く
  - `fstaff`（外国籍スタッフ情報）… `foreign_staff`（jsonb `{count, memo, list:[{name,nationality,contact}]}`）。
    **「外国籍スタッフ在籍＝あり」のときだけ出す**（`onIroForeignChange`）。
    前のデータの「有／無／確認中」は `_iroForeignNorm()` が あり／なし／要確認 に読み替える
  - `request`（依頼内容）… 選択（`request_type`）＋費用の記入欄（`request_fee`）
- **担当者・外国籍スタッフの行を足すときは、その欄だけ描き直す**
  （`_iroRenderContacts` / `_iroRenderFstaff`）。タブ全体を描き直すと、
  ほかの欄の入力中の値が消える（実際に消えた）
- **既存の列（`IRO_BASE_COLS`）はそのまま、あとから足した項目は `intro_reg_orgs.extra`（jsonb）** に入る。
  値を読むのは `_iroValue()` の1箇所
- **項目名の変更・追加・削除は管理者だけ**（`requireAdmin()`）。「⚙️ 項目を編集」を押すと
  各項目に［✏️ 名前］［🗑］が出る。**削除は行を消さず `is_active=false`**（入力済みの内容を残すため）
- 保存すると `updated_at` / `updated_by` を書き、`renderSaveMeta('sm_iro', …)` で
  「✓ 最終更新 日時（ユーザー名）」を出す

### 🗓️ 社内の年間カレンダー（社内の一番下）

- 実体は **`company_calendars`**（**1年度＝1行**。年度は4月はじまり）。
  `fy` / `target_hours`（目標労働時間/日）/ `std_hours`（所定労働時間/日）/
  `days`（日付ごとの区分）/ `holidays`（◇祝日）/ `birthdays`（🎂 誕生月）
- **日の区分は `CAL_DAY_KINDS` の1箇所だけ**（勤務日／休日／祝日／特別休暇）。
  **休みとして数えるのは `CAL_OFF_KINDS` の1箇所**（所定労働日数から引くもの）
- **集計は `_calMonthStats()` の1箇所だけ**＝
  所定労働日数＝その月の日数 − 休みの日数／月間最低労働時間＝×目標時間／月間総労働時間＝×所定時間。
  年間休日（上期4〜9月／下期10〜3月／合計）は `_calHalfStats()`
- **直せるのは管理者だけ**（`_calCanEdit()` ＝ `isAdminUser()`／保存は `requireAdmin()`）。
  管理者以外は見るだけ（日付を押しても変わらない・保存ボタンも出ない）
  - 日付を押すと **勤務日 → 休日 → 祝日 → 特別休暇** の順に変わる（`calCycleDay`）
  - ［📅 土日を休日にする］は**まだ何も入っていない土日だけ**を休日にする（祝日・特別休暇は触らない）
  - ◇祝日を足すと**その日は自動で「祝日」の色になる**（2か所で直さなくていいように）
- **保存は upsert（`on_conflict=fy`）**。画面の操作はその場では書かず、［💾 保存］でまとめて入れる
- 印刷は A4縦（`printCompanyCalendar`）。ボタン・入力欄は落としてから出す

### 🖨️ 社内書類生成（社内 → 🖨️ 社内書類生成 ／ 画面キー `DOC_GEN_SCREEN_KEY`＝`doc_gen`）

- 書類を作る道具をいくつも入れる入れ物。**道具の一覧は `DOC_GEN_TOOLS` の1箇所だけ**
  （`k` / `l` / `build` / `init`。左の一覧に絵文字は付けない）。左の縦のメニュー（1. 2. …の番号は並び順から振る）と中身が同時に追従する。
  いまは **1. 🏷️ ラベル作成 ／ 2. 📜 職業紹介の契約書**
- 🏷️ **ラベル作成**＝ A4・2列×6段＝12枠の宛名ラベル（〒郵便番号／住所／企業名＋担当者名（任意）／TEL）。企業と人材の2カテゴリー
  - **用紙の寸法は `LABEL_SHEET` の1箇所だけ**（mm。いまは一般的な A4 12面＝1枠 86.4×42.3mm・上下 21.5mm・左右 18.6mm）。
    用紙を変えるときはここだけ直す
  - 1枠の中身は **`_lblInnerHtml()`**、用紙1枚は **`_lblSheetHtml(screen)`**、見た目は **`_lblCss()`** の1箇所ずつ＝
    画面のプレビューと印刷が必ず同じになる
  - 企業を選ぶと **住所の候補（`_lblAddrOpts()`＝本社・就業場所・追加の就業場所）**と
    **担当者の候補（`_lblPersonOpts()`＝`contact_persons`・`contact_name`・代表者）**を出す。
    **2つ以上あるときは選ぶまで入れられない**（`placeLabel()` が止める）。1つだけなら自動で選ぶ
  - 担当者を入れると「様」、入れないと企業名に「御中」（敬称はその場で選び直せる）。「さん」「様」は名前から落とす
  - 企業は **専用に読む**（`LABEL_CO_COLS`）＝ `allCompanies` は軽いSELECTのことがあるため
  - 枠を押すとその枠に入れる（使いかけのラベル用紙に使える）。入っている枠を押すと内容を④に読み込んで直せる
  - 12枠の中身は `localStorage`（`kmt_label_slots_<user_id>`）に覚える（この端末・このユーザーだけ）。作業中の枠はDBに書かない
  - 📄 **ページはいくつでも足せる**＝ 枠は**1本の配列 `_lblSlots`**（12枠＝`LABEL_N` ずつ1ページ。p ページ目は `p*12`〜`p*12+11`）。
    ページ数は `_lblPageCount()`、長さを12の倍数にそろえるのは **`_lblPadPages()` の1箇所**、いま見ているページは `_lblPage`。
    ページのボタン（📄 1 12/12 ／［＋ ページを追加］／［🗑 このページを消す］）は `_lblRenderPageBar()`
    - **12枠がうまると次のページを自動で足す**（`placeLabel()` の最後）。枚数は `LABEL_MAX_COPIES`（10ページぶん）まで
    - 枠の言い方（「2ページ 3番」）は `_lblSlotName()` の1箇所。ページを消すとうしろが前に詰まる（`lblDelPage()`。1ページ目だけのときは消せない）
    - **印刷・作成履歴の見本は入っているページだけ**（`_lblFilledPages()` → `_lblSheetsHtml()`）。1ページ＝1枚で `break-after:page`
  - 🏢／👤 **入力のカテゴリーは `LABEL_KINDS` の1箇所だけ**（`co`＝企業ラベル／`wk`＝人材ラベル。見出し・検索の案内・
    「企業名／氏名」の欄名・既定の敬称）。いま選んでいるのは `_lblKind`、切り替えは `setLblKind()`
    - **1枠ごとに `kind` を持つ**ので、同じ用紙に企業と人材を混ぜられる（`kind` の無い古い枠は企業＝`_lblKindOf()`）。
      入っている枠を押すと、その枠のカテゴリーに切り替わって④に読み込む
    - 人材は **専用に読む**（`LABEL_WK_COLS`）。住所の候補は **`_lblWkAddrOpts()` の1箇所**＝
      日本住所（現住所 → `jp_addresses` の前の住所）→ 在留カードの送付先 → 🏢 所属機関（気付）
      （気付は「企業名　気付」＋「氏名 様」の2行）。人材の住所には郵便番号の列が無いので、
      **住所の頭の〒を分けるのは `_lblSplitZip()` の1箇所**。人材では③ 担当者は出さない
  - 🖨️ **印刷は ［印刷のみ］／［印刷＋履歴保存］ を選ぶ**（`_lblAskPrint()` の1箇所。作成履歴の［もう一度印刷］も同じ）。
    ⚠️ **窓は先に開いてから履歴を書く**（保存を待ってから開くとポップアップを止められる）
  - 📜 **作成履歴は `label_print_log`**（作成者・日時・枚数（企業／人材）・宛名のまとめ `summary`・12枠の中身 `slots`・枠線）。
    **書くのは `_lblSaveLog()` の1箇所だけ**、まとめは `_lblSummary()`、数え方は `_lblTally()`（画面の件数と同じ）。
    一覧は `openLabelHistory()`、1件の見本は `openLabelHistItem()`＝［📥 この内容を読み込む］（`lblHistLoad`）／
    ［🖨️ もう一度印刷］（`lblHistReprint`）。ログなので削除は付けていない（`is_deleted` も無い）
    - 🏷️ **タイトル（任意）は `label_print_log.title`**（＋ `title_by` / `title_at`）。印刷のダイアログの欄（`_lblTitleDraft`）で付けて
      ［印刷＋履歴保存］で一緒に入る／あとから一覧・見本の［✏️］で付け直す＝ **書き替えるのは `lblHistEditTitle()` の1箇所だけ**、
      見た目は `_lblTitleHtml()` の1箇所。長さは `LABEL_TITLE_MAX`。検索にも効く。もう一度印刷するときは前のタイトルが入った状態で開く
  - ✏️ **見本（`#lblOnePrev`）は contenteditable**＝ 直した中身は `_lblDraft.html` に入り、枠にもそのまま入る
    （`_lblInnerHtml()` は `html` があればそれを出す）。**残してよいものは `_lblCleanHtml()` の1箇所だけ**
    （div/span/br/b と `lb-` の class だけ。貼り付けは文字だけ）。④の欄・住所・担当者を選び直すと `html` を消して作り直す。
    ⚠️ **打っている最中は見本を描き直さない**（`_lblRenderOne()` は見本にフォーカスがあると飛ばす。作り直すときは `force`）
  - 印刷は `printLabels()` → `_lblAskPrint()`。⚠️ **`@page` の余白は 0**（ブラウザが日時・URLを刷り込まない／位置が用紙の寸法どおりになる）。
    印刷するときは倍率100%で

- 🗂 **道具の選び方は左の縦のメニュー**（`#docGenTabs`。左メニューの見出しと同じく「1. 🏷️ ラベル作成 ／ 2. 📜 職業紹介の契約書」）。
  900px 以下だけ上に横並び。番号は `DOC_GEN_TOOLS` の並び順から振る
- 📄 **2. 委任契約書 ／ 3. 取引基本契約書（大房）**＝ 渡されたWordの原本のとおりの文面（勝手に要約しない）。**文言と入れる欄は `SC_DOCS` の1箇所だけ**、
  書類は `_scDocHtml(k, d)`（プレビュー・Word・印刷が共用）、画面は `buildSimpleContractTool(k)`。甲＝受け入れ企業（所属機関から選ぶと 名称・住所・代表者・委託費が入る＝ `scPickCo()`）。
  空欄は画面で黄色、書類では空きのまま。委任契約書の報酬・支援委託費は空から（数字だけ入れて、円(税別)は書類側＝ `_scYen()`）
  - ✏️ ［文面を直す］＝ プレビューをその場で書き替え（この1通だけ）。直した文面は `_sc[k]._html`、出力は `_scBodyHtml(k)`。欄を変えると作り直す（1回たずねる）
  - 📜 **直した文面は「版」として `sc_text_versions` に残す**（書類の種類 `kind` ごと・名前は編集日時＝ `created_at`。論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）。
    ［直し終わる］（と出力するとき）で、もとにした版から変わっていれば1つ作る＝ **書くのは `_scSaveVersion()` の1箇所だけ**。開いたときはいちばん新しい版（`_scUseLatest()`）、
    ［文面の版］の選択欄で前の版・元の文面（SC_DOCS のまま）に切り替え（`scPickVer()`）、［版の一覧］＝ `openScVersions()`（削除は管理者だけ）。いまの書類の文面は `_sc[k]._html`、もとにした版は `_sc[k]._ver`（'' ＝元の文面）
    - 🏷 **欄の中身を入れる場所は `_scF(key, html)` の印（`data-scf`）**＝ 版は印の中を空にして持ち（`_scStrip()`）、出すときに `_scApplyFields()` が今の欄の中身を入れる＝ 文面を直したあとでも宛先・担当・日付を変えれば書類に入る。
      ⚠️ **`_scDocHtml()` に欄を足すときは必ず `_scF()` で包むこと**（包まないと版に前の書類の中身が残る）
    - > ⚠️ **過去の事故**（2026/12/14）: 以前は直した文面に宛先・担当がそのまま焼き付いていて、別の企業を選んでも「石橋豊 御中」「営業部 蛭田」のままだった。
      > これまでのご案内書の直し（11/18・12/14 アヒュ）は 2026/12/15 に版として取り込んだ（`note`＝これまでに直した文面から取り込み・`src_doc_id`＝元の作成履歴。宛先の部分は印に置き換えた）
  - 📜 **出力するたびに `simple_contract_docs` に1件残す**（中身 `data`・直した文面 `html`）。［作成履歴］＝ `openScHistory(k)`（読み込む・出し直す・削除＝論理削除）。
    `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
  - 📏 **印刷・PDFの収まりは `_scFitPrint(doc)` の1箇所だけ**（印刷の窓で本文の幅を紙と同じにして高さを測る）＝ `data-one`（委任契約書）は1枚に入るまで zoom で縮める／
    `data-keep` のかたまり（取引基本契約書 第14条2項の（1）〜（5））はページの境目をまたがないよう少し縮め、無理ならその前で改ページ。
    ⚠️ プリンターは少し縮めて印刷するので1枚に入っても、PDF保存は縮まらずにはみ出す（実際にはみ出した）
    ・**1つの項（`.kc-doc p`）はページの途中で切らない**（`_jcCss()` の `break-inside:avoid`）＝ 入らなければ項ごと次のページ（第14条の３が切れていた）
- 📄 **4. 支援委託契約に関する説明書（参考様式第１－２５号）＝ 1人＝1枚**（`buildS125Tool()` / `initS125Tool()`）。所属機関を選ぶ → その所属機関の人材にチェック（最初は 🤝 支援人材だけ＝ `workerBucket()`）→ 人数ぶんのページ
  - **全員そろえる欄の既定は `S125_DEF` の1箇所だけ**（契約の相手方 株式会社KMT・19登－002272／契約年月日 2026-12-15／契約期間 2027-01-01〜2029-12-31）。該当に○は固定。**下の日付＝契約年月日**
  - 委託料は人材ごとに **`fmUnitOf()`**（支援委託費の表と同じ金額）。作成責任者は所属機関の代表者（直せる）
  - 書類は `_s125PageHtml()` の1箇所（プレビュー・Word・印刷）。作成責任者の欄に「印」は付けない
  - 📋 **【作成リスト】タブ（`_s125View`）＝ 1-17別紙と同じ `s117_targets` の人**に、1-25 を作ったかのチェック（`done_125` / `done_125_at` / `done_125_by`）を足したもの。列＝ 企業番号・企業名・人材採番（人材の管理番号を `worker_id` から引く）・人材名・対応状況。
    書くのは `s125ToggleDone()` の1箇所（チェックで だれ・いつ が入り、外すと消える）。しぼり込み＝ 企業名・人材名の検索／チェック済み・未チェック。［この企業で作る］＝ `s125MakeFor()`
- 📄 **5. 支援計画書（参考様式第１－１７号 １号特定技能外国人支援計画書）＝ 1企業＝1通（A4縦）**（`buildS17Tool()` / `initS17Tool()`。所属機関・人材の選び方は 1-25 と共用＝ `_s125Tool === 's17p'`）
  - **Ⅳ欄（支援内容1〜9）の行・実施方法の選択肢・既定の書き方（有・実施時期）は `S17_SECS` の1箇所だけ**（文言は入管庁の Excel のとおり。要約しない）。1つのかたまり（実施予定・委託・担当者・実施方法をまとめる行）＝ `blocks` の1つ
  - 入力の値は `_s17.d` の1つ（Ⅳ欄＝ `d.b[かたまりのid]`）。作り直すのは `_s17Reset()`（所属機関を選んだとき＝ `_s17OnCo()`）、人材を選び直したときは `_s17OnWks()`（実施言語だけ入れ直す）
  - Ⅰ欄は選んだ人材から（`_s17Person()`。2名以上＝「別紙の名簿のとおり（ほか◯名）」＝ 6. 1-17別紙を添付）。実施言語は国籍から `S17_LANG_OF`、支援担当者は `_regWorkerStaffOf()` のフルネーム＋（支援担当者）
  - Ⅲ欄（登録支援機関）は概要書（`reg_org_profiles` のいちばん新しい版＝ `_s17KmtDef()`）。直した内容は localStorage（`S17_KMT_KEY`）に覚える＝ 登録年月日などは1回入れれば次から入る
  - 書類は `_s17DocHtml()` の1箇所（プレビュー・Word・印刷）。作成履歴は `simple_contract_docs`（kind＝`s17p`・`data.d` に入力の中身）
  - ⚠️ 記入例（入管庁の 001459175.pdf）はこちらの環境から読めなかった＝ 既定の実施時期は概要書（事前ガイダンス・生活オリエンテーションの時間）と様式の書き方から入れた
- 📄 **6. 支援対象者名簿（参考様式第１－１７号 別紙）＝ 1企業＝1通（A4横）**（`buildS117Tool()` / `initS117Tool()`）。所属機関・人材の選び方は 1-25 と共用（`_s125` ／ どちらを開いているかは `_s125Tool`）
  - **列は `S117_COLS` の1箇所だけ**（業種＝人材の【分野】`applicant_field`／業務区分はシステムにまだ無いので空欄）。書類は `_s117DocHtml()` の1箇所
  - ✏️ **全項目を手で直せる**＝ 書類の下の【③ 表の内容を直す】（`_s117RenderEdit()`）。直した値は `_s125.ov`（人材id → {列のキー: 値}、所属機関名は `_co`）＝ **表に出す値は `_s117Val()` の1箇所**（直した値 ＞ 人材情報）。所属機関を選び直すと消える。DBには書かない
  - 🟨 空の欄は黄色（`_s117Cell()`。印刷・Wordでは色を消す）
  - 🟨 **編集欄（③・委任契約書などの②・1-25の③）も空なら黄色＝ `_blankMark()` の1箇所**（欄に `data-bm="1"` を付けて、描いたあと `_blankMarkAll(box)`／打つたびに `_blankMark(this)`）
  - 📋 **【作成リスト】タブ（`_s117View`＝`doc`／`list`）＝ `s117_targets`**（1行＝1人材：企業番号・企業名・届出方法・企業担当・人材＋状況）。
    2026/11/16 にスプレッドシート「5-10作成企業リスト＋支援機関変更」の A〜D・I 列から36件を取り込み済み（`source`＝`sheet_import`。人材は氏名・管理番号で `worker_id` に結び付けた）。
    **状況の選択肢・色は `S117_STATUSES` の1箇所だけ**（未着手〈既定〉／対応中／完了／要確認）、書くのは `s117SetStatus()`（選んだその場で保存・`status_at` / `status_by`）。
    ［＋ 新規登録］＝ `openS117New()` → `saveS117New()`（所属機関 → 人材を何人でも。1人＝1行・`source`＝`manual`・すでにリストにいる人は選べない）／［削除］＝ `s117DelRow()`（論理削除・2回たずねる）
    ✏️ 項目は押すとその場で編集欄（`_s117EdCell()`／保存は `s117SaveCell()` の1箇所・Enter／離れると保存・Esc でやめる）。届出方法の選択肢は `S117_SUBMIT`、企業担当は `_s117StaffOpts()`（KMT担当の名簿＋リストにある名前）
    👤 【対応者】（`s117_targets.handler`）＝ 選択式。**先頭に出す人は `S117_HANDLER_TOP` の1箇所**（アヒュ・高橋・新宅・柿沼）、続けて企業担当と同じ名簿（`_s117HandlerOpts()`）
    ［この企業で作る］＝ `s117MakeFor()`（その企業とリストの人材だけを選んだ状態で【書類を作る】へ）。論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
- ✉️ **7. ご案内書（支援委託契約書の取り交わし）＝ `SC_DOCS.annai`**（委任契約書と同じ部品＝ 欄・［文面を直す］・Word／印刷・作成履歴 `simple_contract_docs`）。
  企業を選ぶと 宛先の企業名・担当者（所属機関のメイン担当）・部署が入る。**部署を決めるのは `_annaiDeptOf()` の1箇所**（`ANNAI_SOUMU`＝アヒュ・ニサ・白井 → 総務部、ほか → 営業部）。
  担当者を直すと部署も合わせる（部署はあとから手で直せる）。日付の既定は今日（欄の `defFn`）
- 📜 **1-25・1-17・1-17別紙の作成履歴は `simple_contract_docs`（kind＝`s125`／`s17p`／`s117`）**＝ 出力した書類の html をそのまま残す（出し直しは html から）。書くのは `_s1xSaveHist()`、一覧は `openS1xHistory(mode)`、出力は `_s1xOutput()` の1箇所
- 📜 **［全書類の作成履歴］（左の一覧のいちばん下・`openDocGenAllHistory()`）**＝ `label_print_log`・`simple_contract_docs`・`intro_contract_docs` をまとめて新しい順に出すだけ（`_dgAllRows()`）。行を押すとその書類の履歴が開く。⚠️ **新しい書類に履歴を足したら `_dgAllRows()` にも足すこと**
- 📄 **8. 通訳業務の委託契約書＝ `SC_DOCS.tsuyaku`**（委任契約書と同じ部品。文面は渡されたWordのとおり・明らかな誤字〈もとする・住いこい・医科・政党〉だけ直した）。甲＝依頼する会社（所属機関から選ぶ）／言語・報酬（1時間・半日・1日）・振込先・乙は欄で直せる。1枚に収める（`data-one`）
- 📜 **9. 職業紹介の契約書**（職業紹介に係る業務提携個別契約書）
  - **書式は `JC_FORMATS` の1箇所だけ**（先頭＝既定＝（新）内定承諾書の回収月で締め／（旧）入社した月で締め／（旧）在留資格の許可後に請求）。
    書式で変わるのは **紹介手数料の締め・支払条件・特約事項の3つだけ**（`JC_FMT_KEYS`）で、ほかの文章は `JC_COMMON`。
    3つのどれかを手で直してから書式を切り替えると1回たずねる（`jcPickFormat()`）
  - 甲（KMT）の既定は **`JC_KOU` の1箇所**（住所・代表者・許可番号・責任者）。画面の ⑤ で直せるが、その契約書だけに効く
  - 乙は **提携先登録支援機関（`intro_reg_orgs`）から選ぶ**（`jcPickOrg()`＝名称・住所・責任者＝担当者の1人目。敬称は落とす）／手で入れる／
    ［＋ 新規提携先］＝ **`createIntroRegOrg(afterFn, {name})` を共用**。手で入れてあった住所・責任者は新しい提携先にも書き込んで連携する（`jcAfterNewOrg()`）。
    連携しているかは `otsu.org_no`（提携先には代表者の列が無いので、代表者の氏名は手で入れる）
  - 前文・各欄の文章も全部その場で直せる。前文の `{乙}` に乙の名称が入る。**空欄は書類では手書き用の空き**
  - **書類を組み立てるのは `_jcDocHtml(d)` の1箇所だけ**（プレビュー・Word `_jcWordHtml`・印刷 `_jcPrintHtml`＝`printNoBrowserHead` を通す）。見た目は `_jcCss()`。
    - 📝 **Word の文字の大きさ・行の間は `JC_WORD` ＋ `_jcWordCss()` の1箇所だけ**（10pt・行14pt固定・余白15/20mm＝2ページに収める）。⚠️ Word は「.kc-doc p」の入れ子の書き方を読まず、表の中に Word の既定（段落のあとの余白）が付いてバラバラになるので、要素の名前と `p.MsoNormal` でそろえる
    - ✂️ 表の1行（項目）はページの途中で切らない（`table.kc-t tr{break-inside:avoid}`）＝ 特約事項などは行ごと次のページ
    - ✍️ **署名欄は甲・乙とも同じ列の幅＝ `JC_SIGN_COLS` の1箇所だけ**（ラベル／住所・代表者／「印」）＝「印」は名前の長さに関係なくKMT代表の印と同じ位置
    ⚠️ CSSの class は `kc-` 始まり（`jc-` は求人チャットが使っているので使わない）
  - 出力は［📄 書類生成のみ］／［💾 書類生成＋履歴保存］（`jcExport(save)`）。**履歴は `intro_contract_docs`**（中身を `data` に丸ごと持つ＝
    【📜 作成履歴】から読み込み直し・出し直しができる）。削除は論理削除で、`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
  - 入力中の中身は localStorage（`kmt_jcon_draft_<user_id>`）に覚える。［🆕 新しく作る］で（新）の書式から作り直す

### 📈 月報・実績（社内 → 📈 月報・実績 ／ 画面キー `MR_SCREEN_KEY`＝`monthly_report`）

GLTの月報Excel（国別チーム月報・年度まとめ・3か月ごと目標・支援者数・SNS月報・広告月報）をシステムに移したもの。
左メニューは【社内】の 👥 担当一覧 の上。タブは6つ（`MR_TABS`）＝ 📝 月報 ／ 📊 チーム実績・目標 ／ 👤 担当者別（評価）／ 👥 支援人数の推移 ／ 📣 SNS ／ 📢 広告

| 実体 | 中身 |
|---|---|
| `monthly_reports` | チーム × 月で1行（`ym,team` で一意）。`nums`（手で書いた人数）・`support_count`・`report_date`・目標/トラブル/改善の4つの文 |
| `monthly_report_staff` | 担当者 × 月の手直し（`ym,staff_name` で一意）。`nums` |
| `monthly_report_targets` | 目標（`year,period,scope,name` で一意）。`period` 0＝年間／1〜4＝期、`scope`＝`team`／`staff`、`vals`＝`{total,kmt_min,kmt,intro,new,retire,retire_line}` |
| `sns_followers` | SNSのフォロワー数（`ym,platform,team` で一意） |
| `ad_reports` | 広告1回＝1行。**論理削除**（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある） |

- **項目（紹介／新規採用 変更・認定／元実習生 変更・認定／入社 切替・配属／退職 退職・CL）は `MR_KEYS` の1箇所だけ**
  （`grp` がまとまり。月報の入力欄・チーム実績・担当者別・CSVが同時に追従する）。チームは `MR_TEAMS`、文の欄は `MR_TEXTS`
- 🤖 **人数は自動で数え、手で書いたものがあればそちらを使う**
  - 👥 **支援人数は `MR_SUPPORT_SYS_FROM`（2026-06＝人材のデータが入りはじめた月）からシステムの人材の記録が正**（手で直せない・月報の欄は読むだけ）。
    それより前は月報（Excel）の数。どちらかを決めるのは `_mrSupportOf()` の1箇所
  - **値を決めるのは `_mrValOf()`（チーム）／`_mrStaffValOf()`（担当者）／`_mrSupportOf()`（支援人数）の3つだけ**＝
    `nums` にキーがあれば手入力（オレンジ）、無ければ自動。欄を空にすると自動に戻る
  - 👥 **その月の末に支援人材だったかは `_mrSupportAt(w, ym)` の1箇所だけ**＝
    **今月は外国人材の【🤝 支援人材】そのもの（`workerBucket()`＝配属前もふくむ）**＝ 外国人材の画面の人数と必ず同じ。
    過去の月は日付から組み直す（はじまり＝依頼日・配属日の早いほう〈`_mrSupportStart()`。どちらも空なら登録日〉／おわり＝退職日）。
    いま【📦 過去の人材】の人は**退職日があるときだけ**その日まで数える。【➖ 支援外】と辞退・キャンセルは数えない
    - **抜けた日（支援人材 → それ以外）は `_mrSupportExit(w)` の1箇所だけ**＝ ① 操作ログ（`audit_log` の在職ステータスの変更。
      `_mrLoadSrc` が `changed_fields->status` だけ読み、`_mrBuildStLog()` で 人材id → [{at, from, to}] にする）②無ければ退職日。
      はじまり（`_mrSupportStart()`）も、操作ログで支援人材から変わっている人は登録日を足す（依頼日が空で配属前のあいだ数えられないのを防ぐ）
    - 📊 **増減の内訳（表の下）＝ `_mrFlowOf(ym, team)` の1箇所だけ**。人ごとに `_mrSupportAt` の前月末／今月末をくらべるので
      **前月末 ＋ 増 − 減 ＝ 今月末 が必ず合う**（合わなければ ⚠️）。区分・ラベルは **`MR_FLOW_KINDS`**、抜けたときのステータス → 区分は `_mrFlowOutKind()`。
      出すのは **`MR_FLOW_FROM`（2026-07）から**（6月はデータを入れはじめた月で、取り込んだ人が「新規」に入るため）。
      数字を押すと `openMrFlowList()`（人の一覧 → 人材が開く）。チームの切り替えは `_mr.flowTeam`
    - 5チームに入らない国籍は**支援人数の推移だけ**【その他】の行に出す（`MR_SUPPORT_TEAMS` / `_mrSupportTeamOf()`）
    - ⚠️ いつ抜けたか分からない人（退職日が空で操作ログも無い）は過去の月に数えられない＝ 表の上に人数と［一覧を見る］（`_mrSupportGaps()` / `openMrSupportGaps()`）
    - > ⚠️ **過去の事故**: 以前は「配属日 ≤ 月末 ＆ 退職日が空か月末より後」だけで数えていたので、
      > 配属前・5チーム以外の国籍が入らず、退職済・支援機関変更済み・在職中（支援なし）で退職日が空の人を数え続けていた
      > （2026年10月で 617名 ／ 外国人材の支援人材は 692名）
  - **自動の数え方は `_mrAutoOf(ym)` の1箇所だけ**（めやす）＝
    紹介＝（紹）決定者の `period`（「◯年◯月度分」）／ 新規採用・元実習生＝人材の依頼日（`request_date`）× 申請種別（変更・認定）、
    いまの在留資格が技能実習なら元実習生（希望在留資格が2号・家族滞在＝`MR_AUTO_SKIP_VISA` は数えない）／
    配属＝配属日 ／ 退職＝退職日 ／ 支援人数＝その月の末に支援中（辞退・KMT支援外を除く）。**切替・CL は元のデータが無いので手入力だけ**（`auto:false`）
  - 担当者＝人材の `staff` と（紹）決定者の `jinzai_staff`。**名前をそろえるのは `_mrStaffNorm()` の1箇所**（名簿の名前に寄せる・表記ゆれは `MR_STAFF_ALIAS`）
  - 読む元は `_mrLoadSrc()` の1箇所（人材・（紹）決定者）
- 🎯 **達成数＝（紹介＋新規採用＋元実習生）−退職。数えるのは `_mrAchieve()` の1箇所だけ**。
  ⚠️ **2024年のExcelは退職を引いていなかった**ので `MR_ACHIEVE_SUB_RETIRE_FROM`(2025) より前は引かない（過去の達成率がExcelと同じになる）
- 判定のしきいは **`MR_GRADES` の1箇所**（100%以上 GOOD／61〜99% 注意／60%以下 BAD）。期は `MR_PERIODS`（暦の3か月・`p:0` が年間）。
  年間の目標が無いときは4期の合計（`_mrTargetOf()`）。**目標を書けるのは管理者だけ**（`openMrTargets` / `openMrTargetDetail` → `_mrSaveTargetRows()`）
- 💾 月報・担当者別の手直しは**手動保存**（［💾 保存］／［💾 まとめて保存］。upsert）。未保存は `mrHasUnsaved()`＝ `showScreen` と `beforeunload` でたずねる。
  SNS は欄を直すとその場で保存
- 📥 **過去のデータは 2026/10/06 にExcelから取り込み済み**（月報209件＝2023年の支援人数だけの行を含む・目標50件・SNS84件・広告37件。`source`＝`excel_import`）。
  支援人数は 2024〜2025年＝「表」シート、2023年＝「支援者数」シート、2026年＝各月の月報。
  ⚠️ 過去の月報は**チーム単位**しか無いので、担当者別は**システムのデータがある月だけ**数が出る
- ⚠️ 月報の文には人材名・企業名が入っている＝ **kmt.html に埋めない**（DBにだけ持つ）
- 🗂 **画面の上の大きな分類は `MR_SECTIONS` の1箇所だけ**＝ 【①月報実績】（`MR_TABS` の6つ）／【②管理実績】（`mgmt`）。切り替えは `setMrGroup()`、月報実績の中で最後に見ていたタブは `_mr.monthTab`
  - ⚠️ `MR_GROUPS` は月報の項目のまとまり（紹介・新規採用…）の名前なので別もの
- 🛠 **②管理実績＝ `mgmt_results`**（1行＝ 管理して良くなった業務1つ。`user_name` / `team`（所属）/ `improved_on` / `kind`（管理項目）/ `task` / `before_text` / `before_min` / `after_text` / `after_min` / `per_month` / `memo` ＋ 部長確認 `approved_at` / `approved_by`）。論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方
  - **管理項目の選択肢・色は `MG_KINDS` の1箇所だけ**（工数を省いた業務／以前より速くなった業務／改善された事務作業）。1か月で省けた時間＝ **`_mgSaveMin()` の1箇所**（（以前の1回 − 管理後の1回）× 月の回数）、ユーザーごとの件数は `_mgSum()`
  - 描くのは `_mgRender()`、記入は `openMgModal()` → `saveMg()`。書けるのは本人と管理者（`_mgCanEdit()`）、部長確認（`mgApprove()`）は管理者だけ＝ 人事管理システムの「改善一覧の件数（部長確認済み）」に使う元（まだ `eval_stats` には足していない）
  - 表がまだ無いときも月報は止めない（`_mgNoTable`＝ 赤い注意を出して［＋ 管理実績を記録］を押せなくする）
  - 💴 **金額にするきまりは `MG_HOUR_YEN`（時給1,500円）／`MG_FREQ`（毎日＝×20・毎週＝×4・毎月）／`MG_EVAL_RATE`（係数50%）／`MG_EVAL_MONTHS`（改善した月から12か月）の一かたまりだけ**。
    列は `freq`（頻度）・`people`（何人分の作業か）を足した（2026/12/08 に表を作成）。`per_month` は 頻度の回数 × n で保存＝ 1か月の節約＝ `_mgSaveMin()`（× 人数）、金額＝ `_mgSaveYen()`
  - 📊 **評価制度の「2. 効率化への貢献」（`sec:'eff'`）＝ effYen（貢献額＝ 節約額 × 期間に入る月数 × 係数）／effHour／effCnt（期間に記録した件数）／effOffice（改善された事務作業＝ 時間で表しにくい改善の件数）**。数えるのは `_evCompute` の中の1箇所、部長確認がまだの記録も数える（件数の横に確認済みの数）

### 💸 立替管理（立替登録）

- **選択肢は5つの const の1箇所だけ**。増やす・並べ替えるときはここを直せば
  登録画面・一覧・絞り込みが同時に追従する

  | const | 中身 |
  |---|---|
  | `EXPENSE_STATUSES` | 未請求／請求済／入金済 |
  | `EXPENSE_BILL_TO` | 人材／企業／登録支援機関 |
  | `EXPENSE_ITEMS` | 名目（航空券代・宿泊代・試験代（2号試験）・試験代（ビジネスキャリア検定）・JITCO保険・セントラルインシュランス保険） |
  | `EXPENSE_PAY_METHODS` | 支払（決済）方法＝AMEX／ANA／振込／現金 |
  | `EXPENSE_PAID_METHODS` | 入金方法＝振込／現金 |

- 名目は選択肢に無いものを「その他（記入）」の欄に書く。**保存先は今までどおり `item_name` の1列**
  （古いデータも `EXPENSE_ITEMS` に無ければ自動で「その他」の欄に出る）
- **ステータスで出る欄が変わる**（`renderExpenseStatusFields()` の1箇所）。
  請求済＝請求者・請求日／入金済＝＋入金確認者・入金日・入金方法。
  **切り替えたときだけ**空欄に「自分＋今日」を入れる（`onExpenseStatusChange()`。開いただけでは入れない）
- **請求先で出る欄が変わる**（`renderExpenseBillToFields()` の1箇所）
  - 人材 … 人材を**1名**選ぶ → **企業はその人材の所属で決まる**（選ばせない・読み取り専用で出す）
  - 企業 … 企業を**1社**選ぶ → 人材は**何名でも足せる**
  - 登録支援機関 … `org_name` は手入力／**企業も人材も何件でも足せる**
- **人材名・企業名は打つと候補が出る欄**（`_expPickHtml` / `expPickOpen` / `expPickChoose`）。
  選んだ結果は隠しの `ef_worker_id` / `ef_company_id` に入り、**この2つが唯一の正**
  （表示の文字は毎回 id から引き直すので、名前だけ書き換わることがない）
- ✏️ **請求先＝企業のときは一覧に無い企業も手入力できる**＝ 企業の欄（`ef_company_q`）に打った文字は、企業を選んでいなければ `_expRow.company_name_custom` に入る（`expPickOpen(kind, typed)` が選んだ企業と違う文字を打ったら選択を外す）。
  人材欄と同じく「打つと候補が出る・手入力も可」（候補が無ければパネルは出さない）。保存（`saveExpense`）は名前がぴったり1社に当たればその企業、無ければ `company_name_custom`。売上管理の【立替費用】もこの名前で1行になる
- **使わない列は保存時に必ず `null` で書く**（`saveExpense`）。
  請求先を切り替えたときに前の内容が残らないようにするため
- 候補の人材・企業は `_expEnsureMasters()` が専用に取っておく。
  **`allWorkers` は画面によって軽いSELECTで上書きされるので当てにしない**
- 一覧に出す名前は **`expWorkerNames()` / `expCompanyNames()` の2つだけ**
  （複数のときは「1件目 ＋ 他◯名」。残りはマウスを乗せると出る）。
  `expWorkerNameOf()` / `expCompanyNameOf()` はそれを「、」でつないだもの（検索・削除の確認に使う）

#### 🔍 一覧の並べ替え・絞り込み・経理チェック済みを隠す（立替管理・カード決済報告で共通）

- **2つの画面の違いは `PAY_LIST_CFG` の1箇所だけ**（日付の列・支払方法の列・選択欄のid・読み直す関数）。
  状態は **`_payListUI` の1箇所**（`dir`＝利用日の向き／`hideChecked`＝経理チェック済みを隠すか）
- ⚠️ **一覧はサーバー側でページを分けている**（`sbFetchPage`）ので、**絞り込み・並べ替えは問い合わせに入れる**＝
  **作るのは `_payListQuery(table)` の1箇所だけ**（担当者 `staff` ／ 支払方法 `payment_method`・利用カード `card` ／
  `acct_checked=not.is.true` ／ `order=<日付>.<向き>.nullslast,created_at.desc`）。
  画面に出ている20件だけを並べ替えると、ページをまたいだ順番がおかしくなる
- 利用日の向きは［📅 利用日 新しい順／古い順］のボタンと、表の「利用日」の見出しの**どちらでも**切り替わる（`togglePayListSort`）
- 担当者・支払方法の選択肢は **DBに入っている値から作る**（`_payListFillOpts`。一覧を読むたびに取り直す）。
  支払方法は決まった一覧（`EXPENSE_PAY_METHODS` / `CARD_LIST`）を先に並べ、一覧に無い昔の値（「クレカ」など）を後ろに足す
- 隠しているときに経理チェックをその場で付けたら、描き直しで消える（`_payListRows`）
- ［✕］（絞り込みを消す）は、隠す設定も一緒に戻す。並び順はそのまま

#### 👥 人材・企業を「＋」で何件でも足す

- 実体は **`expenses.worker_list` / `company_list`**（jsonb の `[{id,name}]`）。**別テーブルを作らない**
- **読み書きは `_expList()` / `_expListOf()` の1組だけ**を通す。
  **`_expListOf()` が古い記録も吸収する**＝ `worker_list` が空なら
  `worker_id`（embed の名前）か `worker_name_custom` から1件だけの形を作るので、
  **これまでの記録もそのまま出るし、開いて保存すればその1件が新しい形にそろう**
- 画面の行は `_expWorkerRows` / `_expCompanyRows` に持ち、描くのは **`renderExpRows(kind)` の1箇所**
  （`addExpRow` / `removeExpRow` / `updateExpRow`。人材も企業も `kind` で切り替えるだけの同じ作り）
- **候補（datalist）を決めるのは `_expCandidates(kind)` の1箇所**＝
  **請求先が【企業】のときの人材は、その企業の人材だけ**。一覧に無い名前はそのまま手入力できる
  （名前で1人／1社に決まるときだけ `id` も持つ。同名が2件以上なら `id` は空のまま）
- 🪪 **人材の候補は「人材番号　氏名」で出し、人材番号順にならべる**
  （請求先が【人材】のピッカーも、【企業】【登録支援機関】の行の候補も同じ）
  - **並べるのは `_expSortWorkers()` の1箇所**（番号は `000-001` と桁がそろっているので文字のままくらべる。
    **番号が入っていない人材は末尾に氏名順**）
  - **候補・入力欄に出す文字は `_expOptLabel()` の1箇所**（企業は今までどおり企業名だけ）。
    ⚠️ **保存する名前に番号は入れない**＝ `updateExpRow()` が「番号　氏名」で選ばれたときも
    `name` には氏名だけを入れる（一覧・検索に使う `_expPairName()` と必ずそろう）
  - 番号を打っても氏名を打っても候補が絞れる（datalist の値が「番号　氏名」なので）
- **1件目は今までどおり `worker_id` / `company_id`（一覧に無い名前は `*_name_custom`）にも書く**
  （`saveExpense` の `first()`）。一覧の embed と古い記録との行き来のため。
  ⚠️ **列名は `workers` / `companies` にしない**（`select=*,workers(name),companies(name)` の embed とぶつかる）
- 行を1つも足していないときは、開いた時点で**空の行を1つ**出す（＋を押さなくても書ける）
- モーダルは**手動保存**（`_manualSave.expenseModal` ／ 接頭辞 `ef_` ／ `sm_expense`）。
  ［💾 保存］を押すまで書かない。保存しても**モーダルは閉じない**（最終更新をその場で見せる）。
  ピッカーや領収書の追加・削除は input イベントが出ないので `_expTouch()` で未保存の印を付ける
- 🗑 削除は**論理削除**（`is_deleted` / `deleted_at` / `deleted_by`）。
  入口は一覧の右端（`deleteExpenseRow`）とフッター右端（`deleteExpense`）の2つで、
  中身は **`_expDeleteRow()` の1箇所**。消す前に `_confirmDeleteTwice()` で2回たずねる。
  取得には `is_deleted=not.eq.true` を付ける

#### 💸→💰 立替（請求先＝企業）→ 売上管理の【立替費用】

- ☑ **登録画面のステータスの右の［経理担当から請求］（`expenses.acct_bill`）が付いた立替だけが売上管理に入る**。判定は `_expSaleTarget()` の1箇所（拾い直しの `_expSalePending()` も `acct_bill=is.true` で引く）。外すと売上の行から外れる（行の立替が0件なら行ごと消える）。2026/11/05 に、それまで売上管理に入っていた17件にはチェックを入れた
- チェックの付いた立替を**請求先＝企業・未請求**で保存すると、売上管理に項目 **`EXP_SALE_ITEM`（立替費用）**の行が自動でできる。
  **KMTの売上には数えない**（`SALE_ITEMS_OFF_TOTAL` に入れてある＝［全項目］では薄い字で出るが合計・売上内訳には入らない。［項目：立替費用］で見る）
- **1行＝ 企業 × 請求月（＝利用日の月）**。どの売上の行に入っているかは **`expenses.sale_id` の1箇所だけ**
  - つなぐのは **`_expSyncSale(id)` の1箇所だけ**（`saveExpense` と `_expDeleteRow` のあとに呼ぶ）。
    新しくつなぐのは **企業・未請求**だけ。その企業・月の行がもう［請求］済みなら**別の行を作る**（請求ずみの金額を黙って変えない）
  - 企業・月を変えた／請求先を変えた／削除した → 元の行から外す。**行の立替が0件になったら売上の行ごと消す**
  - 売上の行の中身を作り直すのは **`_expRecalcSale(saleId)` の1箇所だけ**＝ 金額（税抜＝税込＝合計。立替は不課税）／
    人材名／**備考＝「名目（人材名）」を ／ でつなぐ**／請求法人（企業の `kmt_corp_type`）
  - つなぎ忘れ（保存のときに落ちた・この機能より前の立替）は **`_expSalePending()`** が
    売上管理・立替管理を開いたときに拾い直す
- 🔁 **請求・入金は両方向でそろえる**
  - 立替 → 売上 … `_expRecalcSale` が、つながっている立替が**全部**請求済なら［請求］を付け、そうでなければ外す
  - 売上 → 立替 … `toggleSaleDate` から **`_expFromSaleToggle()`** が 未請求⇄請求済 にする
  - ⚠️ **入金済は連動しない＝ 立替管理で1件ずつ付ける**（売上管理は［未入金］の列になったため。そう頼まれた）
- ⚠️ **売上管理から【立替費用】の行は消させない**（`deleteSale` / `deleteSaleRow`）＝ 消しても立替から作り直されるため。立替管理で直す
- ⚠️ 売上の画面で金額・備考を手で直しても、**その立替を保存し直すと立替の内容で上書きされる**
- 送り状（`SOUJO_DOCS`）の「立替費用御請求書」はこの行があると自動で✓。手数料管理簿には出さない（`_feeLedgerList`）

### 💳 カード決済報告

- 立替管理と同じ作り（一覧＋手動保存のモーダル＋論理削除）。実体は **`card_payments`** テーブル
- **選択肢は3つの1箇所だけ**

  | const | 中身 |
  |---|---|
  | `CARD_ITEMS` | 名目＝航空券代・宿泊代・レンタカー代・印鑑代・広告料（＋その他は記入） |
  | `CARD_LIST` | 利用カード＝AMEX（KOTA TAKAMURA／KEN KOMORI／TUNNISA FAUZIA／AKIRA OFUSA）・ANA（KEN KOMORI） |
  | `CARD_PURPOSES` | 目的＝配属・定期面談・本帰国（＋その他は記入） |

- 名目・目的の「その他」は**選択肢に無い文字をそのまま列に入れる**（`item_name` / `uses[].purpose_other`）
- **利用目的は「対象企業 × 目的」の行を何社ぶんでも足せる**＝ `card_payments.uses`（jsonb の
  `[{company_id, company_name, purpose, purpose_other}]`）。読み書きは **`_cardUseList()` /
  `cardUsesValue()` の2つだけ**を通し、描くのは `renderCardUses()` の1箇所
  - 対象企業は **`<datalist>`（`cardCoList`）** なので、打つと候補が絞られ、**名簿に無い企業も手入力できる**。
    候補から選べたときだけ `company_id` も入れる（あとで集計できるように）
  - 一覧に出す文字を作るのは **`_cardUseText()` の1箇所**（「企業名：目的」）
- モーダルは**手動保存**（`_manualSave.cardModal` ／ 接頭辞 `kp_` ／ `sm_card`）。
  保存できたら閉じる。行の追加・削除は input が出ないので `_cardTouch()` で未保存の印を付ける
  - ⚠️ 接頭辞に `cf_`（候補者）や `ef_`（立替）を使い回さないこと
- 🗑 削除は**論理削除**（`is_deleted` / `deleted_at` / `deleted_by`）。消す前に `_confirmDeleteTwice()` で
  2回たずねる。取得には `is_deleted=not.eq.true` を付ける

#### 📎 領収書（立替管理・カード決済報告で共通）

- 実体は `expenses.receipts` / `card_payments.receipts`（jsonb の `[{url,name,mimeType,size,at,by}]`）。
  **Drive に入れるのは `_uploadReceiptToDrive()` の1箇所だけ**（GAS 経由。両方ここを通る）
  - ⚠️ **GASへ送る中身は、うまく動いているチャットの添付・求人票の写真とまったく同じ形にする**
    （`action` / `driveUrl` / `fileName` / `fileData` / `mimeType` の5つだけ）。
    以前はカード決済だけ `subFolder` にカード名を足していたが、カードごとのフォルダを直に指しているので要らない。
    ほかの経路が送っていないものを1つ足すと、うまくいかないときに切り分けられなくなる
  - ⚠️ **ファイルは入っているのに `success:false` で返ることがある。**
    ドライブ側は「ファイルを作る」→「リンクで見られるようにする」の順で動くので、
    後半だけ失敗すると実物は入っているのにエラーが返る（実際に5個ぶん増えた）。
    **`fileUrl` が返ってきていれば成功としてあつかう**（同じファイルを何度も入れないため）。
    URLも返らなかったときは `err.mayExist` を立てて「入っていることがあります」と知らせる
  - ⚠️ **「アクセスが拒否されました: DriveApp。」の正体はフォルダの共有のしかた。**
    ドライブ連携は入れたファイルを1つずつ「リンクを知っている全員（**閲覧者**）」にするが、
    **フォルダ自体が「リンクを知っている全員（編集者）」だと、ファイルがその共有を受け継いでしまい、
    閲覧者に下げようとして断られる**＝ ファイルは入るのにエラーが返る（実際にそうなった）。
    直し方は2つ。どちらでもよいが、**「編集者」の全体共有のままにしないこと**が要点
      ① フォルダを「リンクを知っている全員（**閲覧者**）」にする（連携が付けるのと同じ権限なので通る）
      ② フォルダを［制限付き］にして、必要な人を個別に足す
    どちらでも、**書き込みにいく `RECEIPT_GAS_ACCOUNT` がオーナーか編集者**である必要がある。
    うまく動いているフォルダ（求人票の写真・チャットの添付）はどれも編集者の全体共有になっていない
  - 文言は **`RECEIPT_SHARE_HINT` の1箇所**。言い換えるのは `_receiptErrText()`、
    画面に出すのは `_receiptSayError()`（フォルダを開くリンク付き）
  - ドライブに書きにいくのは `kmt@k-m-t.jp`（`RECEIPT_GAS_ACCOUNT`）
- 置き場は **`EXPENSE_RECEIPT_DRIVE_URL`（立替）／`CARD_RECEIPT_DRIVE_URL`（カード決済）の1箇所ずつ**
  - カード決済は**カード名のフォルダ**に入れる。フォルダのURLが分かったら
    **`CARD_DRIVE_FOLDERS`（カード名 → フォルダURL）に足すだけ**。空なら親フォルダに入る
    （GAS には `subFolder` にカード名を渡している。対応していないときは親に入る）
- ファイル名はどちらも **「利用日(yyyymmdd) 名目 金額」**（`_expReceiptBaseName` / `_cardReceiptBaseName`）。
  **3つそろっていないと添付させない**（カード決済は利用カードも要る＝保存先が決まらないため）
- 一覧の「領収書」欄と「経理チェック」欄を作るのは
  **`_rcptCellHtml()` / `_acctCellHtml()` の2つだけ**（立替もカード決済も同じ見た目）
- 経理チェックは**押したその場で保存する**（`toggleAcctChecked()` の1箇所。
  `acct_checked` / `acct_checked_at` / `acct_checked_by`。だれがいつ付けたかは ✔ の隣とツールチップに出る）

#### 💵 現金小口のボタン

- 立替管理の［🔄 更新］の左。**リンクは `PETTY_CASH_SHEET_URL` の1箇所だけ**で、
  開くのは `openPettyCashSheet()`（`requireAdmin()` を通す）
- **ボタンは誰にも見えるが、押せるのは管理者だけ**（管理者以外は 🔒 を付けて薄くし、
  押すとトーストで知らせる）。シート自体の閲覧権限は Google 側で決まる

#### 📎 領収書の添付

- 実体は `expenses.receipts`（jsonb の `[{url,name,mimeType,size,at,by}]`）。
  実ファイルは**GAS → Google Drive**（チャットの添付・求人票の写真と同じ経路）。
  **置き場は `EXPENSE_RECEIPT_DRIVE_URL` の1箇所だけ**。最大 `EXPENSE_RECEIPT_MAX`(6) 件
- **Drive でのファイル名は「利用日(yyyymmdd) 名目 金額」**（例 `20260825 航空券代 52000.pdf`）。
  名前を作るのは **`_expReceiptBaseName()` の1箇所**。2件目からは末尾に `(2)` `(3)` を付ける
- **利用日・名目・金額のどれかが空だと添付させない**（ファイル名が作れないため。
  赤字で「先に入れてください」と出す）
- 名前は**添付した時点**で決まる。あとから利用日や金額を直しても Drive のファイル名は変わらない
- 添付・削除しただけでは確定しない（`_expTouch()` で未保存の印 →［💾 保存］で `receipts` を書く）

### 💰 売上管理 月別シートの合計行

- 🏛️ **請求法人が大房行政書士法人の行＝ 申請費用・大房側請求（`_saleIsOfusaBill()`）。名前は `SALE_OFUSA_ENTITY` の1箇所、表示は `saleCorpDisp()`（企業の請求法人より先に見る）**。決定報告から入れるとき `kmt_entity` にも入れる（`saveDecisionInitialFeeToSales` の申請費用／`linkIntroDecisionFromReport` の大房側請求）
- 🔤 **見出しの【登録日】【企業名】【項目】を押すと並べ替え（もう一度で逆順）＝ 列とくらべる値は `SALE_SORTS` の1箇所だけ**（状態は `_saleSort`・key 空＝読み込んだときの並び。並べるのは `_saleSorted()`＝ 空は最後。項目は `SALE_ITEM_OPTS` の並び順）
- 📅 **いちばん左の【登録日】＝ `created_at`。並べ方は `_saleRegSort()` の1箇所だけ**（登録の古い順＝ 新しい行はいちばん下。同じ時刻なら企業番号順）。
  配属後請求のタブも同じ向き（`order=created_at.asc`）
  - 💴 **支援委託費の行だけは請求書CSV（`mfBuildInvoices`）と同じ順＝ 企業番号（枝番は親＝`feeParentNo`）→ 企業名。並べ直すのは `_saleShienCsvOrder()` の1箇所**（`_saleRegSort` のあと。支援委託費の行があった場所に入れ直すだけ＝ ほかの項目は登録順のまま）
  - 🔁 **登録もれを後から入れた行は備考の頭に「（YYYY/M/Dに反映）」**（`SALE_LATE_MARK_RE`）＝ 登録日の下に橙の印（`_saleLateBadge()`）。備考の表示（`saleNoteDisplay`）からは落とす
- 明細表の一番下（`<tfoot class="sale-total-row">`）に **いま絞り込んでいる `rows` の合計**を出す。
  金額（税抜・税込）・数量・作成／請求／入金の件数と、効いている絞り込みの名前
  （`activeFilterLabels`）が並ぶ。**数え方は `renderSaleMonthTable` の1箇所**
- **上のサマリ（総合計カード・📊 売上内訳）はその月の全体**（絞り込んでも変わらない）。
  ここを `rows` に変えると「その月の売上」が分からなくなるので変えないこと
- 🧮 **売上詳細で単価・数量を打つと金額を入れ直す＝ `saleCalcAmount()` の1箇所**（税抜＝単価×数量〈空なら1〉／税込＝×1.1。そのあと金額は手で直せる）
  - > ⚠️ **過去の事故**: 以前は単価だけ保存されて金額がそのまま＝一覧・合計は金額を見るので「単価を変えても反映されない」と言われた
- 🔒 **金額を別の画面で作っている項目は `SALE_AUTO_ITEMS` の1箇所だけ**（支援委託費＝人材×月の表／立替費用＝立替管理）。
  売上詳細では単価・数量・金額を読むだけにし（`saleApplyAutoLock()`）、`saveSale` もその5列を送らない＝
  直しても `syncShienFees()` / `_expRecalcSale()` で元に戻るため。直す画面へは `saleGoAutoSource()` で移る
- 💜 **KMTの売上として数えない項目は `SALE_ITEMS_OFF_TOTAL` の1箇所だけ**（いまは大房行政書士法人に入る `申請費用`）。
  ⚠️ **表・合計・売上内訳・総合計は `allSales` ではなく `base`**（＝`SALE_ITEMS_OFF_TOTAL` を除いたもの）**から数えること**。
  ［全項目］では薄い字＋「合計に入らない」で出す（`_saleOffRow()`＝ 合計行・件数に入れない）。［項目：申請費用］を選んだときはその合計が出る
  - ［項目］の選択肢と売上の編集画面の［項目名］は、**どちらも `SALE_ITEMS_OFF_TOTAL` から
    いちばん下に薄い字で**出す（定義を2つ持たない）。
    ⚠️ **編集画面の選択肢に足し忘れると、その行を開いて保存したとき先頭の「初期費用」に化ける**（実際に化けた）
- 絞り込みは5つ（**状況（未作成／未請求／未入金）** ／ 項目 ／ 支払方法 ／ 請求方法 ／ 請求法人）。
- 🏷️ **【項目】はいくつでも選べる。選んでいる項目は `saleItemSel` の1箇所だけ**（空＝全項目）。
  選択肢は `SALE_ITEM_OPTS` ＋ `SALE_ITEMS_OFF_TOTAL`（いちばん下に薄い字）、パネルを作るのは `saleItemPickHtml()` の1箇所。
  ⚠️ パネルは月の表（`saleContentArea`）の外に置く＝表を描き直しても開いたままで続けて選べる
  絞り込みが1つでも効いていると見出しが「絞り込みの合計」になる
- ✅ **状況の絞り込みは `SALE_TODO_KINDS` の1箇所だけ**（表の 作成／請求／未入金 と同じ列を見る）。
  未作成・未請求＝チェックが無い行／未入金＝［未入金］にチェックがある行（`has:true`）。2つ以上えらぶと全部に当てはまる行
  - 【作成済み】【請求済み】（`ok:true`）＝ チェックがある行。未作成⇄作成済み・未請求⇄請求済みは `pair` で一緒に選べない（選んだほうに切り替わる＝ `toggleSaleFilter`）
- 💰 **［入金］の列はやめて［未入金］の列にした（2026/11/26）＝ 入金が無いときだけチェックする**（付いていない請求済みの行は入金済みあつかい）。
  列は **`SALE_UNPAID_COL`（`unpaid_date`）の1箇所だけ**＋ `unpaid_by`／外したとき `unpaid_cleared_date` / `unpaid_cleared_by`（書くのは `toggleSaleDate`）。
  ⚠️ 前の `paid_date` は消さずに残してある（もう画面では使わない）
- **0件のときは合計行を出さない**（「データがありません」の行だけにする）
- 数量は**未入力の行を1件**として数える（新規決定数の数え方とそろえてある）
- 📊 **サマリの「新規決定数」（初期費用）と「紹介人数」（人材紹介料）は、行数ではなく数量の合計**。
  数えるのは `renderSaleMonthTable` の中の **`_qtySum(項目名)` の1箇所だけ**（数量が未入力の行は1件）
- 📅 **請求月は `saveSale` で `_saleYm()` の1箇所を通して「YYYY-MM」にそろえる**（読めなければ保存しない）。
  ⚠️ 月の表は `billing_month=eq.YYYY-MM` で引くので、「2026－09」（全角）「2026/9/24」「2026・9・24」の
  ように入ると**どの月にも出ない**（2026/09/25 に実際に3件あった）
- 📅 **売上の編集画面の【請求月】は3択。決めるのは `_saleBillingMonthHtml()` / `_saleBillingMonthValue()` の1組だけ**
  ＝ **📅 今月（既定）**／📦 配属後請求（`null`）／✏️ 手入力（`<input type="month">`。選んだときは今月が入る）。
  既存の行は 今月と同じ→今月・空→配属後請求・それ以外→手入力 で開く（`_saleBillingMonthKind()`）。
  手入力が空・読めないときは `undefined` を返し、`saveSale` が止める
- ✏️ **［作成］［請求］［入金］のチェックの日付はあとから手で直せる**＝ 日付の文字を押すと入力欄になる。
  **日付の文字を作るのは `_saleDateSpanHtml()`、直すのは `editSaleDate()` の1組だけ**（チェックの付け外しは今までどおり `toggleSaleDate()`）
  - ⚠️ 保存は **Enter か欄から離れたとき**（Esc でやめる）＝ Chrome は年を1けた打つたびに change を出すので change では書かない。年が 2000〜2100 の外なら保存しない
  - 💸 立替費用の行は、つながっている立替の日付もそろえる（状態は変えない）

### ↩ 返金・キャンセル（売上管理の【配属後請求】の右のタブ `refund` ／ 実体 `sales_refunds`）

- ⏱ **売上管理のタブを切り替えたら、前のタブの読み込みの結果で描き直さない＝ `_saleLoadSeq` ＋ `_saleLoadStale()` の1箇所**（`switchSaleTab` と `loadSales` が番号を進め、await のあとで見る）。
  > ⚠️ 月の表は支援委託費の同期などで遅いので、月のタブを開いてすぐ【返金・キャンセル】を押すと、あとから届いた月の表で上書きされて一発で開かなかった

- 1行＝1件（人材 × 返金・キャンセル）。**種類は `REFUND_KINDS` の1箇所だけ**（並び順のまま縦に並べる）＝ `cancel` 入社前の辞退・キャンセル／`early_leave` 早期退職／`prepaid` 支援委託費の返金／`other` その他（内容は `kind_other`）。⚠️ 画面に①〜③の番号は付けない（言い方は `_refundKindText(r)` の1箇所）
- 📄 返金率の欄（`#rdf_rate_box`＝早期退職）のいちばん上に「返金条件については、契約書を確認してください」（入社前の辞退・キャンセルは申請費用も全額返金／早期退職は契約による）
- 早期退職の返金率＝ `refund_rate`（%。選択肢は `REFUND_RATES`＝100／50／その他、既定 `REFUND_RATE_DEF`＝50。読むのは `_rdfRate()`）。返金額＝ もとの金額 × 返金率（`rdfRecalc()`）
- 所属機関は打って選ぶ（`rdf_company_q` ＋ datalist、id は隠しの `rdf_company_id`。文字 → 所属機関は `_rdfCoByText()`、一覧に無い名前はそのまま `company_name`）
- 💴 **退職による支援委託費の返金は、もとの金額を支援委託費の表から入れる＝ `_fmLastBilled(workerId, upto)` の1箇所**（表と同じ `_fmRowHtml()` で、その月までに直近で金額が入っているセル。何か月分かは 金額÷1か月の委託費）。
  入れるのは `_rdfFillFromFee()`（種類・人材を選んだとき。手で入れた金額は残す＝ `_rdfFeeAuto`）と、表の「返金あり」から開いたとき（`_fmRefundToPage()`）。前払いの期間＝ その月〜（何か月分−1）か月後。欄の下に出どころ（`_rdfFeeHint()`）
  ⚠️ 支援委託費の売上の行は企業ごとで人材名を持たないので、【もとの売上】の候補には出ない
- 💴 **支援委託費の返金は税込も持つ＝ `sales_refunds.refund_amount_incl`**（支援委託費の表は税抜のため。欄は【返金額（税込）】＝ `#rdf_incl_box`、返金額は【返金額（税抜）】）。
  **税込にするのは `_rdfInclOf(税抜, 月額, 月数)` の1箇所だけ**＝ 税込請求の企業（`tax_included`）は `feeInclRound(月額)` × 月数／それ以外は 税抜 × 1.1 の四捨五入。税抜を直すと `_rdfInclSync()` が入れ直す（税込はあとから手で直せる）。
  一覧・合計の「返す金額」は **`_refundPayAmt(r)` の1箇所**（支援委託費の返金は税込）
- 🔎 **対象となる売上の候補は「選んでいる対象の費用」と「選んでいる所属機関」の行だけ＝ `_rdfSaleCand(s)` の1箇所**（対象の費用が その他 のときは費用を問わない）。対象の費用・所属機関を変えると候補を引き直す
- 🔎 **人材の名前と売上の行の名前が近いかは `_nameLike(人材名, 行の文字, 行の人材名)` の1箇所だけ**（姓名が逆・（ニックネーム）付き・名前の一部だけ・全角半角を同じとみなす。言葉に分けるのは `_nmTokens()`）＝ 元の売上の候補（`_rdfLoadSales`＝姓・名・ニックネームのどれかで引いてからふるう）と、売上管理の［×］から開いたときの人材（`_rdfFrom`）が通る
- もとの売上は、新規なら見つかった行をはじめから選ぶ（同じ費用の行 → いちばん新しい行。`_rdfLoadSales(cur, fresh)`）。「選択しない」も選べる
- 入金日＝ `paid_date`（＋ `paid_date_at` / `paid_date_by`）＝ **もとの請求に対する入金の日**（ちゃんと入金されたかの確認。返金の日ではない）。もとの金額の隣・種類を問わず出す。**入れられるのは経理担当だけ＝ `_rdfCanPaid()`**（＝ `_saleCxCanDelete()`）。ほかの人の保存では送らない。選んだ売上の行の［入金］チェックの日を欄の下に出す（`_rdfPaidHint()`。自動では入れない）
- 🔀 **返金か補填かを選ぶのは辞退・キャンセルと早期退職＝ `_refundHasHandling()`。選択肢は `_rdfHandlingOpts(kind, pay)` の1箇所だけ**（早期退職＝ 返金／補填〈空の古い記録は返金〉／辞退・キャンセル＝ 未入金・請求前は「返金・補填なし」だけ、入金済み・不明・空は 返金／補填／未定）。欄は `#rdf_handling_box`（`onRefundKindChange()` が種類・入金状況を変えるたびに作り直す）。一覧の上のまとめの最後のカードは「完了」
- 💴 **支援委託費の返金は「支払済み期間 ◯年◯月～◯年◯月」（`prepaid_from` / `prepaid_to`）、返金額の右に「◯年◯月～◯年◯月分」＝ `_refundPeriodText(to, 未経過の月数)` の1箇所**（一覧の返金額の下も同じ）。画面の言い方は 元の売上／請求金額（`original_amount`）。税の選択はやめた（`refund_tax` は隠しで税込のまま）
- 🔒 **売上管理の［未入金］を付け外し・日付を直せるのは経理担当だけ＝ `_saleUnpaidCanEdit()` の1箇所**（`toggleSaleDate` / `editSaleDate` の先頭）
- 🧾 **入金状況（`pay_status`）は辞退・キャンセルならいつも出す**（必須は売上管理の［×］から開いた請求後のときだけ）。ほかの種類では保存しない
- ③ だけ 区分（`REFUND_CANCEL_BY`＝人材の辞退／企業のキャンセル）＋ 理由（`cancel_reason`・任意）と 対応（`handling`＝ `refund` 返金／`replace` 補填／`none` 返金・補填なし／空＝未定。選択肢は `REFUND_HANDLINGS`）を持つ。返金で対応するかは **`_refundIsRefund(r)`**
- 進み具合＝ 返金は `REFUND_STATUSES`（口座確認中 → 口座確認済み → 返金済み）／補填は `REPLACE_STATUSES`（補填人材探し中 → 補填完了 ＋ 補填の人材）。**全体の状態（対応未定／口座確認中／補填人材探し中／返金済み／補填完了／記録のみ）は `_refundStateOf(r)` の1箇所だけ**（一覧の上のまとめ・未完了の絞り込み・タブの数字が同じものを見る）
  - 🔁 **他の請求と相殺＝ `REFUND_OFFSET`**（進捗の4つめ・状態は「相殺済み」＝完了）。選ぶと口座の欄は出さず【相殺する請求】（`sales_refunds.offset_note`）を出し、日付の欄は「相殺日」。口座の保存（`_rdfAcctSave`）もしない
  - 💳 辞退・キャンセルの**入金状況は必須**（`saveRefund`）。**未入金なら入金日の欄（`#rdf_paid_box`）は出さない**（`onRefundKindChange` の1箇所）
  - 画面の言い方＝ 対象となる売上（データがあれば表示されます）／対象となる売上金額
- 👤 **補填の人材はその所属機関の人材から選ぶ＝ 選択肢は `_rdfReplaceOptions(会社, id, 名前)` の1箇所だけ**（`#rdf_replace_worker_id`。所属機関を変えると作り直す＝ `onRefundCoChange()`）。保存は `replace_worker_id` と `replace_worker_name` の両方。前の手入力の名前は「（いまの値）」で残す
- 返金額の自動計算は **`rdfRecalc()` の1箇所だけ**＝ ① もとの金額 ÷ 2 ／ ② 月額（`fmUnitOf()` から）× 未経過の月数（退職した月の次の月〜前払いのおわりの月）／③ もとの金額。あとから手で直せる
- もとの金額は売上の行（`sales_forecast`。人材名・備考に名前がある行）から選べる（`sale_id` で結び付く）
- 一覧の進み具合はその場で切り替え（`refundQuickSet()`。返金済み／補填完了にすると日付・名前も入る）。モーダルは手動保存（`_manualSave.refundModal` ／ 接頭辞 `rdf_` ／ `sm_refund`）、保存できたら閉じる
- 🔤 **一覧の見出しの【登録日】【発生日】を押すと並べ替え（もう一度で逆順）＝ 列とくらべる値は `REFUND_SORTS` の1箇所だけ**（状態は `_refundUI.sort` / `.dir`・既定は登録日の新しい順。並べるのは `_refundSorted()`＝ 空の発生日は向きにかかわらず最後）
- 一覧の絞り込みに 返金／補填（**`REFUND_HD_FILTERS` の1箇所**。返金＝ `_refundIsRefund()`／補填＝ ③で補填）
- 🔒 **返金先の口座＝ `sales_refund_accounts`（返金1件＝1行）。見られるのは入力した本人と経理担当（白井）だけ**
  - 表は RLS 有効・ポリシーなし＝ 公開キーから直接読めない。読み書きは DB の **`refund_account_get` / `refund_account_set` だけ**（見てよいかは DB の `_refund_acct_ok()`＝ 名前が「白井」で始まる人。⚠️ 画面の `FEE_LOCK_USERS` を変えたら DB も直す）
  - 画面は `_rdfAcctLoad()` / `_rdfAcctRender()` / `_rdfAcctSave()`（［💾 保存］のとき・変えたときだけ）。**入力は1つの枠（`#rdf_acct_text`）だけ＝ 項目ごとに分けない**（そう頼まれた）。保存先は `note` の1列、書いてほしい項目の案内は `REFUND_ACCT_HINT`（銀行名、支店名、口座種別、口座番号）。前の形の列（bank_name など）は `_rdfAcctText()` が1つの枠に寄せて出す
  - ⚠️ `sbFetch` を通さない（操作ログに口座番号を残さない）＝ `_refundRpc()` の1箇所。ほかの人には「🔒 入力済み（だれ・いつ）」だけ。一覧の印は `sales_refunds.has_account`（DB の関数が書く）
- 論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方に入れてある
- 📖 **タブの上の［使い方］＝ `openRefundGuide()`。文章は `REFUND_GUIDE_SECS` の1箇所だけ**（どういった場合に入力するか・登録の入口・種類ごとの入れ方・進み具合・売上の行・気をつけること。場所はもうタブを開いているので書かない）。仕組みを変えたらここも直すこと

#### ✕ 売上管理の［×］（初期費用の行だけ）→ 返金・キャンセルに登録

- **［×］を出す項目は `SALE_CANCEL_ITEMS`（いまは初期費用）の1箇所だけ**。ほかの項目は今までどおり 🗑。右端のボタンは **`_saleRowBtnHtml(s)` の1箇所**、項目の下の印は `_saleCxBadge(s)`
- 押す（`saleCancelRow()`）→「返金・キャンセルページに追加しますか？」→ ［はい］＝ 【返金・キャンセル】のタブへ移って `openRefundModal(null, {sale})` ／［いいえ］＝ 記録せずに今までどおり削除（入れ間違いのとき）
  - 元の売上の行は **`_rdfFrom`（{sale, billed}）の1箇所**。種類は ③ に固定、所属機関・人材・費用・もとの金額（1名ぶんの税込）は売上の行から入れる
  - **請求前**（`billed_date` が空）＝ 対応は「返金・補填なし」に固定。区分（人材の辞退／企業のキャンセル）は必須。保存すると売上の行は **取り消し済み**
  - **請求後**＝ **入金状況（`REFUND_PAY_STATUSES`＝未入金・入金済み・不明）が必須**（`sales_refunds.pay_status`）。保存すると売上の行は **経理の削除待ち**。⚠️ **ただし入金済みなら売上の行は残す**（実際に入ったお金なので削除待ちにしない＝ 合計にも入れたまま・「返金あり」の印だけ）
  - 控え＝ `sales_refunds.sale_billed`（登録したとき請求済みだったか）／`sale_month`
- 売上の行の状態は **`sales_forecast.cancel_state` の1つ**（空＝ふつう／`pending`＝経理の削除待ち／`done`＝取り消し済み）＋ `cancel_at/by`・`cancel_done_at/by`・`refund_id`。**書くのは `_saleCancelMark()` の1箇所だけ**
  - 取り消し済み（`_saleCanceled()`）＝ 行は取り消し線・薄いグレー（CSS の `tr.sale-cx-done`）で残し、**合計・件数・売上内訳・新規決定数に入れない**（`renderSaleMonthTable` の `base` / `rowsLive`）。
    ほかに外すところ＝ 全体目標の実績・請求書CSV（支援委託費以外・申請費用）・手数料管理簿・送り状の自動の✓・決定報告からの初期費用／紹介料の二重チェック
  - 経理の削除待ち（`_saleCxPending()`）＝ 合計には入れたまま（請求済みのため）。**削除（＝取り消し済みにする）は経理担当だけ＝ `_saleCxCanDelete()`（`FEE_LOCK_USERS`）の1箇所**、押すのは `saleCancelDone()`（請求書・売掛金を消したあと）。
    ⚠️ 管理者でも経理担当でなければ消せない（そう頼まれた）。🗑（`deleteSaleRow`）・詳細の削除（`deleteSale`）も同じ守り
- ↩ **売上の行の「返金あり」の印＝ `sales_forecast.refund_id`（`cancel_state` が空のとき）。書くのは `_saleRefundLink()` の1箇所だけ**＝ 返金で対応する（`_refundIsRefund()`）登録で【もとの売上】を選ぶと付く（返金・キャンセルのページから直接登録したものも）。
  売上を選び直した・返金でなくなった・削除したら外す。印は `_saleCxBadge()`、押すと `saleOpenRefund()`（返金・キャンセルのタブでその登録を開く）
- 返金・キャンセルの一覧には 請求前／請求後・入金状況と、売上の行の状態（`_refundSaleNote()`＝ 経理の削除待ち／取り消し済み。`loadRefunds()` が `_refundSaleState` に読む）を出す

### 🙈 売上管理の［金額を隠す］（ほかの部署・外部の方に画面を見せるとき）

- 入口は上の帯の［金額を隠す］／［金額を表示する］の1つだけ（`toggleSaleAmtHidden()`。btnMap の `sales`）。状態は **`_saleAmtHidden` の1つ**＝ 覚えない（読み直すと表示に戻る）
- **金額とみなす文字は `SALE_AMT_RE` の1箇所だけ**（「◯◯円」「¥◯◯」「税抜／税込／内申請 ◯◯」）。人数・件数は隠さない
- 隠し方＝ 画面の文字を `.amt-mask` の箱で包み（**`_saleAmtMask()` の1箇所**）、CSS の `body.sale-amt-hidden .amt-mask` で灰色の帯にする。描き直しは MutationObserver（`_saleAmtWatch()`）が包み直す。売上管理の画面のあいだだけ包む
- ⚠️ 入力欄（モーダル）の中の金額は隠さない

### 🔁 毎月の定期請求（売上管理の［🔁 毎月の定期請求］／ `sales_recurring`）

- 1行＝1つの決まった請求（企業・項目・内容＝備考・単価・数量・請求法人・はじまりの月〜終わりの月）。例：しんこう技研のホームページ保守費用 6,000円（2026-10〜）
- **売上に入れるのは `_saleRecurSync()` の1箇所だけ**（`loadSales` の中で毎回）＝ はじまりの月〜今月のうち、まだ無い月の行を `sales_forecast` に作る。印は **`sales_forecast.recurring_id`**（これで二重に作らない）。先の月は作らない
- 売上管理でその月の行を消すと `_saleRecurSkip()` が `skip_months` に入れて作り直さない。すでに入った行は設定を直しても書き替えない
- 設定画面は `openSaleRecurring()` / `renderSaleRecurring()` / `saveSaleRecurring()`。削除は論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）

### 💴 在留許可手数料の支払状況（外国人材の【⑥ 手数料支払状況】タブ ／ 実体 `visa_fee_notices`）

- 大房から人材チャットに入る「◯◯さんの手数料の決済リンクが届きました！」（本文が @全員・`mentions` は空）を、**KMT DB のトリガー `trg_visa_fee_notice`（`_visa_fee_notice_from_msg()`）が1件＝1行にして入れる**（一意は完了報告のURLの `r=`＝ `token`。人材・企業は部屋から。失敗してもチャットの書き込みは止めない）。2026/12/22 に前の32件も入れた
- 📣 **はじめて届いたとき、同じトリガーがメイン・サブ担当・人材担当・総務（`users.team='総務'` の有効なユーザー）を @メンションした返信を1件入れる**（送り主は「システム（手数料支払状況）」・名前は `_kmt_staff_full_one()` でフルネーム・`mentions` に同じ名前＝ 🔴自分あて）。⚠️ 返信の本文に「決済リンクが届きました」「form/pay/?r=」を入れない（トリガーが拾うため）。返信が入らなくても記録とチャットは止めない
- KMT が持つのは **企業・人材に案内したかだけ**＝ `guide_status`（todo／done）・`guide_to`（`FEE_NOTICE_TO`）・`guide_method`（`FEE_NOTICE_METHODS`）・`guided_at` / `guided_by`・`note`。書くのは `saveFeeNotice()` の1箇所（入力は `openFeeNotice()`）
- 大房側の記録（支払済み・完了報告の日時・払った人）は参考＝ 大房DBの **`kmt_fee_status(p_tokens)`**（`shinsa_archive.fee_report_token` で引く・読むだけ・300件まで）を `ofusaRpc` で読む。⚠️ 大房の「報告済み」は KMT への報告なので、案内したかの判定には使わない（支払済みのものだけ未案内から外す＝ `_feeTodoOf()`）
- 🔔 **未案内の判定は `_feeTodoOf()`、だれに出すかは `_feeNoticeIsMine()` の1箇所だけ**（その企業のメイン・サブ担当・人材担当＝ `_renHasName`／`FEE_NOTICE_ALL_TEAMS`＝総務は全件）。上の🔔 `#feeNoticeAlerts`・マイページ `#myFeeNoticeAlerts`＝ `updateFeeNoticeAlerts()`。期限まで `FEE_NOTICE_SOON_DAYS`(3)日を切ったら点滅。読み込みは `loadFeeNotices()`（起動時・マイページ・5分ごと・タブを開いたとき）
- 💬 **チャットの決済リンクのメッセージの下の枠＝ `_feeChatPanelHtml(m)` の1箇所**（`renderSingleMessage` の bodyHtml の最後。行を引くのは `_feeOfMsg()`＝ chat_message_id → 本文の r=。まだ読んでいなければ1回だけ読み直す＝ `_feeLazy`）。
  ［案内します］＝ `feeChatMark(id,'doing')`（`guide_status`＝doing・まだ未案内に数える）／［案内済み］＝ `openFeeNotice(id,{fromChat:true})` → 保存で done／どちらもその決済リンクへの返信を1件送る＝ `_feeChatPost()`（本文は「【手数料支払状況】…→ 案内します／案内済み」。⚠️ 「決済リンクが届きました」「form/pay/?r=」を本文に入れない＝ トリガーが拾うため）。
  ［支払状況を開く］＝ `openFeeStatusPage(id)`（その行を光らせる＝ `_feeFlashId`）。状態の言い方は `_feeStateText()` の1箇所
- ✅ **支払済みは `_feePaid()` の1箇所だけ**＝ 大房で支払済み ／ KMT側で確かめた（`visa_fee_notices.paid_at` / `paid_by`。案内の画面の［支払済み（KMTで確認した）］＝ `saveFeeNotice` が書く）。2026/12/22 に KAKAN SUKANDI さんを KMT確認で支払済みにした
- 🗂 **タブは `FEE_TABS` の1箇所だけ**＝ 未案内（`_feeTodoOf`）／未支払（案内済み・大房でまだ支払済みでない）／完了（大房で支払済み＝ `_feePaid`）／すべて。読むのは `_feeTabOf()`
- 💴 **［手数料について］＝ `openFeeInfo()`**（O-Link と同じ料金表＋入管庁のリンク）。金額は `FEE_INFO_OLD` / `FEE_INFO_TABLE` / `FEE_INFO_PR_NEW`、リンクは `FEE_INFO_LINKS`、表は `_feeInfoHtml()` の1箇所だけ（画像は使わない）
- ⚠️ 大房のメッセージの書き方（許可の内容：／お支払い金額：／お支払い期限：／お支払いはこちら：／form/pay/?r=）が変わったら、トリガーの正規表現も直すこと

### 📦 【過去】の売上（2020年11月〜2025年12月 ／ `sales_past`）

- これまでの Excel（KMT売上管理ver2）の月ごとのシートから取り込んだ売上。**読むだけ**で、アプリからは書き込まない
- ⚠️ **今の売上（`sales_forecast`＝2026年1月〜）とは別の表。** 混ぜていないので、月のタブ・請求情報・
  支援委託費の同期・手数料管理簿・全体目標には出ない（2026年のデータには一切さわらない）
- 列は Excel のまま残す＝ `item_raw`（通常委託費・新規委託費など元の書き方）／`item_name`（集計用に
  支援委託費・初期費用・人材紹介料・申請費用・通訳・翻訳費用・その他 にまとめたもの）／
  作成日・請求日・入金が日付でないとき（「済」など）は `made_text` / `billed_text` / `paid_text`。
  「大房側から請求」の行は `kmt_entity='大房行政書士法人'`。どのシートの何行目かは `src_sheet` / `src_row`
- 見る場所は2つ
  - 売上管理【📦 過去（〜2025年）】タブ（`renderSalesPastTab` / `renderSalesPastRows`。読み込みは `_salesPastLoad()` の1回だけ）
  - マイページ【評価制度】の社内全体のページ（`_evCoLoad` が `SALES_PAST_SELECT` で読む）
- 評価制度で過去の行をそろえるのは **`_salesPastRows()` の1箇所**（申請費用・立替費用を落とす＝今の売上と同じ数え方）。
  **今の売上がある月より前だけ**を足す（同じ月を二重に数えない）
- 📊 **年ごとの売上（内訳の比率と前年比）は `_evYearSales()` / `_evYearSalesHtml()` の1組だけ**。
  内訳の分け方と色は **`EV_YEAR_ITEMS` の1箇所**（書いていない項目は「その他」）。
  今年の伸び率は「通年（登録ぶん）」と「同じ期間（1月〜先月）」の2つを出す
- 毎月の売上の増減（`_evCompanyCalc` の `sales`）も過去ぶんを足すので、`EV_COMPANY_SALES_FROM`（2024-01）から数える
  （＝社内全体の点の「毎月の売上」の月平均も2024年1月からになる）

### 💹 評価制度の 3-2 決算期の切り替え ／ 3-3 決算期ごとの損益（管理者だけ）

- **株式会社KMT の決算日は6月30日＝ 決算期は `KMT_FY_START_MONTH`(7) 月〜翌年6月**。期の区切りは **`_evYearKey()` / `_evYearIdx()` / `_evYearLabel()` の3つだけ**（暦年／決算期の両方）。3-2 の切り替えは `_evYearMode`（`setEvYearMode()`）
- 3-3 の決算の数字は DB の **`fiscal_results`**（`fy`＝期のはじまりの年。RLS 有効・ポリシーなし・公開キーの権限なし）。読むのは `fiscal_results_get(p_user_id)`（入館証＋管理者）、書くのは `fiscal_results_save(p_user_id, p_pin, p_row)`（管理者＋暗証番号・`_delete` で削除）
  - ⚠️ **kmt.html・CLAUDE.md に決算の数字を書かない**（公開リポジトリ）。2026/12/30 に R6.7〜R7.6・R7.7〜R8.6 の2期を決算書から入れた
  - 入れるのは 売上高・値引/戻り高・販管費・営業外収益/費用・特別利益/損失・法人税等（`EV_FIS_FIELDS`）。営業利益・経常利益・当期純利益は **`_evFisCalc()` の1箇所**で計算する
  - 画面は `_evFiscalHtml()`（管理者でなければ何も出さない）、入力は `openFiscalEdit()` → `saveFiscal()`。読み込みは `_evCoLoad` の中の `_evFisLoad()`
  - 「システムの売上（参考）」は売上管理の合計を同じ区切りで出したもの（一般社団法人KMT も入る＝ 決算書とは合わない）

### 🌏 評価制度の「1-3. 各期の目標達成・支援人数・売上（国籍別）」

- 社内全体のページ（`_evCompanyHtml`）の 1-3。**数えるのは `_evQuarterNat()`、画面は `_evQuarterNatHtml()` の1箇所だけ**。
  期は全体目標（`sales_targets`）がある年の4期＋ **通年（`EV_Q_ALL`＝その年の1〜12月。目標は4期の合計・比べる相手は前の年の通年）**。目標は `kmt_target`（決定）＋ `intro_target`（紹介。空なら「紹介なし」）
- 国籍の行は `MR_SUPPORT_TEAMS`（月報と同じ5か国＋その他）＋ `EV_NAT_UNKNOWN`（不明）
  - 決定人数＝売上の初期費用の数量。**国籍は人材名から引く**（`_evNatOfName()` ＝ workers・intro_decisions・candidates の名前 → 国籍）
    - 名前のくらべ方は **`_evNameKey()` の1箇所だけ**（（ニックネーム）・日本語のメモ・記号を落とし、ローマ字の語を並べ替えてつなぐ＝ 姓名の順が逆でも同じ）。名前の欄を人ごとに分けるのは `_evNamesOf()`（改行・、・,・，）。
      ぴったり当たらないときは、語が片方に全部入っている名前が1つの国籍に決まるときだけ使う（`_evNatOfName()`）。まだ「不明」に残るのは、売上に人材名が無い・名簿に無い・つづりがちがう・国籍が空 のどれか
  - 支援人数＝期末の月の `_mrSupportOf()`（月報・実績と同じ。今の期は今月）
  - 売上＝名前がある行はその人の国籍、**名前の無い支援委託費は所属機関の期末の支援人材の国籍の割合で按分**（`_evCoNatMix()`）
- ⚠️ **2026年1〜6月の今の売上（`sales_forecast`）には支援委託費しか入っていない**。
  その月の初期費用・紹介料などは `sales_past` に Excel から足してあり（`worker_name` は備考から取り出した人材名）、
  **今の売上と過去を1本にするのは `_salesMergeRows()` の1箇所だけ**（`SALES_PAST_ADD_UNTIL` までの月は過去の表の支援委託費以外を足す）

### 💴 支援委託費の表（人材 × 月）

- セルの操作は2つ。**クリック＝確定の付け外し／ダブルクリック＝編集**。
  クリックはダブルクリックと重なるので `_fmClickTimer` で少し待ってから実行する
  （待っている間にダブルクリックが来たら取り消す）
- ✏️ **編集中に欄の外を押したら「保存するだけ」**＝ 押した先のセルの確定（クリック）は飲み込む。
  **見るのは `_fmSwallowClick` の1箇所だけ**（編集中の pointerdown で立て、次の click で下ろす）。
  > ⚠️ 以前は、数字を打って Enter を押さずに別のセルを押すと、**保存と一緒に押したセルの確定まで切り替わっていた**
- ➖ **空のまま保存すると「請求なし」＝金額0**（以前は計算値に戻っていた。やめるときは Esc）。
  「ー」「-」「.」「なし」など**請求なしとみなす文字は `_fmNoBillText()` の1箇所だけ**で、保存すると金額0にそろえる
  （2026/10/14 にDBの31件もそろえた）。**表示は右寄せの「ー」（`FEE_NOBILL_MARK`）**＝ 期間外のセルも同じ
  - 数字はマイナス（返金）も金額として入る（「-120000」「－120,000」）
- ⚡ **重くしないきまり**（2026/11/26。1,059名 × 37か月＝4万マスで、1回描くのに0.3秒・HTML 5.7MB・1クリックごとに表ぜんぶを描き直していた）
  - **1行を作るのは `_fmRowHtml(w, ctx)` の1箇所だけ**（`ctx`＝ `_fmCtx()`。見出しは `_fmHeadHtml()`、合計の行は `_fmTotCells()`）。行は `<tr data-wid>`、行ごとの金額は `_fmRowVals`（人材id → 月ごとの値）・表に出した人は `_fmLastWs`
  - **1マスを直したら `_fmRefreshAfterCell(mno)`＝ その人の行・見出し・合計・件数だけ差し替える**（`fmToggleConfirm` / `fmSaveOverride`）。⚠️ 未確定・特記事項の絞り込み中は行が出入りするので全体を描き直す
  - 描くときは はじめ `FM_FIRST_ROWS` 行だけ出し、残りは `FM_CHUNK_ROWS` 行ずつあとから足す（重なったら古いほうは `_fmRenderSeq` で止める）
  - ⚠️ **マスに title・data-val を書かない**＝ title はマウスを乗せたときに `fmCellHover()` → `_fmCellTip()` が作る。ダブルクリックの金額は `_fmRowVals` から引く
  - 見出しの未確定の件数は表に出した人（`_fmLastWs`）を渡して数える（`_fmUnfixedCount(m, list)`＝ 37か月ぶん絞り込みをやり直さない）。検索欄は `fmSearchSoon()`（250ms 待つ）
- ✏️ **ダブルクリック＝ 小窓（`#fmEditModal`）で 金額・📝 特記事項・✅ 確定 を直す。開くのは `fmCellEdit()`、書くのは `fmSaveOverride(mno, m, raw, opt)` の1組だけ**（その場の入力欄はやめた）
  - 💴 **金額の欄は数字だけ**（数字・カンマ・マイナス・円・万＝ `FM_AMT_CHARS_RE` の1箇所。打った先から `fmEdAmountFilter()` がほかの文字を落とす／`fmEditSave()` も数字でなければ保存しない）。**退職日などの事情は特記事項に書く**。
    前に文字（例「2号申請」）で入れたセルは、開くと金額の欄を空にしてその文字を特記事項に移す（`_fmEdit.textMove`＝ 保存で金額は請求なし＝0）。⚠️ `fmSaveOverride()` は古い文字の値を読むために文字も受け取れるまま
  - 開いたときの金額の文字は `_fmEdit.init`＝ **金額の欄をさわっていなければ金額は書き替えない**（`opt.keepAmount`。特記事項だけ入れても計算値のまま）
  - 特記事項は **`worker_fee_overrides.note`**（＋ `note_at` / `note_by`）。**あるかの判定は `_fmNoteOf()` / `_fmHasNoteIn()` の1箇所だけ**＝ セルの黄色（`.fmx td.fmcell.hasnote`＝右上の三角・ほかの背景より優先）・
    ツールチップ・上の［特記事項あり］（`#feeNoteOnly`＝ `_fmVisibleWorkers()` でしぼる・件数は `#feeNoteOnlyLbl`）が同じものを見る
  - 返金あり＝ **`worker_fee_overrides.refund`**（＋ `refund_at` / `refund_by`）。小窓のチェック（`#fmEdRefund`）で付け外し、書くのは `fmSaveOverride` の `opt.refund`（変えたときだけ）。マスの左上に赤い「返金」（`.fmx td.fmcell.refund::before`）。金額は変えない
    - ↩ **返金ありを新しく付けて保存したら `_fmRefundToPage()` の1箇所が「返金・キャンセルに追加しますか？」とたずねる**＝［追加する］で `openRefundModal(null, {fee})`（種類＝② 前払いの支援委託費・人材・月額・その月・特記事項をメモに入れて開く。あとは手動保存）
    - 💴 **そこから新しく登録できたら、返金額（税抜）をその月のセルにマイナスで入れる＝ `_rdfFeeCellWrite()` の1箇所だけ**（元のセルは `_rdfFeeCell`＝{mno, month}。`fmSaveOverride()` を通す＝ 特記事項・返金あり・確定はそのまま／月次確定ずみの月は入らず知らせる）。あとから返金・キャンセルを直してもセルは変わらない
  - 🚫 特記事項の言い方に絵文字を付けない（そう頼まれた）
  - ⚠️ 特記事項だけの行は「手入力」（`_fmOvHasValue()`）に数えない＝ 金額は計算値のまま。確定を外しても特記事項がある行は消さない（`fmToggleConfirm`）
- **確定＝濃字だけ**（`.fmcell.fixed`）／**未確定＝淡字＋薄い赤の背景**（`.fmcell.unfixed`）。
  CSSはこの2つの1箇所。**確定に線や背景色は付けない**（表がうるさくなって見づらかった）
- 実体は `worker_fee_overrides`（`management_no` ＋ `billing_month` で1行）。
  1セル＝ `{ amount, text_value, confirmed }`
  - `amount` … 金額（数字を入れたとき）。`null` なら計算値のまま
  - `text_value` … **数字以外を入れたとき**（例「2号申請」）。金額は0であつかう
  - 数字かどうかの判定は `fmSaveOverride` の中の1箇所（全角数字・カンマ・円・万に対応）
- 画面での読み方は **`_fmOvOf()` / `_fmOvHasValue()` / `_fmOvAmount()` の3つ**を通す
  （古い「数値だけ」の形も読めるようにしてある）
- 確定を外したときに金額も文字も無い行は消す（`fmToggleConfirm`）
- **記録が無い月は `FEE_CONFIRMED_UNTIL`（2026-07）までを確定ずみ**とみなす。
  判定は **`fmIsFixed()` の1箇所**。既定と同じ状態に戻すだけの操作では行を作らない
- **当月でまだ確定していないセルは赤字＋濃いめの薄赤**（`.fmcell.todo`）。今月の列は薄い青（`.thism`）
  - **背景は `.fmx td.fmcell.unfixed` / `.fmx td.fmcell.todo` と書く。**
    `.fmx td.thism`（今月の列の薄い青）のほうが強いので、`.fmcell.xxx` だけだと
    今月の列で薄赤が消える（実際に消えた）
- **月のセルは幅を固定して折り返す**（`.fmx th.mo,.fmx td.fmcell` の1箇所＝74px・`word-break`）。
  「2号申請中のため停止」のような文字を入れても横に広がらず、全部見える
- **年では切り替えない。** 期間は `fmMonthList()`（24か月前〜12か月先）を作って**横スクロール**。
  開いたときは `fmScrollToDefault()` が**今月の列を一番右**に合わせる（＝1年前あたり〜今月が見える。
  「1年前を左端」にすると今月が見切れるので、右端そろえにしてある）。［📍 今月へ］で戻せる。
  位置合わせは**画面上の位置から測る**（`offsetLeft` は入れ子や余白でずれる）
- 💴 **人材ごとの委託費＝ `workers.fee_per_person`**（空＝所属機関の `companies.fee_per_person` に従う）。
  **使う金額を決めるのは `fmUnitOf(w, c)` の1箇所だけ**（予定の金額 `fmWorkerMonthFee`・表の描画・売上への同期・請求書CSV が通る）
  - 表の【委託費】の欄を押すとその場で直せる（`fmUnitCellHtml()` → `fmUnitEdit()` → **書くのは `fmSaveWorkerUnit()` の1箇所**。
    `workers.fee_per_person_log` に `{date, from, to, own, at, by}` を先頭に1行足す）。空・企業と同じ金額は null に戻す
  - 企業の設定額とちがう人は赤字（判定は `fmUnitDiffers()`）。⚠️ 手で入れた月の金額（`worker_fee_overrides`）と実績は今までどおりそちらが先
- **氏名〜在職ステータスの5列は固定**（`.fz1`〜`.fz5`）。年計の列は無し
  - ⚠️ **スマホ（`@media(max-width:640px)`）では氏名・企業名の2列だけ固定にする。**
    5列ぶん（586px）が画面幅を超えると、月の列が固定列の下に隠れて
    **横スクロールしても出てこない**（実際に出てこなかった）
  - この上書きは **`.fmx .fz` の定義より後ろ**に書くこと（同じ強さなので前に書くと負ける）
  - 上の「確定処理依頼」の説明（`#feeMgmtNote`）は**どの画面幅でも最初はたたむ**＝
    見出しと1行だけ出し、押すと箇条書き（`.fmnote-more`）まで開く（［▼ 詳しく見る］／［▲ 閉じる］）。
    **開閉は `#feeMgmtNote` の `.open` の1つだけ**。開いたままだと表が画面の下に押し出されるため
- ↔ **表の上に横スクロールのつまみと ◀ ▶**（`#feeHScrollBar`）。表の下まで行かなくても左右に引っぱれる。
  **つなぐのは `bindHScrollBar(本体, 入れ物, みぞ, つまみ)` の1箇所だけ**（支援委託費＝`fmBindHScroll()`／申請記録＝`renderApplyRecords` の最後が呼ぶ。
  表を描き直すたびに呼んで大きさを測り直す。window の resize は `[data-hs]` の本体をまとめて測り直す1回だけ）。◀ ▶ は `fmHScrollStep()`（3か月ずつ）
  - ⚠️ **ブラウザのスクロールバーを写す作りにしない**（Mac などは使っていないときに消えるので、つまみが見えない）。
    自前の「みぞ（`#feeHScrollTrack`）＋つまみ（`#feeHScrollThumb`）」を pointer イベントで動かす
  - 横にあふれていないときは出さない
- **氏名を押すと人材の詳細／企業名を押すと所属機関の詳細**が開く。
  リンクを作るのは **`fmOpenLink()` の1箇所**。表全体（`#feeMatrixTable`）に
  クリック＝確定・ダブルクリック＝編集が付いているので、**`event.stopPropagation()` は必須**
- 画面の上の案内文（「確定処理依頼」）は **`renderFeeMgmt` の中の1箇所**にまとめてある
- 絞り込みは メイン担当／サブ担当／**国籍**／フリーワード。選択肢を作るのは
  **`fmFillStaffFilters()` の1箇所**（いま表に出しうる人材から作るので、いない国籍は出ない）。
  国籍の `<option>` は**必ず `value` に生の国籍名を入れる**（表示は旗付きなので、
  value が無いと「🇻🇳 ベトナム」で比較してしまい一致しない）
#### 📅 日付の打ち間違い（年がおかしい）

- **表の開始月・終了月は `_fmYm()` の1箇所を通す**（`fmWStart` / `fmWEnd`）。
  年が `FEE_YEAR_MIN`〜`FEE_YEAR_MAX`(2000〜2100) の外なら打ち間違いとみなして飛ばし、次の日付（配属日）を使う
  - > ⚠️ **過去の事故**: 224-001 の入国日が「2203-03-23」（2023の打ち間違い）だったので、
    > 開始月が2203年になり**支援委託費の表にまったく出なかった**（`billing_start_month` → `entry_date` → `joined_date` の順に見るため）
- 🚫 **外国人材の 💾 保存は、年がおかしい日付の欄があると止める**（`saveWorker` の先頭）。
  **見るのは `_badDateInputs(root)` の1箇所だけ**＝ モーダルの中の `input[type=date]` で、
  年が4桁でない・`DATE_YEAR_MIN`〜`DATE_YEAR_MAX`(1900〜2100) の外のもの。その欄まで移動して光らせる
  - 欄の名前は **`_badDateLabel(el)` の1箇所**（行の中の欄＝通算期間の就労先・日本住所は項目名を持たないので行の種類から作る。
    5年満了日は「10番の就労先の日付から自動計算」と書き添える）
  - 💬 **［チャット開始］（`saveAndStartChat`）は、直していなければ保存せずに開く**。保存が止まったときも［保存せずにチャットを開く］を選べる
    （以前は保存が止まるとチャットそのものが開けなかった）
- ⌨️ **日付の欄を打っているあいだは行を描き直さない＝ `_afterDateTyping(fn)` の1箇所だけ**（欄から離れたときに1回だけ描き直す）
  - > ⚠️ **過去の事故**: Chrome は年を1けた打つたびに change を出す（0002 → 0020 → 0202 → 2022）。
    > 日本住所（`updateJpAddrRow`）と通算期間の就労先（`updateTokuteiRow`）はそのたびに行を描き直していたので、
    > 欄が作り直されて続きが打てず、**0222年・2205年・0020年のまま保存されていた**（2026/10/13 に人材6名で見つかった）
  - ⚠️ **打っている途中かを `document.activeElement` だけで見ない**＝ Chrome は年→月→日の区切りを移る瞬間に、
    フォーカスが一瞬 body にある状態で change を出す。どの欄かは event の target で見て、すぐあと（setTimeout 0）に
    まだその欄にいれば離れる（blur）まで待つ（ver.20261013.6 まで、これで1文字目から打てなかった）
  - ⚠️ **change で行を描き直す日付の欄を足すときは、必ず `_afterDateTyping()` を通すこと**

#### 🔒 月次確定（月のロック）と 🔎 未確定の絞り込み

- **ロックされているかは `_fmIsLocked(m)` の1箇所だけ**（実体は `fee_month_locks`。1行＝1か月）。
  ロックすると**その月は編集できない**（確定の付け外しも金額の書き替えも止める）＝
  `fmToggleConfirm` / `fmSaveOverride` の先頭で見る。セルからは `.ed` を外して `.mlock` にする
- **ロックできるのは `FEE_LOCK_USERS`（経理担当＝白井）＋ 管理者**（`_fmCanLock()` の1箇所。
  名字だけでもフルネームでも合う＝`_renNameIn()` を通す）。
  入口は月の見出しの 🔓/🔒（`fmToggleMonthLock()`）。**未確定が残っていると件数を出して確認する**
- 🗂 **在職ステータスの絞り込みは複数選択＝ 選んでいるものは `_fmStSel` の1箇所だけ**（空＝全ステータス）。選択肢は `_fmStOpts()`（表に出しうる人材のステータス＋特定技能2号）、当たるかは `_fmStHit(w)`、ボタンとパネルは `renderFmStPanel()` / `toggleFmStPanel()`
- 📅 **未確定の絞り込みに出す月は先月と今月だけ＝ `FEE_UNFIXED_PICK_BACK`（今月から何か月前まで）＋ `_fmUnfixedPickMonths()` の1箇所**（「未確定がある人だけ」もこの月だけを見る）
- **未確定かどうかは `_fmUnfixedOf(w, m)` の1箇所だけ**。
  絞り込み（「未確定」の選択欄）も、見出しに出る件数（`_fmUnfixedCount`）も同じものを見る
- 表に出す人材を作るのは **`_fmVisibleWorkers()` の1箇所**（描画も件数もここを通る）

#### 表に出さない人材＝「除外者」

- 除外者は2種類あるが、**まとめて `_fmIsExcluded()` の1箇所で判定する**。
  既定ではどちらも出さず、「**除外者を表示**」にチェックを入れると両方まとめて出る

  | 種類 | 実体 | 外し方 |
  |---|---|---|
  | ✕で手動で外した人 | `fee_excluded_workers` | 氏名の ✕ |
  | 退職済で直近1年に記録がない人 | 自動判定 | 自動 |

- 🔑 **✕の除外は人材ごと（`fee_excluded_workers.worker_id`）に持つ。判定は `_fmManualExcl(w)` の1箇所だけ**
  （`FEE_EXCLUDED` のキーは `'id:<人材id>'`。人材idの無い古い行だけ `'mno:<管理番号>'`）。
  `fmExcludeWorker(id)` / `fmRestoreWorker(id)` は**人材idを受け取る**
  - > ⚠️ **過去の事故**: 以前は管理番号が主キーだったので、**同じ管理番号の人材が2人いると、
    > 片方（退職・辞退）を✕で外しただけで、もう片方（在職中・配属前）まで表から消えた**
    > （076-001 ELPIS ELIK SIADARI・214-001 MUSLIM ANSORI。2026/09/30 に直した）
  - ⚠️ 金額・確定（`worker_fee_overrides`）と ↩ の自動除外の解除（`fee_kept_workers`）は**いまも管理番号で持つ**＝
    管理番号がかぶると2人で共有になる。**そもそもかぶらせない**のが本筋なので、
    外国人材の 💾 保存で **`_confirmMnoUnique()` の1箇所**がDBに聞いて、かぶっていれば確認を出す
    （**どちらも退職済なら重複でもよい**＝ 確認を出さない。判定は `_mnoDupOk()` の1箇所）
- **どちらも ↩ で1人ずつ表に戻せる。戻す処理は `fmRestoreWorker()` の1箇所**
  - ✕で外したぶん … `fee_excluded_workers` から消す
  - 自動除外ぶん … **`fee_kept_workers` に入れて残す**（`FEE_KEPT`）。
    自動判定だけだと開き直すたびにまた消えてしまうため
  - 戻した人をもう一度外すのは今までどおり ✕（`fee_excluded_workers` に入る）
- **退職済で「直近1年（今月を含む12か月）」に何も入っていない人材**の判定は
  **`fmHasRecentRecord()` / `_fmRetiredNoRecord()` の1箇所だけ**
  - 「入っている」＝手入力（`_fmOvHasValue`。金額でも文字でも）があるか、実績（`FEE_ACTUALS`）の
    金額があること。**予定（自動計算）は入力ではないので数えない**
  - `FEE_KEPT` に入っている人は自動除外しない（`_fmRetiredNoRecord` の先頭で見る）
  - セルに何か入力しても自動で表に戻る（`fmHasRecentRecord` が true になるため）
- ⚠️ **✕で外したのに、いまは🤝 支援人材（`workerBucket()`＝'support'）の人は、表の上（`#feeMgmtNote`）に赤い注意を出す**。
  判定は **`_fmExclStale(w)` の1箇所**（テスト用の人材は除く）。だれがいつ外したか（`fee_excluded_workers.excluded_by` / `excluded_at`）は
  `FEE_EXCL_INFO` ＋ `_fmExclInfoText()` で、注意と ↩ の title に出す。✕の除外は自分では消えないので、KMT支援に戻った人が黙って請求から抜け続けないため
  - ［このまま除外］（`fmExclStaleAck()`）＝ 請求しないと確かめた人は `fee_excluded_workers.stale_ack_at` / `stale_ack_by` を入れて注意から外す（`FEE_EXCL_INFO[..].ack`）
  - > ⚠️ 2026/10/30 に「067-021・067-022 が出ない」と言われた＝ 10/1 に白井さんが✕で外していた（どちらも KMT支援外なのでそのままで正しい）
- 「除外者を表示」の横に人数の内訳は出さない（ラベルは文字だけ）。
  表から居なくなった人は、チェックを入れれば全部出るので、そちらで確認する

#### 📄 請求書CSV（マネーフォワード クラウド請求書）

支援委託費の表の金額から、そのまま取り込めるCSVを書き出す。
入口は画面右上の［📄 請求書CSV］（`openMfInvoiceCsv`）。月を選ぶ → 一覧で確かめる → 法人ごとに落とす。

- **列の並び・件名・支払期限・敬称・タグ・単価のきまりは `MF_*` の一かたまりだけ**。
  請求内容を組み立てるのは **`mfBuildInvoices(ym)` の1箇所**で、
  **プレビューもCSVも必ずここを見る**（画面と出力が食い違わない）
- 1企業＝請求書1件（「請求書」行1つ＋人数ぶんの「品目」行）。
  金額が0の月は出さない（**マイナス＝返金は出す**）。
  文字が入っているセル（「2号申請」など）は金額0なので出ない＝⚠️で人数を知らせる
- **枝番（`folder_no` に `-`）の企業は親にまとめる**＝工場別に請求書を分けない
  （株式会社YSK（佐賀）／モスニック株式会社茨城工場 など）。
  **判定は `feeParentNo()` / `feeGroupRep()` の1箇所だけ**で、
  **売上管理への同期（`computeCompanyFeeAggregates`）とまったく同じきまり**を使う（必ず同じ内容になる）。
  親になる行は「枝番でない → 請求法人が入っている → 請求タイミングが入っている」の順で選ぶ
  - ⚠️ **会社名では絶対に判定しない。** 以前は売上側だけ `'株式会社YSK'` をベタ書きしていたので、
    企業名を直すと統合が黙って壊れる状態だった
- 🏬 **店舗ごとに請求書を分ける企業は `MF_SPLIT_BY_WORKPLACE` の1箇所だけ**（いま `'203'`＝株式会社ラポール）。
  その企業だけ、**人材の就業場所（`workers.workplace_name`）ごとに1通**にし、取引先名称も店舗名にする
  （「株式会社ラポール（蒲田店）」）。**判定は `folder_no`**（企業名を直しても壊れない）。
  就業場所が空の人材は企業名のまま1通にまとまるので、⚠️で知らせる。
  売上管理への同期（`computeCompanyFeeAggregates`）と送り状は**分けない**（今までどおり1社1行・1社1通）
- **株式会社KMT と 一般社団法人KMT は別のCSV**（`MF_ENTITIES` の1箇所。振込先の口座もここ。
  株式会社＝普通 0683512／一般社団法人＝普通 0693258 と口座が違う）。
  `companies.kmt_corp_type` が空の企業は株式会社KMTに入れ、⚠️で知らせる

| CSVの項目 | 出どころ |
|---|---|
| 取引先名称・敬称 | `companies.name`（法人名なら御中／個人名なら様＝`_mfHonorific()`） |
| 件名 | 請求サイクル × 請求タイミング（`_mfSubjectRange()`）。当月末・初月末＝その月からNか月／終月末＝その月で終わるNか月／翌月末・終月の翌月末＝前の月で終わるNか月 |
| 請求日・売上計上日 | その月の末日 |
| お支払期限 | 振込＝**翌月末**／口座振替＝**引落日**（下の節）。`billing_timing` に「翌々◯日払い」と書いてあればそちらが優先（内村組・カワイ＝翌月末+10日／澤幡製作所＝+5日）。決めるのは `_mfDueDate()` の1箇所 |
| 請求書番号 | `K` + `folder_no`(3桁) + `-` + yyyymm + **通し番号(001から)**。並びはK番号の順 |
| タグ | 請求方法（送付）, 支払方法〔, 税込〕。**`口振` は `口座振替` に直す**（`_mfPayMethod()`）。**書き出したときの所属機関の内容が正**（元のExcelのタグは見ない） |
| 備考・振込先 | 支払方法で決まる（`MF_PAY` の `note` と `MF_ENTITIES` の `bank`。口座振替は振込先「-」） |
| 品名 | `人材名 様` |
| 単価 | その月のセルの金額 ÷ 請求サイクルの月数。**税込請求の企業だけ「×1.1 を10円単位に丸めた額」**（`_mfUnitPrice()`） |
| 数量・単位 | 請求サイクルの月数 ／ `か月` |
| 品目消費税率 | `10%` |

- **企業名を直しても紐づきは壊れない**（人材・チャット・面談記録・売上・書類の履歴などは全部 `company_id`）。
  名前で照合しているのは **決定報告履歴タブ（`_drCoNorm`）の1箇所だけ**で、
  株式会社/(株)・全角半角・スペース・記号の違いは吸収する。
  **カッコ内や工場名を足す／消すときだけ照合キーが変わる**ので、そこだけ確かめる。
  請求書CSVの敬称も名前で決まるので（`_mfHonorific`）、法人格を足すと 様 → 御中 に変わる
- 🧾 **［請求］にチェックが入った【支援委託費】の売上の行は `syncShienFees` が書き替えない・消さない**（請求した金額を勝手に変えない）。
  いまの支援委託費の表と違っていれば **`_shienBilledDiff`（売上の行id → 今の表の値）の1箇所**に入れ（`_shienNoteDiff()`）、
  売上管理の表の［金額（税込）］の下に「⚠️ 支援委託費の金額に変更があります」／0円なら「⚠️ 支援委託費が0円になりました」（`_shienDiffNote()`）と、表の上に件数を出す
  - ［今の金額にする］＝ `shienDiffApply()` ／［このままにする］＝ `shienDiffKeep()`＝ `sales_forecast.shien_ack`（`{incl, at, by}`）に残し、
    **表の税込がその値のままなら出さない**（また変わったら出る）
  - ⚠️ ［請求］のチェックを外すと、次に開いたときから今までどおり表の値で書き替わる
  - 🚪 **退職などで ✕ 除外した人は、請求済みの月の「変更あり」にしない**＝ くらべる値は `computeCompanyFeeAggregates(ym, {keepRetiredExcl:true})`。
    入れるのは **`_fmBilledKeepExcl(w)` の1箇所**＝ ✕ で外した人のうち、いま 📦 過去の人材（`workerBucket()`＝'past'）の人だけ。
    在職中のまま ✕ で外した人は今までどおり変更として出す。まだ請求していない月の行は今までどおり除外して書き替える
- 🧮 **税込が丸い契約の企業の1人ぶんの税込は `feeInclRound(excl)` の1箇所だけ**（売上への同期 `computeCompanyFeeAggregates` と請求書CSV `_mfUnitPrice` が通る）。
  その税抜が「10円単位の税込÷1.1」の四捨五入か切り捨て（54,545／18,181）なら10円単位（60,000／20,000）、
  それ以外＝日割りなどの半端（43,402）は1円単位で四捨五入（47,742）
  - > ⚠️ **過去の事故**: 以前は全部10円単位に丸めていたので、日割りの人が 47,742円 → 47,740円 になっていた（旭食品工業 2026年9月 107,740円）
- **税込請求かどうかは `companies.tax_included`**（所属機関の【契約・委託費】のチェック）。
  委託費が10円で割り切れない企業（18,182円 など）＝契約が税込のきりのよい金額の企業に付ける
- **Shift_JIS で書き出す。** ブラウザに「Shift_JISで書く」機能は無いので、
  **`TextDecoder('shift_jis')` から逆引きの表を1回だけ作る**（`_sjisTable()` / `sjisBytes()`。
  外部ライブラリを増やさない）。表に無い文字（① 髙 絵文字）は `?` にしてトーストで知らせる
- 出す前の⚠️は **`_mfWarnings()` の1箇所**（送付方法が空／請求法人が空／請求サイクルが空／
  文字が入っている人材／その月の未確定）。1件＝ `{ t:見出し, items:[{label, sub, note, open}] }` で、
  **`items` を付けると［▼ 一覧を見る］がその場に開き、行を押すとその人材・企業が開く**
  （出し方は `_mfWarnHtml()` / `_mfWarnToggle()` の1箇所）
  - ⚠️ **数える相手は「表に出ている人」＝除外者を除いた全員**（`_fmIsExcluded()` の1箇所）。
    `_fmVisibleWorkers()` を見ると担当や国籍の絞り込みで件数と中身が食い違い、
    `FEE_EXCLUDED` だけで見ると**退職済で直近1年に記録がない人**（表に出ていない）まで数えて、
    確定ずみの月なのに「未確定が150件」と出る（実際に出た）
- ⚠️ **モーダルは広くする**（`#mfCsvModal .modal-box` の1箇所＝1180px）。
  既定の幅だと人数・金額の列が切れる

#### 📄 請求書CSV（支援委託費以外）

売上管理【🧾 請求情報】の［📄 請求書CSV（支援委託費以外）］（`openMfxInvoiceCsv`）。**元データは売上管理（`sales_forecast`）のその月の行だけ**
（支援委託費は上の［📄 請求書CSV］＝ `mfBuildInvoices()` が別に作る）。ヘッダー・振込先・敬称・支払期限・タグ・Shift_JIS は支援委託費と同じ部品（`MF_*` / `_mfDueDate` / `_mfTags` / `_mfDownload`）

- **請求先 × 項目で1通。一覧と通し番号は項目ごと（`MFX_ITEM_ORDER` の順＝ 初期費用 → 人材紹介料 → 通訳・翻訳費用 → その他 → 立替費用）→ 請求先の順**（同じ月・同じ請求先・同じ項目はまとめ、品目は人材ごと。同じ品名・単価・税率の行は数量を足して1行＝ `_mfxMerge()`）。
  組み立ては **`mfxBuildInvoices()` の1箇所**（プレビューもCSVもここを見る）
- **項目ごとの件名・品名・単位・税率は `MFX_ITEMS` の1箇所だけ**＝ 初期費用（受け入れサポート費用…・式・10%）／人材紹介料（品名＝受入企業・名・10%）／
  立替費用（品名＝立替の名目・件・不課税。中身は `expenses.sale_id` でつながった立替を1件ずつ）／通訳・翻訳費用・その他（詳細＝備考）
  - 💴 **初期費用は内・申請費用（`app_fee`＝1名ぶん）を引いた額で請求する**（25万円 − 5万円 ＝ 20万円）
  - 📝 **初期費用の備考には支払方法の1行のうしろに【在留許可手数料（法定手数料）について】の案内を足す**＝ 文は `MFX_INIT_NOTE` の1箇所（`MFX_ITEMS` の `noteAdd`）
- **請求先を決めるのは `_mfxBillTo()` の1箇所**＝ 人材紹介料は登録支援機関（`soshiki` → 提携先 `intro_reg_orgs`。無ければ同じ名前の所属機関）／
  それ以外は所属機関（枝番は親にまとめる＝ `feeParentNo()` / `feeGroupRep()`）／`company_name_custom` は提携先に当たればそちら
- 請求書番号＝ 所属機関は **K＋企業番号**、提携先は **T＋提携先の番号**（`intro_reg_orgs.no`）、どちらでもないものは T000（⚠️を出す）＋ 番号の年月 ＋ 通し番号。
  **通し番号の開始は `_mfxStartNo()`**＝ 支援委託費のCSV（同じ年月・同じ法人）の件数の次（重ならないように。画面で直せる）
- 出さないもの＝ `MFX_SKIP_ITEMS`（支援委託費・申請費用）／請求法人が `MFX_SKIP_ENTITY`（大房行政書士法人）／大房側請求の行（`_saleIsOfusaBill()`）／
  金額が未定の行（⚠️で知らせる）／［請求］チェック済みの行（画面のチェックで含められる）
- 請求法人は売上の `kmt_entity`（一般社団法人KMT なら一般社団法人のCSV）＝ `_mfxEntity()`
- ☑ **発行する請求書は1通ずつチェックで選べる**（既定は全部）。**外したものは `_mfxOff`（請求書の key）の1箇所だけ**、
  選んだものを出すのは `_mfxPicked()`＝ 件数・合計・通し番号（外したものは飛ばして詰める）・CSV が同じものを見る。
  付け外しは `mfxToggle()` / `mfxToggleAll()`、請求月を変えると全部チェックに戻る（`_mfxReload()`）
- 🏛️ **申請費用は同じ画面のいちばん下＝ 大房行政書士法人からの請求のCSV**（`mfaBuildInvoices()` の1箇所。**元は売上のその月の `初期費用` の行の内・申請費用（`app_fee`＝1名ぶん × 数量）＝ `_mfaIsSrc()` の1箇所**。⚠️ 個別に登録した `申請費用` の行（名徳興産 JUSMAN など）は対象外／大房側請求の行も除く）
  - **請求元・件名（在留資格申請費用）・タグ（KMT初期費用）・備考・振込先・品名は `MFA_ENTITY` の1箇所だけ**。口座振替は使えない＝ 期限は必ず翌月末
  - 品名は建設かどうかで変わる＝ **`_mfaItemName()` の1箇所**（人材の分野 → 無ければ所属機関の業種に「建設」があれば「…及び国交省申請」）
  - 請求先は企業（枝番は親にまとめる）／備考に「請求先: 人材」がある行は人材ごとに1通（敬称は様）
  - **請求書番号は空のまま書き出す**（マネーフォワード側が通し番号を振る）。チェック（`_mfxOff`）は支援委託費以外と共用

#### 🏦 口座振替スケジュール（集金代行サービス）

代行業者のスケジュール表は**半期ごと**に配られるので、**届いたぶんは登録して正とし、
まだの月だけ計算で出す**（見込み）。一覧は売上管理【🧾 請求情報】の
［🏦 口座振替スケジュール］（`openKozaSchedule`）。

- 実体は **`koza_transfer_schedule`**（**1行＝1月度**。`ym` は引落月）。
  **列は `KOZA_COLS` の1箇所だけ**＝ 口座振替依頼書 到着締切日／確定締切日（＋`confirm_time`）／
  口座振替日（引落日）／回収結果連絡日／回収金入金日
- **日を決めるのは `kozaTransferInfo(請求月)` の1箇所だけ**（請求書CSVの `_mfDueDate` も画面も同じものを見る）
  1. その月度が登録されていれば **`transfer_date` が正**（`fixed:true` ＝ ✅ 確定）
  2. 無ければ **請求月の翌々月4日**（`KOZA_DAY` / `KOZA_MONTHS_AHEAD`）。
     **土日・祝日・年末年始（12/31〜1/3＝`BANK_CLOSED_MMDD`）なら翌営業日**（～ 見込み）
     （例 2026年8月末請求 → 10月4日は日曜なので **10月5日(月)**）
- 請求月 → 月度の読み替えは **`kozaYmOf()` の1箇所**
- **祝日は社内の「📅 年間カレンダー」（`company_calendars.holidays`）が正**（`loadBankHolidays()`）。
  ⚠️ **その年度が未登録のときは土日と年末年始だけで計算する**ので、画面が⚠️で知らせる（`_kozaFyLoaded()`）
- **登録・修正できるのは経理担当と管理者だけ**（`_kozaCanEdit()` ＝ 月次確定と同じ `_fmCanLock()`）。
  ［✏️ スケジュール表を登録・修正］（`openKozaEdit` / `saveKozaSchedule`）で12か月ぶんまとめて入れる。
  **引落日を入れた月だけ「確定」**になり、全部空にすると行ごと消える
- 請求書CSVは、その月がまだ見込みのときに⚠️で知らせる（`_mfWarnings` の中の1箇所）
- 出す範囲は `KOZA_LIST_BACK` / `KOZA_LIST_FWD` の1箇所

#### 📮 送り状（書類送付のご案内）

請求書と一緒に入れる送り状を作る。入口は売上管理【🧾 請求情報】の［📮 送り状］（`openSoujo`）。
**請求方法が「郵送」の企業だけ**が対象で、**1社1通**。

- **郵送かどうかの判定は `_isPostCompany()` の1箇所**（`invoice_method` に「郵送」が入っていれば拾うので、
  「郵送,メール」でも出る）
- **文面は `SOUJO_*` の一かたまり、組み立ては `buildSoujoHtml()` の1箇所だけ**
  （画面のプレビュー・Word・印刷が同じものを見る）
- **同封できる書類は `SOUJO_DOCS` の1箇所**。3つの印で動きが決まる

  | 印 | 意味 |
  |---|---|
  | `auto:'支援委託費'` | 売上リスト（`sales_forecast`）にその月のこの項目があれば、はじめから✓が付く |
  | `koza:false` | 口座振替が使えない書類（在留資格申請費用）。①②／③の分け方に使う |
  | `bill:false` | 請求書ではないもの（領収書・案内）。①②の数え方から外す |

- 自動で付いた✓は**画面で押して足し引きできる**（`soujoToggleDoc`）。月を変えても手で直したぶんは覚えている
- **文面のちがいは支払方法の2つだけ**
  - 振込 … 本文はそのまま
  - 口座振替 … 「口座振替日」（`kozaTransferInfo()`）と「変更の連絡期限」（`_soujoChangeDue()`
    ＝ **確定締切日の前営業日**）が入る。スケジュール表が未登録の月は日付を出さず、
    ひな形どおり「口座振替スケジュールの確定締切日の前営業日の日付」と書く（画面にも⚠️を出す）
- **①②③ を振るのは「口座振替の企業に、口座振替できない書類が混ざるとき」だけ**。
  並びは **口座振替できる請求書 → 在留資格申請費用 → その他** で、本文の `①②` / `③` はこの順から作る
- 在留資格申請費用の注記は **`SOUJO_ZAIRYU_NOTE` の1箇所**
  （口座振替＝「別途お振込みが必要となります。」／振込＝「振込先が異なりますのでご注意ください。」）
- 和暦にするのは **`_soujoWareki()` の1箇所**
- 🔍 **企業の検索は `_soujoHit()` の1箇所だけ**（企業名・企業番号・`_navFindNorm()`）＝ しぼるのは表の行だけで、書き出す送り状（`_soujoPicked()`）は全部。検索欄（`#soujoQ`）は `#soujoBody` の外＝ 作り直さない
- ↕ **描き直してもスクロールの位置を変えないのは `_soujoKeepScroll(fn)` の1箇所だけ**（表の枠とモーダルの本文の scrollTop を控えて戻す。✓の付け外し・検索が通る）
- 📄 **Word は CSS の改ページを読まない**＝ 1通ごとの区切りは `SOUJO_WORD_BREAK` を `buildSoujoDocHtml(list, forWord)` の1箇所で入れる（印刷・PDF は CSS のまま）
- 📄 **Word 用の1通は `_soujoWordHtml(v)` の1箇所だけ**（文言は `buildSoujoHtml()` の組み立てから取り出す＝ 2つ持たない）。Word はクラスの CSS・空の div（空行）・flex を読まないので、1行ずつ `<p>` に行間・余白を直に書き、書類の並びは表（左の字下げは空のマス）。行間・空行の高さは `SOUJO_WORD` の1箇所だけ
- 出力は Word（`soujoWord`）と 印刷・PDF（`soujoPrint`）。どちらも `_soujoFullHtml()` を通る
  - ⚠️ **印刷・PDF は `@page` の余白を 0 にして、余白は `.soujo` の padding で作る。**
    こうしないとブラウザが上下に URL・日付・ページ番号を刷り込んでしまい、そのまま送れない
    （Word は Word 側で余白を持つので今までどおり `@page WordSection1` の margin）
- **改行・空行・下線の位置は元のWordのとおり**（`SOUJO_KOZA_1` / `SOUJO_KOZA_N` の `<br>` と `<u>`、
  `buildSoujoHtml()` の `SP`）。読みやすさが変わるので勝手に詰めない。
  口座振替日は中央寄せ・太字・大きめ（`.kozabi`）、連絡の締切日と ※注記には下線
- ⚠️ **1通がA4 1枚におさまるようにしてある**（書類5点で約253mm・6点で283mm／A4は297mm。
  余白は `.soujo` の padding 18mm）。`_soujoCss()` の行間や空行（`.sp`）をゆるめると2枚に割れる

### 💴 金額の入力欄は3桁ごとにカンマを自動で入れる

- **付けるのは `_moneyUpgrade()` の1箇所だけ**（MutationObserver で新しい `<input>` を拾う＋ document の `input` で打つたびに整える）。
  対象は **`_isMoneyInput()`**＝ 金額っぽい id（`MONEY_ID_RE`・除外は `MONEY_ID_NOT_RE`）／class（`MONEY_CLASS_RE`）／求人票の「円」の項目／`data-money="1"`（逃げ道。`data-money="0"` で外す）
- ⚠️ **欄の `.value` は今までどおりカンマ抜きの数字を返す**（欄ごとに `value` を差し替える）＝ 保存・計算のコードは変えない。`valueAsNumber` は使わない
- type=number の欄は text（inputmode=decimal）に変える（number はカンマを出せない）。カンマを付けるのは数字だけのとき（「約20万」などの文字はそのまま）
- ⚠️ 人数・年・時間・率・電話・番号は金額ではないので `MONEY_ID_RE` に入れない。金額の欄を足すときは id に fee / amount / salary / price など入れるか `data-money="1"`

### 🛠 マイページ【システム改善依頼】（タブ `sysreq`）

- 元データは要望リストの `_srRows` だけ（別に持たない）。数えるのは **`_mySrCounts()` の1箇所**＝ 自分の依頼（未完了・依頼者が自分＝`_renSameName()`）／実装完了（自分の依頼で ✅ 実装完了＝`_mySrDoneRows()`）の2つだけ（全体・着手済みのカードはいらないと言われた）。タブの文字・上のカード・一覧が同じ数になる
- 管理者リストの依頼は管理者にしか数えない。開く・書くは `openSysReqModal` ／ 全体は `showScreen(SR_SCREEN_KEY)` をそのまま使う。描くのは `updateMySrTab()`（読み込みのたびに呼ぶ）

### 📊 マイページ【評価制度】（タブ `eval`・いちばん右）＝ 人事管理システム（KMT HR）へ渡す統計の元

- 🔓 **2026/12/09 に公開＝ 全員がタブを見られる（`EV_ADMIN_ONLY`＝false・判定は `_evCanSee()`）。ただし本人は自分のページだけ**＝ 全員のページ・全体の数字（ほかの人の名前と点）を見てよいかは **`_evSeeAll()` の1箇所だけ**（管理者＋ `EV_VIEW_USERS`＝高村・蛭田）。
  それ以外の人は `_evRender` が対象を自分に固定し（選択欄を出さない・自分が見つからなければ何も出さない）、総合ランキング・人ごとの円（`_evChartsHtml` の全体の枠）・順位の一覧（`_evRankListHtml`）を出さない。［人事管理システムへ保存］は管理者だけ
- 👁 **管理者は「対象」の［ユーザーのページ一覧］（`_ev.view`＝`list`＝ `_evListHtml()`）から各ユーザーの評価制度ページを開ける＝ 開くのは `_evOpenUser(id)` の1箇所**（本人が見るのと同じ1人のページ＋上に「◯◯さんのページを表示中」・［← ユーザーのページ一覧］）
- 🔕 **この関係のアップデートは `WHATS_NEW` に出さない**（そう頼まれた。バージョンの2か所だけ上げる）
- **項目は人事管理システム（Supabase の別プロジェクト `kmt-hr-system`）の評価項目に合わせる＝ `EV_METRICS` / `EV_SECS` の1箇所だけ**
  （`hr`＝人事管理システムの個人KPI（`kpis.name`）／`codes`＝ジョブディスクリプション（`jd_items.code`）／`lower`＝少ないほどよい）
- **数え方は `_evCompute(d)` の1箇所だけ**（元データを読むのは `_evLoad(per)` の1箇所・期間ごとに1回）
  - 📋 **新規決定数・紹介案件数＝ 決定報告の数**（2026/12/04 に変えた）＝ 1件につき当てはまる人それぞれに1点（同じ人が2つの役割でも1点）。役割は **`EV_DR_ROLES` の1箇所**（送信・メイン・サブ・提案）、元データの行に役割を残す
    - 新規決定数＝ KMT案件で申請種別が `EV_NEW_APP_TYPES`（変更・認定。`data.app_type`）／送信した人・その企業のメイン・サブ・提案した人
    - 紹介案件数＝ 他社支援・企業単独／送信した人・提案した人（メイン・サブは付けない）
    - 提案した人は **`_evDrProposers()` の1箇所**＝ 控えの `proposer` → 空なら同じ氏名の候補者の求人への紐付けを作った人（同じ求人 → いちばん早い紐付け）。当てはまる人がいない役割には点を付けない
  - 🚚 配属数＝ 支援スケジュールの【配属】（`event_type=placement`）の実施者（`staff_names`）
  - 🚫 **退職者数・退職率・達成数（紹介＋新規−退職）は【参考（成果に反映しない）】の枠（`sec:'ref'`）**＝ 数えるだけ
  - 📅 定期面談の予定登録＝ `EV_MEET_PLAN_FROM`（2026-07）から、期末の担当の支援人材1人につき 6か月で `EV_MEET_PLAN_PER_6M`(2) 回（期間の月数で割り当て）。日付未定の予定も数える。値＝ 人ごとに必要な回数までを足した数 ÷ 必要な回数、小さい文字に実施済み
  - 💬 随時相談＝ 期末の担当の支援人材についての随時相談（だれが記録したかは問わない）÷ 人数 ÷ 月数
  - 🎖 **4等級（`users.eval_grade` が 4 で始まる＝ 4M・4S）は、支援・面談の項目（担当の支援人材・退職率・定期面談の予定登録と実施率・随時相談）を所属機関のメイン担当のぶんだけで数える＝ 判定は `_evMainOnly()` の1箇所だけ**（人材の担当・サブは数えない）。
    等級の選択肢は `EV_GRADES`（人事管理システムの `employees.grade` と同じ言い方）、入れるのはユーザー設定の【等級（評価）】（`uf_eval_grade`）。⚠️ **`users.eval_grade` の列は 2026/12/14 に足した**（それまで無く、`_evLoad` の `users?select=id,eval_grade,eval_country` が落ちて等級・担当する国が評価に効かず、等級を入れたユーザーの保存も落ちていた）。読む列は `USER_SAFE_COLS` と `loadUsers` の両方に入れてある。`_evLoad` が `users?select=id,eval_grade` を別に読む
  - 担当の支援人材＝ 人材の担当か所属機関のメイン・サブが本人で、期末に `_mrSupportAt()`
  - 定期面談の実施率＝ 期間の定期面談の予定（担当ぶん）のうち、結び付いた面談記録に対応結果があるもの
  - 面談記録・随時相談＝ `company_meetings.staff_name` ／更新の決定＝ `renewal_status_log.changed_by` ／決定報告＝ `decision_report_log.created_by`
  - タスク＝ `task_requests`（期限か作成日が期間内・完了＝status 4以上）／期限超過＝ `staff_overdue_log` ／運用要領＝ 画面移動なしで合格した章
  - 名前くらべは `_renSameName()` / `_renHasName()`（名字だけでも合う）
- 期間は `_evPeriods()` の1箇所だけ（今月・先月・今の半期・前の半期・年度。**暦の年＝ 上期 1〜6月／下期 7〜12月／年度 1〜12月**＝ 2026/12/02 に4月はじまりから変えた。名前は人事管理システムと同じ「2026下期」「2026年度」）
- **［人事管理システムへ保存］＝ `saveEvStatsToHr()` → `hr_eval_stats`（期間 × 人で1行・`period,user_id` で upsert＝`SB_UPSERT_KEYS`）**。人事管理システムはこの表を読んで評価に使う（読み取り側はまだ作っていない）
- 描くのは `renderMyEvalPanel()` / `_evRender()`、入れ物は `#evWrap`（`#myEvalPanel` の中）
- 🧮 **人事管理システムの「成果の数字」（担当・営業・管理）は DB の `eval_stats(p_from, p_to)` の1箇所で数える**（人事管理側と同じ数字）。評価シート（HR の `evaluations.sheet`）と同じ形にするのは **`_evHrSheetOf()` の1箇所だけ**（DB の `eval_sheet()` も同じ形）＝
  companies＝メイン担当の企業数／workers＝人材担当の人数／moved.a＝動いた数（営業の面談記録＋新規営業のリスト）／rates の newJob・oldJob＝[求人を獲得した企業, 営業した企業]・newDec・oldDec＝[決定した企業, 求人を獲得した企業]／decided＝決まった数／kaizen。
  1人のページのいちばん上に出す（`_evHrSheetHtml()`）、［人事管理システムへ保存］で `stats.sheet` にも入る
- 🏅 **個人成果の点数（100点満点）＝ 1人のページのいちばん上。区分は `EV_SCORE_SECS` の1箇所だけ**（チャートの番号の 1.目標への貢献・2.営業・3.支援・4.効率化・5.業務の確実さ。6.知識・研修（2026/12/09 に一旦外した）・7.対応記録は入れない）。
  **数えるのは `_evPersonalScore(u)` の1箇所だけ**＝ 区分の中の数字ごとに社内の順位を点（1位＝100・最下位＝0＝ 総合順位と同じ）にして平均。1.目標への貢献は 新規決定＋紹介 の件数の順位。全体の点＝ 点が出た区分の平均。表示は `_evPersonalScoreHtml()`。
  ⚠️ まだ人事管理システムへは送っていない（画面に出すだけ）
- 🧮 **成果点（等級1〜3）の試算＝ `_evSeikaCalc(sh)` の1箇所、基準は `EV_SEIKA` の1箇所だけ**（人事管理システムの tantoP / eigyoP / kanriP と同じ式。人事管理の「基準」で変えたら同じ値にする）。
  担当点＝ 担当の量（企業数÷20＋人材÷100）2.4↑5／1.8↑4／1.2↑3／0.6↑2／他1 ／ 営業点＝ 動いた数（ここでは3点で試算）×40%＋確率（4つの率の点の平均）×30%＋決まった数×30% ／
  確率・決まった数＝ 全社の標準に対して 150%↑5／120%↑4／80%↑3／50%↑2／他1（分母5未満は3点）／ 管理点＝ 改善の件数 4↑5／3＝4／2＝3／1＝2／0＝1。区切りの値の誤差は `EV_EPS`。
  `_evHrSheetOf()` の分母は人事管理と同じ＝ 求人の獲得率（既存）＝メイン担当の企業／決定の獲得率＝求人の募集人数（`slots_new` / `slots_old`）／改善＝ `kaizen`＋`mgmt_cnt`（管理実績・部長確認済み）。`mgmt_cnt` が無い（DB が古い）ときは改善一覧だけで数える
- 🔢 **見出しは通し番号（1. 目標への貢献と順位 → 2. 人事管理システムの成果の数字 → 3.〜 EV_SECS → 最後に 総合ランキング）、カードは ①②…、人事管理システムの欄の中は ⑴⑵…**（`_evRender` / `_evHrSheetHtml` の中。番号を手で書かない）
- 📅 **期間に四半期（今の四半期＝既定・前の四半期）＝ `_evPeriods()` の `q:<年>Q<n>`**（暦の3か月＝ 月報の第1〜4期と同じ区切り）
- 📊 **全体に対しての割合・社内の順位・総合順位は `_evStats()` の1箇所だけ**（`_ev.res` から作る）＝ 順位を付ける相手は `EV_RANK_TEAMS`（営業・GLT）／件数の項目は全体（全員ぶんの元データを重ねずに数えた件数）に対して何%、率・平均の項目（単位％と `EV_AVG_METRICS`）は社内平均／総合順位＝ `EV_RANK_SECS` の項目ごとの順位を点（1位＝100・最下位＝0）にした平均（全員同じ値の項目は数えない）。カードの1行は `_evCardStatHtml()`、いちばん下の表は `_evRankListHtml()`
- 📈 **［数字］／［チャート］の切り替え＝ `_ev.mode`（既定は数字・覚えない）。チャートを作るのは `_evChartsHtml(u)` の1箇所だけ**（円グラフ＝ `_evPie(sl, size, center, sub)` の1箇所。u あり＝ 目標への貢献（目標を円に・自分／ほかの人／目標まで）・全体に対しての割合（項目ごとに自分／ほかの人）・社内での順位は同じ円の下に「社内 ◯位／◯人」（青＝上半分・赤＝下半分＝ `_evTone()`）・総合順位は見出しの説明に＝ 順位だけの円の枠はやめた＋全体の2つ／全体表示＝ 総合ランキング（点数は割合ではないので棒のまま）・新規決定と紹介をだれが何件（人ごとの円。人の色は `EV_PIE_COLORS` を `_evRankUsers()` の順で固定・9人目からはその他））。数字は `_evStats()` / `_evTargetOf()` をそのまま使う＝ 数字の画面と必ず同じ。色は `EV_CH` の1箇所、箱は `_evChBox()`（⚠️ `data-no-softgrad` を付ける＝ 付けないと全体のグラデーションでバーがぼける）、バーは `_evChBar()`
- 🎯 **四半期の目標は月報・実績の【チーム実績・目標】と同じ `monthly_report_targets`（チームの総合目標 `vals.total`）＝ 引くのは `_evTargetOf(per, team)` の1箇所だけ**（期間にかかる四半期の合計。月は含む四半期）。いちばん上の枠は `_evGoalHtml()`＝ 総合順位／会社の目標と実績（新規決定＋紹介）／自分の貢献（目標・実績に対して何%）／チーム＝ `users.eval_country` の国の目標。2026年の目標はまだ入っていない（未設定と出る）
- 🧭 **評価は2つの値＝ 1. 売上への貢献（営業 `kpi`／支援 `care`）・2. 効率化への貢献（`eff`＝準備中。数え方の案だけ `note` に書いてある）**＝ 区分は `EV_SECS` の1箇所
  - 💰 **金額は決定報告の控えから＝ `_evDrAmount(x)` の1箇所だけ**（KMT案件＝ `initial_fee`／請求条件が申請費用・フルサポート＝0／紹介案件＝ `contrib_amount` → `intro_fee`）。**1件の金額を点が付いた全員に満額**（そう決めた）。決定人数は人材名ごと＝ `_evDrNames()`
  - 🗂 **その他案件（通訳など）＝ 売上管理の【担当者】（`sales_forecast.staff_name`）が入った行**。選択肢は `_saleStaffOptionsHtml()`。数えない項目は `EV_OTHER_SKIP_ITEMS`（初期費用・人材紹介料・支援委託費）、取り消し済みも除く
  - 📅 **定期面談の義務＝ 3か月（暦の四半期）ごとに、その四半期に支援中の人材1人1回。状態を決めるのは `_evMeetDuty(d, wkById)` の1箇所だけ**（言い方は `EV_MEET_ST`＝ 実施・記録あり／登録なし／未実施／記録なし／予定あり）。`EV_MEET_PLAN_FROM` より前の四半期は数えない。
    担当＝ 人材の担当（GLT）＋ 所属機関のメイン担当（4等級はメインだけ）。やっていない回数（`meetMiss`）＝ 四半期が終わって ok でないもの＋ 面談日から（`MEETING_TODO_DUE_DAYS`＋`EV_MEET_LATE_DAYS`）日過ぎても記録がないもの
  - 🧾 **未記入（`unfilled`）＝ 自分がメイン担当の所属機関の人材の、未記入の項目の数**（外国人材のアラートと同じ `missingRequiredFields()`・いまの時点）。全体＝ `d.unfilledAll`
  - 💼 **求人の見込み充足率（`jobFill`）・決定充足率（`jobDec`）＝ 営業の枠**。対象＝ いまの求人＋期間中に過去へ移った求人（`jobsAct`）、自分が営業担当かGLT担当の求人の 見込み÷募集／内定÷募集（1件は募集人数まで）
  - 🧭 **全体管理者は `EV_MANAGERS` の1箇所だけ**（いまは 蛭田＝全社・紹介案件は対象外／ニサ＝インドネシア）。範囲で数える項目は `EV_MGR_METRICS`（支援・求人の充足率）＝ 担当でなく範囲（人材・求人の国籍）ぜんぶで数え、`x.mgr` を付けて担当者どうしの順位から外す（`_evStats`）。判定は `_evMgrOf()` / `_evMgrInScope()`
  - 🏢 **社内全体の評価で見る人は `EV_COMPANY_USERS` の1箇所だけ**（蛭田・高村・白井・ニサ）＝ 金額・決定（`EV_COMPANY_SKIP`）は個人の順位に入れず（`_evCompanySkip()`）、ページは［社内全体の評価］（`_evCompanyHtml(u)` の1箇所）で開く。［個人数値］（`_ev.indiv`）で今までの個人のページ
    - 中身＝ ① 全体目標の達成率（売上管理【全体目標】＝ `sales_targets` の人数 vs 売上の数量。実績は目標が入っている四半期の月だけ）／1-2 四半期ごとの目標達成率／② 求人の見込み・決定充足率（いまの求人ぜんぶ）／
      ③ 毎月の売上（税抜。申請費用・立替費用・取り消しを除く・`EV_COMPANY_SALES_FROM` から終わった月まで）／④ 支援人数（`_mrSupportOf` の合計・`EV_COMPANY_SUPPORT_FROM` から）
    - 🧮 **社内全体の点（4名とも同じ点・0〜100点・目標どおり＝60点）＝ 基準表は `EV_CO_SCORE` の1箇所だけ**（指標ごとに 0点／60点／100点の値と重み＝ 目標達成率40・売上25・見込み充足率20・支援人数15）。点は `_evCoPoint()` / `_evCompanyScore()`、数字は `_evCompanyCalc()`（画面と点が同じものを見る）。
      総合順位では、決定・金額の項目の数ぶん社内全体の点を入れる（`_evStats` の overall）。⚠️ 見込み充足率は過去の平均がまだ無いので仮に 70%＝60点
    - 見た目＝ 枠は `_evCoBox()`（説明はたたんで［詳細］で開く）。全体目標の達成率は円（KMT・紹介・合計）
    - 月平均と年ごとの平均以上／より下の回数は **`_evAboveAvg()` の1箇所だけ**。元データは `_evCoLoad()` が1回だけ読む（`_ev.co`）。⚠️ システムの売上は 2026年1月から（それより前は画面に注意を出す）
  - 🚫 **【対象外】＝ その業務を担当していない人・その数字で直接評価されない人の項目。点数に効くかの判定は `_evIsNa(u, k)` の1箇所だけ（承認ずみだけ）**。
    置き場は `eval_zero_reasons` の `period`＝`EV_NA_PERIOD`（'ALL'＝期間をまたいで効く）の行（reason＝`na_req` 申請中／`na` 承認ずみ、memo＝申請の理由）。新しい表は作らない。
    各項目のカードに［?］（定義＝ `EV_NA_GUIDE` の1箇所・`openEvNaGuide()`）と［対象外］のチェック（`_evNaHtml()`）。申請は本人か管理者（理由が必須＝ `openEvNaAsk()` → `saveEvNaAsk()`）、
    **承認・却下・外すは管理者だけ**（`decideEvNa()`。管理者が付けたものはその場で承認・本人は申請中なら取り下げ可）。承認待ちの一覧は管理者の画面の上（`_evNaPendingHtml()`）。
    承認ずみの項目は 色なし・0の理由を聞かない・社内の順位（`_evStats` の vals）と個人成果の点数（`_evPersonalScore`）に入れない＝ その人がいないものとして数える
  - 🟥 **0は順位に関係なく赤**（少ないほどよい項目は今までどおり0なら青）＝ `_evTone()` の中の1行。
    赤の0には理由を書ける＝ **`eval_zero_reasons`（期間 × 人 × 項目で1行）**。選択肢は **`EV_ZERO_REASONS` の1箇所だけ**（実際に行っていない／記録されていない）＋ メモ。
    書けるのは本人と管理者（`_evZeroCanEdit()`）、出すのは `_evZeroHtml()`（数字・チャートの両方）、入力は `openEvZero()` → `saveEvZero()`、読むのは `_evZeroLoad()`
  - 🔵🔴 **値の色は `EV_TONE`（良い＝青／良くない＝赤）＋ `_evTone()` の1箇所だけ**＝ 順位が上半分なら青・下半分なら赤（少ないほどよい項目で0なら青）。参考・順位なしの項目は色なし
- 🔎 **管理者だけ：各カードの［集計方法・元データ］＝ `openEvDetail(k)`／見出しの［集計方法の一覧（管理者）］＝ `openEvHowAll()`**（どちらも印刷・PDFできる＝ `evDetailPrint()`）
  - **説明の文章（元のデータ・数え方・見直しのポイント）は `EV_HOW` の1箇所だけ**。⚠️ `_evCompute` の数え方を変えたら必ずここも直す
  - 元データの行は `_evCompute` が数えたその場で `r[k].rows`（`{d, t, s, x, xl}`＝ x:false は分母だけ・数えない）に入れる＝ **数と一覧が必ず同じ**。人事管理システムへの保存（`saveEvStatsToHr`）には入れない
  - 新規決定・紹介・配属・退職の自動ぶんの人は `_mrAutoOf(ym).swho`（担当者|項目 → [{n, d}]）から出す＝ 月報の担当者別と同じ

### 🎨 マイページ【在留期限アラート】の見た目（ver.20261028.10）

- 箱のタイトルは絵文字なしの番号（出ている箱に上から通し＝ `_cn`）。中の項目の帯は **`_myDashSection(…, opt)` に `{no, badge}` を渡したときだけ**、全部水色（#4479B0）・白文字・丸数字（`_circledNo()`）にし、見分けは右の件数バッジの色だけ（特例期間・1か月以内＝赤／2か月以内＝オレンジ／3か月以内＝灰）。`opt` を渡さない呼び出し（未記入アラートなど）は今までの色のまま
- 点滅する担当アラートの文章は黒（`ALERT_OWNERS` の `sub` は #111・`_meetDueLine` の文は #111）。色が付くのは 担当マーク・【期限超過】／【要対応】・見出し・件数だけ
- 🔴 タブ名は「システム改善依頼」だけ。**赤い数字＝自分の依頼で着手済みになったもののうち、まだ見ていないもの**（`_mySrNewStarted()` の1箇所）。タブを開くと `_mySrMarkSeen()` が見たことを localStorage（`kmt_sr_started_seen_<user_id>`）に覚えて消える。あとから別の依頼が着手済みになるとまた出る
- マイページのタブは絵文字なしの番号（`buildMyAccountScreen` の `_tn`＝出ているタブに左から通し）。`updateMySrTab()` はタブの文字を書き替えるとき番号を残す
- 更新決定（`renCycle` / `renCycleAll`）・申請依頼まち（`renApply`）のマイページの帯も、色は冒頭の見出し（最初の `<b>`）だけ・文章は黒

### ⚠️ 所属機関の③【対応記録】（`company_incidents` ／ タブ `incident`）

- 所属機関のタブは ① 基本情報 → ② 契約・委託費 → ③ 対応記録 → ④ 決定報告履歴 → ⑤ 財務情報 → ⑥ その他情報（旧メモ）…＝ `switchCoTab` の tabs の並び。企業メモ（`co_company_note`）・企業ノートは③の中（保存は今までどおり所属機関の 💾）
- 1行＝1件の相談・トラブル（`record_date`・`recorded_by`＝自動／`worker_ids`・`worker_names`・`all_workers`＝対象人材／`kind`／`content`／`impact`＝none・minus／`status`＝open・solved〈`solved_at/by`〉／`source`＝manual・chat ＋ `chat_room_id` / `chat_message_id`）。だれでも記録できる
- **選択肢は `INC_KINDS` / `INC_IMPACTS` / `INC_STATUSES` の1箇所だけ**。トラブルかは `_incIsTrouble()`（`INC_TROUBLE_KINDS` か影響マイナス）
- 記入フォームは `openIncidentForm(id, opt)` → `saveIncident()`（`#incModal`）。一覧は `loadCoIncidents()` / `renderCoIncidents()`、進捗の切り替えは `toggleIncidentStatus()`、削除は論理削除（`SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方）
- 💬 チャットのメッセージの［対応記録に送る］（アイコンは `INC_CHAT_ICON`）＝ `sendMsgToIncident(messageId)`。所属機関が分かる部屋（`_incRoomCompanyId()`）だけ出す
- 📊 評価制度の【対応記録】（`EV_METRICS` の inc*）＝ `_evCompute` の中の1箇所。担当＝ 所属機関のメイン・サブか対象人材の担当。担当自身が記録（`incSelf`）／他の担当が記録（`incOther`）を分けて出す（点を付けるのは人事管理側）

### 💬 所属機関の詳細の［チャット開始］

- `openCompanyChatFromModal()` の1箇所（⚠️ `startCompanyChat()` はチャット画面の別の関数）＝ 企業チャットは `_ensureCompanyRoomId()`（無ければ作る）、開くのは `_pendingChatRoomId` → `showScreen('chat')`。直した内容があれば先に `promptSaveModal`。フッターの並びは 💾保存 → 💬チャット開始 → 閉じる（外国人材と同じ）
- ⚡ 自分の依頼が「依頼者確認」で未確認のあいだは、マイページのタブの文字を赤く点滅（`_mySrLabelHtml()`／判定は `_srAlertKinds()` の 'confirm' をそのまま使う `_mySrNeedConfirm()`）。［✅ 確認しました］で止まる

### 💼 営業（左メニュー【営業】＝ ① 新規営業 `SL_SCREEN_KEY`＝`sales_leads` ／ ② KPI `SK_SCREEN_KEY`＝`sales_kpi`）

- 実体は **`sales_leads`**（1行＝ 営業先1社。`owner`＝だれのリストか・`status`＝営業中／獲得／見送り・`company_id`・`job_src_row`）。論理削除＝ `SB_SOFT_DELETE_TABLES` と `TRASH_TABLES` の両方、`owner` は `SB_STAFF_COLS`
- **列（`w`＝幅の割合。表は横幅いっぱい・`table-layout:fixed`＝1画面に収める）は `SL_COLS`、状態は `SL_STATUSES` の1箇所だけ**
- 👤 **担当のタブは `_slOwners()` の1箇所だけ**＝ 基本の `SL_OWNERS_DEFAULT`（蛭田・高村・ナム・ファウザン）＋［＋ 担当を追加］（`slAddOwner()`）で足した人（`app_settings.sales_lead_owners`）＋ もうリストがある人／［全員］
- 欄は押してそのまま書ける＝ 離れたら `slSaveCell()` がその1列だけ PATCH（書くのは `_slPatch()` の1箇所）
- ［所属機関に登録］＝ `slMakeCompany()`（見込み・found_by・メイン担当＝リストの担当。同じ名前があれば先にたずねる）／
  ［求人案件・売上見込みにする］＝ `slMakeJob()`（job_progress を1件＝ 営業担当・新規企業・受付日今日・詳細確認中・source `sales_lead`。売上見込みは求人案件を見るのでそちらにも出る）→ 行は「獲得」。
  あとから所属機関を登録したら、その求人案件にも所属機関を入れる（`_slJobCompany()`）
- KPI は `loadSalesKpi()` / `renderSalesKpi()`＝ 期間は評価制度と同じ `_evPeriods()`。営業＝その期間に足した行／獲得＝そのうち求人案件にした行（か状態が獲得）／決定報告＝ `decision_report_log` の営業担当か提案した人（`_skDrHit()`）

- 1マスの中身は **`_slCellHtml(r, k)` の1箇所だけ**＝ 【URL】は書いた URL を押せるリンクで出す（`_slUrlViewHtml()`。押せる形にするのは `_slHref()`＝ http が無ければ https:// を付ける）。空いているところを押すと書く欄になる（`_slUrlEdit` / `_slUrlBlur`）
- 🏷 【分野・職種】＝ 分野は選択式（求人の【分野】と同じ `JP_INDUSTRY_OPTS`。前の値は「（今の値）」で残す）＋ その下に職種の詳細を手入力（**`sales_leads.job_type`**）。求人案件にするとき職種にそのまま入る
- 📎 【進捗】の下に添付＝ **`sales_leads.attachments`**（[{url,name,size,mimeType,at,by}]）。入れるのは `slAttAdd()`（チャットの添付と同じドライブ＝ `_uploadReceiptToDrive`）、外すのは `slAttRemove()`（ドライブのファイルは残る）
- 💼 ［求人・売上見込みに］は、求人登録の必須（所属機関・区分・求人受付日・新規/既存・営業担当・募集人数）をその場で入れてから作る＝ **入れる欄は `SL_JOB_FIELDS` の1箇所だけ**（画面は `_slJobFormHtml()`）。所属機関が空なら会社名で見込みの所属機関も作る
### 📊 評価制度の成果のための入力（ver.20261202.10 ／ 人事管理システムの `eval_stats` が数える元）

- ⚠️ **評価の点・ランク・フィードバックは業務管理のDBに保存しない**（RLSが無いため。点は人事管理側だけで付ける）。`eval_stats` の今の列名は変えない
- 🏢 **求人案件の必須＝ `JP_EVAL_REQUIRED` の1箇所だけ**（所属機関・求人受付日 `reception_date`・新規企業／既存企業 `company_kind`・営業担当・募集人数・区分）。止めるのは `_jpEvalRequireOk()`（新規・保存の両方）。
  所属機関を選ぶと `_jpEvalDefaultsFromCompany()` が空の欄だけ入れる（営業担当＝メイン担当／所属機関が active なら既存企業・それ以外は新規企業。`allCompanies` に status が無ければ読み直す）
- 📋 **決定報告の【営業担当】【提案した人】＝ `drEvalStaffFieldHtml(type)` ／ 読むのは `drEvalValues()` ／ 止めるのは `drEvalRequire()` の1組だけ**（3フォームとも必須・選択肢は有効なユーザー全員）。
  - 🔓 **他社支援・企業単独は営業担当が任意＝ `DR_EVAL_SALES_OPT` の1箇所だけ**（2026/12/15）。この2つは【大房担当】（`ot_ohfusa_staff` / `sl_ohfusa_staff`。id は前のまま）を営業担当のすぐ下に置く＝ `DR_EVAL_OHFUSA_ID`
  控え `decision_report_log` の `sales_staff` / `proposer` / `company_kind` / `job_src_row` に入る（`_saveDecisionReportLog`）。候補者から自動入力すると `_drEvalFromCandidate()` が紐付いた求人の営業担当と提案した人（紐付けの created_by）を入れる
- 💼 **面談記録の【営業（新規）】【営業（既存）】＝ `MEETING_KINDS` の `sales`**（人材・状態の欄は出さない。所属機関の欄 `mfg_co`）。入口は所属機関の画面の［＋ 営業の記録］（`openMeetingForm(null,{sales:true})`＝所属機関なしで開ける）。
  **見込みの所属機関を作るのは `meetingNewProspect()` の1箇所だけ**＝ `status='見込み'`・`found_by`／`found_at`＝自分・今日・`main_staff`＝自分（同じ名前があれば先にたずねる）
- 🎯 **内定日 `candidate_job_progress.naitei_at` を入れる・消すのは `_syncCandidateStatus()` の1箇所だけ**（内定になった紐付けだけ今日／内定から戻すと空。紐付けを新しく作るとき内定なら今日）
- 👤 **登録した人 `created_by` を自動で入れる表は `SB_CREATED_BY_TABLES`（candidates・sending_orgs）の1箇所だけ**（`_sbFetchOne` の POST。ログインしていない外部フォームでは入れない）
- 🤝 **大房側案件（紹介＋申請案件／申請のみ案件）は 所属機関・新規企業／既存企業・営業担当 を必須にせず、代わりに GLT担当を必須にする**（KMTの所属機関にひも付けられず、KMT側の営業担当もいない＝ 評価はGLT担当だけ）。外す欄は `JP_EVAL_INTRO_SKIP`・足す欄は `JP_EVAL_INTRO_ADD`、いま必須の欄は **`_jpEvalReqList()` の1箇所だけ**（保存の確認・欄の赤枠・ラベルの＊＝ `data-evreq` を `_jpEvalStarSync()` が出し入れ）。区分の判定は `_jpCaseIsIntro()`
  - 🤝 **KMT紹介案件も同じあつかい（GLT担当だけで評価）＝ 区分は `JP_EVAL_GLT_KINDS` の1箇所、判定は `_jpEvalGltOnly()` の1箇所だけ**（2026/12/04 に決めた。区分が空なら案件のいまの `case_kind` → 無ければ `_jpCaseIsIntro()`）
  - 🆕 **KMT案件でも【新規企業】（`JP_EVAL_NEW_CO`）のときは所属機関を必須にしない**（まだ所属機関に登録されていない）＝ 同じ `_jpEvalReqList()` の中。新規/既存を変えたら赤枠・＊を描き直す
- ✅ **監査の改善の［部長確認］＝ `_regImpApproveHtml()` / `regImpApprove()` の1組だけ**（完了の行だけ・押せるのは管理者・取り消しも可）。完了でなくなったら保存で外す（`saveRegImp`）
- 🌏 **ユーザーの【担当する国（評価）】＝ `users.eval_country`**（ユーザー設定・管理者だけ。選択肢は `CAND_NATIONALITIES`）
