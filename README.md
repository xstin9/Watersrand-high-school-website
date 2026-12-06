# Watersrand High & Primary School Website

Official website for Watersrand High & Primary School (Grade R to Grade 12), with campuses in Johannesburg, Pretoria and Newcastle (KwaZulu-Natal).

**Live site:** https://watersrandhighschool.co.za
**Staff login:** https://watersrandhighschool.co.za/admin

The purpose of the site is to help parents find the school, see fees and locations, and send an enrolment enquiry. It has no parent accounts and no sign-up. Only school staff can log in, to post news.

---

## What is on the site

- Home with scroll animations
- Why choose Watersrand
- Life at Watersrand (photo gallery)
- News & updates (managed by staff)
- 2027 stationery lists (Grades 4–9 and 10–12)
- Fees, with tabs for Johannesburg, Pretoria and Newcastle
- Bank payment details
- Enrolment form (sent to the school by email)
- Contact and maps for all three campuses

---

## Project structure

```
index.html        The whole public website (text, fees, forms, styles, scripts)
config.js         Supabase address and public key (used by news + admin)
posts.js          Older news posts, kept as a permanent archive
admin/index.html  Staff login and news dashboard (/admin)
images/           All photos and the logo
images/news/      Photos used by news posts
README.md         This file
```

There is no build step. The files are served exactly as they are.

---

## How to update the site

Every change is made on GitHub. Vercel redeploys automatically in about 20 seconds after each commit.

### Change text, fees, phone numbers or addresses
1. Open `index.html` on GitHub and click the pencil icon.
2. Press Ctrl+F to find the text, change it, and click **Commit changes**.

### Replace a photo or the logo
1. Open the `images` folder, then **Add file → Upload files**.
2. Upload the new file with exactly the same name as the old one, and commit.
3. Keep photos under about 300 KB so the site stays fast.

### Add a news post
The easiest way is the staff dashboard at `/admin` (see below).
To add one by hand instead, upload the photo to `images/news`, then edit `posts.js` and paste a new block at the top of the list.

---

## Staff dashboard (/admin)

Staff log in with an email and password. They can:
- Add a post (title, short text, date, optional photo)
- Hide or show a post

Posts are never deleted, so the archive is always kept. Photos are resized automatically before upload.

The dashboard is hidden from search engines and linked only from a small "Staff login" link in the footer.

### Adding or removing staff
This is done in Supabase, not on the website.
1. Open the Supabase project and go to **Authentication → Users**.
2. **Add user**: enter their email and a password, and tick **Auto Confirm User**. Send them the details privately.
3. **Remove access**: delete the user. They are locked out straight away.
4. To change a password, open the user and set a new one.

Public sign-up is switched off, so only accounts created in Supabase can log in.

---

## Services used

| Service | Used for | Where to manage |
|---|---|---|
| GitHub | Stores the code | github.com |
| Vercel | Hosts the site, deploys from GitHub | vercel.com |
| Supabase | News posts, photo storage, staff logins | supabase.com |
| Web3Forms | Emails enrolment forms to the school | web3forms.com |
| Domain registrar | watersrandhighschool.co.za (auto-renews each December) | Registrar account |

### Supabase
- Table `posts`: id, created_at, post_date, title, body, image_url, visible
- Storage bucket `news-photos`: public photos for news posts
- Row Level Security is on: visitors can only read visible posts; only logged-in staff can add or edit.
- `config.js` holds the project address and the **publishable** key. This key is meant to be public.
- **Never** put the `secret` or `service_role` key, or any password, in this repo.

### Enrolment form (Web3Forms)
The form sends applications to the email linked to the Web3Forms access key. To change where applications go, change the email in the Web3Forms dashboard. Restrict the key to the live domain in the same dashboard.

### Domain and DNS
DNS records at the registrar point to Vercel:
- `A` record for the main domain, to the address Vercel shows
- `CNAME` record for `www`, to the value Vercel shows

If the site ever goes offline, check Vercel → Project → Settings → Domains first.

---

## Deployment

1. Edit files on GitHub (or push from a computer).
2. Vercel builds automatically from the `main` branch.
3. Check the **Deployments** tab. The newest one should say **Ready**.
4. Refresh the site with Ctrl+Shift+R.

Framework preset in Vercel: **Other**. Root directory: empty.

---

## Things to keep up to date

- Fees: Pretoria's table shows the 2025 schedule and Newcastle's fees are still to be confirmed. Update both in `index.html`.
- Bank details in the fees section: confirm them with the school office before launch and whenever they change.
- Photos of learners: only publish pictures that parents have consented to in writing.
- School name: use one official name everywhere (High, Secondary or Combined).

---

## Security notes

- No passwords or secret keys belong in this repo.
- Only staff accounts created in Supabase can log in. Remove accounts of people who leave.
- Do not collect ID documents or other sensitive documents through the enrolment form.
- Learners' personal details are handled under POPIA. Only collect what is needed.
- If the repo is public, remember anyone can read the code, including the public key and the contact details on the site.

---

## Contacts shown on the site

Phone numbers, emails and addresses are in `index.html`. Search for the number or address to change it.

---

Built and maintained by Paul Mwa.
