# Project 10: Deploy a Website with GitHub Pages

[Home](../README.md) · [All projects](README.md)

## Objective
Publish a static site.

## Requirements
- A public repository (private repository support depends on plan)

## Step-by-step instructions and commands

### Step 1: Create the site

```bash
mkdir my-site && cd my-site && git init -b main
echo "<!doctype html><title>Hi</title><h1>My first site</h1>" > index.html
git add . && git commit -m "Add site"
```

### Step 2: Push

Create an empty `my-site` repository, then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/my-site.git
git push -u origin main
```

### Step 3: Enable Pages

**Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.

### Step 4: Visit

Open `https://YOUR_USERNAME.github.io/my-site/` after the deployment finishes.

### Step 5: Optional: deploy with Actions

Set the Pages source to **GitHub Actions** and add `.github/workflows/pages.yml`:

```yaml
name: Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v5
```

## Expected results
- The page shows your heading over HTTPS.

## Troubleshooting

| Problem | Solution |
|---|---|
| 404 | Wait a few minutes; confirm `index.html` is at the published root |
| CSS or images missing | Use relative paths such as `css/site.css` |
| Old content | Hard refresh and check the latest deployment |
