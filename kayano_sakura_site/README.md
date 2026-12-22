# 茅乃 咲来 VTuberサイト土台

画像や文章を自分で差し替えながら使える、シンプルな1ページ構成のサイトです。
メインカラーは `#77b3b3` に設定しています。

## ファイル構成

```text
kayano_sakura_site/
├─ index.html                ← サイト本体
├─ README.md                 ← この説明書
└─ assets/
   ├─ css/
   │  └─ style.css           ← 色・余白・レイアウトなどの見た目
   ├─ js/
   │  └─ main.js             ← スマホ用メニューの動き
   └─ images/                ← 自分で画像を入れる場所
```

## まず見るファイル

### index.html
サイトに表示される文章や項目を書いています。
名前、プロフィール、SNSリンクなどを変えるときは主にここを編集します。

### assets/css/style.css
サイトの色・文字サイズ・配置などを決めています。
イメージカラーを変えたいときは、一番上の `:root` の中を変更します。

```css
--main: #77b3b3;
```

### assets/js/main.js
スマホ表示のとき、右上の「☰」を押すとメニューが開く処理だけ入っています。
基本的には触らなくても大丈夫です。

---

# HTMLタグの意味

## `<html> ... </html>`
HTML全体を囲む、一番外側のタグです。

## `<head> ... </head>`
画面上には直接表示されないサイト情報を書きます。
タイトル、説明、CSSファイルの読み込みなどがあります。

## `<title> ... </title>`
ブラウザのタブに表示されるタイトルです。

## `<body> ... </body>`
実際にサイト画面へ表示される内容が全部入っています。

## `<header> ... </header>`
サイト上部のロゴやメニュー部分です。

## `<nav> ... </nav>`
メニューやナビゲーションをまとめるタグです。

## `<main> ... </main>`
サイトのメイン内容全体です。

## `<section> ... </section>`
PROFILE、ABOUT、STREAMのように、内容を区切るために使います。

## `<h1>` `<h2>` `<h3>`
見出しです。
`h1` が一番大きなタイトル、数字が大きくなるほど小さな見出しになります。

## `<p> ... </p>`
普通の文章を書くタグです。

## `<a href="..."> ... </a>`
リンクを作るタグです。
`href` の中にURLを書きます。

例：

```html
<a href="https://youtube.com/ここにURL">YouTube</a>
```

## `<div> ... </div>`
複数の要素をひとまとめにする箱です。
CSSで配置するときによく使います。

## `<span> ... </span>`
文章の一部分だけを囲みたいときに使います。

## `<dl>` `<dt>` `<dd>`
プロフィールの「項目名」と「内容」のような組み合わせに使っています。

```html
<dt>誕生日</dt>
<dd>4月1日</dd>
```

## `<ul>` `<li>`
箇条書きを作ります。

---

# `class` と `id` の意味

## class

```html
<div class="profile-card">
```

`class` は、主にCSSで見た目を指定するための名前です。
同じclass名を複数の場所で使えます。

## id

```html
<section id="profile">
```

`id` はその場所専用の名前です。

メニューの

```html
<a href="#profile">PROFILE</a>
```

をクリックすると、`id="profile"` の場所まで移動します。

---

# 画像を貼る方法

まず画像を `assets/images/` フォルダへ入れます。

例：

```text
assets/images/main.png
assets/images/standing.png
```

そのあと `index.html` にある

```html
<div class="hero-image image-placeholder">
  <span>ここにメインビジュアル</span>
</div>
```

を以下のように変更します。

```html
<div class="hero-image">
  <img src="assets/images/main.png" alt="茅乃咲来 メインビジュアル">
</div>
```

立ち絵も同じです。

変更前：

```html
<div class="image-placeholder portrait-placeholder">
  <span>ここに立ち絵</span>
</div>
```

変更後：

```html
<div class="portrait-image">
  <img src="assets/images/standing.png" alt="茅乃咲来 立ち絵">
</div>
```

画像ファイル名に日本語や空白を入れるより、`main.png` や `standing.png` のような英数字がおすすめです。

---

# SNSリンクの変更

`index.html` の一番下付近にあるLINK部分を編集します。

```html
<a href="#" target="_blank" rel="noopener noreferrer">YouTube</a>
```

`#` のところを実際のURLに変更します。

```html
<a href="https://youtube.com/○○" target="_blank" rel="noopener noreferrer">YouTube</a>
```

`target="_blank"` は、新しいタブでリンクを開く指定です。

---

# 色の変更

`assets/css/style.css` の最初に色をまとめています。

```css
:root {
  --main: #77b3b3;
  --main-dark: #4f8585;
  --paper: #fffdf8;
  --soft: #eef7f6;
  --pink: #efb8c4;
  --text: #2f3b3b;
}
```

ここを書き換えるだけで、サイト全体の色を変更しやすくなっています。

---

# セクションを増やしたい場合

例えば「SCHEDULE」を追加したい場合、`index.html` の `<main>` 内に以下を追加します。

```html
<section id="schedule" class="section">
  <div class="section-heading">
    <p>06</p>
    <h2>SCHEDULE</h2>
  </div>
  <div class="content-card">
    <p>ここに配信予定を書きます。</p>
  </div>
</section>
```

上のメニューにも

```html
<a href="#schedule">SCHEDULE</a>
```

を追加すれば、その場所まで移動できるようになります。

---

# パソコンで確認する方法

`index.html` をダブルクリックすると、ブラウザで表示できます。

ただし、今後JavaScriptや外部データなどを増やす場合は、VS CodeのLive Serverなどを使うと確認しやすいです。

---

# 今入っているページ内容

- TOP
- PROFILE
- ABOUT
- STREAM
- GUIDELINE
- LINK

デビュー前はTOPの `VTuber Debut Coming Soon` を残しておき、デビュー後に別の文章へ変える使い方がおすすめです。
