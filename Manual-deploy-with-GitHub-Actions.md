This page explains how to deploy manually with GitHub Actions.

# Settings

1. Go to [Cloudflare Pages]([https://pages.cloudflare.com) and add a deploy hook from "Settings"

<img src="https://user-images.githubusercontent.com/1063435/216938369-d1a37070-41f5-44a5-ae72-7c68b3b4ffc6.png" width="600">

2. Name the deploy hook "deploy-main" and add

<img src="https://user-images.githubusercontent.com/1063435/216938573-728827d1-90ea-44f5-99c1-223280f69fa5.png" width="600">

3. Note the URL and click "Done"

<img src="https://user-images.githubusercontent.com/1063435/216938710-9bf0fe1e-5ec6-429a-ae91-ca8896c99f1e.png" width="600">

4. Go to your GitHub repository and add a new repository secret from "Settings"

<img src="https://user-images.githubusercontent.com/1063435/216937905-406fd8f6-3e48-4dd0-921b-03ec73c43afb.png" width="600">

5. Input `DEPLOY_HOOK_URL` to "Name" and input the hook URL to "Value" 

<img src="https://user-images.githubusercontent.com/1063435/216939129-3c710b08-33df-4655-be7f-bab87dc0230c.png" width="600">

The preparation is done.

# How to deploy

Hit "Run workflow" from Actions. Then, the deploy will start.

<img src="https://user-images.githubusercontent.com/1063435/216939649-6fbc6e22-cb95-4de1-bbdc-bf3ed2a37ffc.png" width="600">