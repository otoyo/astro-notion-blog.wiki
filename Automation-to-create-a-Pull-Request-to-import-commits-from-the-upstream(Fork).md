This page explains how to automate to create a Pull Request to import commits from the upstream which means the original repository of Fork.

1. Confirm if `github/pull.yml` file exists (if no, create [.github/pull.yml](https://github.com/otoyo/astro-notion-blog/blob/main/.github/pull.yml))
2. Install the GitHub App [Pull](https://github.com/apps/pull)

<img src="https://user-images.githubusercontent.com/1063435/220907826-ac9697ee-518d-437d-8318-44411427dd85.png" width="600" />

Select your own astro-notion-blog repository and install.

<img src="https://user-images.githubusercontent.com/1063435/220908344-481f25d3-7b41-4553-96bb-abe805c8977c.png" width="600" />

A Pull Request will be created automatically if diffs exist.