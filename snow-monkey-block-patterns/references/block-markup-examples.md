# ブロックマークアップ実例集

## ヒーローセクション（背景画像・テキスト中央）

```html
<!-- wp:snow-monkey-blocks/section-with-bgimage {"lgImageMediaType":"image","contentsAlignment":"center","maskColor":"#000000","maskOpacity":0.5,"textColor":"#ffffff","height":"full","align":"full","className":"is-style-smb-section-undecorated-title"} -->
<div class="wp-block-snow-monkey-blocks-section-with-bgimage alignfull smb-section smb-section-with-bgimage smb-section--full is-style-smb-section-undecorated-title" style="--smb-section--color:#ffffff;--smb-section-with-bgimage--mask-color:#000000;--smb-section-with-bgimage--mask-opacity:0.5">
    <div class="smb-section-with-bgimage__bgimage smb-section-with-bgimage__bgimage--lg">
        <div class="smb-section-with-bgimage__mask"></div>
        <img src="画像URL" alt="" class="wp-image-0"/>
    </div>
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">メインキャッチコピー</h2>
                    <div class="smb-section__lede-wrapper">
                        <div class="smb-section__lede">サブキャッチコピー</div>
                    </div>
                </div>
                <div class="smb-section__body">
                    <!-- wp:snow-monkey-blocks/btn-wrapper {"justifyContent":"center"} -->
                    <div class="wp-block-snow-monkey-blocks-btn-wrapper smb-btn-wrapper is-content-justification-center">
                        <!-- wp:snow-monkey-blocks/btn {"label":"詳しく見る","url":"/about/"} -->
                        <div class="wp-block-snow-monkey-blocks-btn smb-btn-wrapper">
                            <a class="smb-btn" href="/about/">
                                <span class="smb-btn__label">詳しく見る</span>
                            </a>
                        </div>
                        <!-- /wp:snow-monkey-blocks/btn -->
                    </div>
                    <!-- /wp:snow-monkey-blocks/btn-wrapper -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section-with-bgimage -->
```

---

## サービス紹介（3カラム アイコン付き）

```html
<!-- wp:snow-monkey-blocks/section {"align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">サービス</h2>
                </div>
                <div class="smb-section__body">
                    <!-- wp:snow-monkey-blocks/items {"md":2,"lg":3} -->
                    <div class="wp-block-snow-monkey-blocks-items smb-items">
                        <div class="c-row c-row--margin" data-columns="1" data-md-columns="2" data-lg-columns="3">

                            <!-- wp:snow-monkey-blocks/items-item-standard -->
                            <div class="wp-block-snow-monkey-blocks-items-item-standard c-row__col">
                                <div class="smb-items__item">
                                    <div class="smb-items__item__figure">
                                        <img src="画像URL" alt="" class="wp-image-0"/>
                                    </div>
                                    <div class="smb-items__item__body">
                                        <div class="smb-items__item__title">サービス名</div>
                                        <div class="smb-items__item__content">サービスの説明文をここに記載します。</div>
                                    </div>
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/items-item-standard -->

                            <!-- wp:snow-monkey-blocks/items-item-standard -->
                            <div class="wp-block-snow-monkey-blocks-items-item-standard c-row__col">
                                <div class="smb-items__item">
                                    <div class="smb-items__item__figure">
                                        <img src="画像URL" alt="" class="wp-image-0"/>
                                    </div>
                                    <div class="smb-items__item__body">
                                        <div class="smb-items__item__title">サービス名</div>
                                        <div class="smb-items__item__content">サービスの説明文をここに記載します。</div>
                                    </div>
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/items-item-standard -->

                            <!-- wp:snow-monkey-blocks/items-item-standard -->
                            <div class="wp-block-snow-monkey-blocks-items-item-standard c-row__col">
                                <div class="smb-items__item">
                                    <div class="smb-items__item__figure">
                                        <img src="画像URL" alt="" class="wp-image-0"/>
                                    </div>
                                    <div class="smb-items__item__body">
                                        <div class="smb-items__item__title">サービス名</div>
                                        <div class="smb-items__item__content">サービスの説明文をここに記載します。</div>
                                    </div>
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/items-item-standard -->

                        </div>
                    </div>
                    <!-- /wp:snow-monkey-blocks/items -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section -->
```

---

## FAQ（アコーディオン）

```html
<!-- wp:snow-monkey-blocks/section {"titleTagName":"h2","align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">よくある質問</h2>
                </div>
                <div class="smb-section__body">

                    <!-- wp:snow-monkey-blocks/accordion -->
                    <div class="wp-block-snow-monkey-blocks-accordion smb-accordion">
                        <details class="smb-accordion__item">
                            <summary class="smb-accordion__item__title">質問1：〇〇について教えてください</summary>
                            <div class="smb-accordion__item__body">
                                <!-- wp:paragraph -->
                                <p>回答内容をここに記載します。</p>
                                <!-- /wp:paragraph -->
                            </div>
                        </details>
                    </div>
                    <!-- /wp:snow-monkey-blocks/accordion -->

                    <!-- wp:snow-monkey-blocks/accordion -->
                    <div class="wp-block-snow-monkey-blocks-accordion smb-accordion">
                        <details class="smb-accordion__item">
                            <summary class="smb-accordion__item__title">質問2：〇〇はどうなりますか</summary>
                            <div class="smb-accordion__item__body">
                                <!-- wp:paragraph -->
                                <p>回答内容をここに記載します。</p>
                                <!-- /wp:paragraph -->
                            </div>
                        </details>
                    </div>
                    <!-- /wp:snow-monkey-blocks/accordion -->

                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section -->
```

---

## CTA（お問い合わせ誘導）

```html
<!-- wp:snow-monkey-blocks/section {"align":"full","backgroundColor":"var(--wp--preset--color--color-01)"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit has-color-01-background-color" style="background-color:var(--wp--preset--color--color-01)">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title" style="color:#ffffff">まずはご相談ください</h2>
                    <div class="smb-section__lede-wrapper">
                        <div class="smb-section__lede" style="color:#ffffff">お気軽にお問い合わせください。</div>
                    </div>
                </div>
                <div class="smb-section__body">
                    <!-- wp:snow-monkey-blocks/btn-wrapper {"justifyContent":"center"} -->
                    <div class="wp-block-snow-monkey-blocks-btn-wrapper smb-btn-wrapper is-content-justification-center">
                        <!-- wp:snow-monkey-blocks/btn {"label":"お問い合わせはこちら","url":"/contact/","backgroundColor":"#ffffff","textColor":"var(--wp--preset--color--color-01)"} -->
                        <div class="wp-block-snow-monkey-blocks-btn smb-btn-wrapper" style="--smb-btn--background-color:#ffffff;--smb-btn--color:var(--wp--preset--color--color-01)">
                            <a class="smb-btn" href="/contact/" style="background-color:#ffffff;color:var(--wp--preset--color--color-01)">
                                <span class="smb-btn__label">お問い合わせはこちら</span>
                            </a>
                        </div>
                        <!-- /wp:snow-monkey-blocks/btn -->
                    </div>
                    <!-- /wp:snow-monkey-blocks/btn-wrapper -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section -->
```

---

## ステップ（3ステップ）

```html
<!-- wp:snow-monkey-blocks/section {"align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">ご利用の流れ</h2>
                </div>
                <div class="smb-section__body">
                    <!-- wp:snow-monkey-blocks/step -->
                    <div class="wp-block-snow-monkey-blocks-step smb-step">
                        <div class="smb-step__body">

                            <!-- wp:snow-monkey-blocks/step-item {"title":"お問い合わせ"} -->
                            <div class="wp-block-snow-monkey-blocks-step-item smb-step__item">
                                <div class="smb-step__item__title"><span>お問い合わせ</span></div>
                                <div class="smb-step__item__body">
                                    <!-- wp:paragraph -->
                                    <p>まずはお問い合わせフォームからご連絡ください。</p>
                                    <!-- /wp:paragraph -->
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/step-item -->

                            <!-- wp:snow-monkey-blocks/step-item {"title":"ヒアリング・お見積もり"} -->
                            <div class="wp-block-snow-monkey-blocks-step-item smb-step__item">
                                <div class="smb-step__item__title"><span>ヒアリング・お見積もり</span></div>
                                <div class="smb-step__item__body">
                                    <!-- wp:paragraph -->
                                    <p>ご要望をお伺いし、お見積もりをご提示します。</p>
                                    <!-- /wp:paragraph -->
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/step-item -->

                            <!-- wp:snow-monkey-blocks/step-item {"title":"制作・納品"} -->
                            <div class="wp-block-snow-monkey-blocks-step-item smb-step__item">
                                <div class="smb-step__item__title"><span>制作・納品</span></div>
                                <div class="smb-step__item__body">
                                    <!-- wp:paragraph -->
                                    <p>制作後、確認・修正を経て納品いたします。</p>
                                    <!-- /wp:paragraph -->
                                </div>
                            </div>
                            <!-- /wp:snow-monkey-blocks/step-item -->

                        </div>
                    </div>
                    <!-- /wp:snow-monkey-blocks/step -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section -->
```

---

## 注意点

- ブロック属性の JSON は実際のエディター出力に合わせること。バージョンによって変わることがある
- 画像URLはプレースホルダー（`画像URL`）のまま渡して、利用時に差し替えてもらうのが安全
- `wp-image-0` はメディアライブラリ未登録の仮IDで、実際の画像IDに差し替えが必要
- `align="full"` を使う場合は親テーマ側で `add_theme_support( 'align-wide' )` が必要（SMは対応済み）
- カラーパレットの値（`var(--wp--preset--color--color-01)` 等）は `add-color-palette.php` で定義した slug と対応する