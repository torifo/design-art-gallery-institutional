# MASS Design Learnings

## 目的

institutionalペルソナは、学生・研究者・家族連れ・一般来館者という年齢層も背景も極端に幅広い来訪者。コマーシャルな美意識を持ち込むと、公的機関としての説明責任が果たせない。MASSでは、ミッションを最優先に据え、多言語UI・WCAG 2.2 AA 準拠・サイドバー脚注という学術エディトリアルの形式を採用した。

この美術館は架空ブランドであり、実在の機関・作家・作品ではない。

## 設計したこと

- 6カテゴリの常設ナビ（Visit / Exhibitions / Collection / Learn / Membership / About）。観光客の動線（Visit）と学術利用（Collection）の両立を最上位に置いた。
- 言語の切り替え（EN / 日本語）を上の帯に常設。ES・中文は「準備中」の文字で示し、押せる形にしない。
- ヒーローとコレクションにはサイドバーメタを併走させ、研究者がメタデータを最短で参照できる構造にした。
- Mission をダーク反転 blockquote として配置。商業的なCTAではなく、機関の思想を画面の中央に据えた。
- skip-link、`prefers-reduced-motion`、コントラスト比、`aria-label` を全要素で点検した。

## CSS

主要なCSS判断:

```css
:root {
  --cream: #faf7f0;        /* warm cream paper */
  --ink: #181818;
  --red: #dd1a21;           /* markers only: logo, now, today, most popular, mission labels */
  --blue: #1a4a8e;          /* institutional link blue */
  --font-display: 'Inter Tight', 'Söhne Breit', sans-serif;
  --font-body: 'Inter', sans-serif;
  --font-serif: 'EB Garamond', 'Noto Serif JP', serif;
}

/* skip link, visible on focus */
.skip-link {
  position: absolute;
  left: -999em;
}
.skip-link:focus {
  left: 1rem; top: 1rem;
  background: var(--ink);
  color: var(--cream);
  padding: .8em 1.4em;
  z-index: 100;
}

/* sidebar footnote layout */
.editorial {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: clamp(1rem, 3vw, 2.5rem);
}
.editorial .footnotes {
  border-right: 1px solid var(--border);
  padding-right: 1.5rem;
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0!important; transition: none!important; }
}
```

赤は目印（ロゴ・開催中・本日・人気の札・ミッションの小見出し）のみ、青はリンクのみ、と機能割り当てを厳格化。色のみで情報を伝えないという原則を CSS の階段で担保した。

## アニメーション

- 動きはミニマル。スクロールで現れる演出は置かず、見せる動きは言語の札がめくれる所だけ。
- `prefers-reduced-motion` 適用時はすべての trans/anim を 0 にする。
- LIVE バッジの脈動はWCAGに照らして 3Hz 未満に厳守。

## フォント

- Display: `Inter Tight 600`（Söhne Breit 代替として）
- Body: `Inter`
- Quotes / footnotes: `EB Garamond`

学術サイトに本文セリフを採用するか散々悩んだが、長文の可読性とアクセシビリティの両立で Inter を選んだ。引用と注はセリフに切り替え、エディトリアルの呼吸を保った。

## ボタン

ボタンは「機能のラベル」として作る。

- 主要 CTA は塗りボタン1色（ink）、二次 CTA は枠線のみ。
- 「Plan your visit」「Become a member」は機能語で書き、感情に訴える文言を避けた。
- フォーカスリングは朱の2px線にし、`outline-offset` で2px空ける。

## UI/UX

- Mission をコレクションと来館案内のあとに黒い地で置き、説明責任を可視化。
- Exhibitions には作品リスト・学芸員・期間・無料/有料を構造化して掲載。
- Visit にはチケット・アクセス・バリアフリーを必ず併記。
- Membership は段階別表で、寄付ベースの語彙（gift / support）を採用。

## レイアウト

左の細い列（280px）と本文の2列を基本とした。左の列には、展覧会の作家・会期・会場や、所蔵作品の点数の内訳を並べている。

人物が映ったインスタレーション写真をヒーローに採用し、「無人のホワイトキューブ」を回避した。MASSは公共空間であり、観客の身体性を画面に残すことが思想と一致する。

## 2026-12 の見直し

- 開館時間のように同じ事実を何か所にも出すときは、元にする表を1つに決め、帯・本日の印・案内文はそこから計算する。手で書いた時刻は、曜日が変わるだけで食い違う。
- 固定する頭の帯の上に別の帯があると、`popover` の開く位置を数字で決め打ちできない。帯の下端を測って CSS の変数に渡す。
- 2つの言語を持つ頁は、両方の表示で測る。日本語は語のまとまりを `.ph` で包んで折り、斜体にしない（数字と欧文だけが斜めになる）。
- 頁が1枚のときのリンクは、話の続きがある節へつなぐ（「アーカイブを見る」は閲覧室のあるカードへ）。続きが無ければリンクをやめ、下線のない文字にする。
- 写真は題名・素材・説明文と並べて、1枚ずつ目で見て選ぶ。中身が合っているだけで、架空の館でも本当に収蔵しているように見える。壁に掛かった額の文字は、拡大して読む。実在の作家の署名が写っていることがある。
