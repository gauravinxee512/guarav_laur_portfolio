# What to change before publishing

Everything you need to edit is marked with `<!-- EDIT: ... -->` in `index.html`.
Search the file for **EDIT** (Ctrl+F) to jump to each spot.

---

## 1. Must change (site looks unfinished without these)

| # | What | Where | What to do |
|---|------|-------|-----------|
| 1 | **Email** | `index.html` → Contact section | Replace `your.email@example.com` in **both** places (the `mailto:` link and the visible text). |
| 2 | **LinkedIn** | `index.html` → Contact section | Replace `YOUR-LINKEDIN-ID` (2 places). |
| 3 | **Phone** | `index.html` → Contact section | Replace `+910000000000` and `+91 00000 00000`, **or delete that whole `<a class="contact-card" href="tel:...">` block** if you don't want your number public (recommended: keep email only; recruiters will find your number on the resume). |
| 4 | **Resume PDF** | `assets/docs/` | Save your resume as exactly `Gaurav_Laur_Resume.pdf` in that folder. It's linked from 3 buttons. Different file name → update all 3 `href="assets/docs/...pdf"` links. |
| 5 | **Profile photo** | `assets/img/` | Save as exactly `profile.jpg`. Square, ~600×600 px, under 200 KB, plain background, formal shirt. If missing, the site shows "GL" initials — that's fine too. |

## 2. Verify (facts I could not confirm from your data)

Your three ChatGPT exports disagree on some points. Fix these so nothing on the site contradicts your resume or a background check.

| Item | Currently on site | Action |
|------|------------------|--------|
| DELDSL dates | `~2 years · until 2026` | Replace with exact months, e.g. `Jun 2024 – Apr 2026`. |
| DELDSL legal name | `DELDSL` | One export said "Teldesel International". Use the name on your experience letter. |
| DELDSL job title | `Network Engineer (NOC)` | Match your offer/relieving letter (NOC Engineer / L2 Network Engineer?). |
| Inxee joining date | `May 2026` | One export mentioned 1 March 2026. Use the date on your offer letter. |
| **Certifications** | CCNA / CCNP / CCIE listed as **Training · Network Bulls** | If you passed the Cisco exams, change `Training · Network Bulls` to `Certified · 2025` and add the Credly / Cisco verification link. If you didn't, leave as is — **never list an uncleared exam as "Certified"**; HR verifies these. |
| Stats in hero | 2.5+ yrs, 400+ devices, 2,000+ customers, ~300 in Zabbix | Keep only numbers you can defend in an interview. Update "2.5+" as time passes. |
| OSPF / BGP chips | In Networking skills | Remove any protocol you haven't actually configured. |
| Project claims | 6 project cards | Remove any project you can't explain end-to-end in an interview (e.g. NOC portal — confirm it was built/deployed, not only designed). |

**Deliberately left out** (don't add back): salary/CTC, company internal IPs and configs, client/project internals beyond names already public, the Karamveer Singh Chahar resume data (different person), laptop specs, gym/health details.

## 3. Optional improvements

**Project links.** Each project card has `href="#"`. While it's `#`, the "View details" link is hidden automatically. When you publish a write-up or GitHub repo for a project, put its URL in `href`:
```html
<a class="project-link" href="https://github.com/gauravlaur/ha-mysql-keepalived" data-link target="_blank" rel="noopener">GitHub →</a>
```
Best ROI: create a public repo for the **HA MySQL + Keepalived** lab with a topology diagram, `keepalived.conf` (lab IPs only), failover test output and screenshots. One documented project beats ten chips.

**Make sure `gauravlaur/automation_pubx` is public and has a README** — the site links to it. A private or empty repo looks worse than no link.

**Link-preview image** (what LinkedIn/WhatsApp show when the URL is shared): make a 1200×630 PNG with your name and title, save as `assets/img/og-cover.png`, then in `<head>` change:
```html
<meta property="og:image" content="https://YOUR-LIVE-URL/assets/img/og-cover.png">
<meta property="og:url" content="https://YOUR-LIVE-URL/">
```

**Colors.** Top of `assets/css/style.css`, `:root` block. `--accent` is the blue, `--bg` the background.

**Add a project** — copy one `<article class="project"> ... </article>` block and edit it.

**Add a job** — copy one `<article class="job"> ... </article>` block; newest job goes first.

**Hero tagline** — the paragraph under your name (`class="hero-sub"`).

**Availability badge** — "Open to senior network / infrastructure roles" under the photo. Remove the `status-card` div if your current employer might see the site.

---

## 4. Test on your laptop

No install needed: double-click `index.html`. For the most accurate test (same as a real server):

```bash
cd portfolio
python3 -m http.server 8000
# open http://localhost:8000
```
Check:
- [ ] Every "Resume" button downloads the PDF
- [ ] Photo shows (or GL initials)
- [ ] Email link opens your mail app with the right address
- [ ] LinkedIn / GitHub links open the right profiles
- [ ] Mobile view: browser DevTools (F12) → phone icon (Ctrl+Shift+M); the ☰ menu works
- [ ] No `YOUR-`, `example.com` or `00000` left: `grep -n "YOUR-\|example.com\|00000" index.html` → should print nothing

## 5. Publish

### Option A — GitHub Pages (free URL: `https://gauravlaur.github.io`)
1. GitHub → New repository → name it exactly **`gauravlaur.github.io`** → Public → Create.
2. "uploading an existing file" → drag the **contents** of the `portfolio` folder (`index.html`, `404.html`, `robots.txt`, `assets/`), not the folder itself → Commit.
3. Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
4. After 1–2 minutes the site is live at `https://gauravlaur.github.io`.

Verify: `index.html` must be at the repo root. If you see a 404 or the README, it's in a subfolder.

### Option B — Cloudflare Pages (free URL: `https://<name>.pages.dev`)
- **Direct upload (simplest):** dash.cloudflare.com → Workers & Pages → Create → Pages → *Upload assets* → project name `gauravlaur` → drag the `portfolio` folder → Deploy. Live at `https://gauravlaur.pages.dev`.
- **Connected to GitHub (auto-updates on every commit):** Create → Pages → *Connect to Git* → choose the repo → Framework preset **None**, build command **empty**, output directory **`/`** → Deploy.

### Custom domain (optional, ~₹800–1,000/yr)
A domain like `gauravlaur.in` looks most professional on a resume. Buy it (Cloudflare Registrar sells at cost), then Cloudflare Pages → your project → Custom domains → add it. HTTPS is automatic.

### Which URL goes on the resume
Use the shortest one, without `https://`: `gauravlaur.github.io` or `gauravlaur.in`. Put it in the header next to email and LinkedIn.

## 6. Tracking who visits (HR / agencies)

A static site can't tell you *which* recruiter visited — no portfolio can without a login. What you can get is visit counts, dates, cities and referrers (e.g. linkedin.com):

- **Cloudflare Web Analytics** (free, no cookie banner needed): Cloudflare dashboard → Analytics & Logs → Web Analytics → Add site. On Cloudflare Pages you can just toggle it on under the project's *Metrics* tab. On GitHub Pages, paste the `<script>` snippet it gives you just before `</body>` in `index.html`.
- **Per-channel tracking trick:** add a query tag to the URL you share, e.g. `gauravlaur.github.io/?src=naukri` on Naukri and `?src=linkedin` on LinkedIn. Analytics shows which source brought visits.
