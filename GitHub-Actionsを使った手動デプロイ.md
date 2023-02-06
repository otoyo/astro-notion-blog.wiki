このページでは GitHub Actions を用いた手動デプロイの方法を説明します。

# 設定

1. [Cloudflare Pages]([https://pages.cloudflare.com) に行き "Settings" からデプロイフックを追加します

<img src="https://user-images.githubusercontent.com/1063435/216938369-d1a37070-41f5-44a5-ae72-7c68b3b4ffc6.png" width="600">

2. `deploy-main` という名前でデプロイフックを追加します

<img src="https://user-images.githubusercontent.com/1063435/216938573-728827d1-90ea-44f5-99c1-223280f69fa5.png" width="600">

3. URLをメモし "Done" をクリックします

<img src="https://user-images.githubusercontent.com/1063435/216938710-9bf0fe1e-5ec6-429a-ae91-ca8896c99f1e.png" width="600">

4. GitHub リポジトリに行き "Settings" からリポジトリシークレットを追加します

<img src="https://user-images.githubusercontent.com/1063435/216937905-406fd8f6-3e48-4dd0-921b-03ec73c43afb.png" width="600">

5. "Name" に `DEPLOY_HOOK_URL` を入力し、 "Value" にデプロイフックの URL を入力します

<img src="https://user-images.githubusercontent.com/1063435/216939129-3c710b08-33df-4655-be7f-bab87dc0230c.png" width="600">

これで準備は完了です。

# デプロイ方法

Actions から "Run workflow" を選択すると、デプロイがスタートします。

<img src="https://user-images.githubusercontent.com/1063435/216939649-6fbc6e22-cb95-4de1-bbdc-bf3ed2a37ffc.png" width="600">