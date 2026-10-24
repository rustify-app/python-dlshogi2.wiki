# memo repo（マーケティング自動化）

マーケティングの自動化（記事投稿・Engage・note の機能・メール配信）は **Windmill に一元化した**。
この repo は Windmill の定義（`f/`）と、Windmill に載せていない少数のスクリプトだけを持つ。

- Windmill: https://windmill.lovekapibarasan.org 、workspace `marketing`
- **デプロイは `wmill sync push`**（git push では入らない）。必ず `--dry-run` で差分を見てから、
  自分が触ったパスだけを `--includes` で入れる。スケジュールは `--include-schedules`
- 作る・直すときは AGENTS.md の Windmill skill に従う。試すのは `wmill script preview` / `wmill script run`
- 投稿系の Run はほぼ全部 `dry_run: true` が既定。本番は明示的に `false` を渡す
- 時刻を狙う処理は Windmill のスケジュールで行う。手元で `sleep` して待たない
- JST はこの PC の `TZ=Asia/Tokyo date` では正しく出ない。
  `powershell -NoProfile -Command "[System.TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTime]::UtcNow,'Tokyo Standard Time')"` で取る

## ⚠️ インフラの情報をここに書かない

ホスト名・IP・VM・kube context・どのクラスタで何が動いているか、は**書かない・書いてあっても信じない**。
作業の直前に実物を見る（`kubectl config get-contexts`、各 context で `get ns/pods`）。
home の manifest と手順は https://github.com/LoveKapibarasan/homelab-kubernetes
（`manifests/<app>`, `docs/<app>`, `scripts/<app>`）が正。

## データの置き場所

| もの | 置き場所 |
|---|---|
| 記事（全アカウント・全言語） | Windmill datatable `main` の schema `content`（`articles` / `posts` / `images` / `image_uploads` / `magazine_members`）。resource `f/content/content_db` |
| 画像 | Silo（S3互換）。resource `f/engage/silo_media`。各プラットフォームにはそこから上げて、そのプラットフォームの URL を使う（他プラットフォームの画像 URL を参照しない） |
| メール送信記録 | 同 DB の `mail.sends` |
| 運用ノウハウ・ペルソナ・API 仕様メモ | Cognee（`ops/cognee/README.md`）。旧 `marketing_strategy/` と `API/docs/` はここにしか無い |
| シークレット | Infisical（Marketing プロジェクト `/whatcha` `/shogidojo` など）と Windmill の secret variable。**値を表示しない** |

スキーマは `migrations/datatable/main/`。

## Windmill の Run（主なもの）

| 用途 | パス |
|---|---|
| note 予約投稿（毎日 19:00 JST、DB の scheduled 記事） | `f/content/note/publish_scheduled` |
| note 即時投稿・更新 | `f/engage/note/publish` / `f/content/note/update` |
| 身内アカウントからのスキ | `publish` の `like_network`、既存記事は `f/engage/note/network_like` |
| マガジン（宣言的。DB の `magazine_members` に合わせる、19:40 JST） | `f/content/note/magazine_reconcile` / `magazine_seed_refs` |
| note の同期・通知・トレンド・セッション確認・埋め込み確認 | `f/content/note/{sync,notices,trend,trend_draft,session_check,embed_check}` |
| 画像の監査 | `f/content/image_audit` |
| Engage（いいね・コメント） | `f/engage/<platform>/run_daily`（note は `f/engage/note/run_daily` を account 別に） |
| 各 SNS への投稿 | `f/engage/<platform>/post`（x / bluesky / facebook / linkedin / instagram / medium / qiita / zenn） |
| Qiita・Zenn・はてな | `f/engage/qiita/publish` / `f/engage/zenn/publish_queue` / `f/engage/hatena/publish`（投稿用メールアドレス宛てのメール。ブログ審査中は `unverified` 止まり） |
| フォロバ | `f/engage/note/follow_back` / `f/engage/qiita/follow_back` |
| 将棋道場サイトへの投稿 | `f/engage/shogidojo/post`（公式 CLI 経由） |
| Whatcha 登録者へのメール | `f/whatcha_mail/{mail_list,send_campaign,onesignal_export}` |

スケジュールは `f/**/*.schedule.yaml`（全部 `Asia/Tokyo`）。一覧は `wmill schedule list`。
失敗の調査は `wmill job list --failed` → `wmill job get <id>` → `wmill job logs <id>`。

## repo に残っているもの

```
f/                      # Windmill の定義（スクリプト・スケジュール）
migrations/             # datatable のスキーマ
ops/windmill/ ops/cognee/
api/worker/stealth/     # Stealth Firefox サービス（イメージは GitHub Actions でビルド）
api/scripts/report/     # GA / Search Console のレポート
api/scripts/images/ api/scripts/video/   # 画像・動画の生成（宣言的な形に置き換えを検討中）
api/lib/vault.py        # 上の Python から Infisical を読む
```

- **Stealth のイメージはクラスタ内でビルドしない。** `.github/workflows/stealth-browser-image.yml` で作り、
  `api/worker/stealth/browser-service.yaml` に `sha-<12>@<digest>` で固定して apply する
- git に入れるときは**パスを明示する**（`git add -A` しない）。作業ツリーには持ち主の別作業が混ざっている

## アカウント

| アカウント | note urlname | 用途 |
|---|---|---|
| `whatcha` | whatcha | Whatcha 公式 |
| `shogidojo` | rustify（表示名「将棋道場」） | 将棋道場 公式 |
| `toddyi` | toddyi | Toddyi 公式 |
| `lovekapibarasan` | lovekapibarasan | 個人 |

**Run の結果に、どのアカウントで動いたかを必ず出す**（ラベルと実行時の whoami / cookie 照合）。

### Whatcha 公式チャネル

| | URL |
|---|---|
| note | https://note.com/whatcha |
| X | https://x.com/whatcha_app |
| Instagram | https://www.instagram.com/whatchaapp/ |
| TikTok | https://www.tiktok.com/@whatcha_app |
| YouTube | https://www.youtube.com/@Whatcha-App |
| Medium | https://medium.com/@whatcha |
| Facebook | https://www.facebook.com/profile.php?id=61594795834306 |
| LinkedIn | https://www.linkedin.com/in/whatcha-app-13122643b |
| Qiita | https://qiita.com/Whatcha |
| Zenn | https://zenn.dev/whatcha（GitHub `what-are-you-do-ing/Zenn` 連携） |
| Bluesky | https://bsky.app/profile/whatcha-app.bsky.social |
| はてな | Hatena ID `whatcha-app`（ブログ審査中） |

- **推測でハンドルを名乗らない。** `whatcha.bsky.social` は赤の他人。Medium の旧 `@hey_22886` はリダイレクトしない
- `~/.env.global` の `BLUESKY_*` / `HATENA_*` / `MEDIUM_*` は**個人アカウント**。公式は Infisical `/whatcha`

## 記事を出すとき

- **文字の無いアイキャッチを出さない。** CTR 20.0% 対 3.2%。`api/scripts/images/image_gen.py` → `image_text.py` で文字を入れてから Silo へ
- 本文で URL を単独行に置くと note はリンクカードにする。カードにできない URL は `[文言](URL)` にする
- CTA は3か所（冒頭で名乗る／納得した直後／末尾）。「使ってみてください」と頼む
- **他人の記事を引用・言及したら本文末尾に「### この記事で参照した記事」として出典を載せ**、引用した記事だけマガジンに入れる（著者に通知が飛ぶ。読んでいない記事を入れない）
- Facebook / LinkedIn / Medium は英語で出す
- **将棋道場（@rustify）の note 記事は、必ず将棋道場サイトにも投稿し、note 本文にそのリンクカードを入れる。** 誘導が目的なので、リンクの無い記事は出さない
- **棋譜は許諾の範囲を守る。** 竜王戦は1局につき図面1枚・10手まで、全棋譜不可、主催者クレジット必須。`f/engage/shogidojo/post` は `[game:]`（全棋譜が出る）を拒否する
- 投稿後 48 時間で 10〜20 スキに乗るとおすすめ／タグ上位に入る。身内アカウントからのスキは `like_network`。**実在しないアカウントや IP 偽装はしない**
- note の下書き保存は API では不可（`status` が `published` 以外は 422）。非公開での新規投稿は止まる
- note はスクリプトからログインできない（reCAPTCHA）。cookie は人が取って Infisical に入れる

## ⚠️ SNS は Stealth 経由だけ

- 閲覧・いいね・返信・投稿は **`api/worker/stealth/` の Stealth Firefox だけ**。SNS の HTTP API や素の Playwright を使わない。
  例外は Qiita API v2 と Zenn（GitHub リポジトリ）
- 同じセッションにブラウザでない通信が混ざると止められる（Instagram は 2026-09-24 にこれで停止した）
- 投稿の前にアカウントを cookie で確かめる（画面の名前は当てにならない）
- **captcha・challenge・checkpoint を自動で越えない。** 止めて人に渡す。LinkedIn と YouTube のログインは
  `api/worker/stealth/linkedin_login_relay.py`（YouTube は `--site youtube`）で人が操作する
- **LinkedIn と YouTube は、別のブラウザから持ってきた cookie では保たない。** 2026-10-12 に LinkedIn は
  コピーした session を2時間以内に失効させた（プロフィールから `li_at` が消えた）。session は Stealth の
  プロフィールの中で作る。変数の cookie はプロフィールが空のときだけ入れる（毎回入れると、中で作った session を古い写しで上書きする）
- 推測で成果を数えない。いいね・コメントは URL と結び付けて、ページ上で確かめてから数える

### 上限

| | 上限 |
|---|---|
| コメント | いいね 20 件につき 1 件まで。OpenAI で危険・センシティブ・強い主張・有料・文脈不足を除外、判定不能なら送らない |
| 429 | 受けたら止まる（コメントの 429 はコメントだけ） |
| note | スキは連続 20 件強で 429。1 日 80 件まで。新規アカウントは一度ブラウザでコメントするまで API コメントが 403 |
| Instagram | 投稿 1 日 1 本、いいね 1 日 30 件（1 回 15 件）、間隔 45〜110 秒 |
| X | 最も厳しい。日本語は 1 文字 2、URL は 23 で数える |
| Reddit | u/whatcha-app。アップボートは 1 回 10 件（06:15 / 18:15 JST）。コメントは検証済みアップボート 20 件につき 1 件（実行をまたぐ台帳 `/profiles/reddit-whatcha-ledger.json`）、リンク・宣伝は入れない。ルールで AI / bot を禁じる sub は飛ばす（r/Journaling・r/CasualConversation は不可）。癖: `/r/<sub>/about/rules/` はモッド用画面に飛ぶのでルールはサイドバーから読む／ja-JP だと英語投稿が機械翻訳されるので en-US で開く／1 タブで 2 GB を超えるのでタブを作り直す |
| Qiita | 新規作成は 1 時間 1 件。更新は制限なし |
| Zenn | 「投稿数の上限」がある。`zenn-publish-queue` スケジュールは現在無効 |
| フォロー | 間隔 2 秒以上。note は意図的な片思い（`@info` など）があるので外さない |

### アウトリーチ（Pitch replies / Follow-back + thanks、2026-10-12）

Stealth 側は `api/worker/stealth/outreach.py`（共通）＋ `<platform>_pitch.py` / `<platform>_followers.py`
（既存 `*_engage.py` のセレクタを再利用）。Windmill は `f/engage/<platform>/pitch` / `follow_thanks`、
共通処理と記録は `f/engage/outreach_db.py`。記録と重複防止は datatable `main` の `outreach.actions` /
`outreach.followers`（DM は一人一回の unique index、同じ著者 30 日以内は trigger で拒否）。
スケジュールは無効で作成し、2026-10-12 にユーザーが 10 本とも有効化（`dry_run: false`）。

- **Pitch replies**: 直近 7 日の投稿のうち、**著者自身が Whatcha で具体的に解ける悩みを書いているものだけ**に返信する。
  判定は gpt-4.1 の厳格プロンプト（こじつけ禁止。疲れ・病気・忙しさは対象外、悲嘆・危機・未成年・政治宗教・有料・宣伝禁止のコミュニティは除外、
  確信度 high のみ、悩みの引用が本文に実在すること）。返信は投稿の言語で、まず本人の言葉に応え、**作っている者だと名乗る**。
  同じ文面は繰り返さない（過去の文面と類似度 0.8 以上は送らない）。上限: **1 日 3 件/プラットフォーム、X は 1 件、Instagram・TikTok は 1〜2 件**（リンクはクリックできないので URL なし）。
- **Follow-back + thanks**: 新しいフォロワーをフォローバック（1 日 20 件）、**14 日以内にフォローした人にだけ** お礼 DM を**一人一回**（1 日 5 件）。
  bot・ブランド・未成年・DM を閉じている人には送らない。フォロー日時が見えない所は「初めて見た日」で数え、初回の一覧（baseline）には送らない。
  送る前に会話に自分のメッセージが無いことも確かめる。note / Qiita は既存の `f/engage/note/follow_back`・`f/engage/qiita/follow_back`（DM なし）。
- **UTM**: `https://whatareyoudo.ing/?utm_source=<platform>&utm_medium=comment&utm_campaign=problem-reply` /
  `...&utm_medium=dm&utm_campaign=follow-thanks`
- 429・challenge・スパム警告・返信/コメント/DM 制限・"action blocked" を見たらそのプラットフォームは即停止（Run は失敗で終わる）。
  返信・フォロー・DM は投稿／プロフィール／会話を開き直して確かめてから `verified`。見えなければ `unverified`（上限と重複防止には数える）
- X の DM は X Chat。鍵の無いブラウザでは `/i/chat/pin/recovery` でパスコードを求められるので、Windmill 変数 `f/engage/x_chat_passcode`（Infisical `/whatcha` X_CHAT_PASSCODE）を**その画面でだけ**入力する。通らなければ停止。送信は Enter を押さず送信ボタン
- 2026-10-12 時点: Pitch は X / Bluesky / Medium / TikTok が dry run で動作。Instagram はタグページが古い人気投稿しか出さず
  7 日以内の候補が出ない。Facebook は検索結果から投稿日時が読めず全件スキップ。LinkedIn と YouTube はプロフィールのログインが切れている（人がログインし直す）。
  Follow-back + thanks は Bluesky（フォロー・チャット）と X（フォロー・X Chat）。Instagram・Medium はフォロワー 0 でセレクタを確かめられず未実装、
  TikTok・LinkedIn も未実装。note / Qiita は既存のフォローバック、Reddit は別作業
- ブラウザ Pod の更新はノードのメモリに余裕がなく surge できない。live の Deployment は `maxSurge: 0` に変更済み（空いている時に入れ替える）

## ⚠️ 登録者へのメール（`f/whatcha_mail/`）

- 同意は `v2.user_settings.notif_email_enabled` だけ。**読めなければ送らない**
- 配信停止リンク（アプリ本体と同じ署名）と `List-Unsubscribe` / `List-Unsubscribe-Post` を必ず付ける。**配信停止できない広告メールは出さない**
- 送信は `mail.sends` に1通1行。同じ campaign の再実行は送信済みを飛ばす。見た目の確認は `<名前>-test` の campaign で
- 既定は毎分 12 通、5 件続けて落ちたら止まる

## ⚠️ 問い合わせが来たとき（マーケ班の仕事）

`hey@whatareyoudo.ing` などに要望が届いたら、この順で4つともやる。

1. **事実を確認する。** 規約で禁じているのは認証・ACL の回避、スクレイピング・過負荷・リバースエンジニアリング、スパムだけ。憶測で「できません」と答えない
2. **実装班に Gitea で伝える**（GitHub は誰も見ていない）。`docs/proposals/<年月>-<題>.md` の提案 PR。**コードは入れない**
3. **広報「ハル」名義で返信する。** 専門用語を普通の言い方に直す。**送る前に必ず PM に全文を見せて承認をもらう。**
   「〜名義で送って」は書き方の指示であって送信の許可ではない。気持ちの乗った問い合わせには、まず人に答える。
   こちらの都合を書かない。製品への思いは開発者（LoveKapibarasan）名義で別に出す
4. **note に記事を書く。** 誰からか分からない形にし、返信を送ってから公開する。末尾に要望の送り先を入れる

## CLI の不足は Issue に

Shogidojo / Whatcha の CLI で足りない機能は、自分で作り込まずに Gitea（`LoveKapibarasan/Shogidojo`、
`LoveKapibarasan/what-are-you-do-ing`）に Issue を出して実装班に渡す。

@AGENTS.md
