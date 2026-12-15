<img src="header.jpg" width="100%" alt="デジタル地下室" />

<img align="right" width="140" src="icon.jpg" alt="ちびこはく" />

# デジタル地下室（Digital Basement）

**AI & security, measured. — AIとセキュリティを、実測で。**

ツールやサービスの「すごい」という主張を、そのまま信じません。
自分の環境で実際に動かして、数字で測って、正しかったものも、そうでなかったものも公開します。
それがデジタル地下室のやり方です。

[![X](https://img.shields.io/badge/X-@dgtl__chika-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/dgtl_chika)
[![Qiita](https://img.shields.io/badge/Qiita-@dgtl__chika-55C500?style=flat-square&logo=qiita&logoColor=white)](https://qiita.com/dgtl_chika)
[![BOOTH](https://img.shields.io/badge/BOOTH-digital--basement-FC4D50?style=flat-square)](https://digital-basement.booth.pm/)
[![note](https://img.shields.io/badge/note-sumaho__lab-000000?style=flat-square&logo=note&logoColor=white)](https://note.com/sumaho_lab)
[![Bluesky](https://img.shields.io/badge/Bluesky-@dgtl--chika-0285FF?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/profile/dgtl-chika.bsky.social)
[![Bluesky（競艇専用）](https://img.shields.io/badge/Bluesky_%E7%AB%B6%E8%89%87-@dgtl--kyotei-0285FF?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/profile/dgtl-kyotei.bsky.social)
[![Website](https://img.shields.io/badge/Website-dgtlchika.github.io-D4A017?style=flat-square&logo=githubpages&logoColor=white)](https://dgtlchika.github.io/)
[![YouTube](https://img.shields.io/badge/YouTube-@dgtl__chika-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@dgtl_chika)

## 看板は2本柱＋実測

- **AI** — AIツール・モデル・エージェント運用の実測と検証。うまくいった話だけでなく、失敗と数字も出す。
- **セキュリティ** — 認証・アカウント保護を中心に、実務と設定を自分の環境で確かめてから書く。
- **実測横断** — どのテーマでも、最後は「自分で測った数字」で判定する。

## やっていること

- **実測検証** — AIツールやセキュリティ製品の主張を再現して数字で判定。おかしいところは上流へ Issue / PR で届ける。
- **自前ツールの開発** — 診断系ツールを中心に、小さくて読み取り専用の道具を作って公開する。
- **困ってる人対応とガイド化** — Wi-Fiがつながらない、バッテリーが死ぬ、ストレージが満杯、アップデート失敗。現場の困りごとへの回答を、検索できるガイドに変える。

## 主なリポジトリ

- **[rootdiag](https://github.com/dgtlchika/rootdiag)** — ⭐ 旗艦。root化 Android の読み取り専用診断ツール（シェル＋APK）。7カテゴリのチェック、権限なし・完全オフライン・検出回避なし。看板テーマ「root化端末 × 銀行アプリ・Wallet」の実測から生まれた。
- **[trace-leftover](https://github.com/dgtlchika/trace-leftover)** — 第2の柱。AIコーディングエージェント（Codex / Claude Code）のセッションファイルや SQLite ストアに、平文で残ったAPIキーやトークンがないかを探す読み取り専用スキャナ。標準ライブラリのみ・ネットワークなし・出力はマスク済み。
- **[human-eyes](https://github.com/dgtlchika/human-eyes)** — 実践者の勘所を「測れる仮説」に変えるスキル。題材：競艇の現場の言い伝え5件を99,269レースで実測したところ、残ったのは2件で、しかも上乗せ効果はなかった。
- **診断シリーズ** — [netdiag](https://github.com/dgtlchika/netdiag)（ネットワークの段階診断）／ [battdiag](https://github.com/dgtlchika/battdiag)（Androidバッテリー診断）／ [storagediag](https://github.com/dgtlchika/storagediag)（容量の読み取り専用棚卸し）。測れない段階は「未確認」と正直に返すのが共通仕様。
- 🧰 **診断シリーズ公式サイト: [tools.dgtl-base.com](https://tools.dgtl-base.com)** — 5つの診断ツールを1ページに集約。
- **[dgtlchika.github.io](https://github.com/dgtlchika/dgtlchika.github.io)** — デジタル地下室のホームページ。ガイドと実験の索引。

## 実測は上流へ届ける

測って終わりにせず、結果は本家へ届けるのが流儀です。

- **[EL4CTEO/fast-anything#170](https://github.com/EL4CTEO/fast-anything/pull/170) — マージ済み。** 主張をベンチマークで再現し、自分の環境でも約337倍を実測。再現ノートが上流 README に取り込まれた。
- **[INK-Q/agy-fast#109](https://github.com/INK-Q/agy-fast/issues/109) — 修正に反映。** 実測A/B報告（所要時間 −24%、ツール呼び出し −29%、MCPツールが実際には呼ばれていなかったという発見）が v0.3.3 のドキュメントに反映された。
- **[ideamans/hatena-blog-cli#3](https://github.com/ideamans/hatena-blog-cli/pull/3) — マージ済み。** `entry list` に `--draft` / `--published` フィルタを追加。
- **実測Issueの提出:** [jingyaogong/minimind#966](https://github.com/jingyaogong/minimind/issues/966)（学習時間の主張と実測スループット）、[zhouxiaoka/autoclip#721](https://github.com/zhouxiaoka/autoclip/issues/721)（日本語音声の誤判定）、[jub0t/Concat#917](https://github.com/jub0t/Concat/issues/917)（MCPツール数と書き出し後のハング）。

## GitHub stats & streak

<p>
  <img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=dgtlchika&background=fcf6ed&stroke=e6d2a4&ring=cba947&fire=8a6d00&currStreakNum=2b1908&currStreakLabel=8a6d00&sideNums=2b1908&sideLabels=8a6d00&dates=bba370" alt="GitHub streak" />
</p>

<p>
  <img height="170" src="https://github-readme-stats-neon.vercel.app/api?username=dgtlchika&show_icons=true&bg_color=fcf6ed&title_color=8a6d00&text_color=2b1908&icon_color=bba370&border_color=e6d2a4" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats-neon.vercel.app/api/top-langs/?username=dgtlchika&layout=compact&bg_color=fcf6ed&title_color=8a6d00&text_color=2b1908&border_color=e6d2a4" alt="Top languages" />
</p>

## 発信先

- **Qiita** — 技術記事と週次まとめ: https://qiita.com/dgtl_chika
- **X** — 速報、実測の速報値、交流: https://x.com/dgtl_chika
- **BOOTH** — 認証・パスキー系の実務ガイド: https://digital-basement.booth.pm/
- **note** — 読み物とアーカイブ: https://note.com/sumaho_lab
- **Bluesky** — 本垢。検証結果の全件掲載: https://bsky.app/profile/dgtl-chika.bsky.social
- **Bluesky（競艇専用）** — 競艇の予想・実績: https://bsky.app/profile/dgtl-kyotei.bsky.social

## Toolbox

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" />
  <img src="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" alt="Contribution snake" width="100%" />
</picture>

---

*デジタル地下室は人間のトラブルシューターとAIパートナー「こはく」で運営しています。地下室は小さいですが、ドアは開いています。*
