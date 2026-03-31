あの `<span class="material-symbols-outlined">settings</span>` という記述だけでアイコンが表示される仕組み、すごくスマートで使いやすいですよね！

あなたのドット絵アイコンも、全く同じようにWebフォントとして提供することが可能です。

この魔法のような仕組みの正体は、フォントの\*\*「リガチャ（合字：Ligature）」\*\*という機能です。本来は「f」と「i」を繋げて美しく見せるための文字装飾機能ですが、これを応用して「s・e・t・t・i・n・g・s」という文字列が入力されたら「⚙️（歯車アイコン）」を表示する、という設定をフォントファイル内に埋め込んでいます。

あなたのアイコンをこの形式にするための「レシピ（手順）」を解説します。

* * *

### 🍳 ドット絵Webフォント作成レシピ

#### Step 1: アイコンを「SVG形式」で用意する

Webフォントの元データは、PNGなどの画像ではなく\*\*SVG（ベクターデータ）\*\*である必要があります。 ドット絵であっても、1ピクセルを「四角いベクターの図形」として描画したSVGファイルを作成します（Asepriteなどのドット絵ツールからSVG出力するか、Illustrator等でトレースしてSVG化します）。 _ファイル名は `settings.svg` のように、そのまま呼び出したい文字列にしておくと後が楽です。_

#### Step 2: Webフォント生成ツールを使う

一番簡単で確実なのは、**「IcoMoon App」**（ブラウザ上で動く無料ツール）を使う方法です。

1.  IcoMoon Appに、作成したSVGファイルたちをドラッグ＆ドロップで読み込みます。
2.  読み込んだアイコンを選択し、画面下部の「Generate Font」をクリックします。

#### Step 3: リガチャ（合字）の設定をする（重要！）

1.  IcoMoonのフォント生成画面で、各アイコンの横に「fi」という小さなマーク（Ligatures設定）があるので、これを有効にします。
2.  各アイコンのテキスト入力欄に、呼び出したい文字列（例：`settings`、`home`、`search`）を入力します。
3.  画面右下の歯車マーク（Preferences）から、フォントの名前（例：`PixelSymbols`）を決めます。

#### Step 4: ダウンロードしてCSSを整える

「Download」を押すと、`.woff` などのフォントファイル一式と、サンプルのCSSがダウンロードされます。 Material Symbolsと同じような使い心地にするために、CSSを以下のように整えます。

CSS

```
/* フォントを読み込む */
@font-face {
  font-family: 'Pixel Symbols';
  src: url('fonts/pixelsymbols.woff2') format('woff2');
}

/* アイコン用の共通クラス */
.pixel-symbols {
  font-family: 'Pixel Symbols';
  font-weight: normal;
  font-style: normal;
  font-size: 24px; /* お好みのサイズ */
  display: inline-block;
  line-height: 1;
  text-transform: none;
  letter-spacing: normal;
  word-wrap: normal;
  white-space: nowrap;
  direction: ltr;
  
  /* ここが魔法のタネ：リガチャ（合字）を有効にする設定 */
  font-feature-settings: 'liga';
  -webkit-font-smoothing: antialiased;
}
```

#### Step 5: HTMLで呼び出す

あとは、ご自身のWebサイト（または利用者のWebサイト）でCSSを読み込み、HTMLを書くだけです。

HTML

```
<span class="pixel-symbols">settings</span>
<span class="pixel-symbols">home</span>
```

* * *

この仕組みを作ってしまえば、先ほど話題に出たGitHubで「フォントファイル（.woff2）」と「CSSファイル」を公開するだけで、世界中の開発者がMaterial Symbolsと全く同じ感覚であなたのドット絵アイコンを利用できるようになります。

今回はIcoMoonを使った「手動」での作成手順をご紹介しましたが、GitHubにSVGをアップロードするだけで全自動でWebフォントとCSSが生成される「自動化（CI/CD）」のレシピも存在します。まずはIcoMoonなどでテスト用のアイコンをいくつか作って試してみたいですか、それとも自動化の仕組みについて詳しく知りたいですか？

