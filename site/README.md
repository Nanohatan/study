# 学習ノート（Hugo）

## 動かす

```sh
cd site
hugo server        # http://localhost:1313
```

デザインは A「純喫茶」（`hugo.toml` の `skin = "cafe"`）。
`designPreview = true` にすると右下に B/C 案との切替ボタンが出ます。
Hugo なしで見た目だけ確認するなら `design-preview.html` をブラウザで開くだけでOK。

## 書き方

- 新しいノート: `hugo new content notes/statmech/02-equilibrium.md`
- 数式: `$...$`（インライン）、`$$ ... $$`（ディスプレイ）。ビルド時に KaTeX で HTML 化されるので、閲覧側で JS は動きません。
- メガネのプリンの吹き出し（tex の `\shishimai ＜…`）:

  ```
  {{< purin q="系ってなんですか？" >}}
  Markdown で書けます。$E_i$ も使えます。
  {{< /purin >}}
  ```

- 定義・定理・例の囲み:

  ```
  {{< box "定義" "エルゴード性" >}}
  本文
  {{< /box >}}
  ```

- 科目（`content/notes/<科目>/_index.md`）はトップでメニュー表として並びます。
  `description` が品名の下の説明になります。

## 学習計画（カレンダー）

「学習計画」タブは Googleカレンダーの公開 ICS（`hugo.toml` の `calendarICS`）をビルド時に読み込み、
「これからの予定」と今月・来月のカレンダーを出します。予定は Googleカレンダー側で入れるだけ。

- ビルドしたときの内容で固定されます（`hugo server` 中は10分キャッシュ）。公開先で自動更新したいなら定期ビルドを設定する
- 取得に失敗してもビルドは止まらず、警告が出て予定なしで表示されます
- 繰り返し予定は最初の1回だけ表示されます
- 「今日」の印と、過ぎた予定を一覧から消すのはブラウザ側でやります

## 構成

- `layouts/` — テンプレート（Hugo 0.146 以降の新しいディレクトリ構成）
- `layouts/_markup/render-passthrough.html` — 数式を `transform.ToMath` で変換
- `assets/css/main.css` — 共通レイアウトと3つのスキン（`[data-skin=...]`）
- `static/img/purin.png` — 解説キャラ（`hugo.toml` の `mascot` で変更可）
