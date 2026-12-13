# How to update the site

Every page is a plain HTML file. To change something, open the file, find the text, change it, and save. You can edit right on GitHub: open the file, click the pencil icon, make the change, and click **Commit changes**. The live site updates in a minute or two.

| Page | File |
|---|---|
| Home | `index.html` |
| Team Info | `team-info.html` |
| Officers | `officers.html` |
| Alumni | `alumni.html` |
| Through the Years | `through-the-years.html` |
| Support Us | `support-us.html` |
| Ikon Pass | `ikon-pass.html` |

Tip: on GitHub, press `Ctrl+F` (or `Cmd+F`) inside the editor to search for the text you want to change.

## Common updates

**Race schedule** (`index.html`): search for `Race schedule`. Each race is one card with dates, mountain name, and location. Change the text inside each card.

**Officers** (`officers.html`): each officer is one card. Change the name, role, year/major, favorite mountain, and email. Note the email appears twice in each card (`mailto:` link and the visible text).

**Season results** (`through-the-years.html`): search for `SEASON RESULTS`. Names and places are plain text in lists.

**Hall of Fame** (`alumni.html`): search for `[Name]` and replace with inductee names.

**Testimonials** (`index.html`): search for `[First name]` and replace the placeholder quotes.

**Giving Day / donation links** (`support-us.html`, `alumni.html`): search for `givingday` or `crowdfund` and replace the link.

## Photos

1. Shrink the photo first (about 1000 to 1500 pixels wide is plenty) so the site stays fast.
2. Name it simply, lowercase with dashes, no spaces. Example: `2027-team.jpg`.
3. Upload it into the right folder in `assets` (one folder per page; `shared` is for anything used on more than one page).
4. In the page file, find the photo you're replacing (search for its file name) and change the name in `src="assets/folder/old-name.jpg"` to your new file.

## The menu

The menu and footer are repeated at the top and bottom of **every** page file. If you add, remove, or rename a page, update the menu in all seven files.

## If something breaks

Every change is saved in GitHub's history. Open the file, click **History**, find the last working version, and restore it. Nothing is ever permanently lost.
