![Slideshow-PE](assets/ogp.svg)

[![License](https://img.shields.io/github/license/watanabe3tipapa/slideshow-pe.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/commits/main)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/stargazers)

[English](README.md) | [日本語](README_ja.md)

# Slideshow-PE

GitHub Pages でスライドショーを作成・公開するためのランディングページ兼 reveal-md スライドテンプレートです。

## 特徴

- **ランディングページ** — Tailwind CSS 製ガイドサイト（ダークモード、ECharts 比較チャート、ハンバーガーメニュー、スクロールスパイ完備）
- **reveal-md スライド** — Markdown からプロフェッショナルな Reveal.js プレゼンテーションを生成
- **デュアルデプロイ** — GitHub Actions がランディングページとスライドの両方をビルドして GitHub Pages に公開
- **自動デプロイ** — main ブランチへの push で CI/CD パイプラインが自動実行
- **レスポンシブ対応** — モバイルファースト設計、折りたたみナビゲーション

## スクリーンショット

![Screenshot](assets/ogp.svg)

## インストール

```bash
git clone https://github.com/watanabe3tipapa/slideshow-pe.git
cd slideshow-pe
npm install
```

## 使い方

```bash
# ランディングページのプレビュー
npm run dev

# reveal-md スライドのビルド
npm run build

# ビルドされたスライドのプレビュー
npm run preview
```

## プロジェクト構成

```
slideshow-pe/
├── index.html            # ランディングページ / ガイドサイト
├── package.json          # npm スクリプト (dev / build / preview)
├── .github/workflows/    # GitHub Actions (deploy.yml)
├── assets/               # ファビコン、画像
├── slides/
│   ├── md/slides.md      # スライドコンテンツ (Markdown)
│   ├── css/custom.css    # カスタムスライドスタイル
│   └── docs/             # ビルド済み HTML (gitignore 対象)
```

## 使用技術

| 技術 | 用途 |
|------|------|
| [reveal-md](https://github.com/webpro/reveal-md) | Markdown → Reveal.js スライド生成 |
| [Reveal.js](https://revealjs.com/) | HTML プレゼンテーションフレームワーク |
| [Tailwind CSS](https://tailwindcss.com/) | ユーティリティファースト CSS（CDN） |
| [ECharts](https://echarts.apache.org/) | インタラクティブ比較チャート |
| [Mermaid](https://mermaid.js.org/) | ダイアグラム描画 |
| [Font Awesome](https://fontawesome.com/) | アイコンセット |
| [GitHub Actions](https://github.com/features/actions) | Pages 用 CI/CD |

## コントリビューション

コントリビューションを歓迎します。[CONTRIBUTING.md](CONTRIBUTING.md) と [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) をご一読ください。

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. Pull Request を送信

## ライセンス

MIT License — [LICENSE](LICENSE) ファイルをご覧ください。

## 連絡先

GitHub: [https://github.com/watanabe3tipapa/slideshow-pe](https://github.com/watanabe3tipapa/slideshow-pe)
