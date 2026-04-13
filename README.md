# snow-monkey-skills

Snow Monkey テーマを使った WEB 制作を効率化するための Claude Skill 集です。

## ディレクトリ構造

```
snow-monkey-skills/
├── snow-monkey-customization/
│   ├── SKILL.md
│   └── references/
│       └── advanced-patterns.md
├── snow-monkey-block-patterns/
│   ├── SKILL.md
│   └── references/
│       └── block-markup-examples.md
└── README.md
```

## Skills

### snow-monkey-customization

`my-snow-monkey-plus` プラグインの構造に沿ったカスタマイズコードを生成する Skill。

**カバー範囲:**

- カスタマイズプラグイン方式の前提（子テーマ不使用の理由）
- `snow-monkey/` / `functions/` ディレクトリへの配置判断
- Snow Monkey 固有フック 3 種の使い分け
  - アクションフック（コンテンツ挿入）
  - `snow_monkey_get_template_part_args_*`（テンプレート変数の変更）
  - `snow_monkey_template_part_render_*`（HTML の直接操作）
- カラーパレット追加・ブロックスタイル登録・enqueue・body_class 等の実装パターン
- SCSS 構造（`@use` / `@forward`・モバイルファースト・clamp フォントサイズ）
- カスタム投稿タイプ / タクソノミー一括登録
- 管理画面カスタマイズ・検索カスタマイズ

### snow-monkey-block-patterns

Snow Monkey Blocks を使ったブロックパターンの登録コードと HTML マークアップを生成する Skill。

**カバー範囲:**

- `register_block_pattern()` / `register_block_pattern_category()` の使い方
- ヒアドキュメント方式・`ob_start()` 方式でのパターン登録
- ブロックコメント記法の基本
- 主要ブロックの構文（section・section-with-bgimage・items・btn・accordion・step）
- よく使うパターン HTML（ヒーロー・サービス紹介・FAQ・CTA・フロー）

## 前提

- [Snow Monkey](https://snow-monkey.2inc.org/) テーマ使用
- カスタマイズは [my-snow-monkey-plus](https://github.com/rocket-martue/my-snow-monkey-plus) プラグインで管理
- PHP: WordPress Coding Standards 3.0.0 以降準拠
