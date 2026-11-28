# The Artemis Collective — website

Three plain pages, no build step: `index.html` (landing), `services.html`, `inquire.html`.
Colors and fonts live at the top of `style.css`. Images live in `images/`.

## 1. Put it on GitHub Pages

1. Create a new **public** repo on github.com (for example `artemis-collective`).
2. Push this folder to it:
   ```
   git remote add origin https://github.com/<you>/artemis-collective.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save.**
   The site appears at `https://<you>.github.io/artemis-collective/` within a minute or two.
4. Custom domain (optional): add a file named `CNAME` containing the domain, then point the
   domain's DNS at GitHub Pages (same steps as jraft.co).

## 2. Connect the inquiry form

GitHub Pages only serves files — it can't receive a form. The inquiry form on `inquire.html`
POSTs JSON to a small Cloudflare Worker (`artemis-inquiry`), which forwards each submission
to a Grok Bot webhook routine. The routine notifies you in chat. The Worker does not store
submissions, and visitor contact info is not kept by a third-party form company.

The form already points at `https://artemis-inquiry.aimee-blanchard.workers.dev/`. Do not put
a webhook URL or key in this repo or in the page source.

To create the Worker (the same approach as jraft.co's `jraft-inquiry` relay):

1. Sign in at the Cloudflare dashboard (a free account is enough; no credit card).
2. Open **Workers & Pages** (under **Compute**), choose **Create**, and start from the Hello World template.
3. Name it `artemis-inquiry` and **Deploy**.
4. Click **Edit code**, replace the starter with the Worker source (the same relay as
   `jraft-inquiry`, with the CORS allowlist set to `https://artemistudio.co` and
   `https://www.artemistudio.co`), then **Deploy** again.
5. Open the Worker's **Settings → Variables and Secrets**. Add `WEBHOOK_URL` as **Text** and
   `WEBHOOK_KEY` as a **Secret**, using the webhook URL and key from the
   "artemistudio.co inquiry form" routine panel. Save / Deploy.

After the Worker is live, submit a test inquiry on the site and confirm a chat notification arrives.

The form has no file-upload field; ask for photos or plans in your reply.

## 3. Adding renderings later

- Landing image: replace `images/landscape.jpg` (keep the name, or update `index.html`).
- Services page: swap the image in the `.band` block, or add more.
- A portfolio grid style (`.gallery`) is ready in `style.css` for when there are several renderings.
