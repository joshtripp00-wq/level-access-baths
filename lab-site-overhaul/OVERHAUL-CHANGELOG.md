# Level Access Baths — Full Overhaul (Dec 9, 2026)

Done while you were out. **Nothing was pushed live** — this is all in the deploy zip, waiting for your review.

---

## 1. Rebrand: navy + orange (your new logo)

- Cropped your new black/orange LAB logo and built clean transparent versions: `logo-full-navy.png` (nav), `logo-full-white.png` / `logo-full-reversed.png` (footer), plus a new navy/orange `favicon.png`.
- Rebranded the whole site from navy+gold to **navy + orange**. Gold is gone. New tokens: `--navy #141d33`, `--orange #ef5a0c` (buttons/accents), `--orange-bright #fe6403` (the logo mark), warmer neutrals. Old `--gold*` token names were remapped to orange and then renamed to `--orange*` in the HTML for cleanliness.
- Dropped the redundant "LEVEL ACCESS BATHS / LIVE WITHOUT LIMITS" text lockup next to the old monogram — the full logo already says the name, so the nav is cleaner now.
- Muted the "Builds — Coming Soon" nav pill so it stops competing with the orange CTA buttons.

## 2. The big one — killed the "AI voice"

Rewrote the customer-facing copy across the whole site to sound like a real installer wrote it, not a template. Specifically hunted down and removed:

- **The em-dash rhythm** ("X — and Y — built to Z") that's the #1 giveaway.
- **Italic cutesy accent words** in headlines ("Zero-Entry Showers, Zero *Compromises*," "Renovate Once. Stay for Decades.," "You *Deserve* Better"). Headlines are now plain and direct. (One restrained orange accent word per hero stays — that's a design choice, not the tell.)
- **The triplet cadence** ("Honest sale. Clean installation. Real follow-up.").
- Filler reassurance stacking ("— just ask," "no bait pricing," "no surprises," "without sacrificing," "built to last a lifetime," "spa-like," "elevates," "peace of mind").
- "Discover Your Perfect Shower / Tell us what matters most and we'll show you the solutions built exactly for you" type copy.

**Pages rewritten:** homepage (hero, every section, service cards, differentiator, pricing block, final CTA, quiz data), about, contact (hero + how-the-visit-works + bullets), services, pricing, all 5 service pages (heroes + shared CTA), healthcare-professionals, gallery, builds card.

**Voice now:** plain, specific, a little blunt. Real numbers ("done in a day or two," "500-plus showers," "33-inch grab bar at 45 degrees"), concrete details ("we pull the old tub, cast iron included"), no gloss.

**Left mostly alone on purpose:** the Learning Center guide pages (cost guide, aging-in-place upgrades, ADA requirements, etc.). They read as genuinely informative long-form and are an SEO asset — they don't have the salesy-hero problem.

## 3. Positioning

Kept the founder-credibility angle as the durable differentiator (seasoned installer, 500+ showers, ex-national-brand, no PE quotas/call centers/pressure) — it's true now and still works as you grow a crew and expand to other cities. Removed the "the person who quotes you installs your shower" promise, which breaks the moment you add sales staff.

## 4. Cleanup / technical

- Removed stray committed junk (`lab-site-deploy-flat_*.zip`, `lab-site-deploy-flat 4/`).
- Validated every page's inline JS with `node --check` (the lesson from the quiz-config crash) — all clean.
- No broken internal links. Favicon on every page. Titles unique.
- `estimate.html` (internal back-office tool, noindexed) left on its own dark theme intentionally.

## Still open / your call later
- True **vector logo file** when you have it — I'll regenerate crisper assets.
- Real **gallery photos** as jobs complete.
- **Google Business Profile** setup.
- If you want, a short standalone "Why we're different" section built specifically for your in-home sales team to walk customers through.
