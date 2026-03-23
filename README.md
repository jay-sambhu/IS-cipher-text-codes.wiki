# Wiki Import Guide (2 Minutes)

Use this guide to publish all files from this `wiki/` folder to your GitHub Wiki quickly.

## Prerequisite
- Repository already exists: `https://github.com/jay-sambhu/IS-cipher-text-codes`
- Wiki feature is enabled in your repository settings

## Option A: Fastest (Copy/Paste in GitHub UI)
1. Open your repository on GitHub.
2. Go to the **Wiki** tab.
3. Create a page named `Home` and paste content from `wiki/Home.md`.
4. Repeat for each file below (page name = file name without `.md`):
   - `Getting-Started.md`
   - `Caesar-Cipher.md`
   - `Playfair-Cipher.md`
   - `Rail-Fence-Cipher.md`
   - `Vigenere-Cipher.md`
   - `Stream-Cipher.md`
   - `Security-Notes.md`
   - `FAQ.md`
   - `Contributing.md`
5. Create/update special pages:
   - `_Sidebar` from `wiki/_Sidebar.md`
   - `_Footer` from `wiki/_Footer.md`

## Option B: Best for Updates (Git Push to Wiki Repo)
Run these commands from your project root:

```bash
cd /home/devxgamer/Desktop/Informtion\ Security
git clone https://github.com/jay-sambhu/IS-cipher-text-codes.wiki.git temp-wiki
cp wiki/*.md temp-wiki/
cd temp-wiki
git add .
git commit -m "Add initial wiki pages"
git push
```

## Verify
- Open: `https://github.com/jay-sambhu/IS-cipher-text-codes/wiki`
- Confirm navigation appears from `_Sidebar`
- Confirm footer appears from `_Footer`
- Confirm YouTube link appears in `Home`, `_Footer`, and `_Sidebar`

## Notes
- `Home.md` becomes your wiki landing page.
- Keep page names exactly the same to preserve internal links.
- If a page does not show, refresh the wiki once after push.
