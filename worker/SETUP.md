# Garcon Receipts: setup

Here's how the app works:

- **Phone app** (the files at the top of this repo): served by GitHub Pages at
  `https://garcongroup.github.io/garcon-receipts/`
- **Worker** (`worker/worker.js`): a free Cloudflare Worker that holds the
  Xero login and the crew code. The phone only ever talks to the Worker.
- **Xero**: each receipt becomes a **DRAFT** bill from contact *Receipts – to check*,
  with $0, one line ("Receipt — submitted by Name") and the photo attached. If the worker
  says it's a job purchase, the Job Ref is set; if not (e.g. fuel), the line says
  "(not job related)" and no Job Ref is set.
  **Photos or PDFs:** workers can send a photo (shrunk to under 1 MB) or a PDF up to 10 MB
  (attached as is; the phone makes an image of page 1 for the receipt reader).
  **Receipt reading:** the Worker uses Cloudflare's AI to read the supplier, date, total, GST
  and receipt number off the photo, and fills them into the draft bill. The supplier becomes
  the bill's contact (an existing Xero contact if one matches, otherwise a new one). If a
  receipt can't be read, the bill is $0 from *Receipts – to check*, as before. Always check
  the amounts against the photo before approving.
  If the worker says it's a **reimbursement** (they paid with their own money), the bill's
  contact is the worker's name instead, so it shows what you owe them. Xero uses an
  existing contact with exactly that name, or creates a new one.
  The office types in the amount and account, then approves it in Xero as usual.
  The Worker can only read tracking categories, create draft bills and attach files.
  It can't approve, pay, edit or delete anything.

You'll do these steps in order. Allow about 30 minutes.

---

## 0. Check Xero first

1. In Xero go to **Accounting → Advanced → Tracking categories**. Make sure a category
   called exactly **Job Ref** exists and that it lists your jobs as options. The dropdown
   in the app shows the active options.
2. Optional: create a contact (supplier) called **Receipts – to check**. The name uses an
   en dash. If you skip this, Xero creates the contact with the first bill.

## 1. Cloudflare, part 1: create the Worker so you have its address

1. Sign up or log in at **dash.cloudflare.com**. The free plan is enough.
2. Go to **Workers & Pages → Create → Create Worker** (the "Hello World" starter).
   Name it **`garcon-receipts`** and click **Deploy**.
3. Copy its address, for example `https://garcon-receipts.YOURNAME.workers.dev`.
   This guide calls it **WORKER_URL** from here on.
4. Click **Edit code**. Delete everything, paste in all of `worker/worker.js`
   from this repo, then click **Deploy**.

## 2. Xero developer portal

1. Go to **developer.xero.com → My Apps** and log in with the Xero login that runs the
   Garcon organisation.
2. Click **New app**:
   - App name: `Garcon Receipts`
   - Who will use the app: **Just my organisation**
   - What are you building: **Web apps, portals or online dashboards** (Standard OAuth 2.0)
   - Company or application URL: `https://garcongroup.github.io/garcon-receipts/`
   - Redirect URI: **`WORKER_URL/callback`**, for example
     `https://garcon-receipts.YOURNAME.workers.dev/callback`. It has to match exactly,
     with no trailing slash.
   - Tick the terms and click **Create app**.
3. If Xero asks you to pick a plan, choose **Starter** (free).
4. Open **Configuration**. Copy the **Client id**, then click **Generate a secret** and
   copy the **Client secret**. The secret is shown only once. Don't paste it anywhere
   except Cloudflare.

The Worker asks Xero for these permissions (scopes):
`openid offline_access accounting.invoices accounting.attachments accounting.settings.read accounting.contacts`.
New Xero apps (created since March 2026) use these "granular" scopes. If Xero rejects one
during login, set a variable **`XERO_SCOPES`** in Cloudflare (see step 3.3) that lists the
scopes your app's Configuration page shows as allowed. Keep `offline_access` in the list.

## 3. Cloudflare, part 2: storage, secrets and settings

1. **KV storage:** go to **Storage & Databases → Workers KV → Create namespace** and name it
   `garcon-receipts`.
2. **Bind it to the Worker:** go to **Workers & Pages → garcon-receipts → Settings →
   Bindings → Add → KV namespace**.
   - Variable name: **`RECEIPTS_KV`**. It must be exactly this.
   - KV namespace: `garcon-receipts`
3. **Variables and secrets:** go to **Settings → Variables and Secrets → Add**. Set the
   first four as type **Secret** and the last one as **Text**:

   | Name | Type | Value |
   |---|---|---|
   | `XERO_CLIENT_ID` | Secret | Client id from Xero |
   | `XERO_CLIENT_SECRET` | Secret | Client secret from Xero |
   | `ADMIN_KEY` | Secret | A long random password that only you know, e.g. 30+ letters and numbers. It protects `/connect`. |
   | `CREW_CODE` | Secret | The one code the whole crew types, e.g. a 6-digit number like `482913` (see below) |
   | `ALLOWED_ORIGIN` | Text | `https://garcongroup.github.io` |

   About `CREW_CODE`:
   - Everyone uses the same code. Each worker also types their own name once, and that
     name goes on the bill ("Receipt — submitted by Dave Smith").
   - To lock someone out, or if the code gets around, change `CREW_CODE` and click Deploy.
     Phones with the old code are asked for the new one next time they open the app.
   - After 8 wrong codes from one phone or network, that phone or network is locked out
     for 15 minutes.
4. **Receipt reading (Workers AI):** go to **Settings → Bindings → Add → Workers AI** and
   set the variable name to **`AI`**. That's all. Cloudflare's free daily AI allowance is
   plenty for a crew's receipts. If you skip this, the app still works but bills come in at $0.
5. **Keep-alive timer:** go to **Settings → Trigger events → Add → Cron trigger** and set
   it to `17 18 * * *` (once a day). This refreshes the Xero login so it doesn't expire
   when nobody sends receipts for a few weeks. Xero drops a login after 60 days unused.
6. Click **Deploy**, if Cloudflare shows a pending-changes banner.

## 4. Connect Xero (one time)

1. On your computer, open **`WORKER_URL/connect?key=YOUR_ADMIN_KEY`**.
2. Log in to Xero, choose the **Garcon** organisation and click **Allow access**.
3. You should see *"Connected to Xero organisation: …"*.
4. You can check the connection any time at `WORKER_URL/status?key=YOUR_ADMIN_KEY`.

The Worker saves the new Xero refresh token every time it refreshes, so you shouldn't need
to repeat this. Do it again only if `/status` says the connection is broken, for example
after someone disconnects the app inside Xero.

## 5. GitHub: publish the app

1. `index.html` in **garcongroup/garcon-receipts** already points at
   `https://garcon-receipts.james-557.workers.dev`. If the Worker address ever changes,
   edit the `var API = '…'` line near the bottom of `index.html`.
2. Go to the repo's **Settings → Pages**. Under Source choose **Deploy from a branch**, then
   **main** and **/ (root)**, and click **Save**.
   - GitHub Pages on a **private** repo needs a paid GitHub plan (Team) for the org. On the
     free plan, first make the repo public in **Settings → General → Danger Zone → Change
     visibility → Public**. Nothing secret is in this repo: the crew code and Xero keys only
     live in Cloudflare.
3. About a minute later, the app is live at **https://garcongroup.github.io/garcon-receipts/**.

## 6. Put it on the crew's phones

- **iPhone:** open the link in **Safari**, tap **Share → Add to Home Screen**.
- **Android:** open the link in **Chrome**, tap **⋮ → Install app** (or "Add to Home screen").
- Open the app, enter the crew code and your name once, and they're remembered on that
  phone. **Change name** (top right) lets someone else use the phone.

## 7. Test it

Send one test receipt. In Xero, go to **Business → Bills to pay → Draft**. You should see a
bill from *Receipts – to check* with the photo attached and the Job Ref filled in.

---

### If something goes wrong

| The phone says | Fix |
|---|---|
| "App not set up yet" | Step 5: the `API` line still has `YOUR-SUBDOMAIN`. |
| "Can't reach the receipts server" | Bad signal, or the `API` address is wrong. If every phone fails, also check `ALLOWED_ORIGIN`. |
| "Wrong crew code" | The code typed doesn't match `CREW_CODE` in Cloudflare. |
| "Crew code isn't set up yet" | Add the `CREW_CODE` secret in Cloudflare (step 3.3). |
| "Xero isn't connected yet" or "Xero login failed" | Do step 4 again. |
| "Tracking category "Job Ref" not found" | Rename the category in Xero, or add a variable `TRACKING_NAME` with its real name. |
| "Draft bill was made … but the photo didn't attach" | The bill exists without the photo. Ask the worker to email or text the photo. Don't resend. |

To see the Worker's logs, go to Cloudflare → garcon-receipts → **Logs** (turn on
Workers Logs).

### Free-tier limits

Cloudflare's free plan allows 100,000 requests a day and 1,000 KV writes a day. Each
receipt uses about 4 requests, and a write only when the Xero token refreshes (about every
30 minutes while the app is in use). The Xero Starter tier comfortably covers a crew's
receipts.
