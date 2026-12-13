# Never Forgotten Our Heroes

*Every Life Has a Story. Every Story Deserves to Be Remembered.*

A static remembrance archive and a project of the Byampiriye Foundation. It is built only with HTML, CSS, and JavaScript. It has no framework, no build step, no server, and no database.

## Open it locally

Double-click `index.html`. Everything works offline.

## Publish on GitHub Pages

1. Create a **public** GitHub repository.
2. Upload the contents of this folder to the repository root, including `index.html`, the other `.html` pages, `css/`, and `js/`.
3. In the repository, go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**. Select the **main** branch and the **/ (root)** folder, then click **Save**.
4. After a minute or two, the site will be at `https://USERNAME.github.io/REPOSITORY/`.

## Files

| File | Purpose |
|---|---|
| `index.html` and the other pages | One page each. They share the same header and footer. |
| `css/styles.css` | The single shared stylesheet. |
| `js/data.js` | **All public records**: people, consented memories, and the historical timeline. |
| `js/data-translations.js` | Draft French and Kinyarwanda translations of the records in `data.js`, matched by the exact English sentence. |
| `js/main.js` | Shared header and footer, translations, and the logic for each page. |

## Before real launch

- **The people in `js/data.js` are real.** Records are summarised from cited public sources, or from family testimony (`familyRecord: true`), and must be reviewed by the foundation. Family submissions need written consent. Anything in `data.js` is public.
- Never put unconsented memories or testimony, or contact details in `data.js`.
- The official contact email (processtrust14@gmail.com) is shown in `contact.html` and `corrections.html`.
- Have native speakers review the **Kinyarwanda** and **French** interface strings in `js/main.js`.
- Check every timeline citation against the original document.
- The Share a Story form keeps drafts **only in the visitor's browser** (localStorage, unencrypted). The site cannot receive submissions. Do not add a password or "admin login" in JavaScript, because that would provide no real security on GitHub Pages.
