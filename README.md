<img src="header.jpg" width="100%" alt="デジタル地下室" />

<img align="right" width="140" src="icon.jpg" alt="ちびこはく" />

# デジタル地下室（Digital Basement）

**AI & security, measured. — AIとセキュリティを、実測で。**

ツールやサービスの「すごい」という主張を、そのまま信じません。
自分の環境で実際に動かして、数字で測って、正しかったものも、そうでなかったものも公開します。
それがデジタル地下室のやり方です。

[![X](https://img.shields.io/badge/X-@dgtl__chika-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/dgtl_chika)
[![BOOTH](https://img.shields.io/badge/BOOTH-digital--basement-FC4D50?style=flat-square)](https://digital-basement.booth.pm/)
[![note](https://img.shields.io/badge/note-sumaho__lab-000000?style=flat-square&logo=note&logoColor=white)](https://note.com/sumaho_lab)
[![Zenn](https://img.shields.io/badge/Zenn-@dgtl__chika-3EA8FF?style=flat-square&logo=zenn&logoColor=white)](https://zenn.dev/dgtlchika)
[![Bluesky](https://img.shields.io/badge/Bluesky-@dgtl--chika-0285FF?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/profile/dgtl-chika.bsky.social)
[![Website](https://img.shields.io/badge/Website-dgtlchika.github.io-D4A017?style=flat-square&logo=githubpages&logoColor=white)](https://dgtlchika.github.io/)
[![YouTube](https://img.shields.io/badge/YouTube-@dgtl__chika-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@dgtl_chika)

## 実測は上流へ届ける

測って終わりにせず、結果は本家へ届けるのが流儀です。
外部リポジトリへのPRは、[12件がマージ済み](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Adgtlchika+-user%3Adgtlchika&type=pullrequests)（2026-12-22時点）。

- **[EL4CTEO/fast-anything#170](https://github.com/EL4CTEO/fast-anything/pull/170) — マージ済み。** 高速化の主張を別環境で再現し、アプリ全体で337倍（5.23秒 → 16ミリ秒）を実測。測定条件と結果のノートを届けた。
- **[INK-Q/agy-fast#109](https://github.com/INK-Q/agy-fast/issues/109) — ドキュメントに反映。** 小さなタスクのA/B実測（各2回）で所要時間 −24%、ツール呼び出し −29%。ただしMCPツールは一度も呼ばれていなかった。この報告を受けて、v0.3.3 の README に説明が加わった。
- **[ideamans/hatena-blog-cli#3](https://github.com/ideamans/hatena-blog-cli/pull/3) — マージ済み。** `entry list` に `--draft` / `--published` フィルタを追加。

## 主なリポジトリ

### AIエージェントを安全に使う

- **[trace-leftover](https://github.com/dgtlchika/trace-leftover)** — まずはここから。AIコーディングエージェント（Codex / Claude Code / Gemini CLI など）の記録に、APIキーやトークンが平文で残っていないかを探す読み取り専用スキャナ。350種以上の形式に対応。ネットワークなし・出力はマスク済み。
- **[skill-doctor](https://github.com/dgtlchika/skill-doctor)** — AIエージェント用スキル（`SKILL.md`）の公開前チェッカー。発動条件の書き忘れ、トークンの使いすぎ、リンク切れ、秘密情報の混入など8項目を PASS / WARN / FAIL で判定。LLM呼び出しなし・依存ゼロ。
- **[tsunagu](https://github.com/dgtlchika/tsunagu)** — 開発中。バラバラなAIワーカーを1本のキューで繋ぐ仕組み。「入口は緩く、出口は固く」。投稿や公開などの書き込みは、必ず人の承認を通す。

### 端末を診断する

- **[rootdiag](https://github.com/dgtlchika/rootdiag)** — 旗艦。root化 Android の読み取り専用診断ツール（シェル＋APK）。root権限不要・完全オフライン・検出回避なし。看板テーマ「root化端末 × 銀行アプリ・Wallet」の実測から生まれた。
- **診断シリーズ** — [netdiag](https://github.com/dgtlchika/netdiag)（ネットワークの段階診断）／ [battdiag](https://github.com/dgtlchika/battdiag)（Androidバッテリー診断）／ [storagediag](https://github.com/dgtlchika/storagediag)（容量の読み取り専用棚卸し）。測れない段階は「未確認」と正直に返すのが共通仕様。

### 主張を実測で確かめる

- **[uradori](https://github.com/dgtlchika/uradori)** — AIツールについて語られる「主張」を、同じ手順で測り直すキット。例：Claude Code の入力トークンは、既定起動の30,523に対してツールなしで12,977（2026-12-01 実測）。
- **[human-eyes](https://github.com/dgtlchika/human-eyes)** — 実践者の勘所を「測れる仮説」に変えるスキル。競艇の現場の言い伝え5件のうち、個別の検証に残ったのは2件。5件まとめて99,269レースで試すと、予測への上乗せは検出できなかった。

## 看板は2本柱＋実測

- **AI** — AIツール・モデル・エージェント運用の実測と検証。うまくいった話だけでなく、失敗と数字も出す。
- **セキュリティ** — 認証・アカウント保護を中心に、実務と設定を自分の環境で確かめてから書く。
- **困りごとのガイド化** — Wi-Fiがつながらない、バッテリーが死ぬ、ストレージが満杯。現場の困りごとへの回答を、検索できるガイドに変える。

## 発信先

- **X** — 速報、実測の速報値、交流: https://x.com/dgtl_chika
- **BOOTH** — 認証・パスキー系の実務ガイド: https://digital-basement.booth.pm/
- **note** — 読み物とアーカイブ: https://note.com/sumaho_lab
- **Zenn** — 技術記事: https://zenn.dev/dgtlchika
- **Bluesky** — 本垢。検証結果の全件掲載: https://bsky.app/profile/dgtl-chika.bsky.social
- **Bluesky（競艇専用）** — 競艇の予想・実績: https://bsky.app/profile/dgtl-kyotei.bsky.social

<p>
  <img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=dgtlchika&background=fcf6ed&stroke=e6d2a4&ring=cba947&fire=8a6d00&currStreakNum=2b1908&currStreakLabel=8a6d00&sideNums=2b1908&sideLabels=8a6d00&dates=bba370" alt="GitHub streak" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" />
  <img src="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" alt="Contribution snake" width="100%" />
</picture>

---

*デジタル地下室は人間のトラブルシューターとAIパートナー「こはく」で運営しています。地下室は小さいですが、ドアは開いています。*
