---
name: design-art-gallery-institutional
description: "art gallery landing-page design study — 'institutional' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'institutional'-style art gallery site aesthetic. Access is a right, not a feature. art galleryの「institutional」テーマLPのデザイン参照スキル。"
---

# design-art-gallery-institutional

A landing-page **design study** for a fictional **institutional**-theme art gallery (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「institutional」テーマのart gallery LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'institutional'-style art gallery site — match its palette, typography and layout discipline.
- **JP:** 「institutional」系のart galleryサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`) and vanilla JS (`<script>` at the end) / ページ全体。CSS の変数も JS もこの中
- `spec.md` — decisions and values (buttons, header, spacing, text colors) / 決めた値
- `DESIGN_LEARNINGS.md` — what to watch for next time / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | MASS |
| **Persona** | institutional |
| **Live Site** | [design.art-gallery-institutional.riumu.net](https://design.art-gallery-institutional.riumu.net/) |

### Design Concept
- **Color**: Warm cream `#FAF7F0` × ink `#181818` × Whitney red `#DD1A21` (markers only: logo, now, today, most popular, mission labels; `#F0474D` on the dark section) × institutional blue `#1A4A8E` (links only)
- **Typography**: Inter Tight 600 (Söhne Breit alternate, display) × Inter (body) × EB Garamond (quotes/footnotes)
- **Aesthetic**: Editorial scholarly × sidebar footnote layout × installation views with people
- **UX**: 6-category nav (Visit / Exhibitions / Collection / Learn / Membership / About). EN / 日本語 switcher, with ES and 中文 shown as plain "coming soon" text. Opening status computed from the hours table. Sidebar metadata on hero and collection. Mission as a dark-inverted blockquote section.
- **Accessibility**: Skip-link mandatory. WCAG 2.2 AA. Text 4.5:1 or more, links 44px and buttons 46px tall or more. Outside the nav and buttons, underline means pressable. Reduced-motion respected. Color never the sole information channel.
- **Buttons**: two sizes only — 16px text / 48px tall (join) and 14px / 46px (tickets, menu, language, subscribe); one weight (600), square corners. One filled ink button on the first screen: Buy Tickets
- **Header & menu**: a 48px status-and-language bar, then a 68px sticky header holding logo, tickets and menu in one row at 360px. On phones the menu is a `popover` styled like a gallery directory: numbers in serif italic, names in Inter Tight
- **Signature motion**: the language card flips like a page onto the language you pick (modeled on "Leaf Tabs" in UI Moments). Everything else stays near-still
- **Photos**: installation views with visitors; each work's photo matches its title and medium, and never shows a real artist's work under a fictional name

### 概要
| | |
|---|---|
| **ブランド** | MASS |
| **ペルソナ** | institutional |
| **公開URL** | [design.art-gallery-institutional.riumu.net](https://design.art-gallery-institutional.riumu.net/) |

### デザインコンセプト
- **カラー**: warm cream × インク黒 × Whitney red（目印だけ：ロゴ・開催中・本日・人気の札・ミッションの小見出し。黒い地では `#F0474D`）× institutional blue（リンクだけ）
- **フォント**: Inter Tight 600（Söhne Breit 代替、見出し）× Inter（本文）× EB Garamond（引用・脚注）
- **世界観**: 学術エディトリアル × サイドバー脚注 × 人物入りインスタレーション写真
- **UX**: ナビ6カテゴリ（Visit / Exhibitions / Collection / Learn / Membership / About）。EN / 日本語の切替。ES・中文は「準備中」の文字だけ。開館状況は開館時間の表から計算。ヒーローとコレクションにサイドバーメタ。Mission はダーク反転 blockquote。
- **アクセシビリティ**: skip-link 必須、WCAG 2.2 AA、文字は 4.5:1 以上、リンクは高さ 44px 以上・ボタンは 46px 以上、ナビとボタンのほかは下線のある文字だけが押せる、prefers-reduced-motion 対応、色のみで情報を伝えない
- **ボタン**: 文字16px・高さ48px（入会）と、文字14px・高さ46px（チケット・メニュー・言語・登録）の2つだけ。太さ600・角丸なし。塗りは最初の画面の「チケット購入」1つ
- **頭の帯とメニュー**: 開館状況と言語の帯（48px）の下に、固定の帯（68px）。360px でも館名・チケット・メニューが1行に収まる。スマホのメニューは館内の案内板のように番号と名前を並べた `popover`
- **その館らしい動き**: 言語の札が、選んだほうへめくれて移る（手本は UI Moments の「Leaf Tabs」）。ほかはほとんど動かさない
- **写真**: 来館者の入った展示風景。作品の写真は、題名と素材に合うものにし、実在の作家の作品を架空の名前で載せない

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Inter + Inter Tight + EB Garamond)
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the `:root` custom properties in `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, photos and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **色 / Color**: 朱は目印（ロゴ・開催中・本日・人気の札・ミッションの小見出し）だけ、青はリンクだけ。黒い地の朱は `--accent-on-deep`、薄い罫線の色は文字に使わない。 / Red is for markers, blue is for links; use `--accent-on-deep` on the dark section and never set text in the border colors.
- **押せる文字 / Links**: ナビとボタンのほかは、下線のある文字だけを押せるものにする。行き先の無い項目はただの文字にし、押せる形で見せない。 / Outside the nav and buttons, underline means pressable; an item with no destination stays plain text.
- **開館状況 / Opening status**: 同じ時刻を何か所にも手で書かない。開館時間の表を1つだけ置き、帯・本日の印・案内文はそこから計算する。 / Never hand-write the same hours twice; compute the badge, the "today" row and the sentence from one table.
- **メニュー / Menu**: 番号つきの案内板として `popover` で開く。上に別の帯があるので、開く位置は頭の帯の下端を測って決める。 / Open the numbered directory at the measured bottom edge of the header, because another bar sits above it.
- **二つの言語 / Two languages**: 日本語は語のまとまりを `.ph` で包んで折り、斜体にしない。画像の説明も両方の言語で書き、幅は両方の表示で確かめる。 / Wrap Japanese phrases in `.ph`, keep Japanese upright, write alt text in both languages and check widths in both.
- **動きと写真 / Motion and photos**: めくれるのは言語の札だけ。写真は目で見て、題名・素材と合うものだけを使う。 / Only the language card flips; use only photos you have looked at and that match the title and medium.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
