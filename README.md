# MyKitBox

Practical tools for business analysts in banking.

## Before you publish

1. Read the About section and adjust the wording if you like.

## Publish free on GitHub Pages (about 10 minutes)

1. Sign in at github.com (or create a free account).
2. Click **New repository**. Name it `mykitbox`, set it to **Public**, and create it.
3. On the repository page, click **uploading an existing file**. Drag in everything inside this folder (`index.html`, `assets`, `tools`, `writing`, `README.md`) and click **Commit changes**.
4. Go to **Settings › Pages**. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
5. After a minute or two, your site is live at `https://<your-username>.github.io/mykitbox/`.

## Optional: your own domain

Buy a domain (for example `mykitbox.in`) from any registrar. In **Settings › Pages › Custom domain**, enter it and follow GitHub's DNS instructions. Tick **Enforce HTTPS** once it is available.

## Adding a new tool or article

- Tools: put the single HTML file in `tools/`, then copy one of the tool cards in `index.html` and update its text and link.
- Articles: copy a file in `writing/`, change the title and text, then add a card in the Writing section of `index.html`.

## Structure

```
index.html            Home page
assets/site.css       Shared styles for the home page and articles
tools/                The three tools (each a self-contained HTML file)
writing/              Articles
```
