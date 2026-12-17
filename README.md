# Nebraska Football ReliaQuest Bowl - Families Site

A phone-first family manual. Everything, including every photo and map, is inside `index.html`.

## Files to upload (all at the top level of the repository)
`index.html`, `sw.js`, `manifest.webmanifest`, `assignments.json`, `team-itinerary.pdf`, `og-n.png`, and the `icons` and `fonts` folders.

## Put it online with GitHub Pages (GitHub Desktop)
1. In GitHub Desktop: File > New repository. Name it (for example `bowl-families`) and create it.
2. Copy `index.html`, `sw.js`, `manifest.webmanifest`, `assignments.json`, `og-n.png`, and the `icons` and `fonts` folders into the repository folder. They must sit directly in it, not inside another folder.
3. Type a summary, click Commit to main, then Publish repository.
4. On github.com open the repository > Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
5. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

To update later: change `index.html`, Commit to main, Push origin. Phones get the new version the next time they open the site with a signal.

## Travel assignments (the Travel Assignments page)
The page reads `assignments.json` (next to `index.html`). Each person is one entry; the name box searches it. Example:

    {"lists":[{"key":"arrival","title":"Arrival Day Bus List","date":"Saturday, December 26","pdf":"assignments/arrival-bus.pdf"}],
     "people":[{"name":"LASTNAME, FIRSTNAME","rows":[{"list":"arrival","value":"BUS 9","note":"Straight to hotel"}]}]}

`key` ties a row to its list. `pdf` is optional; put PDFs in an `assignments` folder at the top level. A list with no `pdf` shows as Coming soon. Edit the file on github.com (pencil icon) and commit; phones pick it up the next time they open the site with a signal.
GitHub Pages is public, so the names and seats in this file are visible to anyone with the link.

## Update content
Open `index.html` in VS Code or on github.com (pencil icon). Do not use TextEdit. Find the block that starts with `<script id="site-data">`. Pages, schedule lines, events, contacts, and attractions are all in plain text there. Photos and maps are stored at the very bottom of that block (`IMGDATA`).

## Put it on a phone
Open the link once with a signal. iPhone: Share > Add to Home Screen. Android: browser menu > Add to Home screen / Install app. It opens like an app and works without a signal after the first visit.

## Important: GitHub Pages is public
Anyone with the link can open the site, including the cell numbers on the Contacts page. The optional `accessCode` setting only deters casual visitors.
