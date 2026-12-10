# ふたりの家計簿 — CLAUDE.md

同棲カップル向けのリアルタイム共有家計簿アプリ。スマホのブラウザか、ホーム画面に追加したアプリとして使う。
仕様の全体（機能・画面・データ）は `design.md` にまとめてある。

## アーキテクチャ

**ファイル構成**
- `index.html` — アプリ全体（HTML / CSS / JS をすべて1ファイルに収める）
- `manifest.json` — ホーム画面に追加したときの設定（名前・色・アイコン）
- `apple-touch-icon.png`・`icon-192.png`・`icon-512.png`・`favicon-32.png` — ホーム画面とタブのアイコン
- `firebase-config.js` — Firebase設定（.gitignore対象、手動またはCI生成）
- `firebase-config.example.js` — 設定テンプレート
- `firestore.rules` — Firestoreセキュリティルール
- `.github/workflows/deploy.yml` — GitHub Pages 自動デプロイ
- `design.md` — 仕様書

**技術スタック**
- Vanilla JS / HTML / CSS（フレームワークなし）
- Firebase 10.14.1 の compat 版（CDN）
  - Firestore（リアルタイム同期。端末のキャッシュを使うオフライン永続化あり）
  - Authentication（メール/パスワード）
- Chart.js 4.4.4（CDN）— 円グラフ・棒グラフ
- Lucide（index.html 内の SVG スプライト、ISC ライセンス）— アイコン
- Google Fonts — Noto Sans JP・Inter（数字）

**公開URL**: https://hayashimaru.github.io/kakeibo/

## 認証の仕組み

「共有コード」と「パスワード」でログインする独自方式。
- メールアドレスは `kakeibo_{共有コード}@shared.local` として Firebase Auth に登録
- 同じコードとパスワードを使えばパートナーも同じデータにアクセスできる
- ログインと新規作成は画面で切り替える（`authMode` が `'login'` / `'create'`）
  - ログイン: `signInWithEmailAndPassword` だけ。アカウントがなくても自動では作らない
  - 新規作成: 確認用のパスワードを入れ、確認ダイアログのあとで `createUserWithEmailAndPassword`
- 共有コードは小文字にそろえ、英数字・`-`・`_` だけ。パスワードは6文字以上
- ログイン状態は `Persistence.LOCAL` で端末に残す。`onAuthStateChanged` より前に `setPersistence` を待つ
- 起動するとまず起動画面（`#bootScreen`）を出し、ログイン済みならログイン画面を出さずにホームを開く

## Firestoreデータ構造

```
sessions/{uid}                — 設定のドキュメント（下のフィールド）
sessions/{uid}/expenses/{id}  — 今月の支出（精算レコードも含む）
sessions/{uid}/archives/{YYYY-MM} — 過去の月のアーカイブ
```

`firestore.rules` で、ログインしている本人の `sessions/{uid}` 以下だけ読み書きできる。

**設定のドキュメント `sessions/{uid}` のフィールド**
| フィールド | 中身 |
|------|------|
| `categories` | `{ カテゴリ名: { color, iconKey, emoji } }`。保存は `mergeFields: ['categories']` で丸ごと置き換える（`merge: true` だと削除したカテゴリが残る） |
| `partnerNames` | `{ bf, gf }` — 表示名 |
| `recurringExpenses` | 固定費の配列 `{ id, category, amount, payer, memo, daysOfMonth: [日,…] }` |
| `skippedRecurring` | 削除した、固定費から作った支出の id。自動生成で復活させないため。今月の分だけ残す |

**支出レコード `expenses/{id}` の形式**
```js
{
  id: string,            // ドキュメント id と同じ
  date: "YYYY-MM-DD",
  category: string,      // CAT のキー
  amount: number,
  payer: '彼氏' | '彼女', // 内部キー。表示名ではない（下の注意を参照）
  memo: string,
  settled: boolean,      // 精算済み
  isRecurring: boolean,  // 固定費から自動で作ったもの
  recurringId: string,   // 元の固定費の id
  createdAt: Timestamp
}
```
- 固定費から作った支出の id は `rec_{固定費id}_{YYYY-MM-DD}`。その月にない日（31日など）は月末に寄せ、id は `rec_{固定費id}_{YYYY-MM}-d{元の日}`
- 精算レコード（一覧の「精算」の行）も同じコレクションに入る: `isSettlement: true`・`category: '_settlement'`・`payer: '_system'`・`amount: 0`、`settleData` に精算額と、精算した支出の写し（`snapshot`）を持つ。集計からは `real()` で外す

**アーカイブ `archives/{YYYY-MM}`**: `{ expenses: [支出レコード…], archivedAt }`。支出は配列で持ち、書き込みはトランザクションで行う

## データの流れ

- 支出の日付で月を決める。来月以降の日付は選べない
  - 今月の日付 → `expenses` に書く
  - 過去の月の日付 → その月のアーカイブに未精算として追記する（`appendToArchive`）
- 起動したときと、開いたまま日付が変わって画面に戻ったとき（`runStartupTasks`）に、この順で処理する
  1. 今月より前の日付の支出を、その月のアーカイブへ移す（`archivePastMonths`。追記してから削除するので、途中で失敗しても次回に続きから処理される）
  2. 今月の固定費のうち、支払日を過ぎたものを支出として作る（`createCurrentMonthRecurring`）
  3. 未精算が残っている過去の月を探し、いちばん古い月をホームの「前月持ち越し」カードに出す（`checkPrevMonthCarryover`）
- 精算: 多く払った人へ、差額の半分を渡す（`settleOf`）。「精算済みにする」と「精算レコードの追加」は1つのバッチで書く
- オフラインのときの書き込みは端末に保存され、通信が戻ると送られる。3秒待っても終わらなければ「送信待ち」として画面を止めない（`writeOrQueue`）

## 主要なグローバル変数（index.html 内）

| 変数 | 説明 |
|------|------|
| `expenses` | 今月の支出配列（Firestoreリアルタイム同期） |
| `NAMES` | 表示名 `{ bf, gf }`。初期値は `{ bf: '彼氏', gf: '彼女' }`。名前の変更で変わる |
| `CAT` | カテゴリ辞書 `{ name: { color, iconKey, emoji } }`（表示は `catIcon(c)` で決める） |
| `recurringExpenses` | 登録済み固定費リスト |
| `skippedRecurring` | 削除した、固定費から作った支出の id |
| `carryoverData` | ホームに出す、前月持ち越しの精算（なければ `null`） |
| `currentUser` | Firebase Authユーザーオブジェクト |
| `db`, `auth` | Firebase インスタンス |

## 画面構成（タブ）

すべての画面の上に、大きな見出しのヘッダーがある（`updateHeader(tab)` でタブに合わせて見出しを変える）。右上のボタンで設定メニュー（名前の変更・カテゴリの編集・ログアウト）を開く。

- **ホーム**（見出しは「◯月」）— 今月の合計・カレンダー・前月持ち越し（未精算の過去の月があるときだけ）・精算カード・カテゴリ別内訳のグラフ・最近の支出（5件）
- **追加**（「支出を追加」）— 支出入力フォーム（通常支出 / 固定費）と、登録済み固定費の一覧
- **一覧**（「一覧」）— カテゴリ・支払者フィルター付きの今月の全件リスト。左にスワイプして削除。精算の行をタップすると内訳が開く
- **アーカイブ**（「アーカイブ」）— 過去の月の閲覧。支出の編集はできない。未精算分の精算だけできる

## デプロイ

`main` ブランチへのプッシュで GitHub Actions が自動デプロイ。
Firebase設定値は GitHub Secrets から注入される（`firebase-config.js` をCIで生成）。

**必要なSecrets**:
`FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`,
`FIREBASE_STORAGE_BUCKET`, `FIREBASE_MESSAGING_SENDER_ID`, `FIREBASE_APP_ID`, `FIREBASE_MEASUREMENT_ID`

## ローカル開発

```bash
# firebase-config.js がなければ作成
cp firebase-config.example.js firebase-config.js
# 値を実際のFirebase設定に書き換える

# ローカルサーバーで開く（file:// では動かない）
npx serve .
# または
python3 -m http.server 8080
```

> `firebase-config.js` は `.gitignore` に含まれているためコミットしない。

## デザインルール

すっきり上品なグラスモーフィズム。オフホワイトの背景の隅に、ぼかしたオーロラを置く。
色・濃さ・影の値は `index.html` の `:root` の CSS 変数にまとめてある。値を直書きせず、変数を使う。

| 用途 | 値 |
|------|----|
| 背景 | `--bg` #F7F6FB。隅にオーロラ `.aurora`（ラベンダー・ピーチ・ミント、濃さ `--aurora` 0.4）。固定して動かさない |
| 文字 | `--text` #1F1D2B、補足 `--sub` #5E5A73 |
| アプリの色 | ラベンダー。文字・アイコンは `--primary` #5F4BC0、薄い面は `rgba(var(--lav-rgb), …)` |
| 支払者の色 | 名前1＝青（`--bf-*`）、名前2＝ピンク（`--gf-*`）。支払者の表示だけに使う |
| 支出カード | 支払者の色で全体を薄く染める（濃さ `--tint` 0.05） |
| 主なボタン | `.btn-primary`（くっきりラベンダー: `--btn-grad` #7D68E3→#6650CC、白文字） |
| 成功・削除 | `--success` #23855B、`--danger` #C93A3A |

- 最大幅 480px（スマホ最適化）。ダークモードは作らない
- ガラス: カードは `.card`（白 45%・`blur(18px) saturate(160%)`・白い縁・内側のハイライトと淡い影）。`backdrop-filter` には `-webkit-backdrop-filter` も必ず並べて書く
  - 透けるガラスに非対応の端末と「透明度を下げる」の設定には、CSS の末尾で対応済み。ガラスの部品を増やしたら、そこにも足す
  - 何件も並ぶ支出カードには `backdrop-filter` を付けない（100件でも重くならないように）。背景のオーロラはもともとぼけているので、見た目はほぼ変わらない
- フォント: Noto Sans JP（400 / 500 / 600）。金額・日付の数字は Inter（クラス `.num` か変数 `--num`）
- アイコン: Lucide の線のアイコンだけを使う
  - `<body>` の先頭の SVG スプライトに `<symbol id="i-名前">` で入っている。JS では `icon('名前')`、HTML では `<svg class="ic" aria-hidden="true"><use href="#i-名前"/></svg>`
  - 新しいアイコンは、lucide-static の SVG の中身をスプライトに足す
- カテゴリのアイコン: `iconKey`（Lucide の名前）で持つ。古いデータは `emoji` から `EMOJI_TO_ICON` で変換して表示する。保存するときは `iconKey` と `emoji` の両方を書く（古い版のアプリでも表示できるように）
- ロゴ「ふたりの色のガラス」: 淡いオーロラのタイルに、青とピンクのすりガラスの円が横に重なる
  - ヘッダーは `.logo-mark`、起動中とログインの画面は `.logo-tile`
  - ホーム画面のアイコンは PNG（`apple-touch-icon.png`・`icon-192.png`・`icon-512.png`・`favicon-32.png`）。端まで背景を塗り、円は中央の安全な範囲に収める
  - 画像を差し替えたら、`index.html` と `manifest.json` の `?v=` の数字を上げる
- ヘッダー: 大きな見出し型で、内容と一緒にスクロールする。右上のまるいボタンで設定メニュー（名前の変更・カテゴリの編集・ログアウト）を開く
- タブバー: 画面の下に浮いたピル形のガラス
- アニメーション: カード追加・タブ切替・ボタンに軽いモーション。精算のお祝いは控えめにする

## 注意事項

- JS・CSS・HTMLすべてが `index.html` 1ファイルに書かれている。新しいファイルを作らないこと。
- Firestoreリアルタイムリスナーは `setupListeners()` / `stopListeners()` で管理する。
- `orderBy` を使わず全件取得してクライアント側でソートしている（serverTimestamp pending 問題を避けるため）。
- 支出の `payer` は内部キー `'彼氏'` / `'彼女'` で保存する。名前を変えても保存済みのデータは書き換えない。表示名は `payerName(key)`、色のクラス（`bf` / `gf`）は `payerClass(key)` で出す。
- ログアウトしたら `resetAppState()` で状態をすべて初期値に戻す。グローバル変数を増やしたら、ここにも足す。
- `firebase-config.js` は絶対にコミットしない。

## デザインハーネス（AI向け制約）

### 禁止パターン

#### カード・レイアウト
❌ カードの左端に装飾のカラーバーを付けない
✅ カードは `.card` のガラス（白い縁と淡い影）で区切る

❌ サマリーを派手な色のカードで囲まない
✅ 数字を大きく・余白で見せる

❌ カード・入力欄・リストの行の余白を詰めすぎない（padding 8px 以下にしない。タグやメニューの枠など小さな部品は除く）
✅ カード内paddingは12px以上を維持する

❌ タップできる部品を小さくしすぎない
✅ 主なボタン・タブ・メニューの項目は 44px 以上、小さな補助ボタンでも 36px 以上

#### 色・装飾
❌ 青とピンクを支払者の表示以外に使わない
✅ アプリの色はラベンダー。装飾の色はオーロラの3色（ラベンダー・ピーチ・ミント）の範囲に収める

❌ 色相が離れた2色（ラベンダーとミントなど）のグラデーションをボタンに使わない。中間が灰色っぽく濁る
✅ 主なボタンは `.btn-primary`（同じ系統の濃淡のグラデーション＋白文字）

❌ 色・影・ぼかしの値を直書きしない
✅ `:root` の変数（`--glass-shadow`・`--item-shadow`・`--btn-shadow`・`--glass-blur` など）を使う

❌ 絵文字を UI に使わない（ボタン・見出し・メッセージ・カテゴリの表示も含む）
✅ アイコンは Lucide だけ。絵文字はカテゴリのデータ（古い版との互換用）にだけ残す

❌ 文字のコントラストを 4.5:1 より下げない
✅ 補足の文字は `--sub` より薄くしない。ラベンダーの文字は `--primary` 以上の濃さにする

#### タイポグラフィ
❌ 金額とヘッダーの大きな見出し以外で 28px 以上のフォントサイズを使わない
✅ 大きな見出しは 30px、カードの見出しは 15px、本文は 14px、補足は 11〜12px

❌ 太字（font-weight: 700）を使わない
✅ 強調は 500〜600 まで（読み込んでいるのは Noto Sans JP 400/500/600、Inter 500/600）

#### タブバー
❌ アクティブタブを背景色で囲まない
✅ アクティブはアイコン+テキストを `--primary` に変えるだけ

#### アニメーション
❌ 0.5秒を超えるアニメーションを使わない
✅ 追加:0.3s、タブ切替:0.2s、ボタン:0.15s を上限とする
　例外は、読み込み中の回転と精算のお祝い（金額のカウントダウン 1.2s・紙ふぶき 2.4s・約3秒で自動で閉じる）。お祝いはタップで閉じられ、「視差効果を減らす」がオンなら動きを省く

❌ 背景のオーロラを動かさない
