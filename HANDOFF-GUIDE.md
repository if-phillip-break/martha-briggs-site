# Website handoff guide

For the officers of the Martha Briggs Educational Club, Inc., and for whoever hands the website over to them.

This guide covers how the club takes full ownership of its website, connects its own web address, keeps the site up to date, and what it costs. For step-by-step editing instructions, see [EDITING-GUIDE.md](EDITING-GUIDE.md).

---

## At a glance

- **Hosting is free.** The website runs on GitHub Pages, which costs nothing.
- **The only regular cost is the web address (domain): about $10–20 a year.**
- **Most updates need no technical skill.** A fill-in-the-form editor (Pages CMS) handles the deadline, award amount, contact details, events, meeting details and the application PDF.
- **Changes go live by themselves** 1–2 minutes after saving.
- **Nothing is permanent.** Every change is kept in history and can be undone.
- **News belongs on Facebook.** The site sends visitors to the club's Facebook page for meeting changes, events and club news, so day-to-day news never needs a website edit.

---

## Part 1: Take ownership

The website currently lives under the account of the person who built it. These steps move it into the club's name, so the club never depends on any one person.

### Step 1: A club email account for all logins

Use one email address that belongs to the club, not to a person, for every account below: GitHub, the domain, and Pages CMS. The club already uses **marthabriggsec@gmail.com**.

The password and recovery details pass from officer to officer, like the keys to the house.

### Step 2: Create the club's GitHub Organization (free)

An Organization is a shared account that several people can manage together.

1. Sign in to **github.com** with a GitHub account made from the club email. Create one if needed; it's free.
2. Click your profile picture (top right) → **Your organizations** → **New organization** → choose the **Free** plan.
3. Name it after the club, for example `marthabriggsclub`. This name becomes part of the website's backup address.
4. Under **People**, invite at least **two officers** (for example the president and the secretary) and make them **Owners**.
5. Ask every owner to turn on **two-factor authentication**: Settings → Password and authentication. They should save their recovery codes with the club's records.

### Step 3: Move the website into the Organization

The person who built the site does this:

1. Open the website's repository on GitHub → **Settings** → **General** → scroll to **Danger Zone** → **Transfer**.
2. Choose the club's Organization and confirm.

All files and history move with it.

> **Important:** after the transfer, the site's address changes from `if-phillip-break.github.io/martha-briggs-site` to `<club-organization>.github.io/martha-briggs-site`, and the old address stops working. Do the custom domain (Part 2) at the same time, so visitors and printed materials always use the club's own address.

### Step 4: Re-connect the form editor

Pages CMS needs permission to edit the repository in its new home:

1. A club owner signs in at **https://app.pagescms.org** with GitHub.
2. When asked, install the Pages CMS app on the club's Organization and give it access to the website repository.
3. Open the repository in Pages CMS and check that **Website settings** appears.

Members who will edit can be added in two ways:

- give them their own GitHub account and add them to the Organization, or
- invite them by email from the repository's collaborator settings in Pages CMS.

### Step 5: The builder steps back

Once the club has made a few edits on its own and the domain is working, the builder can drop to read-only access, or leave the Organization entirely.

---

## Part 2: The club's own web address (domain)

First, check whether the club already owns a domain. If it does, skip to "Connect the domain". Whoever controls it must be able to log in.

### Buy the domain

1. Pick a name, for example `marthabriggsclub.org`.
2. Buy it from a well-known registrar such as **Cloudflare Registrar**, **Porkbun** or **Namecheap**.
   - Sign up with the **club email**.
   - Turn on **auto-renew**, and pay with the club's card.
   - Turn on **two-factor authentication**.
   - Add a second officer as a contact if the registrar allows it.
   - Turn on WHOIS privacy if it's offered; it's usually free.

> **The biggest risk to the website is the domain expiring.** Once it lapses, anyone can buy it. Auto-renew, a current card, and two people who can log in prevent this.

### Connect the domain to the website (about 15 minutes)

1. **In GitHub:** open the website repository → **Settings** → **Pages** → **Custom domain**. Type `www.marthabriggsclub.org` (your actual domain) and click **Save**.
2. **At the registrar:** open the domain's **DNS settings** and add these records:

   | Type | Name | Value |
   | --- | --- | --- |
   | CNAME | `www` | `<club-organization>.github.io` |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

   Delete any older "parking" records the registrar added for the same names.
3. **Wait.** Changes usually take effect within an hour, but can take up to a day.
4. **Back in GitHub → Settings → Pages**, tick **Enforce HTTPS**. This gives the site a free security certificate and the padlock in the browser.
5. **Protect the domain:** in the club Organization's **Settings** → **Pages** → **Verified domains**, add the domain and follow the steps. This stops anyone else from claiming it on GitHub.

No changes to the website's code are needed. It works on any address.

### Optional: email at the domain

A domain address like `info@marthabriggsclub.org` looks professional, but the current Gmail address works fine.

- **Free:** most registrars, and Cloudflare's free Email Routing, can forward `info@…` to the club Gmail.
- **Full mailboxes:** Google Workspace is free through **Google for Nonprofits** if the club is a registered 501(c)(3). Otherwise it's about $7 per user per month.

---

## Part 3: Who updates what

| What changes | Who | How |
| --- | --- | --- |
| Scholarship deadline, award amount, checklist, application PDF | Scholarship chair or web steward | Pages CMS form |
| Contact details, meeting time and place, events list, giving details | Web steward | Pages CMS form |
| Meeting changes, news, event photos | Any member | **Post on Facebook.** The site already points visitors there. |
| Page wording, history text, pictures on pages, layout | Web steward or a technical helper | Edit the page files on GitHub (see [EDITING-GUIDE.md](EDITING-GUIDE.md)) |

**Name a web steward** as an officer duty. That person:

- keeps the website up to date,
- holds the access list (below), and
- passes the job on at officer elections, the same way the treasurer passes on the books.

---

## Part 4: Training session (about 1 hour)

Before the builder steps back, sit down with the web steward and anyone else who will edit. Have them do each of these themselves, on their own computer:

- [ ] Sign in to Pages CMS and open **Website settings**.
- [ ] Change the scholarship deadline, save, wait two minutes, and see it on the live site.
- [ ] Upload a new application PDF and check that the download button works.
- [ ] Add an item to the events list and remove it again.
- [ ] **Undo a change** from the file's History on GitHub. Seeing that mistakes can be reversed is the most reassuring part.
- [ ] Open the **Actions** tab and recognize a green check (published) and a red ✗ (a typo to fix).
- [ ] Find the Facebook link and confirm club news is posted there.

---

## Part 5: Access list

Fill this in, print it, and keep it with the club's records. Update it whenever officers change.

| Account | Login (email) | Who can sign in | Where recovery codes are kept |
| --- | --- | --- | --- |
| GitHub Organization: `______________` | marthabriggsec@gmail.com | 1. ______________ 2. ______________ | ______________ |
| Domain registrar: `______________` | marthabriggsec@gmail.com | 1. ______________ 2. ______________ | ______________ |
| Pages CMS editors | (signs in through GitHub or an email invite) | ______________ | — |
| Facebook page admins | — | ______________ | — |

- Domain name: `______________`
- Renews on: `______________`
- Card on file: `______________`

---

## Part 6: Yearly checklist

| When | Task |
| --- | --- |
| **January** | Update the scholarship deadline, award amount and application PDF in Pages CMS. |
| **January** | Check that nothing on the live site still shows `[SQUARE BRACKETS]` (placeholders waiting for real information). |
| **Before the domain's renewal date** | Confirm auto-renew is on and the card on file is current. |
| **After officer elections** | Add new officers to GitHub and the registrar; remove people who have stepped down; update the access list; hand over the web steward duty. |
| **September** | Check the meeting time, season and place for the new year. |
| **Any time** | Post news and meeting changes on Facebook. |

---

## Part 7: Costs

| Item | Cost |
| --- | --- |
| Website hosting (GitHub Pages) | Free |
| GitHub Organization | Free |
| Form editor (Pages CMS) | Free |
| Security certificate (HTTPS) | Free |
| **Domain name (.org)** | **About $10–20 a year.** Check the *renewal* price, not just the first-year deal. |
| Email forwarding at the domain (optional) | Free |
| Google Workspace mailboxes (optional) | Free with Google for Nonprofits (501(c)(3)); otherwise about $7 per user per month |

**Expected total: about $10–20 a year.**

GitHub Pages' limits (1 GB of files, about 100 GB of visitor traffic a month) are far beyond what a club website uses.

---

## If something goes wrong

- **The site didn't update:** see "If something goes wrong" in [EDITING-GUIDE.md](EDITING-GUIDE.md). The Actions tab shows whether the last change published.
- **The site shows old styling after an update:** press **Ctrl+Shift+R** (Cmd+Shift+R on a Mac) to force a full reload.
- **The domain stopped working:** check at the registrar that it hasn't expired, then check that the DNS records in Part 2 are still there.
- **Locked out of GitHub:** another Organization owner can restore access. This is why the club needs at least two owners.

## Good to know

- **The repository is public.** Anyone can see its files. Never put member phone numbers, home addresses or other private details in it.
- **Facebook is the club's news channel.** The website is the steady reference: who the club is, scholarships, how to join and give. Keeping news on Facebook means the website rarely needs urgent edits.
