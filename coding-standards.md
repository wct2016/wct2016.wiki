# コーディングルール

セマンティックなマークアップや命名規則を要求するつもりはありませんが、
迷ったときはこのページの内容を参考にして下さい。

言語毎のインデントスタイルやインデントサイズ、ホワイトスペースの設定は [EditorConfig](http://editorconfig.org/) で定義する

## HTML
- W3C の仕様: http://www.w3.org/TR/html5/
- もう少し実装レベルの話ではこちらを準拠: http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml
- **[section, article を使う前に知っておきたいこと](http://wp-e.org/2014/04/06/1734/)**
- 外部ドメインやファイルへのアンカーリンクは `target="_blank"` を指定
- HTML タグは小文字で記述する
- 終了タグは記述する
- HTML ファイル内では基本的に HTML のみのマークアップを行い、視覚表現（装飾やアニメーション）はCSS で行う

## Jade
* プロトタイプとして HTML の作成に使用する
* 記法、クラスやプロパティは前項の HTML に準拠
* ファイル間にて共通で使用するデータは `setting.json` でまとめる
    * 例 : `<meta>` タグ内の `description`, `keywords` など

### Jade におけるファイル分割のルール
* ファイル分割は core, layout, modules を採用する
* core : 関数等システムのベースになるファイルを配置
* module : 繰り返し使えそうな要素をモジュール化する
* layout: ヘッダーやフッター等は layout として記述
    * `_layout-header.jade`
    * `_layout-footer.jade` など
* "_" (アンダーバー) から始まるファイルは html ファイルとして出力しない
* 新たにページを生成する際には "new.jade" をコピーしてスタートする

## CSS(SCSS)
### 基本的な考え方
* Sass は SCSS 記法で記述する
* [BEM](https://bem.info/) の考え方に準拠

### Foundation
[[Foundation]] を参照

#### id
* idで指定されたスタイルを上書きするのは大変なため、スタイル目的の id は基本的に使用し
ないこと
* js の操作に使う場合のみ id を使用する

#### class
* レイアウト要素については [SMACSS](https://smacss.com/ja) を部分的に取り入れ、接頭詞「l-」を使用する
* block と element の接続にはダブルアンダーバー (__) を利用し、element, modifier は “&” を含んだセレクタで指定する
* modifier の接続にはダブルハイフン (--) を利用 ([MindBEMding](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/))する
* element は1つが望ましい（最大2つまで）
    * Element の階層が深くなるとその分セレクタ名称も長くなり、可読性及びメンテナンス性が失われるため

#### SMACSS と BEM（MindBEMding）を採用したマークアップの例

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>example</title>
</head>
<body>
	<div class="l-container">
		<header class="l-header">
			<h1 class="logo"><a href="">logo</a></h1>
			<nav class="gNav">
				<ul class="gNav__list">
					<li class="gNav__item gNav__item--about"><a href="">about</a></li>
					<li class="gNav__item gNav__item--product"><a href="">product</a></li>
					<li class="gNav__item gNav__item--contact"><a href="">contact</a></li>
				</ul>
			</nav>
		</header>
		<div class="l-main">
			<section class="block">
				<h2 class="block__title">This is a title.</h2>
				<p class="block__description">description</p>
				<p class="block__content">Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
				Sed in fermentum diam, non elementum lorem. Cras tempor est rutrum, ullamcorper justo quis,
				 commodo nulla. Nulla cursus mauris ut feugiat pellentesque. Morbi mauris velit,
				 dapibus nec sapien tempor, aliquet feugiat lorem.</p>
			</section>
		</div><!-- / .l-main -->
		<footer class="l-footer">
			<p class="copyright">© 2015 exp</p>
		</footer>
	</div><!-- / .l-container -->
</body>
</html>
```

#### `.scss`ファイルの記述例

```scss
.block {
	width: 100px;
	height: auto;
	margin: 0;
	background: #ffffff;
	&__element {
		padding: 20px;
	}
	&--modifier {
		background: $colorRed; 
	}
}
```

#### 参考
* [https://bem.info/](https://bem.info/)
* [https://app.codegrid.net/entry/bem-basic-1](https://app.codegrid.net/entry/bem-basic-1)
* [http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)


### SCSS ファイル分割のルール

* ファイル分割は Jade と同様に core, layout, modules を採用する
* layout と module は sass-globbing で読み込む対象とし、内包されるファイルは全てファイル名順に読み込まれる

core : リセットやミックスイン関数等システムのベースになるファイルを配置
 * `_config.scss`
 * `_default.scss`
 * `_mixins.scss`
 * `_normalize.scss`

module: ボタンやプラグイン用スタイルなど繰り返し使えそうな要素をモジュール化する
 * `_module-buttons.scss`


layout: ヘッダーやページのスタイルは layout として記述し、保守性向上や git 上でのコンフリクトを避ける為、想定される利用シーン毎にファイルを積極的に分割すること
 * `_layout-header.scss`
 * `_layout-footer.scss`
 * `_layout-common.scss`
 * `_layout-mediaqueries.scss`

* 例:  [https://github.com/vwxyutarooo/wct2014.dev](https://github.com/vwxyutarooo/wct2014.dev)

## ファイルの命名規則
HTML ファイル、ディレクトリ、画像ファイル及び CSS (ID 及び CLASS セレクタ) の名前の付け方は以下を基本ルールとする
* 英数字のみを使用
* 機種依存文字の使用禁止
* 必ずアルファベットからはじめ数字からはじめてはいけない
* 全角スペース、半角スペース (Space) の使用禁止
* “\”, “/”, “*”, “:”, “?”, “<”, “>”, “|”, “＄” これらの文字の使用禁止

### 画像
- `img` タグの `alt` はブランクでも OK
- レスポンシブなので、width と height は書いても書かなくても OK
- 画像内に文字が確認できる場合にはその文言を `alt` に記述
- 画像ファイルにおける命名規則は “種類” と “個性” を “_” アンダーバーでつなげる

例 img_company.jpg

| 種類       | 個性        |
|:-----------|:------------|
|img|company|

#### 種類の規則

“種類” は種別の判断が出来る英単語を使用し、単語が複数ある場合はキャメルケースで繋げる

| 種類       | 説明        |
|:-----------|:------------|
|img|画像・写真|
|ttl|タイトル|
|txt|テキスト|
|icon|アイコン|
|btn|ボタン要素|
|bg|背景|

#### 個性の規則

“個性” も “種類” と同じくそれ自体を判断が出来る英単語を使用し、単語が複数ある場合はキャメルケースで繋げる