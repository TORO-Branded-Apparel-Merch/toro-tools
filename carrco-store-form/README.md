# Carrco store selections form

A one-page form for Carrco to pick colors, decoration and art for each store item.

## Put it on GitHub Pages
1. Create a new repository (it can be private if your GitHub plan allows Pages on private repos).
2. Upload `index.html` and the `img` folder, keeping the folder structure.
3. In the repository, open Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. The site URL appears on that page after a minute or two.

## Before you share it
Open `index.html` and fill in the `CONFIG` block near the top of the script:

- `toroEmail`: your email. With no form service, Submit downloads a CSV of their picks and opens an email to this address so they can attach it.
- `formEndpoint` (recommended): a Formspree form URL such as `https://formspree.io/f/abcdwxyz`. Create a free form at formspree.io. Submit then sends everything straight to you by email, item by item, with a CSV copy, and no email app is needed on their side.
- `allowFileUploads`: set to `true` only if your Formspree plan accepts file uploads (paid plans). Each item then gets its own file picker, and files arrive named by item number (for example `TB-6418_logo.ai`).

Art links work on any plan. Each item has its own art link field, so art only applies to that item.

## Changing items
The items, colors and notes are in the `ITEMS` list in `index.html`. To drop items Carrco didn't choose, delete their entries from that list (and optionally their photos from `img`).
