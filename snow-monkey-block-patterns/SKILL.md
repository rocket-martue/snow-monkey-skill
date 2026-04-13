---
name: snow-monkey-block-patterns
description: >
  Snow Monkey Blocks を使ったブロックパターンの登録コードとHTMLマークアップを生成するSkill。
  「ブロックパターンを追加したい」「ヒーローセクションのパターンを作りたい」
  「CTA・FAQ・サービス紹介のパターンをプラグインで登録したい」
  「register_block_pattern の書き方を知りたい」「SMBのブロック構文がわからない」など、
  Snow Monkey Blocks のブロックパターンに関する実装依頼には必ずこのSkillを使うこと。
---

# Snow Monkey ブロックパターン Skill

`my-snow-monkey-plus` プラグインにブロックパターンを追加するためのSkill。
パターン登録PHP・ブロックHTMLマークアップを生成する。

---

## ブロックパターンの登録方法

### ファイル: `snow-monkey/register-block-patterns.php`

```php
<?php
/**
 * ブロックパターンの登録
 *
 * @package my-snow-monkey+
 */

add_action(
    'init',
    function () {
        // パターンカテゴリーを登録
        register_block_pattern_category(
            'my-snow-monkey-plus',
            array( 'label' => __( 'My Site', 'my-snow-monkey-plus' ) )
        );

        // パターンを登録
        register_block_pattern(
            'my-snow-monkey-plus/hero-section',
            array(
                'title'      => __( 'ヒーローセクション', 'my-snow-monkey-plus' ),
                'categories' => array( 'my-snow-monkey-plus' ),
                'content'    => require MY_SNOW_MONKEY_PATH . '/block-patterns/hero-section.php',
            )
        );
    }
);
```

### パターンファイルの配置

`content` に渡す HTML は別ファイルに分離して管理するのが保守しやすい。
`require` で読み込むと、PHP内の `echo` は実行されず文字列として返せないので
`ob_start()` / `ob_get_clean()` パターンか、ヒアドキュメントを使う。

**方法①: ヒアドキュメント（シンプル）**

```php
register_block_pattern(
    'my-snow-monkey-plus/cta-section',
    array(
        'title'      => __( 'CTA セクション', 'my-snow-monkey-plus' ),
        'categories' => array( 'my-snow-monkey-plus' ),
        'content'    => <<<HTML
<!-- wp:snow-monkey-blocks/section {"align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">お問い合わせ</h2>
                </div>
                <div class="smb-section__body">
                    <!-- wp:paragraph {"align":"center"} -->
                    <p class="has-text-align-center">まずはお気軽にご相談ください。</p>
                    <!-- /wp:paragraph -->
                    <!-- wp:snow-monkey-blocks/btn-wrapper {"justifyContent":"center"} -->
                    <div class="wp-block-snow-monkey-blocks-btn-wrapper smb-btn-wrapper is-content-justification-center">
                        <!-- wp:snow-monkey-blocks/btn {"label":"お問い合わせはこちら","url":"/contact/"} -->
                        <div class="wp-block-snow-monkey-blocks-btn smb-btn-wrapper">
                            <a class="smb-btn" href="/contact/">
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
HTML,
    )
);
```

**方法②: ob_start()（PHPを含む場合）**

```php
ob_start();
include MY_SNOW_MONKEY_PATH . '/block-patterns/hero.php';
$content = ob_get_clean();

register_block_pattern(
    'my-snow-monkey-plus/hero',
    array(
        'title'      => __( 'ヒーロー', 'my-snow-monkey-plus' ),
        'categories' => array( 'my-snow-monkey-plus' ),
        'content'    => $content,
    )
);
```

---

## ブロックコメント記法の基本

Snow Monkey Blocks のブロックマークアップは WordPress のブロックコメント記法に従う。

```
<!-- wp:ブロック名 {JSON属性} -->
  HTML出力
<!-- /wp:ブロック名 -->
```

- **ブロック名**: `snow-monkey-blocks/section` のように `namespace/block-name`
- **属性**: JSON形式でブロックコメントに記述。省略可能（デフォルト値が使われる）
- **ネスト**: 内側にブロックをネストできる

---

## 主要ブロックの構文リファレンス

### section（基本セクション）

```html
<!-- wp:snow-monkey-blocks/section {"titleTagName":"h2","align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section alignfull smb-section smb-section--fit">
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">セクションタイトル</h2>
                    <div class="smb-section__lede-wrapper">
                        <div class="smb-section__lede">サブタイトルやリード文</div>
                    </div>
                </div>
                <div class="smb-section__body">
                    <!-- 内側のブロックをここに -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section -->
```

**よく使う属性**:
- `"align":"full"` — フル幅
- `"contentsAlignment":"left"` — 左寄せ（`center` / `right` も可）
- `"titleTagName":"none"` — タイトル非表示
- `"className":"is-style-smb-section-undecorated-title"` — タイトル装飾なし
- `"backgroundColor":"var(--wp--preset--color--color-01)"` — 背景色

### section-with-bgimage（背景画像付きセクション）

```html
<!-- wp:snow-monkey-blocks/section-with-bgimage {"lgImageMediaType":"image","maskColor":"#000000","maskOpacity":0.5,"textColor":"#ffffff","align":"full"} -->
<div class="wp-block-snow-monkey-blocks-section-with-bgimage alignfull smb-section smb-section-with-bgimage" style="--smb-section--color:#ffffff;--smb-section-with-bgimage--mask-color:#000000;--smb-section-with-bgimage--mask-opacity:0.5">
    <div class="smb-section-with-bgimage__bgimage smb-section-with-bgimage__bgimage--lg">
        <div class="smb-section-with-bgimage__mask"></div>
        <img src="画像URL" alt="" class="wp-image-0"/>
    </div>
    <div class="smb-section__inner">
        <div class="c-container">
            <div class="smb-section__contents-wrapper">
                <div class="smb-section__header">
                    <h2 class="smb-section__title">ヒーロータイトル</h2>
                </div>
                <div class="smb-section__body">
                    <!-- wp:paragraph -->
                    <p>キャッチコピーなど</p>
                    <!-- /wp:paragraph -->
                </div>
            </div>
        </div>
    </div>
</div>
<!-- /wp:snow-monkey-blocks/section-with-bgimage -->
```

### items（アイテムグリッド）

```html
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
                    <div class="smb-items__item__title">タイトル</div>
                    <div class="smb-items__item__content">テキスト</div>
                </div>
            </div>
        </div>
        <!-- /wp:snow-monkey-blocks/items-item-standard -->

    </div>
</div>
<!-- /wp:snow-monkey-blocks/items -->
```

**items の列数属性**: `"sm":1` `"md":2` `"lg":3` でレスポンシブ列数を指定

### btn / btn-wrapper（ボタン）

```html
<!-- wp:snow-monkey-blocks/btn-wrapper {"justifyContent":"center"} -->
<div class="wp-block-snow-monkey-blocks-btn-wrapper smb-btn-wrapper is-content-justification-center">
    <!-- wp:snow-monkey-blocks/btn {"label":"詳しく見る","url":"/page/","backgroundColor":"#2073e5","textColor":"#ffffff"} -->
    <div class="wp-block-snow-monkey-blocks-btn smb-btn-wrapper" style="--smb-btn--background-color:#2073e5;--smb-btn--color:#ffffff">
        <a class="smb-btn" href="/page/" style="background-color:#2073e5;color:#ffffff">
            <span class="smb-btn__label">詳しく見る</span>
        </a>
    </div>
    <!-- /wp:snow-monkey-blocks/btn -->
</div>
<!-- /wp:snow-monkey-blocks/btn-wrapper -->
```

### accordion（FAQ用）

```html
<!-- wp:snow-monkey-blocks/accordion -->
<div class="wp-block-snow-monkey-blocks-accordion smb-accordion">
    <details class="smb-accordion__item">
        <summary class="smb-accordion__item__title">よくある質問のタイトル</summary>
        <div class="smb-accordion__item__body">
            <!-- wp:paragraph -->
            <p>回答内容をここに記載します。</p>
            <!-- /wp:paragraph -->
        </div>
    </details>
</div>
<!-- /wp:snow-monkey-blocks/accordion -->
```

---

## パターン生成の手順

1. **用途確認**: どのページ・セクション用か、カテゴリー名を決める
2. **構成設計**: どのブロックを組み合わせるか（section + items、section + btn等）
3. **HTML生成**: ブロックコメント記法に従って生成。属性は最小限に留める
4. **登録コード生成**: `register_block_pattern()` でラップ
5. **ファイル配置**: `snow-monkey/register-block-patterns.php` に追記

---

## ブロックパターン登録の参照情報

- Snow Monkey のビルトインパターン例: `block-patterns/` ディレクトリ（GitHub: inc2734/snow-monkey）
- パターンライブラリ: https://snow-monkey.2inc.org/snow-monkey-patterns/
- Snow Monkey Blocks ブロック一覧: https://github.com/inc2734/snow-monkey-blocks
- WP公式: https://developer.wordpress.org/block-editor/reference-guides/block-api/block-patterns/

詳細なブロックマークアップ例は `references/block-markup-examples.md` を参照。