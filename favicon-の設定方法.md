`favicon.ico` を `public/` ディレクトリ直下に配置してください。

もしくは `favicon.png` や `favicon.svg` を `public/` 以下に配置し `layouts/Layout.astro` ファイルの `<head>` タグ内で `link` タグを使って次のように指定します。 

```diff
  <head>
    ...
+   <link rel="icon" href={getStaticFilePath('/favicon.svg')} />
    ...
  </head>
```