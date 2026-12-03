# What's needed from the organizer — Alpenglow Family Escapes launch

Last updated: 2026-12-03. This list is not published on the website (it's in `internal/`), but anyone
who can read the GitHub repository can see it.

The site itself is finished. It can only go live and collect real responses once the
**"Before launch"** items below are done. Everything under **"Before taking money"** can wait until
the interest list shows enough demand.

---

## Before launch (required)

### 1. Turn on GitHub Pages  ⏱ 2 min
This project now lives in its own repository, `mralexanderlin/alpenglow-escapes`, which is
**private**. GitHub Pages on a private repository needs a paid plan (GitHub Pro, about US$4/month).
- **With GitHub Pro (recommended):** go to Settings → Pages → Source: *Deploy from a branch*, Branch:
  `main`, folder `/ (root)`, then Save. The site appears at
  https://mralexanderlin.github.io/alpenglow-escapes/ and the planning files stay private.
- **Free option:** go to Settings → General → Danger Zone → *Change visibility* → Public, then turn on
  Pages as above. The website still hides `internal/`, `server/` and `integrations/`, but anyone on
  GitHub could read the costs, the margin target, the lead-scoring rules and this list.

### 1b. Add a contact email  ⏱ 5 min
The site no longer mentions Kingsmen. The privacy notice must name a contact, so set up a monitored
address (for example a free Gmail such as `alpenglowescapes@…`) and put it in `config.js` →
`organizer.contactEmail`. Until then, the page says "our contact email (being set up)".

### 1c. Take the old copy off withkingsmen.com
The previous version is still live at `withkingsmen.com/sunpeaks/`. Branch
`claude/sun-peaks-waitlist-site-ou7ka3` in the withkingsmen repository removes it; merge that into
`main` to take it down.

### 2. Connect the form to a Google Sheet  ⏱ ~10 min
The form refuses to "save" until this is done. On the live site it shows an honest
"not accepting responses yet" message.
Follow `integrations/google-apps-script/README.md`:
1. Create a private Google Sheet.
2. Paste in `Code.gs` and run `setup`.
3. Deploy it as a web app.
4. Paste the `/exec` URL into `waitlist.endpoint` in `config.js`.
5. Send a test submission.

Send me the URL and I'll add it and test the form end to end.

### 3. Approve the travel-date options  ⏱ 5 min
The form offers these windows in `config.js` → `trip.dateOptions`:
- Late January 2027
- BC Family Day long weekend (Feb 13–15, 2027)
- Another February 2027 weekend
- Spring break, March 2027
- Holiday season 2027/28
- Other

Remove any window you couldn't realistically source.

### 4. Confirm the published price assumptions  ⏱ 10 min
The site shows **$799 per participant ($3,196 for a family of four)**. That price meets the 20%
margin only under these assumptions, all still estimates:

| Assumption | Current value | If it's wrong |
|---|---|---|
| Group mix | 2 families of 5 + 5 families of 4 (avg 4.29 people per unit) | If every family is 4 people, the margin falls to 15.3%. The engine adds a supplement for families of 1–3, but not for families of 4. |
| Accommodation | $450 per unit per night, up to 6 people per unit, taxes included | If it's 10% higher, the price needs to be $849. |
| Charter | $7,000 return allowance | At $9,000 the price needs to be $899. |
| Coordinator lodging | **Not costed** (`staffUnits: 0`) | Add one unit, or say where the coordinator stays. |
| Admin + risk allowance | $1,000 + $1,500 | — |

Edit `internal/pricing/assumptions.json`, or use the local admin dashboard, then run
`npm run build:pricing`. The build refuses to publish any price below the 20% margin.

### 5. Whistler lift-ticket prices
I couldn't verify them on the official site, so the comparison table says "check current resort
pricing". You can leave it that way, or send me the current numbers from whistlerblackcomb.com.
All the other ticket prices were checked on 2026-12-03. Re-check them before launch if more than a
few weeks have passed.

### 6. Publish changes
GitHub Pages serves `main` from the repository root. Changes pushed to `main` go live within about a
minute.

---

## Nice to have
- **Grouse Mountain photo:** it's a late-season shot with less snow. Swap it if you'd like.
- **Analytics:** set `analytics.plausibleDomain` (cookieless) or `ga4MeasurementId` in
  `config.js`. If you use GA4, check that the privacy page still matches.

## Before taking any booking, deposit or payment
These steps aren't needed for the interest list. Work through
`internal/docs/LEGAL-PRELAUNCH-CHECKLIST.md`:
- Consumer Protection BC travel-licence question
- a licensed charter operator
- insurance
- supplier contracts
- participant terms
- GST/PST advice

## Running the campaign
- **Responses** land in the Sheet. The **Summary** tab shows totals.
- For lead tiers and CSV export, open the admin dashboard locally (`npm run dev` → `/admin/`) and
  load a CSV exported from the Sheet.
- Promotional emails go **only** to people who ticked the marketing box. Trip-status updates can go
  to everyone who asked to hear about this trip.
