# ATA INNOVATE HUB — Video Guide
## Add, replace and categorise videos without redesigning the website

All videos are controlled from one clearly marked list in `index.html`. You do not need to change the layout, gallery, or player.

## 1. Find the list to edit

1. Open `index.html` in a plain text editor (for example, Notepad on Windows, TextEdit on Mac in plain-text mode, or VS Code).
2. Search for `EDIT HERE`.
3. You will find three sections: `SITE`, `SHOWREEL`, and `PROJECTS`.

Do not edit anything else unless you know what it does.

## 2. The three things you can change

### A. Showreel (the main video at the top)

Find the `SHOWREEL` entry. It has a `video` field. It is currently empty (`""`), which shows a placeholder slate.

- For an MP4 file: put the file in `assets/videos/` (see below), then set the video to that path, for example `"assets/videos/showreel.mp4"`.
- For YouTube: paste the full video link, for example `"https://www.youtube.com/watch?v=YOUR_VIDEO_ID"`.
- For Vimeo: paste the full video link, for example `"https://vimeo.com/123456789"`.

### B. Individual projects (the gallery)

Each project in the `PROJECTS` list has the same fields. Copy an existing project block to add a new one. Do not invent a client name — leave the client field blank or use a generic description until you have a real project.

For each project, you can change:

- `title` — the project name shown on the card and in the modal.
- `category` — must match one of the exact category names below, including spelling and capital letters:
  - `Commercials`
  - `Visual Storytelling`
  - `Social Media`
  - `Brand Films`
- `description` — one or two sentences about that project. This is shown when a visitor opens the project.
- `video` — the MP4 path, YouTube link, or Vimeo link, as above. Leave it as `""` to keep the placeholder slate.
- `duration` — for example `"0:45"`. Leave it as `"0:00"` if you do not know it yet.
- `thumbnail` — optional. Leave the placeholder unless you have your own thumbnail image.

### C. Categories

The filter buttons at the top of the gallery are: All, Commercials, Visual Storytelling, Social Media, Brand Films.

- To put a project in a category, set its `category` field to exactly that name.
- A project can only be in one category in the current list. If you need a project in two categories, duplicate the project entry and give each copy a different category.
- Do not rename a category in one project without renaming it everywhere, or the filter will not match it.

## 3. Adding an MP4 file

1. Create the folder `assets/videos/` inside the package folder if it is not there already. It is included in this package, empty except for a note.
2. Copy your MP4 file into `assets/videos/`. Use a simple file name with no spaces, for example `brand-film-01.mp4` (not `My Brand Film (final).mp4`).
3. In `index.html`, set that project's `video` field to `"assets/videos/brand-film-01.mp4"`.
4. Save `index.html`.
5. Redeploy the whole package folder to Netlify (see `README.md`). A new MP4 will not appear on the live site until you redeploy.

## 4. Replacing a video

- MP4: replace the file in `assets/videos/` with the new file, keeping the same file name, or update the `video` field to the new file name. Then redeploy.
- YouTube / Vimeo: just paste the new link into the `video` field. No file to upload. Then redeploy.
- To go back to a placeholder, set `video` back to `""`.

## 5. Adding a new project

1. In `index.html`, find the `PROJECTS` list.
2. Copy one complete project block, including its opening `{` and closing `},`.
3. Paste it after the last project, before the closing `]` of the list.
4. Make sure there is a comma after every project block except the last one. A missing comma, or a missing closing quote, will break the gallery — this was fixed in the audit, and the copy template in the on-page owner guide now includes the correct comma.
5. Change the title, category, description, video and duration in your new copy.
6. Save and redeploy.

A quick check before you redeploy: every `video` value must be in double quotes, every line in a project block must end with a comma except the last line in that block, and every project block must end with `},` except the last one, which ends with `}`.

## 6. YouTube and Vimeo notes

- The site supports YouTube watch links, youtu.be links, Shorts, live links, embed links and nocookie links, and Vimeo plain, player, channel and private-hash links. If a link is not recognised, the player shows an explanatory slate instead of a blank screen.
- The video must allow embedding. In YouTube Studio, embedding must be allowed; in Vimeo, the privacy setting must allow embedding on any site, or on your Netlify domain.
- YouTube and Vimeo playback needs internet access. It cannot be tested offline.

## 7. Thumbnails

- If you do not set a thumbnail, the gallery uses a placeholder image.
- To use your own thumbnail, put the image in `assets/` and set the `thumbnail` field to its path, for example `"assets/my-thumbnail.jpg"`.
- Keep thumbnails reasonably small (under about 500 KB) so the gallery loads quickly on phones.

## 8. What not to do

- Do not paste a video link into the `title` or `description` field.
- Do not remove the `EDIT HERE` list.
- Do not add a client name, testimonial or achievement you do not have.
- Do not expect a video you add in the Muse preview to be saved permanently — the preview is for checking only. The permanent copy is the file in this package, redeployed to Netlify.
