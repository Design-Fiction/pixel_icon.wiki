## Gemini の回答

GitHub Actionsを使った「全自動Webフォント生成」のレシピですね！この仕組みを作ってしまえば、今後は\*\*「SVGファイルをGitHubにアップロード（プッシュ）するだけ」で、自動的にフォントとCSSが生成・更新される\*\*という、プロ顔負けの最強の開発環境が手に入ります。

今回は、Node.js製の強力なアイコンフォント生成ツールである\*\*`fantasticon`\*\*と、**GitHub Actions**を組み合わせたレシピをご紹介します。

* * *

### 🍳 全自動Webフォント生成レシピ（CI/CD編）

#### Step 1: フォルダ構成の準備

まずは、GitHubのリポジトリ内に以下のようなフォルダとファイルの構成を作ります。

Plaintext

```
あなたのリポジトリ/
 ├─ src/
 │   └─ icons/          ← ここにSVGファイルを入れます (例: settings.svg)
 ├─ dist/               ← 自動生成されたフォントやCSSがここに出力されます
 ├─ package.json        ← ツールの設定ファイル1
 ├─ .fantasticonrc.js   ← ツールの設定ファイル2
 └─ .github/
     └─ workflows/
         └─ build.yml   ← GitHub Actionsの自動化レシピ（心臓部）
```

#### Step 2: 設定ファイル（3つ）を作成する

リポジトリの直下に、以下の3つのファイルを作成して保存します。

**1\. `package.json`** （Fantasticonをインストールするための準備ファイルです）

JSON
```
{
  "name": "pixel-symbols",
  "version": "1.0.0",
  "scripts": {
    "build": "fantasticon"
  },
  "devDependencies": {
    "fantasticon": "^2.0.0"
  }
}
```
**2\. `.fantasticonrc.js`** （Fantasticonの動作を決める設定ファイルです。ここで「リガチャ（合字）」を使う設定をします）

JavaScript

```
module.exports = {
  inputDir: './src/icons', // SVGが入っているフォルダ
  outputDir: './dist',     // フォントの出力先フォルダ
  fontTypes: ['woff2', 'woff'], // 現代のWebに最適なwoff形式のみ出力
  assetTypes: ['css', 'html'],  // CSSと確認用のHTMLを一緒に出力
  name: 'pixel-symbols',   // フォント名
  prefix: 'pixel-symbols', // CSSのプレフィックス
  // SVGのファイル名（例: settings.svg）をそのままリガチャ（合字）として登録する設定
  normalize: true,
  formatOptions: {
    css: {
      // カスタムCSSのテンプレートを指定することも可能ですが、
      // デフォルトでも ligature（合字）に対応したCSSが出力されます。
    }
  }
};
```

**3\. `.github/workflows/build.yml`** （これがCI/CDの心臓部となる、GitHubへの指示書です）

YAML

```
name: Build Web Font

# src/icons/ フォルダ内のSVGが追加・変更された時だけ自動で動く設定
on:
  push:
    branches:
      - main
    paths:
      - 'src/icons/**/*.svg'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 1. リポジトリのコードを読み込む
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. Node.js（Fantasticonを動かすための環境）を準備する
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      # 3. ツール（Fantasticon）をインストールする
      - name: Install dependencies
        run: npm install

      # 4. フォント生成コマンドを実行する（distフォルダにファイルが作られる）
      - name: Generate Fonts
        run: npm run build

      # 5. 生成された新しいフォントとCSSを、自動的にGitHubにコミット（保存）する
      - name: Commit and Push changes
        uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: "🤖 Auto-generate web fonts from SVGs"
          file_pattern: 'dist/*'
```

#### Step 3: GitHubにプッシュして魔法を見る

これで準備は完了です。あとはこの状態のリポジトリの `src/icons/` フォルダの中に、新しく作ったドット絵のSVG（例：`settings.svg`、`home.svg`）を入れて、GitHubにプッシュ（アップロード）してみてください。

**裏側で起こる全自動フロー：**

1.  GitHub Actionsが「SVGが追加された！」と検知して、クラウド上のサーバーが自動で立ち上がります。
2.  サーバーが `fantasticon` を使って、SVGからWebフォント（woff2等）とCSSを爆速で生成します。
3.  出来上がったファイルを `dist/` フォルダの中に格納し、\*\*「🤖 Auto-generate web fonts from SVGs」というメッセージと共に、自動でリポジトリに保存（コミット）\*\*してくれます。

あなたはしばらく待ってからブラウザでGitHubのリポジトリを更新するだけで、`dist` フォルダの中に最新のフォントファイルと、すぐに使える `dist/pixel-symbols.css` が完成しているのを確認できます。

このCI/CDの仕組みを導入すれば、あなた自身は「ドット絵を描いてSVGを保存する」というクリエイティブな作業だけに集中できるようになります！

