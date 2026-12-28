# NeroFior Solutions website

Source for [nerofior.ca](https://nerofior.ca): a bilingual (English/French), single-page site for NeroFior Solutions, Moncton, New Brunswick.

## Features
- Full-screen opening with an animated mycelium network that reacts to the pointer
- Sections: introduction, services, process, about, contact
- English/French toggle
- Contact form using Netlify Forms
- Responsive layout; the animation holds still for visitors who prefer reduced motion

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site: HTML, CSS and JavaScript |
| `_redirects` | Sends nerofior.com to nerofior.ca |
| `README.md` | This document |

There is no build step or package to install. Fonts (Fraunces and Figtree) load from Google Fonts, with system fallbacks.

## Preview locally
Open `index.html` in a browser. The contact form only works once deployed on Netlify.

## Editing
- **Text:** English is the text inside each element; French is in its `data-fr` attribute. Update both. Elements with `data-fr` should contain text only, because the language toggle replaces their contents.
- **Page title and search description:** edit `<title>` and the `description` meta tag. These don't change with the language toggle.
- **Colours:** edit the variables under `:root`.
- **Photo:** upload the image, then replace the `.photo` background with `background:url(photo.jpg) center/cover`. File names are case-sensitive. Add `role="img"` and an `aria-label` describing the photo, in place of `role="presentation"`.
- **Animation:** in the script, `90` caps the number of points and `130` sets how far apart they can connect.

## Deployment
Netlify is connected to this GitHub repository and publishes each commit to the production branch.

- Build command: none
- Publish directory: repository root

## Domains
- Registrar: Rebel (nerofior.ca and nerofior.com)
- Primary domain: nerofior.ca
- DNS records: use the values shown in Netlify under Domain management
- Keep auto-renew and two-factor authentication on. Don't remove email (MX, SPF, DKIM, DMARC) records when changing website records.

## Contact form
Enable form detection in Netlify under Forms, redeploy, set up email notifications and send a test message.

## Checks before publishing
- [ ] Both languages read correctly and the French has been proofread
- [ ] Layout works on a phone and a computer
- [ ] Contact form message arrives
- [ ] HTTPS works and nerofior.com redirects
- [ ] Every service listed is one you currently offer

## Still to do
- [ ] Add a privacy notice covering the contact form
- [ ] Add your photo
- [ ] Set up business email
- [ ] Add Square Appointments and payments, with cancellation and refund terms

## Notes
- Don't commit passwords, access tokens or client information to the repository.
- To undo a bad update, publish an earlier deploy from Netlify's Deploys page, then fix the file in GitHub.
