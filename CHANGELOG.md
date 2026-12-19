# Changelog

Every change to every standard in this repository, newest first. One line per
file per change, in the form `- path X.Y.Z — what changed`. Superseded rules
and artefacts are recorded here; they are never silently deleted.

## 2026-12-19

- brand/typography.md 1.0.0 — new standard (topic: typography), owner decision: headlines Almarai (Arabic) / Poppins (English), body Cairo, as on vadecom.net. `vadecom/Vadecom-os` typography aligned the same day.
- README.md 1.0.4 — repository map: typography authoritative.
- brand/logos/README.md 1.0.0 — logo standard published (topic: logo): official files only, no redraw/recolour/crop/effects, background = surface-white / surface-soft / blue-base, Light artwork on blue-base and Dark on white/soft, clear and sharp (no low-res exports), no logo on blog banners. This folder is the master; `vadecom/Vadecom-os` now keeps byte-identical copies and points here.
- README.md 1.0.3 — repository map: logos authoritative 1.0.0; logo usage removed from the undecided list.
- (cross-repo) `vadecom/Vadecom-os` aligned the same day to brand/colors.md 2.1.1: its old extended palette (`#004B93`, `#003D7A`, `#0D1B2A`, `#5A6A7A`, `#F5F7FB`, `#E4E8EF`) and "dark navy backgrounds" retired; its copy of the April 2026 PDF guide removed (archived here).

## 2026-10-28

- policy/messaging-and-qualification.md 1.0.0 — new standard (topic: messaging): ownership wording — "organized, documented digital assets" replaces "in your name / you own" (owner decision after the phrase became a slogan and confused clients); client qualification = total marketing budget ≥ USD 2,000/month (management + media + content), platform floors stated as recommendations only; instruction block for WhatsApp Business AI / Meta AI replies. Applied to vadecom.net (67 pages) and the blog (112 posts) the same day.
- README.md 1.0.2 — repository map updated with the messaging standard.

## 2026-10-19

- brand/colors.md 2.1.1 — palette brought in line with vadecom.net (live since 2026-09-25, owner-approved 2026-09-26): closed set of eight. Yellow reinstated as `yellow-cta` (CTA buttons; accent on blue-base); `green-success` added as a functional colour (ticks, pricing, comparisons) with two tints for success components; three white overlays on blue-base added. Supersedes 2.0.0.
- README.md 1.0.1 — repository map updated to brand/colors.md 2.1.1.

## 2026-09-21

- README.md 1.0.0 — repository governance: the four stability rules, status vocabulary, version policy, change procedure, AI reading order.
- brand/colors.md 2.0.0 — colour palette defined as a closed set of six tokens with per-colour rules, opacity steps of blue-base, approved pairings, and a machine-readable block. Supersedes the April 2026 PDF colour guide; yellow removed from the palette.
- brand/archive/vadecom COLOR GUIDE2.pdf — SUPERSEDED by brand/colors.md 2.0.0; moved from brand/logos/ to brand/archive/.
- brand/archive/README.md 1.0.0 — archive index and rules.
- brand/logos/README.md 0.1.0 — logo asset index (draft; logo usage rules not yet decided).
- scripts/check_standards.py — consistency check added (frontmatter, one-authority-per-topic, changelog cross-check, palette drift).
- .github/workflows/standards.yml — CI added: secret scan (gitleaks, full history) and consistency check on every push and pull request.
