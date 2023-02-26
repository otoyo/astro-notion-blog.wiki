Place `favicon.ico` just under `public/` directory.

Or place `favicon.png` or `favicon.svg` under `public/` directory and specify the path by `link` tag in `<head>` as follows.

```diff
  <head>
    ...
+   <link rel="icon" href="favicon.png">
    ...
  </head>
```