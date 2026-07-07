# Git Live Demo — Intern Session

## 1. Initial Setup

```bash
mkdir my-web-app
cd my-web-app
git init
```

## 2. Add the Dummy App & First Commit

```bash
# copy index.html into the folder, then:
git add index.html
git commit -m "feat: add landing page"
```

## 3. Connect to Remote & Push

```bash
git remote add origin <REPO_URL>
git push -u origin main
```

## 4. Create a Branch & Make Changes

```bash
git checkout -b feature/add-contact
```

Open `index.html`, add this inside the `<main>` tag:

```html
<section id="contact">
  <h2>Contact Us</h2>
  <p>Email: hello@isolutions-sa.com</p>
</section>
```

Then commit & push the branch:

```bash
git add index.html
git commit -m "feat: add contact section"
git push -u origin feature/add-contact
```

## 5. Merge Back to Main

```bash
git checkout main
git merge feature/add-contact
git push origin main
```

## 6. Simulate a Teammate's Change (Pull)

On GitHub, edit `index.html` directly (change the footer text to `© 2026 isolutions`), then locally:

```bash
git pull origin main
```

Show the interns that the local file now has the remote change.

## 7. Bonus — View History

```bash
git log --oneline --graph
```
