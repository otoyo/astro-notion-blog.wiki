Place `favicon.ico` just under `public/` directory.

Or place `favicon.png` or `favicon.svg` under `public/` directory and specify the path by `link` tag in `<head>` in the `layouts/Layout.astro` file as follows.

```diff
  <head>
    ...
+   <link rel="icon" href={getStaticFilePath('/favicon.svg')} />
    ...
  </head>
```