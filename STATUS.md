# Website status

Version: 0.2.2 · 2027-01-02 (Taiwan)

## Implemented
- Single-page responsive academic portfolio in research studio style C.
- Compact name; navy/teal hero with original inline SVG knowledge network.
- Research themes, selected teaching tools, selected publications, biography, education/employment, technology timeline, lab and contact.
- Mobile menu, keyboard focus, skip link, reduced-motion support.
- Main site: https://bagilu.github.io/cmlin/

## Sources
- https://sites.google.com/view/chunminlin/bio
- https://tcu.elsevierpure.com/zh/persons/chun-min-lin/
- https://tcu.elsevierpure.com/en/persons/chun-min-lin/

## Editorial decisions / follow-up
- No private draft feature yet.
- Uncertain early faculty rank is omitted; teaching institutions and dates retained.
- Conflicting conference dates and incomplete 2026 author entry not reproduced.
- ESP paper displayed by 2025 online publication year; journal volume retained.
- Pure biomedical media entry not imported pending owner confirmation.
- Selected publications only; complete source bibliography remains linked.
- Chinese-first initial version with English identity, abstract and labels. Full bilingual site not yet implemented.
- Project covers are abstract graphics, not screenshots.

## Validation
- HTML parsed; unique IDs; all in-page links resolve.
- P102, P124, P125 project destinations returned HTTP 200.
- Browser visual and mobile interaction verification pending runtime browser availability at initial push.

## 0.1.1 — Compact layout
- Reduced desktop section padding 78px → 44px and mobile 52px → 32px.
- Body line height 1.8 → 1.6; tightened headings, paragraphs, publication rows and timeline spacing.
- Reduced header, hero, project cover and card heights/padding; preserved font sizes, content and links.
- Static verification: all replacement targets matched; page content and scripts preserved except two inline spacing values. Browser visual verification remains pending.

## 0.2.0 — Two selectable styles
- Style 1 preserves compact navy/teal research studio design; remains first-visit default.
- Style 2 is a white/gray/blue academic text layout inspired by Sarah Wiegreffe; modest name, no large hero art or project covers, compact lists and typography.
- Same content, anchors and links for both styles. No fabricated updates or portraits.
- Discreet footer buttons 1 / 2 with keyboard focus and aria-pressed state.
- localStorage cmlin-style remembers choice. Storage failures do not block switching.
- ?style=1 or ?style=2 overrides stored preference for preview; manual selection removes override without navigation.
- Early head script applies theme before content renders.
- Validated default, saved choice, URL override, invalid value, denied storage, both switching directions, aria-pressed, JS parsing, unique IDs and in-page links.
- Visual browser verification remains pending environment support.

## 0.2.1 — Official faculty portrait
- Added assets/chun-min-lin.jpg, original 607x800 JPEG, from https://bm.tcu.edu.tw/wp-content/uploads/2026/11/member-486.jpg.
- Source faculty listing https://bm.tcu.edu.tw/members/#fulltime identifies image as 林俊銘.
- Portrait appears beside homepage introduction in both styles, with smaller sizes on mobile. Original aspect ratio and photo pixels preserved; no image synthesis or retouching.
- Replaced abstract hero SVG with actual portrait. Theme switch and shared content retained.
- Other faculty metadata not changed by this photo-only request.

## 0.2.2 — Alternating topic backgrounds
- All main sections alternate white / pale background: research white, projects pale, publications white, about pale, lab white, contact pale.
- Style 1 tint #edf4f5; style 2 tint #eef3f7. Full-width backgrounds make topic boundaries visible without adding vertical spacing.
- Lab text and borders adapted to light background. Style 2 project rows remain transparent to show their section tint.
- Verified CSS-only change; content, portrait, navigation and switching scripts unchanged.
