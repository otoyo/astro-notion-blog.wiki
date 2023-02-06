# Prerequirements

事前に下記を済ませておく必要があります。

- [[GitHub Actions を使った手動デプロイ]]

# 設定方法

1. [.github/workflows/deploy.yml](https://github.com/otoyo/astro-notion-blog/blob/main/.github/workflows/deploy.yml) があるか確認します。無ければ同じ内容で作成します。
2. 下記の行をコメントインし、お好みの時刻を UTC で設定します。

```
schedule:
  - cron: '0 8 * * 1' # 8am (Mon) UTC
```
