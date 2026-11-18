# Wingspan Opportunity Foundation website

Static one-page site for Wingspan Opportunity Foundation Inc., hosted on GitHub Pages at wingspanopportunity.org (domain registered at Squarespace).

## Files
- `index.html` is the whole site: HTML, CSS, and the small form script. Edit it directly.
- `assets/` holds logos, favicons, and `social-card.png` (the link preview image).
- `CNAME`, `robots.txt`, `sitemap.xml` support the custom domain and Google indexing. Do not delete them.
- The brand kit and brand guide live OUTSIDE this folder on purpose. This repo is public, so never copy brand guides, policies, budgets, or internal documents into it.

## Brand rules (from the approved brand kit)
- Colors: Deep Ink #22312F, Warm Cream #FAF7F0, Forest #244B42, Sage #A8BCAE, Mist #E9EEE8, Clay #B76B36 (Clay for large accents and rules only, never small text).
- Type: Fraunces Semibold for headlines, Atkinson Hyperlegible for everything else.
- Logos: approved files only, in Deep Ink, white, or cream. No recoloring, stretching, rotation, or effects. Primary horizontal logo at least 220px wide. Rising Wing for everyday use and favicons; Engraved Wing only as an editorial accent.
- Never use Sage or Mist as text on Cream.

## Content rules (non-negotiable)
- Always use the exact legal name "Wingspan Opportunity Foundation Inc." (no comma before Inc.).
- No em dashes anywhere on the site.
- Say "donors" or "funders", never "investors".
- Tax status: until the IRS Form 1023 is FILED, the site says "We are preparing our application to the IRS for recognition as a 501(c)(3) public charity." After filing, it may say "our 501(c)(3) application is pending." Never say "tax-deductible" or "a 501(c)(3) organization" until the IRS determination letter arrives.
- No Donate button or payment links until the Wingspan bank account is open.
- Do not mention The Nest or any specific school as a partner.
- Never publish invented numbers, testimonials, partner schools, or impact figures. Only verified facts.
- No identifiable photos of children without documented written consent.
- Scholarship facts must match the board-approved Scholarship Policy: need scored by an objective tool before school choice, awards of 10% to 80% of tuition, award travels with the child to any eligible school, paid directly to schools one year at a time, one appeal within 30 days, no school's families get priority.

## Forms
- Both sign-up forms post to Formspree. Each `<form>` has a `data-endpoint` attribute. Paste the Formspree URL there (for example `https://formspree.io/f/abc123`). Empty means the form shows a "not connected yet" message.
- Keep the forms minimal. Do not add fields for income, financial details, or children's names.

## Before publishing any change
1. Open `index.html` in a browser and check it at desktop and phone width.
2. Search the file for an em dash, "investor", and "tax-deductible" and fix any hits (the FAQ question "Are donations tax-deductible?" is allowed; its answer must not claim deductibility).
3. Commit with a short message and push to the main branch. GitHub Pages updates in a minute or two.
