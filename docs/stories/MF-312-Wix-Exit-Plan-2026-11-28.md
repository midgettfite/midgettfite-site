# MF-312 — Getting fully off Wix (plan, 2026-11-28)

**Why now:** Dan forwarded a Wix email on 11/28 and asked whether M&F still pays for Wix or should cancel. The new
site went live on 10/28. The plan was to keep Wix for two weeks and then cancel it. That never happened, so M&F is
probably still paying.
**Related:** go-live story (MF-312), cutover runbook (`MF-312-Cutover-Runbook-2026-10-28.md`), Ivy's listings feed
(MF-313), account move plan (`ivy-voice-assistant/docs/project/docs/MF-Account-Move-Plan-2026-10-02.md`, Stages 4, 5 and 8).

## Where things stand (checked 11/28 from public DNS and the live sites)

| Thing | Where it is | Still needs Wix? |
|---|---|---|
| Website `midgettfite.com` + `www` | New site. M&F's account serves it through the `mf-site-bridge` Worker in Steve's Found by Ford account | No |
| Old address `investment-property-management-tn.com` | DNS on Cloudflare, redirects to `midgettfite.com` (old page addresses land on the right new pages) | **Yes: Wix is still the registrar** (expires 2027-10-10) |
| Email (Zoho) | MX, SPF, DKIM and DMARC records in the Cloudflare zone | No |
| Helpful Forms (5 files) | Served from the new site, `/forms/...` | No |
| Payment portal | QuickClick link | No |
| Listing photos on the site | In the repo, `/uploads/...` | No |
| **Ivy's property emails** | PROD reads listings from the Wix rentals page unless `LISTINGS_SOURCE=feed` is set, and `wrangler.toml` doesn't set it. That page now redirects to the new site, so the reader very likely finds 0 listings and keeps its pre-10/28 cache. Those cached emails use **Wix-hosted photos** (`static.wixstatic.com`) and stale listings. | **Yes, and probably stale already** |
| DNS leftovers | `m` → `www42.wixdns.net` (Wix mobile). GoDaddy-era `email`, `e`, `pop`, `webmail`, `mobilemail` and `pda` → `secureserver.net` | No, just clutter |
| Who pays for Wix, which plan, when it renews | Unknown | Need the Wix login |

**Short answer for Dan:** yes, M&F is almost certainly still subscribed. Don't cancel yet. Two things still use Wix
(Ivy's property emails and the old domain's registration), and they take about a week to move. Then we cancel it.

## Tasks

Steps marked **beacon** mean deploys and DNS changes happen from beacon. **Dan** means only Dan (or the Wix account
holder) can do it.

### A. Find out what Wix is billing (Dan + Steve, 15 min)
1. Find out who has the Wix login. Dan's forwarded email went to the account's address, which is a good clue.
2. In Wix, open **Billing & Payments → Subscriptions** and write down each item: the plan (Premium/Business), the
   domain, any mailboxes or apps, the renewal date, the price and the card.
3. Open **Domains** and confirm `investment-property-management-tn.com` is the only domain there (Steve, 11/28:
   it's the only one).
4. Check for anything else in the account: Wix Inbox or Contacts (old form submissions), Bookings, Payments, email
   marketing, other sites.
- **Done when:** the table above has a "billed" line for each Wix item, and we know the renewal date.

### B. Switch Ivy's property emails to the new site (Claude, beacon, ~1 hour + a week of watching)
1. Confirm the suspicion: check PROD worker logs for `[MF-038] listings page parsed to 0` since 10/28, and
   compare `listing_cache` (D1) against the 6 active rentals on the site.
2. In `ivy-voice-assistant/wrangler.toml` `[vars]`, set `LISTINGS_SOURCE = "feed"` and
   `LISTINGS_FEED_URL = "https://midgettfite.com/listings.json"` (the real address, not the workers.dev preview).
3. Point the "See all photos on our website" link (`LISTINGS_PAGE_URL` in `worker/property-email.js`) at
   `https://midgettfite.com/residential-property-for-rent/`.
4. Clear out listing rows that are no longer for rent and any row still holding `wixstatic.com` photos, so
   nothing points at Wix once it's gone.
5. Run the tests, deploy from beacon on main, then trigger a refresh and send one test property email to Steve.
   Its photos should load from `midgettfite.com`.
6. After a week on the feed with no fallbacks in the logs: remove the Wix reader (`listing-scrape.js`; this is
   MF-313's last criterion).
- **Done when:** a real property email shows current listings with photos from midgettfite.com, and nothing in Ivy
  mentions Wix.

### C. Move the old domain's registration off Wix (Steve + Dan, 20 min, then up to 5 days)
`investment-property-management-tn.com` keeps old links and Google results working. Keep it, as MF-312 recommends.
1. In Wix: **Domains → the domain → Advanced → Transfer away from Wix**. Unlock it and get the transfer code.
2. In **M&F's** Cloudflare account (not Steve's): **Domain Registration → Transfer**. Enter the code and pay about
   $10, which adds a year. The DNS zone needs to be in M&F's account first. If it's in Steve's today, copy it over
   the same way as Stage 4.
3. Approve the transfer emails, from Wix and from the registry.
4. Check that the redirect still works: `https://www.investment-property-management-tn.com/residential-property-for-rent`
   → `midgettfite.com/residential-property-for-rent/`.
- **Done when:** whois shows Cloudflare as registrar and the redirect works.

### D. Take a last copy of anything useful in Wix (Claude + Steve, 30 min)
1. Export contacts and form submissions (Wix Inbox/CRM) to a CSV, saved to M&F's files, not a repo.
2. Note the Wix site's Google Search Console and Analytics settings, if any.
3. Screenshot or PDF the key Wix pages, as a record of the old site.
- **Done when:** the export is saved, and Steve has said nothing else in Wix is worth keeping.

### E. Point the rest of the world at midgettfite.com (Steve or office, 30 min)
1. Google Business Profile: website → `https://midgettfite.com`.
2. Google Search Console: add `midgettfite.com`, submit the sitemap, and use **Change of Address** from the old
   domain.
3. Check other places that link to the old address: Facebook page, Zillow or Realtor profiles, email signatures,
   lease templates, yard signs.
- **Done when:** none of them show the Wix address.

### F. Cancel Wix (Dan or the account holder, 10 min, after B, C and D)
1. Check first: B has run a week on the feed, C's transfer is complete, and D's export is saved.
2. Turn off auto-renew and cancel the plan. Remove the card.
3. Ask about a refund of the unused term if the plan was renewed recently.
4. Save the cancellation confirmation, and tell Dan the date and any refund.
- **Done when:** Wix shows no active subscriptions and Dan has the confirmation.

### G. Clean up DNS (Claude, beacon, 10 min, any time)
1. Delete `m` → `www42.wixdns.net`.
2. Check that nobody uses the GoDaddy-era `email`, `e`, `pop`, `webmail`, `mobilemail` and `pda` records, then
   delete them. **Don't touch** `mail`, MX, SPF, DKIM (`zmail._domainkey`), DMARC or the Zoho, Telnyx or `ivy`,
   `jasper`, `privacy` records.
3. Run `website/bridge-worker/check-live.sh` afterwards.
- **Done when:** no Wix or GoDaddy records are left and the checks pass.

### H. Finish moving everything into M&F's Cloudflare (separate evening with Dan; account move plan Stages 3 to 8)
This part isn't about Wix. It's what's left of "everything in M&F's account":
- the `midgettfite.com` zone and its registration are still in Steve's account (Stages 4 and 5);
- the site reaches the domain through `mf-site-bridge` in the Found by Ford account. After Stage 5, attach the
  domain straight to `midgettfite-site` and delete the bridge;
- `privacy.midgettfite.com` (`mf-privacy` Worker in Steve's account) should forward to `midgettfite.com/privacy`,
  then be retired;
- Ivy, the dashboard, D1 and Jasper (Stages 6 and 6b), then retire the old copies (Stage 8).
- **Done when:** the account move plan's status table is all ✅.

## Order
A and B start now, in parallel. C and D need A (the login). E and G can happen any time. F waits for B (a week on
the feed), C and D. H is its own evening and doesn't block cancelling Wix.

A realistic date to cancel Wix is **about 12/8**, if the login turns up this week.

## After it's done
Update MF-312's status and the account move plan's Stage 7 line. The coordinator moves the board cards.

## Progress, 2026-11-28
(Billing details and account addresses are kept out of this public repo. Steve has them.)
- **A done.** The Wix account is Dan's. The site plan was prepaid for several years, has **auto-renew off** and
  runs out in 2028. Wix shows no upcoming payments, and cancelling now would refund nothing. The only recurring
  Wix charge is the domain's yearly renewal. `midgettfite.com` also appears in Wix's domain list with a
  "problem connecting" warning, because it points at the new site now. That's the likely source of Dan's email.
  It's safe to remove from Wix's list.
- **So task F changes:** there's nothing to cancel. Remove `midgettfite.com` from Wix's list, and once C is done,
  take the card off the Wix account.
- **C submitted.** Steve entered the code in M&F's Cloudflare and paid; Cloudflare says the transfer is in progress (up to 7 days, faster if the Wix approval email is clicked). Details of how it got there: Steve OK'd "Transfer away from Wix", and it's confirmed. Wix emailed the authorization code to
  the account's address and turned off the domain's auto-renew. The domain's DNS zone is already in M&F's
  Cloudflare account. Still to do: in M&F's Cloudflare, go to **Domain Registration → Transfer Domains**, enter the
  code and pay about $10, which adds a year. That needs a payment card on M&F's Cloudflare account (account move
  plan 0c). The old domain also has an unused MX record → `webmail1.sitebuildit.com`. Clean it up in G.
- **B deployed.** PROD's listing cache was last refreshed 10/30 with Wix-hosted photos, and two of the three
  active rentals were missing. Ivy PR #65 switches it to the site feed on midgettfite.com and was deployed from
  beacon. All 213 test files pass. Confirmed at the 15:00 UTC refresh: all 10 residential listings came from the feed with photos on midgettfite.com, and the two missing rentals are back. Removed the 2 leftover rows that still had Wix photos (listings no longer on the site). Nothing in the cache points at Wix now. Still to do: remove the Wix reader after a week on the feed (about 12/5).

## Progress, 2026-11-30 (coordinator, read-only checks)
- **C:** whois still shows Wix as registrar with `pendingTransfer` (since 11/28). Dan clicking Wix's approval email would finish it sooner; otherwise it completes by itself by about 12/5.
- **B:** on the feed since 11/28. Removing the Wix reader is due about 12/5.
- **G:** not done. `m.midgettfite.com` still points at `www42.wixdns.net`.
- **D, E, F:** not started. F waits for C.
- Now a card on the Jasper board ("Getting off Wix"), so it's tracked with the other website stories.

## Clean-up steps, 2026-11-30 (worker session, read-only checks; nothing was changed)

### B6. Remove Ivy's Wix reader: ready, deploy on or after 12/5
- **Checked 11/30:** PROD's listing cache has 10 rows, every photo on `midgettfite.com`, none on `wixstatic.com`,
  all refreshed at 16:00 UTC. The worker's logs since the 11/28 switch have no feed failure and no fallback to the
  Wix page. (The logs keep 1 call in 10, so this is a strong sign, not proof. The fresh cache is the other half:
  a fallback to the Wix page would find nothing and leave the cache's time unchanged.)
- **Built:** [Ivy PR #66](https://github.com/midgettfite/ivy-voice-assistant/pull/66). It removes the Wix reader and the `LISTINGS_SOURCE` switch; the website feed is
  the only source. If the feed is down, Ivy keeps the last good photos and still sends the email from the
  Vacancies tab, and it never sends an empty one.
- **Deploy from beacon on or after 12/5**, and only if the logs still show no `[MF-313]` errors. The PR says how.

### G. DNS clean-up (beacon, 10 minutes)
Checked 11/30 from public DNS (`dig`) and a read-only listing of both zones.

**Where:**
- `midgettfite.com` is in **Steve's Found by Ford** Cloudflare account today (it moves to M&F's in task H).
- `investment-property-management-tn.com` is in **M&F's** Cloudflare account.

**Nothing uses these.** None of them appears in the code of Ivy, midgettfite-site or Jasper (only in old notes).
The GoDaddy mail system they point at was replaced by Zoho on 10/01, and three of them (`webmail`, `mobilemail`,
`pda`) point at names that no longer exist.

In Cloudflare: **Websites → midgettfite.com → DNS → Records**, find each record by name, then **Edit → Delete**.

- [ ] `m.midgettfite.com`, CNAME → `www42.wixdns.net` (Wix's old mobile site). Delete.
- [ ] `email.midgettfite.com`, CNAME → `email.secureserver.net` (GoDaddy webmail). Delete.
- [ ] `e.midgettfite.com`, CNAME → `email.secureserver.net` (GoDaddy webmail, short name). Delete.
- [ ] `pop.midgettfite.com`, CNAME → `pop.secureserver.net` (GoDaddy POP mail). Delete.
- [ ] `webmail.midgettfite.com`, CNAME → `webmail.secureserver.net` (GoDaddy webmail; the target is gone). Delete.
- [ ] `mobilemail.midgettfite.com`, CNAME → `mobilemail-v01.prod.mesa1.secureserver.net` (GoDaddy; target gone). Delete.
- [ ] `pda.midgettfite.com`, CNAME → `mobilemail-v01.prod.mesa1.secureserver.net` (GoDaddy; target gone). Delete.

**Leave these alone:** `mail`, `vps`, `imap`, `smtp` (Dan's mail server), the three Zoho MX records, SPF, the
Zoho and Telnyx verification TXT records, `zmail._domainkey`, `dkim._domainkey` and `telnyx1._domainkey` (DKIM),
`_dmarc`, and the `@`, `www`, `ivy`, `privacy`, `jasper`, `office`, `crm` and `jasper-box` records.

**The old domain (Steve's call; not part of the delete list above):**
- [ ] `investment-property-management-tn.com`, MX → `webmail1.sitebuildit.com`. A leftover from an even older host
  (SiteBuildIt), not Wix or GoDaddy. Nobody is known to use an `@investment-property-management-tn.com` address.
  Deleting it means mail to that domain bounces instead of going to a server M&F doesn't control. Recommended:
  delete, after asking Dan whether anyone ever had an email address on the old domain. In Cloudflare:
  **M&F's account → Websites → investment-property-management-tn.com → DNS → Records**, the MX record, **Delete**.
  Leave its two `A` records (`@` and `www` → `192.0.2.1`, proxied): they carry the redirect.

**Check afterwards** (from midgettfite-site):
```
bash docs/stories/bridge-worker/check-live.sh
dig +short m.midgettfite.com; dig +short pop.midgettfite.com      # both print nothing
```
All lines `ok`, especially MX, SPF, DMARC, DKIM, `mail.` A and the `privacy`/`ivy`/`jasper` lines.
- **Done when:** the seven records are gone and `check-live.sh` passes.

### Steps for Steve and Dan (C, D, E, F)

**C. Finish the old domain's transfer (Dan, 1 minute; otherwise it finishes by itself by about 12/5)**
- [ ] Dan: open the email from Wix about transferring `investment-property-management-tn.com` (sent to the Wix
  account's address on or after 11/28) and click **Approve** (or "Confirm transfer").
- [ ] Steve, to confirm: `whois investment-property-management-tn.com | grep -i registrar` shows **Cloudflare**, and
  M&F's Cloudflare **Domain Registration → Manage Domains** shows it as Active.
- [ ] Steve: `curl -sI https://www.investment-property-management-tn.com/residential-property-for-rent` still
  answers `301` to `https://midgettfite.com/residential-property-for-rent`.
- **Done when:** whois shows Cloudflare and the redirect still works.

**D. Last copy of Wix data (Steve with Dan's login, or Dan, 15 minutes)**
- [ ] In the Wix dashboard for the old site: **Customers & Leads → Contacts → More Actions → Export** → all
  contacts → **CSV**.
- [ ] **Customers & Leads → Forms & Submissions** → each form → **Export** (CSV).
- [ ] Save both files in M&F's own files (the office's shared folder), **not** in a repo and not on Steve's
  computer only. Name them like `wix-contacts-2026-12.csv`.
- **Done when:** the CSVs are in M&F's files and Steve has looked once for anything else worth keeping.

**E. Point Google at midgettfite.com (Steve or the office, 20 minutes)**
- [ ] **Google Business Profile:** sign in with the Google account that manages the listing, search Google for
  "Midgett & Fite Realty", click **Edit profile → Contact → Website**, set `https://midgettfite.com`, **Save**.
  Done when the listing's Website button opens midgettfite.com.
- [ ] **Search Console:** at search.google.com/search-console, **Add property → Domain → `midgettfite.com`**.
  Google gives a TXT record; beacon adds it to the `midgettfite.com` zone (Steve's account). The site has no
  sitemap yet (`/sitemap.xml` is 404 on 11/30), so skip **Sitemaps** for now; Change of Address doesn't need one.
- [ ] Add the old domain too (**Add property → Domain → `investment-property-management-tn.com`**, its TXT record
  goes in M&F's account). Then, in the old domain's property: **Settings → Change of address** → pick
  `midgettfite.com` → **Validate & update**. Google checks the redirects (they already work).
- **Done when:** the Business Profile shows midgettfite.com and Change of Address says it's in progress.

**F. Finish with Wix (Dan, 5 minutes)**
- [ ] Now: in Wix, **Domains** (top right, under the account menu) → `midgettfite.com` (the one with the
  "problem connecting" warning) → **⋯ → Remove from Wix** (or "Remove domain"). This only removes it from Wix's
  list; the site and email are not affected. Done when Wix's domain list no longer shows it and the warning emails
  stop.
- [ ] After C is done: **Account → Billing & Payments → Payment Methods** → the card → **Remove**. (Nothing is due:
  the site plan is prepaid to 2028 with auto-renew off, and the domain will have left Wix.) Done when no card is
  on file.

## Progress, 2026-11-30 (afternoon, coordinator on beacon)
- **G done** (Steve: "merge PR 9 and delete the DNS records"). In Steve's Found by Ford Cloudflare account, zone
  `midgettfite.com`, the seven records listed under G were deleted at about 10:38 AM Central: `m` → `www42.wixdns.net`;
  `email` and `e` → `email.secureserver.net`; `pop` → `pop.secureserver.net`; `webmail` → `webmail.secureserver.net`;
  `mobilemail` and `pda` → `mobilemail-v01.prod.mesa1.secureserver.net` (all CNAME, not proxied). A full zone export was
  taken first. To put one back, add the CNAME above. Every other record is unchanged.
- **Checked:** `check-live.sh`: ALL CHECKS PASSED (site pages, old Wix addresses, MX, SPF, DMARC, DKIM, `mail.` A, privacy,
  ivy, jasper). `dig` for `m`, `pop`, `email` and `webmail` returns nothing.
- **Not done:** the old domain's MX → `webmail1.sitebuildit.com` (waits on Dan). The email asking Dan for C and F
  (approve the transfer, remove `midgettfite.com` from Wix's list) went from Steve at about 10:30 AM.
