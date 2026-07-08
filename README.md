# Mortgageport — Mortgage Health Check | Design Concept Presentation

## Project Goal
Create a **premium, agency-quality design draft** for the client's "Mortgage Health Check" campaign, to be reviewed and approved **before development begins**. This is a **design concept deliverable**, not the final buildable Jotform product/PDF/email automation.

The concept redesigns a basic Jotform landing page into a luxury, high-converting financial services experience, and extends the same visual language to an A4 client flyer and a Jotform auto-responder email.

---

## ✅ Currently Completed Features

### 1. Client Presentation Page (`index.html`)
The main deliverable — a scrollable presentation for client approval including:
- Cover / project overview
- Brand foundation section (colors extracted from the official logo)
- **Live desktop + mobile device mockups** of the landing page (embedded, interactive iframes)
- A4 flyer preview frame
- Auto-responder email preview frame
- Full **Design System**: typography, buttons, components, elevation/shadows
- **Design rationale** explaining trust, UX, branding, accessibility and conversion decisions
- Final "Ready to Approve" call-to-action section

### 2. Landing Page Design (`landing-page.html`)
A complete, fully responsive, high-fidelity landing page concept:
- Sticky header with logo, nav, phone number, CTA
- Premium hero with gradient background, floating trust cards, real consultation photography
- Trust indicator strip (ACL, Privacy, Security, BC Investment Group)
- Benefits grid (6 elevated cards)
- "Why Choose Mortgageport" section with imagery + checklist
- 6-step "How It Works" timeline
- Dark navy "What We Check" information section + summary card
- FAQ accordion (functional, JS-powered)
- Luxury floating enquiry form (First/Last Name, Email, Phone, Postcode, Loan Type, Comments)
- Professional footer
- Fully responsive (desktop / tablet / mobile breakpoints)

### 3. A4 Client Flyer (`flyer.html`)
A print-ready-styled A4 (210×297mm proportioned) flyer mockup mirroring the landing page's visual language — hero, benefits, process steps, testimonial quote, CTA block, footer with compliance line.

### 4. Auto-Responder Email (`email-autoresponder.html`)
An email client preview mockup showing the thank-you / auto-responder design — branded header, next-steps checklist, CTA button, trust icons, and compliant footer.

### 5. Shared Design System
- `css/tokens.css` — centralized design tokens (colors, gradients, shadows, radii, spacing, fonts) extracted from the **official Mortgageport logo** (navy `#0A1F3D` / orange `#F5941F` family)
- Consistent typography: **Sora** (display/headings) + **Inter** (body)
- Reusable component patterns: buttons, cards, badges, floating cards, form fields

---

## 🔗 Functional Entry Points (Pages)

| Path | Description | Parameters |
|---|---|---|
| `/index.html` | Main client presentation (start here) | none |
| `/landing-page.html` | Full interactive landing page concept | none |
| `/flyer.html` | A4 flyer design preview | none |
| `/email-autoresponder.html` | Auto-responder email design preview | none |

No backend/API/database is used — this is a fully static, front-end-only presentation. The landing page's enquiry form currently shows a **demo confirmation state** on submit (no data is persisted) since this stage is a design draft, not the final Jotform-integrated build.

---

## 🎨 Design System Summary

**Colors** (extracted from logo):
- Navy 900 `#0A1F3D`, Navy 700 `#123A6B` — trust, professionalism
- Orange 500 `#F5941F`, Orange 600 `#E48412` — action, optimism (CTAs only)
- Grey 50–400, Charcoal 700–900 — neutral structure & text
- White — spacious, premium backdrop

**Typography:** Sora (display/headings) + Inter (body) via Google Fonts
**Icons:** Font Awesome 6
**Effects:** Layered shadow system (sm/md/lg/xl), soft gradients, subtle glassmorphism on floating cards, rounded-corner luxury spacing system

---

## ⚠️ Not Yet Implemented (Next Phase — Development)

This presentation is a **design draft only**. The following are intentionally **not** built yet, pending client approval:
- Actual Jotform-native page build (importable `.zip`/template package)
- Real Jotform form field wiring, conditional logic, and validation
- Print-ready, press-checked **PDF export** of the flyer (current version is an HTML/CSS screen mockup of the A4 layout)
- Jotform auto-responder configured inside the Jotform email builder (current version is an HTML/CSS mockup only)
- Real client testimonials/photos (currently licensed stock imagery is used as placeholders)
- Final legal copy review (ACL number, credit guide, privacy policy links are placeholders)
- Analytics/tracking integration (e.g. GA4, conversion pixels)

## 📌 Recommended Next Steps
1. **Client review & sign-off** on this design concept (colors, layout, copy tone, imagery direction)
2. Confirm final approved copy from the RFP / visual design board (swap placeholder testimonial & legal details)
3. Source or approve final photography (replace stock imagery with brand-approved photos if available)
4. Once approved, rebuild:
   - Landing page as a native Jotform template package (importable)
   - Flyer as a print-ready, bleed-safe PDF (300dpi, CMYK-checked)
   - Auto-responder inside Jotform's email settings using this HTML as the template
5. QA across browsers/devices and connect the live Jotform form endpoint

---

## 🗂️ Data Models / Storage
This project uses **no database or Table API** — it is a purely static, visual design presentation. No forms submit real data in this phase.

## 🌐 Public URL
Use the **Publish tab** to deploy this presentation and share a live link with the client for approval.
