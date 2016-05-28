今年のテーマが2015のものを使いまわしているため、Foundation も2015年当時のバージョンになっています。
現在の Foundation のバージョンは6.xですが、公式のドキュメントを参照する際は**必ず5.xを参照してください。**

**公式ドキュメント: [http://foundation.zurb.com/sites/docs/v/5.5.3/](http://foundation.zurb.com/sites/docs/v/5.5.3/)**

## Media Queries

[http://foundation.zurb.com/sites/docs/v/5.5.3/media-queries.html](http://foundation.zurb.com/sites/docs/v/5.5.3/media-queries.html)

```scss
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
```scss
.entry-title {
  font-size: rem-calc(16);
  @media #{$medium-up} {
    font-size: rem-calc(20);
  }
}
```

ブレイクポイントの数値は、`core/_settings.scss` の Media Queries の箇所で編集できます。

## Grid