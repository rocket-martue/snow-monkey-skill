---
name: snow-monkey-customization
description: >
  Snow Monkey テーマ用カスタマイズコードを生成するSkill。
  my-snow-monkey-plus プラグイン構造（snow-monkey/ ディレクトリ・functions/ ディレクトリ）に配置する
  PHP・SCSS ファイルを WPCS 準拠で生成する。
  「Snow Monkey で〇〇したい」「カラーパレットを変えたい」「ブロックスタイルを追加したい」
  「ナビを切り替えたい」「CSS を追加したい」「フッター前にコンテンツを挿入したい」
  「カスタム投稿タイプを追加したい」「テンプレートをカスタマイズしたい」など、
  Snow Monkey のカスタマイズに関する質問・実装依頼には必ずこのSkillを使うこと。
---

# Snow Monkey カスタマイズ Skill

Snow Monkey テーマ専用カスタマイズプラグイン `my-snow-monkey-plus` の構造に沿って、
カスタマイズコードを生成するためのSkill。

## 前提知識

Snow Monkey は子テーマでなく**カスタマイズ用プラグイン**で拡張する。
`my-snow-monkey-plus` がその雛形。

### ディレクトリ構造

```
my-snow-monkey-plus/
├── my-snow-monkey-plus.php       # 定数定義・クラス読み込み
├── includes/
│   └── class-my-snow-monkey-plus.php  # Singleton・自動読み込み
├── functions/                    # テーマ非依存（常に読み込まれる）
├── snow-monkey/                  # SM専用（SM有効時のみ読み込まれる）
└── assets/
    ├── css/                      # コンパイル済み CSS
    ├── scss/                     # SCSS ソース
    └── js/
```

**自動読み込みルール**: `-`（ハイフン）始まりファイルはスキップ → 一時無効化に使う

### 利用可能な定数

| 定数 | 内容 |
|------|------|
| `MY_SNOW_MONKEY_URL` | プラグインディレクトリの URL |
| `MY_SNOW_MONKEY_PATH` | プラグインディレクトリのパス |
| `MY_SNOW_MONKEY_VERSION` | プラグインのバージョン |

---

## コーディングルール

- **PHP**: WPCS 3.0.0 以降準拠・クロージャ（無名関数）で定義
- 出力: `esc_html()` / `esc_url()` / `wp_kses_post()` でエスケープ
- 入力: `sanitize_text_field()` 等でサニタイズ
- ファイル先頭の `if ( ! defined( 'ABSPATH' ) ) { exit; }` は**不要**（メインクラスで保護済み）
- **SCSS/CSS**: モバイルファースト。`@use` / `@forward` 構文を使う
- **配置先の判断**:
  - Snow Monkey のフック・`Framework\Helper` を使う → `snow-monkey/`
  - WP標準機能・汎用ユーティリティ → `functions/`

---

## Snow Monkey 固有フック（3種類）

### 1. アクションフック（コンテンツ挿入）

```php
add_action( 'snow_monkey_prepend_footer', function () {
    echo do_shortcode( '[rbui slug=footer-cta]' );
} );
```

| フック | 用途 |
|--------|------|
| `snow_monkey_prepend_footer` | フッター前 |
| `snow_monkey_append_footer` | フッター後（追従ボタン等） |
| `snow_monkey_append_contents` | メインコンテンツ後（CTA挿入等） |
| `snow_monkey_after_entry_content` | エントリーコンテンツ後 |
| `snow_monkey_before_contents_inner` | コンテンツ内側の前 |
| `snow_monkey_prepend_site_header` | サイトヘッダー前 |
| `snow_monkey_append_site_header` | サイトヘッダー後 |

### 2. `snow_monkey_get_template_part_args_*` フィルター（テンプレート変数の変更）

テンプレートに渡す **変数（`$vars`）** を変更する。HTMLは変えない。

```php
// 投稿タイプごとに表示項目を切り替える
add_filter(
    'snow_monkey_get_template_part_args_templates/view/content',
    function ( $args ) {
        if ( 'post' === $args['name'] ) {
            $args['vars']['_display_related_posts'] = true;
            $args['vars']['_display_prev_next_nav'] = true;
        }
        if ( 'works-and-voices' === $args['name'] ) {
            $args['vars']['_display_entry_meta']    = false;
            $args['vars']['_display_related_posts'] = true;
        }
        return $args;
    }
);
```

```php
// 関連記事のレイアウト・件数・タイトルを変更
add_filter(
    'snow_monkey_get_template_part_args_template-parts/content/related-posts',
    function ( $args ) {
        if ( 'job-posts' === $args['name'] ) {
            $args['vars']['_entries_layout'] = 'rich-media';
            $args['vars']['_title']          = '他の募集を見る';
            $args['vars']['_posts_query']->set( 'posts_per_page', 3 );
            $args['vars']['_posts_query']->query( $args['vars']['_posts_query']->query_vars );
        }
        return $args;
    }
);
```

```php
// カルーセルをランダム表示に
add_filter(
    'snow_monkey_get_template_part_args_template-parts/common/entries/entries/carousel',
    function ( $args ) {
        if ( 'works-and-voices' === $args['name'] ) {
            $args['vars']['_posts_query']->set( 'orderby', 'rand' );
            $args['vars']['_posts_query']->set( 'order', '' );
            $args['vars']['_posts_query']->query( $args['vars']['_posts_query']->query_vars );
        }
        return $args;
    }
);
```

### 3. `snow_monkey_template_part_render_*` フィルター（HTML の直接操作）

レンダリング済みの **HTML 文字列** を加工する。テンプレート変数では対応できない場合に使う。

```php
// タイトルの後にカスタムデータを挿入
add_filter(
    'snow_monkey_template_part_render_template-parts/loop/entry-summary/title/title',
    function ( $html, $name ) {
        if ( 'works-and-voices' === $name ) {
            $client_name = esc_html( get_post_meta( get_the_ID(), 'client-name', true ) );
            $insert      = '<p class="client-name">' . $client_name . '</p>';
            $html        = preg_replace( '#</h2>#', '</h2>' . $insert, $html );
            $html        = preg_replace( '#</h3>#', '</h3>' . $insert, $html );
        }
        return $html;
    },
    10,
    2  // $name を受け取るために必須
);
```

```php
// ロゴ画像を特定ページで差し替え
add_filter(
    'snow_monkey_template_part_render_template-parts/header/site-branding',
    function ( $html ) {
        if ( ! is_page( 'recruit' ) ) {
            return $html;
        }
        $logo_url = MY_SNOW_MONKEY_URL . '/assets/images/svg/logo-recruit.svg';
        $html     = preg_replace_callback(
            '/<img\s+([^>]*?)src=["\']([^"\']*?)["\']([^>]*?)>/i',
            function ( $matches ) use ( $logo_url ) {
                return '<img ' . $matches[1] . 'src="' . esc_url( $logo_url ) . '"' . $matches[3] . '>';
            },
            $html
        );
        return $html;
    }
);
```

---

## よくあるカスタマイズパターン

### カラーパレット追加・デフォルト非表示

**ファイル**: `snow-monkey/add-color-palette.php`

```php
add_filter(
    'wp_theme_json_data_theme',
    function ( $theme_json ) {
        $get_data          = $theme_json->get_data();
        $add_color_palette = array(
            array( 'slug' => 'color-01', 'color' => '#28839b', 'name' => 'Primary' ),
            array( 'slug' => 'color-02', 'color' => '#6ec6cd', 'name' => 'Primary-Light' ),
        );
        $new_color_palette = array_merge(
            $get_data['settings']['color']['palette']['theme'],
            $add_color_palette
        );
        return $theme_json->update_with( array(
            'version'  => 2,
            'settings' => array(
                'color' => array(
                    'palette'        => $new_color_palette,
                    'defaultPalette' => false,
                ),
            ),
        ) );
    }
);
```

### CSS / JS の読み込み

**ファイル**: `snow-monkey/enqueue-scripts.php`

`Framework\Helper::get_main_style_handle()` で SM のスタイルハンドルを取得し依存関係を設定する。

```php
add_action(
    'wp_enqueue_scripts',
    function () {
        wp_enqueue_style(
            'my-snow-monkey',
            MY_SNOW_MONKEY_URL . '/assets/css/style.css',
            array(
                Framework\Helper::get_main_style_handle(),
                Framework\Helper::get_main_style_handle() . '-blocks',
                Framework\Helper::get_main_style_handle() . '-block-library',
            ),
            filemtime( MY_SNOW_MONKEY_PATH . '/assets/css/style.css' )
        );
    }
);
add_action(
    'enqueue_block_editor_assets',
    function () {
        wp_enqueue_style(
            'my-snow-monkey-editor',
            MY_SNOW_MONKEY_URL . '/assets/css/editor-style.css',
            array( Framework\Helper::get_main_style_handle(), 'wp-edit-blocks' ),
            filemtime( MY_SNOW_MONKEY_PATH . '/assets/css/editor-style.css' )
        );
    }
);
```

### ブロックスタイルの登録

**ファイル**: `snow-monkey/block-styles.php`

```php
if ( function_exists( 'register_block_style' ) ) {
    add_action(
        'init',
        function () {
            $block_styles = array(
                array(
                    'blocks' => array( 'core/heading' ),
                    'styles' => array(
                        array( 'name' => 'heading-border', 'label' => '左ボーダー' ),
                    ),
                ),
                array(
                    'blocks' => array( 'snow-monkey-blocks/btn' ),
                    'styles' => array(
                        array( 'name' => 'gradation',       'label' => 'グラデーション' ),
                        array( 'name' => 'white_line_blue', 'label' => '白線青' ),
                    ),
                ),
            );
            foreach ( $block_styles as $block_style ) {
                foreach ( $block_style['styles'] as $style ) {
                    register_block_style( $block_style['blocks'], $style );
                }
            }
        }
    );
}
```

### body_class にページスラッグ・カテゴリーを追加

**ファイル**: `snow-monkey/body-class.php`

```php
add_filter(
    'body_class',
    function ( $classes ) {
        if ( is_page() ) {
            $classes[] = 'page-slug-' . get_post( get_the_ID() )->post_name;
        }
        if ( is_category() ) {
            $category = get_queried_object();
            if ( $category && ! is_wp_error( $category ) ) {
                $classes[] = 'category-' . $category->slug;
            }
        }
        return $classes;
    }
);
```

### ヘッダーレイアウトを特定ページで変更

**ファイル**: `snow-monkey/header-layout.php`

```php
// sticky / sticky-overlay / sticky-overlay-colored / overlay / ''
function my_custom_header_layout( $value ) {
    if ( is_front_page() || is_page( 'recruit' ) ) {
        return 'sticky-overlay-colored';
    }
    return $value;
}
add_filter( 'theme_mod_header-position-lg', 'my_custom_header_layout' );
add_filter( 'theme_mod_header-position',    'my_custom_header_layout' );
```

### グローバルナビの切り替え

**ファイル**: `snow-monkey/global-nav.php`

```php
add_filter(
    'wp_nav_menu_args',
    function ( $args ) {
        if ( is_page( 'recruit' ) || is_singular( 'job-posts' ) ) {
            if ( 'global-nav' === $args['theme_location'] ) {
                $args['menu'] = 'global-menu-2';
            }
        }
        return $args;
    }
);
```

### コアのブロックパターンを無効化

**ファイル**: `functions/remove-block-patterns.php`

```php
remove_theme_support( 'core-block-patterns' );
```

---

## SCSS 構造ガイド

```
assets/scss/
├── _variables.scss      # CSS カスタムプロパティ・フォントサイズ定義
├── _common.scss         # 共通スタイル
├── _block-style.scss    # ブロックスタイル（mixin + 直接出力）
├── style.scss           # フロント用エントリーポイント
└── editor-style.scss    # エディター用エントリーポイント
```

**style.scss**:

```scss
@charset "UTF-8";
@forward "variables";
@use "common";
@use "block-style";
```

**editor-style.scss**（`.editor-styles-wrapper` でラップ必須）:

```scss
@charset "UTF-8";
@forward "variables";
@use "block-style";

.editor-styles-wrapper {
    body { font-family: var(--font-family); }
    @include block-style.editor-styles();
}
```

**_block-style.scss** の mixin パターン（フロント/エディター共通スタイルを共有）:

```scss
@mixin editor-styles() {
    .is-style-custom { font-size: var(--font-size-xl); }
}
// フロント直接出力
.is-style-custom { font-size: var(--font-size-xl); }
```

**フォントサイズは `clamp()` で設計**（`_variables.scss` パターン）:

```scss
:root {
    --font-size-sm:   clamp(0.75rem,  0.688rem + 0.25vw, 0.875rem); // 12-14px
    --font-size-base: clamp(0.875rem, 0.813rem + 0.25vw, 1rem);     // 14-16px
    --font-size-lg:   clamp(1.125rem, 1.063rem + 0.25vw, 1.25rem);  // 18-20px
    --font-size-xl:   clamp(1.25rem,  1.125rem + 0.5vw,  1.5rem);   // 20-24px
    --font-size-3xl:  clamp(1.5rem,   1.25rem  + 1vw,    2rem);     // 24-32px
}
```

---

## 生成手順

1. **要件確認**: 対象ページ・投稿タイプ・条件を確認
2. **配置先決定**: SM依存 → `snow-monkey/`、汎用 → `functions/`
3. **フック選定**:
   - コンテンツ挿入 → アクションフック
   - テンプレート変数変更 → `snow_monkey_get_template_part_args_*`
   - HTML直接操作 → `snow_monkey_template_part_render_*`
4. **コード生成**: WPCS準拠・クロージャ・適切なエスケープ
5. **SCSSが必要な場合**: モバイルファーストで生成

---

## 参照ファイル

複雑なパターンの詳細は参照ファイルを読むこと:
- `references/advanced-patterns.md` — カスタム投稿タイプ/タクソノミー一括登録、管理画面カスタマイズ