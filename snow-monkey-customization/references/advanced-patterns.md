# 高度なカスタマイズパターン

## カスタム投稿タイプ一括登録

**ファイル**: `functions/custom-post-type.php`

設定を配列で一括管理し、`wp_parse_args()` でデフォルト値とマージするパターン。

```php
<?php
/**
 * カスタム投稿タイプの宣言
 *
 * @package my-snow-monkey+
 */

add_action(
    'init',
    function () {
        // 設定をクロージャ内で定義（グローバルスコープを汚染しない）
        $config = array(
            'news' => array(
                'labels'       => array(
                    'name'          => __( 'お知らせ', 'my-snow-monkey-plus' ),
                    'singular_name' => __( 'お知らせ', 'my-snow-monkey-plus' ),
                    'menu_name'     => __( 'お知らせ', 'my-snow-monkey-plus' ),
                ),
                'rewrite_slug' => 'news',
                'menu_icon'    => 'dashicons-megaphone',
            ),
            'works' => array(
                'labels'       => array(
                    'name'          => __( '制作実績', 'my-snow-monkey-plus' ),
                    'singular_name' => __( '制作実績', 'my-snow-monkey-plus' ),
                    'menu_name'     => __( '制作実績', 'my-snow-monkey-plus' ),
                ),
                'rewrite_slug' => 'works',
                'menu_icon'    => 'dashicons-portfolio',
                'taxonomies'   => array( 'works-category' ),
            ),
        );

        $default_args = array(
            'public'              => true,
            'publicly_queryable'  => true,
            'show_ui'             => true,
            'show_in_rest'        => true, // ブロックエディター対応に必須
            'has_archive'         => true,
            'show_in_menu'        => true,
            'show_in_nav_menus'   => true,
            'exclude_from_search' => false,
            'capability_type'     => 'post',
            'map_meta_cap'        => true,
            'hierarchical'        => false,
            'supports'            => array( 'title', 'editor', 'thumbnail', 'excerpt' ),
        );

        foreach ( $config as $post_type_slug => $post_type_config ) {
            $args = array(
                'label'     => $post_type_config['labels']['name'],
                'labels'    => $post_type_config['labels'],
                'rewrite'   => array( 'slug' => $post_type_config['rewrite_slug'], 'with_front' => true ),
                'menu_icon' => $post_type_config['menu_icon'],
            );
            if ( isset( $post_type_config['taxonomies'] ) ) {
                $args['taxonomies'] = $post_type_config['taxonomies'];
            }
            register_post_type( $post_type_slug, wp_parse_args( $args, $default_args ) );
        }
    }
);
```

---

## カスタムタクソノミー一括登録

**ファイル**: `functions/custom-taxonomy.php`

```php
<?php
/**
 * カスタムタクソノミーの宣言
 *
 * @package my-snow-monkey+
 */

add_action(
    'init',
    function () {
        // 設定をクロージャ内で定義（グローバルスコープを汚染しない）
        $config = array(
            'works-category' => array(
                'object_type'  => array( 'works' ),
                'labels'       => array(
                    'name'          => __( '制作実績カテゴリー', 'my-snow-monkey-plus' ),
                    'singular_name' => __( '制作実績カテゴリー', 'my-snow-monkey-plus' ),
                    'menu_name'     => __( 'カテゴリー', 'my-snow-monkey-plus' ),
                ),
                'rewrite_slug' => 'works-category',
                'hierarchical' => true,
            ),
            'works-tag' => array(
                'object_type'  => array( 'works' ),
                'labels'       => array(
                    'name'          => __( '制作実績タグ', 'my-snow-monkey-plus' ),
                    'singular_name' => __( '制作実績タグ', 'my-snow-monkey-plus' ),
                    'menu_name'     => __( 'タグ', 'my-snow-monkey-plus' ),
                ),
                'rewrite_slug' => 'works-tag',
                'hierarchical' => false,
            ),
        );

        $default_args = array(
            'public'             => true,
            'publicly_queryable' => true,
            'show_ui'            => true,
            'show_in_menu'       => true,
            'show_in_nav_menus'  => true,
            'show_admin_column'  => true,
            'show_in_rest'       => true,
            'show_in_quick_edit' => true,
            'query_var'          => true,
        );

        foreach ( $config as $taxonomy_slug => $taxonomy_config ) {
            $args = array(
                'labels'       => $taxonomy_config['labels'],
                'hierarchical' => $taxonomy_config['hierarchical'] ?? true,
                'rewrite'      => array( 'slug' => $taxonomy_config['rewrite_slug'], 'with_front' => true ),
                'rest_base'    => $taxonomy_slug,
            );
            register_taxonomy( $taxonomy_slug, $taxonomy_config['object_type'], wp_parse_args( $args, $default_args ) );
        }
    }
);
```

---

## 管理画面カスタマイズ

### 一覧にスラッグと ID を追加

**ファイル**: `functions/add-custom-columns.php`

```php
<?php
/**
 * 管理画面カラム追加
 *
 * @package my-snow-monkey+
 */

// 固定ページ一覧にスラッグ列を追加
add_filter(
    'manage_pages_columns',
    function ( $columns ) {
        $columns['post_slug']  = 'スラッグ';
        $columns['wps_post_id'] = 'ID';
        return $columns;
    }
);
add_action(
    'manage_pages_custom_column',
    function ( $column_name, $post_id ) {
        if ( 'post_slug' === $column_name ) {
            echo esc_attr( get_post( $post_id )->post_name );
        }
        if ( 'wps_post_id' === $column_name ) {
            echo esc_html( $post_id );
        }
    },
    10,
    2
);
```

### 管理画面メニューの並び順変更

**ファイル**: `functions/custom-admin-menu.php`

```php
<?php
/**
 * 管理画面メニューカスタマイズ
 *
 * @package my-snow-monkey+
 */

// 投稿のラベル・アイコン変更
add_action(
    'init',
    function () {
        global $wp_post_types;
        if ( isset( $wp_post_types['post'] ) ) {
            $wp_post_types['post']->labels->menu_name = 'お知らせ';
            $wp_post_types['post']->menu_icon         = 'dashicons-edit-large';
        }
    }
);

// メニュー順序変更
add_filter( 'custom_menu_order', '__return_true' );
add_filter(
    'menu_order',
    function () {
        return array(
            'index.php',
            'separator1',
            'edit.php',
            'edit.php?post_type=works',
            'edit.php?post_type=page',
        );
    }
);
```

---

## 検索カスタマイズ

**ファイル**: `functions/posts-search.php`

```php
<?php
/**
 * 検索カスタマイズ
 *
 * @package my-snow-monkey+
 */

// 空欄検索・スペース検索を無効化
add_filter(
    'posts_search',
    function ( $search, \WP_Query $q ) {
        if ( ! is_admin() && empty( $search ) && $q->is_search() && $q->is_main_query() ) {
            $search .= ' AND 0=1 ';
        }
        return $search;
    },
    10,
    2
);

// 全角スペースを半角スペースに変換
add_action(
    'pre_get_posts',
    function ( $query ) {
        if ( is_admin() || ! $query->is_main_query() ) {
            return;
        }
        if ( $query->is_search ) {
            $query->set( 's', str_replace( '　', ' ', $query->get( 's' ) ) );
        }
    }
);
```

---

## 高度なテンプレートオーバーライド

### ページヘッダーを投稿タイプごとに完全差し替え

テンプレート全体を独自 HTML に置き換える場合。`preg_replace` で HTML を操作するより、完全置換の方が明快な場合に使う。

```php
add_filter(
    'snow_monkey_template_part_render_template-parts/common/page-header',
    function ( $html ) {
        if ( ! is_singular( 'works' ) ) {
            return $html;
        }

        // カスタムフィールドを取得
        $client_name = esc_html( get_post_meta( get_the_ID(), 'client-name', true ) );

        ob_start();
        ?>
        <div class="page-header page-header__works">
            <div class="c-page-header__content">
                <?php the_title( '<h1 class="c-page-header__title">', '</h1>' ); ?>
                <?php if ( $client_name ) : ?>
                    <p class="client-name"><?php echo $client_name; ?></p>
                <?php endif; ?>
            </div>
        </div>
        <?php
        return ob_get_clean();
    }
);
```

### エントリーコンテンツの後にパターンを追加

```php
add_action(
    'snow_monkey_after_entry_content',
    function () {
        if ( is_singular( 'works' ) ) {
            echo do_shortcode( '[rbui slug=works-cta]' );
        }
    }
);
```

### 条件分岐で CTA をページごとに出し分ける

```php
add_action(
    'snow_monkey_append_contents',
    function () {
        // 除外ページ
        if ( is_page( array( 'contact', 'privacy-policy', 'legal-notice' ) ) ) {
            return;
        }
        // 特定のアーカイブ
        if ( is_post_type_archive( 'works' ) || is_singular( 'works' ) ) {
            echo do_shortcode( '[rbui slug=works-cta]' );
            return;
        }
        // デフォルト CTA
        echo do_shortcode( '[rbui slug=cta-contact]' );
    },
    20
);
```

---

## Yoast SEO の OGP 画像カスタマイズ

**ファイル**: `functions/yoast-seo-change-ogp-image.php`

カスタムフィールドに画像があればそれを使い、なければデフォルト画像にフォールバック。

```php
<?php
/**
 * Yoast SEO OGP 画像カスタマイズ
 *
 * @package my-snow-monkey+
 */

function my_custom_ogp_image( $ogp_image ) {
    $default_ogp = MY_SNOW_MONKEY_URL . '/assets/images/ogp-image.png';
    $custom_id   = get_post_meta( get_the_ID(), 'custom-ogp-image-id', true );

    if ( $custom_id && is_numeric( $custom_id ) ) {
        $url = wp_get_attachment_image_url( absint( $custom_id ), 'full' );
        if ( $url ) {
            return esc_url( $url );
        }
    }
    return esc_url( $default_ogp );
}
add_filter( 'wpseo_opengraph_image', 'my_custom_ogp_image' );
add_filter( 'wpseo_twitter_image',   'my_custom_ogp_image' );
```