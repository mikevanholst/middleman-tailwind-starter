# Create a New Site from the Middleman + Tailwind Starter

This repository is intended to be used as a **starter template** for building static sites with **Middleman + Tailwind CSS**.

Follow the steps below to create a **brand-new site** with its own GitHub repository.

---

## Quick Start (TL;DR)

```bash
git clone git@github.com:mikevanholst/middleman-tailwind-starter.git NEW_SITE
cd NEW_SITE
rm -rf .git
git init
git add .
git commit -m "Initial commit from Middleman + Tailwind starter"
git branch -M main
```

Create a new empty GitHub repo, then:

```bash
git remote add origin git@github.com:mikevanholst/NEW_REPO_NAME.git
git push -u origin main
```

Run locally:

```bash
bundle install
./bin/dev
```

---

## Detailed Instructions

### 1) Clone the starter

Replace `NEW_SITE` with your project folder name:

```bash
cd ~/Documents
git clone git@github.com:mikevanholst/middleman-tailwind-starter.git NEW_SITE
cd NEW_SITE
```

---

### 2) Remove the starter’s git history

This ensures the new site has its **own independent repository history**.

```bash
rm -rf .git
git init
git add .
git commit -m "Initial commit from Middleman + Tailwind starter"
git branch -M main
```

---

### 3) Create a new GitHub repository

In your browser:

1. Go to GitHub → New repository
2. Name it (for example): `my-new-site`
3. Do **not** add:
   - README
   - .gitignore
   - License
4. Click **Create repository**

Leave the page open.

---

### 4) Connect your local site to the new GitHub repo

Replace `my-new-site` with your repository name:

```bash
git remote add origin git@github.com:mikevanholst/my-new-site.git
git push -u origin main
```

Your new site is now live on GitHub.

---

## Local Development

Install dependencies:

```bash
bundle install
```

Start development mode (Middleman + Tailwind watch):

```bash
./bin/dev
```

Visit:
http://localhost:4567

---

## Production Build

When you are ready to deploy:

```bash
bundle exec tailwindcss   -i ./source/stylesheets/tailwind.css   -o ./source/stylesheets/tailwind-built.css   --minify

bundle exec middleman build
```

The built site will be in:

```text
./build
```

---

## Notes

- `tailwind-built.css` is generated — it should **not** be committed.
- Each site created from this starter should have its **own GitHub repository**.
- This starter repo itself should remain unchanged.

---

## Typical Git Workflow

```bash
git add .
git commit -m "Describe your change"
git push
```

---

Happy building 🚀
