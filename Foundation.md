今年のテーマが2015のものを使いまわしているため、Foundation も2015年当時のバージョンになっています。
現在の Foundation のバージョンは6.xですが、公式のドキュメントを参照する際は**必ず5.xを参照してください。**

**公式ドキュメント: [http://foundation.zurb.com/sites/docs/v/5.5.3/](http://foundation.zurb.com/sites/docs/v/5.5.3/)**

テーマで `@import` している Foundation の mixin
- [Media Queries](https://github.com/wct2016/wct2016/wiki/Foundation#media-queries)
- [Grid](https://github.com/wct2016/wct2016/wiki/Foundation#grid)
- [Forms](https://github.com/wct2016/wct2016/wiki/Foundation#forms)

上記以外で Foundation の mixin を活用したい場合、`_foudation.scss` 内を参照してください。該当するもののコメントアウトを解除すれば OK です。

## 構成

```
core/
├── _config.scss
├── _default.scss
├── _foundation.scss
├── _mixins.scss
├── _placeholder.scss
├── _settings.scss
└── foundation/
```

### Foundation
```
_foundation.scss
_settings.scss
foundation/
```

- `_config.scss` で変数を定義し、`_settings.scss` で `config` で定義した変数を記述しています。
- Foundation はすべて用意された mixin を使うことでカスタマイズしています。

## Media Queries

[http://foundation.zurb.com/sites/docs/v/5.5.3/media-queries.html](http://foundation.zurb.com/sites/docs/v/5.5.3/media-queries.html)

mixin
```sass
@media #{$small-up} { }
@media #{$small-only} { }

@media #{$medium-up} { }
@media #{$medium-only} { }

@media #{$large-up} { }
@media #{$large-only} { }

@media #{$xlarge-up} { }
@media #{$xlarge-only} { }

@media #{$xxlarge-up} { }
@media #{$xxlarge-only} { }
```

例
```sass
.entry-title {
  font-size: rem-calc(16);
  @media #{$medium-up} {
    font-size: rem-calc(20);
  }
}
```

ブレイクポイントの数値は、`core/_settings.scss` の Media Queries の箇所で編集できます。

## Grid

[http://foundation.zurb.com/sites/docs/v/5.5.3/components/grid.html](http://foundation.zurb.com/sites/docs/v/5.5.3/components/grid.html)

コンテンツ幅の max-width は `1080px` に指定しています。

_config.scss
```sass
$maxWidth           : 1080px;
```

_settings.scss
```sass
// b. Grid
// - - - - - - - - - - - - - - - - - - - - - - - - -

// $include-html-grid-classes: $include-html-classes;
// $include-xl-html-grid-classes: false;

$row-width: $maxWidth;
// $total-columns: 12;
// $column-gutter: rem-calc(30);
```

mixin
```sass
.your-row-class{
  @include grid-row($behavior: nest) // Other options include collapse and nest-collapse.
  // Default $behavior value is false
}
.your-column-grid-class {
  @include grid-column(
    // Control the number of columns
    $columns:4,
    // Specify whether or not this is the last column in the row
    $last-column:true,
    // Choose whether or not to center this column
    $center:true,
    // Choose the number of columns to offset this element by
    $offset:3,
    // Specify how many columns to push this element past
    $push:3,
    // Specify how many columns to pull this element past
    $pull:9,
    // Set to true to remove column padding
    $collapse:true,
    // Specify the float direction
    $float:right
  );
}
```

例
```sass
.wrapper {
  @include grid-row();
}
.primary {
  @include grid-column($columns: 8);
}
.sidebar{
  @include grid-column($columns: 4);
}
```

## Forms

[http://foundation.zurb.com/sites/docs/v/5.5.3/components/forms.html](http://foundation.zurb.com/sites/docs/v/5.5.3/components/forms.html)