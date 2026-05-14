---
theme: white
slideNumber: true
---

# GitHub Pagesでスライドショーを作成しよう

## 完全ガイド

Markdownを使ってプロフェッショナルなプレゼンテーションを簡単に作成・公開

---

## このガイドで学べること

- GitHub Pagesの基本的な使い方
- Reveal.jsを使ったスライドショーの作成方法
- MarkdownからHTMLスライドへの変換
- 自動デプロイの設定

---

## 必要なツール

### 必須ツール
- **GitHubアカウント** - リポジトリ作成用
- **Node.js** - reveal-mdインストール用
- **Markdownエディタ** - スライド作成用

### オプション
- **Git** - バージョン管理
- **VS Code** - 開発環境

---

## ステップ1: リポジトリの準備

### GitHubで新しいリポジトリを作成
1. GitHub.comにアクセス
2. 「New repository」をクリック
3. リポジトリ名を入力（例: `my-slideshow`）
4. Publicを選択
5. 「Create repository」をクリック

### ローカルにクローン
```bash
git clone https://github.com/your-username/my-slideshow.git
cd my-slideshow
```

---

## ステップ2: プロジェクト構造の作成

### 必要なフォルダを作成
```bash
mkdir -p slides/md slides/css
touch slides/.nojekyll
```

### 最終的な構造
```
slides/
├── docs/         # 生成されたHTMLファイル（自動作成）
├── md/           # Markdownスライドファイル
├── css/          # カスタムCSS
└── .nojekyll     # Jekyll無効化
```

---

## ステップ3: reveal-mdのインストール

### npmでインストール
```bash
npm install -g reveal-md
```

### インストール確認
```bash
reveal-md --version
```

**注意**: Node.jsがインストールされていることを確認してください

---

## ステップ4: Markdownスライドの作成

### 基本的なスライド構造
```markdown
---
theme: white
slideNumber: true
---

# タイトルスライド

ここに内容を書きます

---

## セクションタイトル

- 箇点1
- 箇点2
- 箇点3

---

## コード例

```javascript
function hello() {
    console.log("Hello, World!");
}
```

---

## 画像の挿入

![画像説明](path/to/image.jpg)

---

## まとめ

- 重要なポイント1
- 重要なポイント2
```

---

## ステップ5: スライドのプレビュー

### ローカルで確認
```bash
cd slides
reveal-md ./md -w
```

ブラウザが自動で開き、スライドが表示されます

### キーボード操作
- **スペース/矢印キー**: 次のスライドへ
- **ESC**: スライド一覧表示
- **F**: フルスクリーン

---

## ステップ6: 静的ファイルの生成

### HTMLファイルの作成
```bash
reveal-md md --static docs
```

これで `docs/` フォルダにHTMLファイルが生成されます

### 生成されるファイル
- `docs/index.html` - メインのスライドページ
- `docs/assets/` - CSS、JS、画像ファイル

---

## ステップ7: GitHub Pagesの設定

### リポジトリ設定
1. GitHubリポジトリの「Settings」タブを開く
2. 左メニューから「Pages」を選択
3. 「Source」を「Deploy from a branch」に設定
4. 「Branch」を「main」、「Folder」を「docs」に設定
5. 「Save」をクリック

### URL確認
設定後、数分待ってから `https://your-username.github.io/my-slideshow/` にアクセス

---

## ステップ8: 自動デプロイの設定

### GitHub Actionsワークフロー作成
`.github/workflows/deploy.yml` を作成：

```yaml
name: Deploy GitHub Pages
on:
  push:
    branches: [ main ]
permissions:
  contents: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - name: Install reveal-md
        run: npm install -g reveal-md
      - name: Build slides
        run: |
          cd slides
          reveal-md md --static docs
      - name: Prepare deployment
        run: |
          mkdir -p deploy/slides
          cp index.html deploy/
          cp -r slides/docs/* deploy/slides/
      - name: Deploy to gh-pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./deploy
```

---

## カスタマイズ方法

### テーマの変更
```markdown
---
theme: black  # white, black, league, sky, etc.
---
```

### CSSでカスタマイズ
`slides/css/custom.css` を作成：

```css
.reveal h1 {
    color: #2563eb;
}

.reveal .slides {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### スライド設定
```markdown
---
theme: white
slideNumber: true
controls: true
progress: true
history: true
---

```

---

## よくある問題と解決法

### スライドが表示されない
- パスが正しいか確認
- `docs`フォルダが生成されているかチェック

### テーマが適用されない
- CSSファイルのパスを確認
- キャッシュをクリア

### 自動デプロイが失敗する
- GitHub Actionsの権限を確認
- ワークフローファイルの構文チェック

---

## 便利なTips

### スライドの分割
```markdown
# メインタイトル

## サブタイトル1

内容1

---

## サブタイトル2

内容2
```

### インラインHTML
```markdown
<div class="highlight">
これはHTML要素です
</div>
```

### ノート機能
```markdown
## スライドタイトル

内容

Note: このノートは発表者にのみ表示されます
```

---

## まとめ

### これであなたもスライドマスター！

- ✅ Markdownで簡単に作成
- ✅ GitHub Pagesで無料公開
- ✅ 自動デプロイで更新も楽々
- ✅ プロフェッショナルな見た目

### 次のステップ
1. このガイドを参考に自分のスライドを作成
2. 様々なテーマを試してみる
3. 高度な機能を調べてみる

**さあ、プレゼンテーション作成を始めましょう！**

---

## マークダウンからスライドショーを簡易に生成する手法

### 方法1: reveal-mdのワンライナー（推奨）

#### 最も簡単な方法
```bash
# 単一ファイルから直接HTML生成
reveal-md slides.md --static

# フォルダ内の全ファイルを処理
reveal-md . --static docs
```

#### 利点
- インストールが簡単（npm install -g reveal-md）
- テーマや設定が豊富
- GitHub Pagesとの相性が良い

---

### 方法2: Marp（VS Code拡張機能）

#### VS Codeで直接編集・プレビュー
1. VS Codeに「Marp for VS Code」拡張機能をインストール
2. Markdownファイルを作成し、フロントマターを追加：

```markdown
---
marp: true
theme: default
---

# タイトル

内容
```

3. コマンドパレットから「Marp: Export Slide Deck」を実行

#### 利点
- エディタ内でリアルタイムプレビュー
- PDFエクスポートも可能
- 学習コストが低い

---

### 方法3: Slidev（モダンな選択肢）

#### インストールと実行
```bash
npm init slidev@latest my-slides
cd my-slides
npm run dev
```

#### 特徴
- Vue.jsベースのモダンなスライドツール
- インタラクティブな要素を簡単に追加
- 豊富なテーマとプラグイン

#### 基本的なMarkdown
```markdown
# ようこそ Slidev

Slidev は Vue コンポーネントを使ったプレゼンテーション

---

# コードブロック

```ts
const count = ref(0)
```

<v-click>クリックで表示される要素</v-click>
```

---

### 方法4: Remark.js（軽量オプション）

#### HTMLファイルの作成
```html
<!DOCTYPE html>
<html>
<head>
    <title>Remark Slides</title>
    <style>
        .remark-slide-content { font-size: 28px; }
    </style>
</head>
<body>
    <textarea id="source">
# タイトル

## セクション

- 箇点1
- 箇点2

---

# 次のスライド

    </textarea>
    <script src="https://remarkjs.com/downloads/remark-latest.min.js"></script>
    <script>
        var slideshow = remark.create();
    </script>
</body>
</html>
```

#### Markdownを直接HTMLに埋め込み
```html
<textarea id="source">
# スライドタイトル

内容をここに書く

---

## 次のスライド

- リスト
- 項目
</textarea>
```

---

### 方法5: オンラインエディタ（インストール不要）

#### 推奨サービス
- **Marp Web**: https://marp.app/
  - ブラウザで直接編集・エクスポート
- **Slides.com**: https://slides.com/
  - ドラッグ&ドロップで簡単作成
- **GitPitch**: https://gitpitch.com/
  - GitHubリポジトリから直接スライド生成

#### 使用例（Marp Web）
1. https://marp.app/ にアクセス
2. Markdownを入力
3. 「Export」からHTML/PDFをダウンロード

---

### 方法6: Pandoc + Reveal.jsテンプレート

#### Pandocで変換
```bash
# Reveal.jsテンプレートを使用
pandoc -t revealjs -s slides.md -o slides.html --self-contained

# カスタムテーマ適用
pandoc -t revealjs -s slides.md -o slides.html \
  --self-contained \
  --variable theme=moon \
  --variable transition=slide
```

#### 利点
- Pandocがインストール済みの環境で使用可能
- 様々な出力形式に対応
- 高度なカスタマイズが可能

---

### 各手法の比較

| 方法 | 簡単さ | カスタマイズ性 | 学習コスト | 推奨度 |
|------|--------|---------------|------------|--------|
| reveal-md | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Marp | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ |
| Slidev | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Remark.js | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| オンライン | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐⭐ |
| Pandoc | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |

### おすすめのワークフロー

#### 初心者向け
1. **Marp for VS Code**で作成・プレビュー
2. **reveal-md**でGitHub Pages用に変換
3. **GitHub Actions**で自動デプロイ

#### 上級者向け
1. **Slidev**でインタラクティブなスライド作成
2. **Pandoc**で高度な変換
3. **CI/CD**で自動化

---

## 参考リンク

- [Reveal.js公式サイト](https://revealjs.com/)
- [reveal-md GitHub](https://github.com/webpro/reveal-md)
- [Marp公式サイト](https://marp.app/)
- [Slidev公式サイト](https://sli.dev/)
- [GitHub Pagesドキュメント](https://docs.github.com/ja/pages)

ご質問があれば、GitHub Issuesでお気軽に！