# MASS — design-art-gallery-institutional Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-22
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
公立美術館・大学美術館・ファウンデーション系（MoMA / Tate / Whitney / Walker Art Center 級）のWebサイトは、ミッション・教育・公共性を伝える責任を負うが、多くのサイトでは「カタログ的羅列」か「広告的フラッシュ」のどちらかに偏り、研究者・学生・一般来館者という多様な来訪者の知的好奇心を一様には満たせない。エディトリアル的な情報密度と、誰でも入れる導線の両立が課題。

### Goal
"MASS"（量塊、博物館的重量感）という架空の現代美術館のランディングページを実装し、**学術的エディトリアル × サイドバー脚注式メタデータ × 多言語前提UI × ミッションステートメント前面化** が、商業ギャラリーとは別軸の信頼を生むことを検証する。

### Non-Goals
- EC機能・チケット販売（リンクのみ、本サイトでは処理しない）
- リアルタイム展覧会データフィード
- ソーシャル機能（コメント・シェア統計）
- 派手な動的演出

### Background
- MASS は本デザイン研究のために作成した架空美術館であり、実在の機関ではない
- 電話は実在しない 0 の並びの番号、メールは `.example` にする
- `design-art-gallery-institutional` リポジトリ予定
- art-gallery シリーズ第4作（非営利・公共軸）

---

## 2. Persona

| 属性 | 詳細 |
|------|------|
| 年齢 | 18–70代（幅広い） |
| 主要層 | 大学生・研究者・教員、家族連れ、観光客、シニア会員 |
| 動機 | 教育、研究、知的好奇心、家族レジャー、メンバーシップ更新 |
| 共鳴する価値 | 学術的正確性、アクセシビリティ、ミッション、コレクション公開性、教育プログラム |
| 嫌うもの | 商業的すぎる訴求、価格優先表示、不必要な視覚効果、複雑なナビゲーション |
| 情報源 | 学術論文、museum newsletter、新聞文化欄、教員推薦、SNS（公式アカウント） |
| アクセシビリティ要求 | 高（視覚障害者対応、多言語、スクリーンリーダー対応必須） |

---

## 3. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 一般来館者 | 現在の展覧会・開館時間・チケット情報をすぐ見つけたい | 来館計画が立てられる |
| US-02 | 研究者 | コレクションを作家・年代・素材で検索したい | 論文・調査に活用できる |
| US-03 | 大学生 | 教育プログラム・学割・インターンシップ情報を知りたい | 参加判断ができる |
| US-04 | 教員 | 学校団体向けプログラムを把握したい | 校外学習を企画できる |
| US-05 | メンバー | 会員プログラム・優先入場・限定イベントを知りたい | 会員継続価値を判断できる |
| US-06 | 海外来訪者 | 多言語UIで情報を得たい（EN / JA / ES / ZH 等） | 母語で正確に理解できる |

---

## 4. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | トップユーティリティバー：開館状況 LIVE バッジ（開館時間の表と日本時間から計算）・言語切替。チケットCTAは頭の帯に置く | P0 |
| FR-02 | ナビ：6カテゴリ (Visit / Exhibitions / Collection / Learn / Membership / About) | P0 |
| FR-03 | ヒーロー：現在展覧会のフルブリード画像 + サイドバー脚注メタ（作家、期間、curator） | P0 |
| FR-04 | Exhibitions セクション：3枚カード（current / upcoming / past）、各カードに脚注式インデックス。会期の初日と最終日は、休館日（月曜）に当てない | P0 |
| FR-05 | Collection セクション：6作品グリッド + サイドバーに点数の内訳（year / medium / movement） | P0 |
| FR-06 | Visit ストリップ：開館時間・住所・地図リンク・Today/Tomorrow 状態表示 | P0 |
| FR-07 | Mission Statement セクション：大型引用・館長署名・設立年 | P1 |
| FR-08 | Learn セクション：3プログラム（K-12 / University / Public Program）リンク | P1 |
| FR-09 | Membership セクション：3階層プラン（Individual / Family / Patron）比較 | P1 |
| FR-10 | フッター：サイトマップ・accessibility statement・newsletter・SNS の名前（架空のためリンクなし） | P0 |
| FR-11 | 言語切替（EN / 日本語）。ES・中文は「準備中」の文字で示し、押せる形にしない | P0 |
| FR-12 | スキップリンク（Skip to main content）・focus visible 強化 | P0 |
| FR-13 | モバイル対応（360px基準、ナビは「メニュー」ボタンで開く popover） | P0 |
| FR-14 | サイドバー脚注がモバイルでは下に折り畳まれる | P0 |

---

## 5. Design System

### Color Palette
```css
--bg:             #FAF7F0;   /* warm cream, 紙的だが institutional 寄り */
--bg-sub:         #F2EEE3;   /* やや深いクリーム */
--bg-deep:        #1A1A1A;   /* ダークセクション (Mission) */
--fg:             #181818;   /* 印刷インク黒 */
--fg-muted:       #5A5A56;   /* 副次テキスト */
--fg-light:       #6E675E;   /* 小見出し・番号（明るい地のどれでも 4.5:1 以上） */
--border:         #D4CFC2;   /* 罫線（線だけ） */
--border-strong:  #B8B2A4;   /* 濃いほうの罫線（線だけ） */
--accent:         #DD1A21;   /* Whitney red、目印だけ（ロゴ・開催中・本日・人気の札） */
--accent-on-deep: #F0474D;   /* 黒い地に置く朱の文字 */
--accent-2:       #1A4A8E;   /* インスティテューショナル ブルー、リンクだけ */
```

### Typography
```css
--font-display: 'Inter Tight', 'Helvetica Neue', 'Hiragino Sans', 'Noto Sans JP', sans-serif;
--font-sans:    'Inter', -apple-system, 'Hiragino Sans', 'Noto Sans JP', sans-serif;
--font-serif:   'EB Garamond', Garamond, Georgia, 'Hiragino Mincho ProN', 'Noto Serif JP', serif;  /* 引用・脚注 */
```
- Söhne / Söhne Breit は商用（Klim Type Foundry）→ Google Fonts 代替: **Inter Tight** + **Inter**
- EB Garamond は Google Fonts で取得可
- Display サイズ: clamp(2.8rem, 6.5vw, 6.5rem)、wght 600、letter-spacing -0.018em
- Body サイズ: 16px / line-height 1.65（読解向け、商業より長い行送り）
- Caption / 脚注: 15〜16px / serif italic / line-height 1.4
- ナビ: 12.5px / sans uppercase / letter-spacing 0.08em（900px以上）
- 日本語の文は斜体にしない（作品名と番号だけ斜体）。語のまとまりを `.ph` で包んで折る

### Spacing
```css
--section:    5rem;    /* 節の上下。900px以上は 8rem */
--section-in: 3rem;    /* ヒーローの下・フッターの上。900px以上は 5rem */
--sidebar-w:  280px;   /* デスクトップサイドバー幅 */
--gutter:     clamp(1rem, 3vw, 2.5rem);
--max:        1440px;
```

### Layout Grid
- メインコンテンツ: 12col grid、`grid-template-columns: 280px 1fr` （サイドバー左固定）
- 厳密整列、museum の壁の額装的均等性
- 余白は institutional 規範（NORE より詰める、HALF より広い）

### Motion
```css
--ease: cubic-bezier(0.22, 1, 0.36, 1);
/* loader: なし（institutional は速度を重視） */
/* hero: fade-in 0.6s のみ */
/* リンク・ボタン: 色と下線 0.2s、押すと scale .97 */
/* スマホのメニュー: 上から 0.28s */
/* 言語の札: 選んだほうへめくれて移る 0.46s（この館らしい動きはここだけ） */
/* near-zero motion philosophy */
```

### Imagery
- 展覧会写真: installation view、来館者の写り込みOK（公共性の演出）
- 作品画像: museum-grade、サイドキャプション必須。作り手が特定できない写真（素材の近接・場所・光）だけを使い、実在の作家の作品を架空の名前で載せない
- 同じ写真は、art-gallery シリーズの 4 サイトを通して 1 回だけ使う
- 教育プログラム写真: 子供・学生・教員、人物中心
- 館長ポートレート: モノクロまたは控えめなカラー
- 写真は中身を目で見て、題名・素材・説明文（alt）と合うものだけを使う。alt は英語と日本語の両方を書く

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 標準＝文字16px・高さ48px（入会）、小＝文字14px・高さ46px（チケット・メニュー・言語・登録）。どちらも太さ600・角丸0 |
| 主ボタン | 墨の塗り。最初の画面では「チケット購入」の1つだけ。ほかは線だけ |
| 押せる文字 | 高さは44px以上。ナビとボタンのほかは下線を付け、下線のない文字は押せない |
| 上の帯 | 左に開館状況、右に言語。高さ48pxで、固定しない |
| 頭の帯 | 高さ68pxで固定。360pxでは館名・チケット・メニューを1行に収める。`scroll-padding-top` は帯の高さ＋8px |
| スマホのメニュー | `popover`。館内の案内板のように番号と名前を並べ、1行52px。頭の帯の下端から開く |
| 節の間隔 | 上下80px、900px以上は128px |
| 左端 | 見出し・カード・会員の表を `--gutter` の線にそろえる |
| 文字の色 | 本文 `--fg`、補足 `--fg-muted`、小見出しと番号 `--fg-light`、黒い地の朱 `--accent-on-deep`。`--border` と `--border-strong` は線だけ |
| その館らしい動き | 言語の札が、選んだほうへめくれて移る（0.46秒）。手本はUI Moments「Leaf Tabs」 |
| 開館状況 | 「開館時間」の表だけを直せば、上の帯・本日の印・案内文がそろって変わる |

---

## 6. Architecture

```
index.html
├── .skip-link           # Skip to main content
├── .util-bar            # 開館状況 LIVE | 言語切替
├── .site-header         # 館名 | 6カテゴリ（狭い画面は popover）| チケット、sticky
├── .hero
│   ├── .hero-fig        # installation view + 撮影者
│   ├── .hero-title      # 大型タイトル + サブタイトル
│   └── .hero-meta       # サイドバー脚注メタ (作家|期間|キュレーター)
├── .section#exhibitions # 3カード (Now / Next / Past)
│   ├── .ex-card
│   │   ├── .ex-num      # "01" 脚注番号
│   │   ├── .ex-img
│   │   └── .ex-meta     # title, dates, curator
├── .section#collection  # 6作品 + サイドバー分類
│   ├── .work-grid       # 2x3 grid
│   └── .col-index       # year / medium / movement の点数
├── .section#visit       # 開館時間・住所・地図リンク
├── .section#mission     # ダーク反転、大型引用、館長署名
├── .section#learn       # 3プログラムカード
├── .section#membership  # 3プラン比較テーブル
└── footer               # 完全サイトマップ・a11y・newsletter
```

---

## 7. Key Design Decisions

| Decision | Chosen | Rationale |
|----------|--------|-----------|
| テーマ | Light / warm cream | 紙質感だが zine 寄りでなく institutional warmth |
| Display font | Inter Tight 600（Söhne Breit 代替） | 商業ギャラリーDidoneを避け、機関的中立性 |
| Body font | Inter 16px / line-height 1.65 | 長文読解、論文的密度 |
| 引用 / 脚注 | EB Garamond italic | 学術書文法の Web 翻訳 |
| アクセント | Whitney red #DD1A21 | 美術館アイデンティティとして強い、商業ピンクと差別化 |
| リンク色 | institutional blue #1A4A8E | 古典的Webリンク、学術論文的 |
| レイアウト | 280px サイドバー + 1fr メイン | 脚注式メタ、研究者向け情報密度 |
| ナビ | 6カテゴリ。900px以上は常時表示、狭い画面は番号つきの案内板（popover） | 情報量が多くてもメガメニュー回避、平等な可視性 |
| 多言語 | EN / 日本語の切替。ES・中文は「準備中」の文字 | 公共性 = アクセス権、英語独占の拒否。押せないものを押せる形で見せない |
| 開館状況 | 開館時間の表と日本時間から計算 | 上の帯・本日の印・案内文が食い違わない |
| ミッション | ダーク反転セクション | 物語の中心、商業セクションから格差をつける |
| アニメーション | near-zero。見せる動きは言語の札だけ | パフォーマンス + a11y + 学術的trustworthiness |
| チケット | 外部リンクのみ。頭の帯の主ボタン | EC は本サイトの責務でない、信頼ある外部に委譲 |
| Footer | フルサイトマップ。どの項目も頁の中の節か外部へつなぐ | a11y + SEO + institutional 慣習 |
| 押せる文字 | ナビとボタンのほかは、下線のある文字だけ | 見ただけで押せるかどうかが分かる |
| Skip link | 必須 | 機関サイトの最低限要件 |

---

## 8. Layout Reference

### Hero (Desktop)
```
┌──────────────────────────────────────────────────────────────┐
│ ● OPEN until 18:00     [EN] 日本語   ES, 中文 coming soon    │  ← util bar
├──────────────────────────────────────────────────────────────┤
│ MASS   Visit  Exhibitions  Collection ...   [Buy Tickets ↗] │  ← nav (6)
├──────────────────────────────────────────────────────────────┤
│  01.    ┌─────────────────────────────────────────────────┐  │
│  ──     │                                                 │  │
│  Now    │       [ INSTALLATION VIEW, full-bleed ]         │  │
│  ──     │                                                 │  │
│  Anna   └─────────────────────────────────────────────────┘  │
│  Marlowe                                                     │  ← sidebar meta
│  ──     "After the Verb"                                    │
│  Apr 8 — Aug 23, 2026                                       │  ← title section
│  ──     Curated by R. Kobayashi                             │
│  Floor 3                                                     │
└──────────────────────────────────────────────────────────────┘
```

### Collection (Desktop)
```
┌──────────────────────────────────────────────────────────────┐
│ COLLECTION                                                   │
├─────────────┬────────────────────────────────────────────────┤
│ BY YEAR     │  ┌──────┐ ┌──────┐ ┌──────┐                 │
│  1960s (24) │  │ ART  │ │ ART  │ │ ART  │                 │
│  1970s (38) │  └──────┘ └──────┘ └──────┘                 │
│  ...        │  ┌──────┐ ┌──────┐ ┌──────┐                 │
│             │  │ ART  │ │ ART  │ │ ART  │                 │
│ BY MEDIUM   │  └──────┘ └──────┘ └──────┘                 │
│  Painting   │                                              │
│  Sculpture  │  View all 1,284 works →                      │
│  ...        │                                              │
└─────────────┴────────────────────────────────────────────────┘
```

---

## 9. Accessibility

| 項目 | 実装 |
|------|------|
| コントラスト比 | fg #181818 on bg #FAF7F0 = 16.6:1 (AAA)。いちばん薄い文字 #6E675E でも 4.8:1 |
| 押す場所 | リンクは高さ 44px 以上、ボタンは 46px 以上 |
| Skip link | ページ最上部、Tab 押下で可視化 |
| キーボード操作 | 全要素 tab 可、focus-visible で #DD1A21 太枠 |
| スクリーンリーダー | 全画像 alt、SVG aria-label、ARIA landmark 適切 |
| 多言語 | `<html lang>` と、画像の説明・読み上げ名を言語ごとに切替 |
| フォントサイズ | px ではなく rem 基本、ユーザー設定尊重 |
| 動き | near-zero、prefers-reduced-motion で全アニメ無効化 |
| 色のみで情報伝達しない | LIVE バッジ ● は色 + テキスト両方 |
| 多重ナビゲーション | Top nav + footer sitemap |
| WCAG | WCAG 2.2 AA 準拠目標 |

---

## 10. Tech & Deploy

- 単一 `index.html`、CSS Custom Properties、Vanilla JS
- フォント: Google Fonts CDN（Inter + Inter Tight + EB Garamond）
- 画像: 静的配置 + Unsplash CDN（museum installation 風）
- 多言語: data-lang 属性切替 (EN / 日本語。ES・中文は準備中の文字)
- デプロイ: GitHub Pages, `design-art-gallery-institutional` リポジトリ
- カスタムドメイン: `design.art-gallery-institutional.riumu.net`

---

## 11. Inspiration & References

- moma.org — 教育プログラム前面化、強いカラーシステム
- tate.org.uk — エディトリアル長文、コレクション検索の深さ
- whitney.org — Whitney red の象徴的使用、上品な編集
- guggenheim.org — installation 写真の使い方
- walkerart.org — ミニマル institutional design の到達点
- newmuseum.org — 商業ギャラリーと institutional の中間

MASS は上記から「**サイドバー脚注 + Whitney red + 多言語前提 + a11y first + ミッション主導**」を抽出した架空の機関。商業3作 (NORE / HALF / HEX) との差別化を a11y と公共性で実現。
