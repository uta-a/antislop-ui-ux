# 投稿・資料と採用理由

2026年12月25日調査。投稿は設計上のヒントとして扱う。具体例、例外条件、検証手順はこのスキルで補った。リンク先の取得や他スキルの導入は利用時に不要。

## 起点となった動画

[gokhan (@gkurttech)「How to unslop your UI, part 1」](https://x.com/gkurttech/status/2136014514784989589) の映像と末尾の一覧を確認。次は各場面を探すための目安。番号は SKILL.md に対応する。

| 番号 | 動画内 | 見る場所 |
|---|---|---|
| 1 | 0分03秒 | 注文行の左端に並ぶ色線 |
| 2 | 0分09秒 | 取引の書き出しでラベルと重複する説明 |
| 3 | 0分15秒 | 予定作成中の参加者の追加方法 |
| 4 | 0分21秒 | ファイル管理の見出しとボタンの言葉 |
| 5 | 0分27秒 | 予約一覧の上部に占める集計や挨拶の面積 |
| 6 | 0分33秒 | 配送遅延と平常時の表示の差 |
| 7 | 0分37秒 | 客室画像が届く前後での予約ボタンの位置 |
| 8 | 0分43秒 | 患者一覧で詳細を開ける範囲 |
| 9 | 0分49秒 | 複数の購入画面に共通する合計と確定操作の近さ |
| 10 | 0分55秒 | メッセージの完成形に沿う仮表示と、途中の誤った空表示 |

## 追加で参照した投稿と実例

- [Steve Schoger の実例比較](https://x.com/steveschoger/status/1215673997725196288) と [フォームの発想法](https://x.com/steveschoger/status/1171429842442522625) から、同種の画面で操作を比較し、入力の順序を出力物から考える方法を採った。
- [Steve Schoger のブランド色](https://x.com/steveschoger/status/1299372332579008515) と [Adam Wathan のボタンの強弱](https://x.com/adamwathan/status/1291724757402976257) を合わせ、アクセントの量と周囲とのコントラストを別々に見る。
- [Jakub Krehel の投稿](https://x.com/jakubkrehel/status/2031414681043186004) と[解説](https://jakub.kr/writing/details-that-make-interfaces-feel-better)から、数字幅、角の同心性、見た目の重心、動作途中の反転を検査に加えた。
- [Emil Kowalski のツールチップ](https://x.com/emilkowalski/status/1962500739336462340)、[アニメーションの解説](https://emilkowal.ski/ui/great-animations)、[Rauno Freiberg の操作設計](https://rauno.me/craft/interaction-design)を参考に、初回と反復操作で待ち時間を分けた。
- [Paul Bakaus の観察](https://www.linkedin.com/posts/paulbakaus_ai-slop-design-tells-design-anti-patterns-activity-7416272383017164800-10DR)、[Supercharge Design のパターン集](https://supercharge.design/blog/60-signs-of-ai-slop-in-ui-design)、[y-shimano の改善例](https://qiita.com/y-shimano/items/f38d20bc27f464e0e2b4)から、カードの入れ子、定型的な構図、強調の競合を診断対象にした。特定のフォントや色を一律に禁じる根拠にはしない。
- [ためトラの関連ツール紹介](https://x.com/naka_1717/status/2127734813238956443) と [Standby Tech の同一課題での比較](https://note.com/standby_tech/n/n6506cf8d46fb) から、見た目の禁止事項を守っても構成が似る例を確認。個別の試行結果をスキルの優劣へ一般化せず、製品名を替えても通用するかという問いを追加した。
- [Refactoring UI の表示ラベル](https://www.refactoringui.com/previews/labels-are-a-last-resort) と[デジタル庁の入力欄](https://design.digital.go.jp/dads/components/input-text/)を読み分けた。表示値から自明な語を減らす場合も、入力欄を識別するラベルは維持する。

## 既存スキルとの比較

[skills.sh の累計インストール表示](https://skills.sh/)の調査時の概数。採用したのは考え方で、以下は独立した選択肢。試す場合のコマンドは参考用。

| スキル | 累計 | 参考にした観点 | 任意の導入コマンド |
|---|---:|---|---|
| [frontend-design](https://skills.sh/anthropics/skills/frontend-design) | 130万 | 題材固有の視覚表現 | `npx skills add anthropics/skills@frontend-design` |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) | 100万 | 実装と操作の照合 | `npx skills add vercel-labs/agent-skills@web-design-guidelines` |
| [design-taste-frontend](https://skills.sh/leonxlnx/taste-skill/design-taste-frontend) | 93万 | 密度と動きの強弱を個別に調整 | `npx skills add leonxlnx/taste-skill@design-taste-frontend` |
| [emil-design-eng](https://skills.sh/emilkowalski/skills/emil-design-eng) | 56万 | 実例と操作感の観察 | `npx skills add emilkowalski/skills@emil-design-eng` |
| [impeccable](https://skills.sh/pbakaus/impeccable/impeccable) | 51万 | プロジェクトの文脈を読み、批評と修正を使い分ける | `npx skills add pbakaus/impeccable@impeccable` |

## 実装・検証の根拠

- [デジタル庁のタイポグラフィ](https://design.digital.go.jp/dads/foundations/typography/) は和文の初期値の参考。数値は同システムの推奨であり、WCAG の最低文字サイズを示すものではない。
- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines) と [web.dev による CLS 改善](https://web.dev/articles/optimize-cls) は入力、フォーカス、画像と遅延コンテンツの領域確保に参照。
- WCAG 2.2 解説の[文字コントラスト](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)、[非テキストのコントラスト](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)、[リフロー](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)、[ターゲットの大きさ](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)、[ステータスメッセージ](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)で適用条件と例外を確認できる。
- WAI-ARIA APG の[モーダル](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)、[リンク](https://www.w3.org/WAI/ARIA/apg/patterns/link/)、[ボタン](https://www.w3.org/WAI/ARIA/apg/patterns/button/)はキーボードとフォーカスの実装例。モーダルを重ねることを避ける方針はこのスキルの設計判断。
