# ATA INNOVATE HUB — Netlify Deployment Guide

## What is in this package?

- `index.html` — the complete website (about 55 KB). All CSS and JavaScript are in this one file.
- `assets/images/` — the four placeholder images as compressed WebP files (about 510 KB in total, 2048×1152 each, quality 82): `hero-studio.webp` (139 KB), `placeholder-commercial.webp` (103 KB), `placeholder-story.webp` (113 KB), `placeholder-audio.webp` (156 KB). The HTML references them with relative paths such as `assets/images/hero-studio.webp`, so they work when the whole folder is deployed to Netlify. Do not deploy `index.html` on its own without this folder, or the images will be missing.
- `netlify.toml` — tells Netlify this is a static site, published from the root folder. No build command is needed.
- `assets/videos/` — an empty folder for your future MP4 files. See `VIDEO-GUIDE.md`.
- `README.md` — this file: deployment and enquiry management.
- `VIDEO-GUIDE.md` — how to add, replace and categorise videos without redesigning the website.

No fictional projects, clients, testimonials or contact details have been added. Contact and social links in the site are still editable placeholders until you supply your real details.

## Deploy on Netlify — Drag & Drop (simplest, no code)

1. Go to https://app.netlify.com/drop — sign in, or create a free Netlify account.
2. Drag the whole `netlify-package` folder onto the Drop page.
   - Do not drag only `index.html` on its own. The images in `assets/images/` and the folder structure for `assets/videos/` must be uploaded with it, or the images will be missing on the live site.
3. Netlify will give you a temporary site address, for example `https://ata-innovate-hub-xxxx.netlify.app`.
4. Wait for the deploy to finish, then open that address and check the site.
5. Test the enquiry form on the live site (see "After deployment — test this" below). Netlify Forms does not work in the preview in Muse; it only works after a Netlify deploy.

## Deploy on Netlify — from a site you already created

1. In Netlify, open your site, go to **Deploys**.
2. Drag the `netlify-package` folder onto the deploy area, or use **Deploy manually**.
3. Wait for the deploy to finish, then open the site address.

## Updating the live site later

After you change `index.html` or add a video file:

1. Drag the updated `netlify-package` folder onto the same Netlify site's **Deploys** page again.
2. Netlify creates a new deploy. Your form submissions are kept — they are not deleted by a redeploy.
3. Open the live site and check the change.

## Enquiry form — Netlify Forms

The form in the site is already configured for Netlify Forms:

- Form name: `project-enquiry`
- Attributes in `index.html`: `name="project-enquiry"`, `method="POST"`, `data-netlify="true"`, `netlify-honeypot="bot-field"`, plus a hidden `<input type="hidden" name="form-name" value="project-enquiry">` and a hidden `bot-field` input for spam protection.
- Fields: name, contact (email or phone), service, message.
- On the live Netlify site, the form submits by POST/AJAX to Netlify. If that submission fails (for example, you are viewing the file locally and not on Netlify), the site shows an honest status message and offers to copy the enquiry as a fallback. Copying is a fallback only — it is not the normal submission path on Netlify.

Netlify detects the form at deploy time from the static HTML. Do not remove the `data-netlify="true"` attribute, the hidden `form-name` field, or the `name="project-enquiry"` attribute, or Netlify will stop detecting it.

### Accessing and managing submitted enquiries

1. Go to https://app.netlify.com and open your ATA Innovate Hub site.
2. In the left menu, go to **Forms**.
3. Open the form named **project-enquiry**.
4. You will see a list of submissions, with the date, name, contact, service and message for each one.
5. Click a submission to read it in full.
6. To check for spam, use the **Spam submissions** view in the same Forms area.
7. To download all enquiries, use **Download as CSV** in the form view.
8. To delete a submission, open it and use Delete. Deleted submissions cannot be recovered.

### Email notifications for new enquiries (optional, set this up in Netlify)

1. In your Netlify site, go to **Site settings > Forms > Form notifications** (in newer Netlify, **Site configuration > Forms > Notifications**).
2. Add an **Email notification** for the `project-enquiry` form.
3. Enter the email address where you want new enquiries sent.
4. Save, then send yourself a test enquiry on the live site and check that the email arrives.

Netlify's free plan includes a limited number of form submissions per month. Check your current plan limits in Netlify under **Forms** if you expect a high volume.

## After deployment — test this

- [ ] Open the live site on a phone and on a computer. Check the menu, gallery filters, and project modals.
- [ ] Submit a test enquiry on the live site with your own details, then check it appears in Netlify under **Forms > project-enquiry**.
- [ ] If you set up email notifications, check the test enquiry email arrives.
- [ ] If you added real videos, open each project and check it plays. See `VIDEO-GUIDE.md`.
- [ ] Check the site at 360px, 375px and 390px widths if you can, using a phone or your browser's responsive view. The layout was checked at 390px in testing, with a new max-width 400px breakpoint added for 360px/375px, but a rendered screenshot at exactly 360px and 375px was not obtainable in the audit environment — so do a quick visual check on a real narrow phone if you can.

## Still to configure / test after deployment

- Your real email, phone/WhatsApp, location and Instagram / TikTok / YouTube / LinkedIn links — these are still editable placeholders in the site. Search for `EDIT HERE` in `index.html` (the owner guide in the site also lists them).
- A test enquiry appearing under **Forms > project-enquiry** on the live site. This cannot be tested before deployment.
- Email notifications for new enquiries, if you want them.
- Real videos / showreel playback with your own files or YouTube/Vimeo links. Placeholders are in place until you add them.
- An optional custom domain, if you want one instead of the Netlify address. Set it up in Netlify under **Domain management**.

## Do not publish without approval

This package has not been published. Nothing in this folder is live until you drag it to Netlify yourself.
