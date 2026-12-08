# How We Made Travroidd

**Travroidd** ([travroidd.in](https://www.travroidd.in)) is a full-stack Indian holiday planning, group tour pricing, and instant e-ticket platform. Below is the technical retrospective covering its design tokens, consolidated serverless gateway architecture, motion physics, responsive hardening, and real production bugs resolved during iterative engineering passes.

---

## 1. Tech Stack & Build Pipeline

| Layer | Technologies Used | Purpose |
| :--- | :--- | :--- |
| **Frontend Runtime** | React 19 (`^19.3`), TypeScript (`~6.0`), React Router (`^7.18`) | Component architecture, strict typing, route-level lazy code splitting |
| **Styling & UI** | Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React, Sonner | Utility-first layout tokens, crisp SVG iconography, non-blocking toasts |
| **Build Tooling** | Vite 8 (`^8.3`), CSS Code Splitting, Manual Vendor Chunks | Isolates `vendor-react`, `vendor-router`, `vendor-supabase`, `vendor-icons` |
| **API & Runtime Parity** | Express 5 (`^5.3`) + 4 Consolidated Vercel Functions | Shared modular handlers usable locally, in Docker/Kubernetes, or on Vercel Hobby |
| **Database & Auth** | PostgreSQL with Row-Level Security (RLS), Stored RPCs, OAuth/JWT | Atomic seat locks, passenger roster persistence, role-based Admin guards |
| **Payments & Printing** | Razorpay HMAC-SHA256 + HTML5 Canvas + CSS `@media print` Portal | Cryptographic checkout verification, 1080×1350 PNG tickets, A4 PDF vouchers |
| **Verification** | Puppeteer E2E, `oxlint`, Custom Security & Overflow Audits | 9 automated suites covering `320px–2560px` viewports and 38 security invariants |

---

## 2. Visual System & Brand Color Tokens

Instead of scattering ad-hoc hex colors across components, Travroidd centralizes its brand palette inside `src/index.css` around deep oceanic navy and vibrant royal blue surfaces paired with slate neutrals:

| Token | Value | Role in UI |
| :--- | :--- | :--- |
| `--color-primary` | `#0B5ED7` | Royal Blue primary CTAs, active tabs, takeoff/share ticket accents |
| `--color-navy` | `#0A2A66` | Executive headings, trust strips, deep card frames |
| **Deep Navy Header/Footer** | `#0A2240` → `#0B2E63` → `#0A2557` | Dark architectural headers, ticket top bands, footer depth |
| `--color-secondary` | `#F0F6FF` | Soft sky tint for inset panels and fare breakdowns |
| `--color-accent` | `#EAF3FF` | Subtle interactive hover wash & pill containers |
| `--color-body-text` | `#0B2447` | High-contrast ink navy typography on light surfaces |
| `--color-muted-foreground` | `#5F7089` | Secondary captions, timestamps, and metadata labels |
| `--color-whatsapp` | `#25D366` | Concierge quick-connect button contrast |

Typography pairs **Inter** and **Poppins** for executive UI legibility with **Kaushan Script** and **Caveat Brush** reserved strictly for selective travel accent flourishes.

---

## 3. Data, Routing & Serverless Gateway Architecture

### Consolidated 4-Function Vercel Hobby Gateway
Serverless hobby deployments enforce a strict ceiling of **12 API functions** per deployment. Rather than duplicating server code or stripping API capabilities, Travroidd routes all 20+ domain handlers through **4 unified entrypoints**:

1. `/api/bookings` — Price quotes, availability checks, booking creation, ticket + phone guest actions, cancellation, and rescheduling.
2. `/api/payments` — Razorpay order creation, constant-time HMAC signature verification, and ledger updates.
3. `/api/admin` — Role-protected itinerary edits, enquiry moderation, and batch seat overrides.
4. `/api/maintenance` — Operational health and maintenance gating.

Inside the shared `apiGateway` layer:
- **Route-Group Rate Limiting:** Distinct quotas protect `auth`, `admin`, `payment`, `lookup`, `action`, `enquiry`, and `bookingCreate` traffic.
- **Resilience Primitives:** `CircuitBreaker`, `TtlCache`, and `X-Request-Id` attribution wrap upstream requests cleanly while keeping identical local execution on `Express 5`.
- **Fail-Closed Environment Isolation:** Missing critical runtime configuration renders a clean `ConfigurationErrorScreen` instead of exposing stack traces or falling back to unsafe defaults.

### Frontend Code-Splitting
In `src/App.tsx`, only the homepage `/` loads eagerly. Destination detail views, Budget Trip Planners, My Account subpages, My Bookings, and `/admin` routes use `React.lazy` behind a height-matched `PageFallback` skeleton to minimize Cumulative Layout Shift (CLS).

---

## 4. Motion, E-Tickets & UI Craft

### Scroll-Driven 3-Phase Flight Companion
Instead of a static decorative divider, `FlightCompanion.tsx` computes viewport bounds (`getFlightBounds(width, height)`) from `320px` to `2560px` and maps vertical scroll progress `t ∈ [0, 1]` through three continuous geometric phases:
- **Takeoff (`0.00 → 0.24`):** Smooth cubic climb out of the origin margin.
- **Cruise & Clockwise Banking (`0.24 → 0.68`):** Sweeping elliptical arc with organic sinusoidal roll/bank perception.
- **Glideslope Flare & Runway Rollout (`0.68 → 1.00`):** Decelerating descent tapering cleanly onto the destination runway with analytical tangent pitch (`atan2(dy, dx)`).

### Compact Account Concierge & Two-Stub Boarding Passes
- **Account Hub Refactor:** Oversized multi-stop gradient hero banners and repetitive status pills (`Verified Traveller`, `Account Synced`, `❤️ email`) were replaced with compact `#FFFFFF` executive headers over a subtle `#F8FAFC` canvas, clean topic-only `>` navigation rows, and a 3-language switcher (**English**, **Tamil**, **Hindi**).
- **Perforated Boarding-Pass Cards:** `/my-bookings` presents essential summary metadata upfront (`Destination`, `Booking ID`, `Date`, `Guests`, and a single lifecycle status pill), revealing full passenger manifests and payment splits only on clicking **`View Details`**. Each right stub features clean Takeoff (**Share**) and Landing (**Download**) actions.
- **Zero-Dependency 1080×1350 PNG Ticket Share:** Clicking **Share** renders a 2× retina HTML5 `<canvas>` boarding pass locally—complete with circular punch-out notches, masked guest phone number, and deterministic barcode—directly into a shareable `PNG File`.

---

## 5. Security, Pricing & Validation Invariants

- **Strict Integer Paise Arithmetic:** `_bookingEngine.js` converts every base tariff, discount slab, and advance split into integer **paise** (`rupees * 100`) before summing, preventing JavaScript IEEE-754 floating-point drift.
- **Age & Institutional Tour Rules:** Automatically classifies passengers into `adult` (`≥ 12` at 100%), `child` (`3–11` at 70% default), and `infant` (`0–2` free unless flat institutional rate applies), plus **College IV (30% off)**, **School Tour (40% off)**, volume slabs (**5% / 8% / 10%** for `4+` / `8+` / `16+` seats), and mandatory **100% upfront payment within 7 days** of departure.
- **Razorpay HMAC & Atomic DB Transition:** Payment capture verifies `HMAC-SHA256(order_id | payment_id)` using constant-time comparison before triggering PostgreSQL stored function `fn_process_payment_inventory_transition` so inventory decrements only once per confirmed payment.
- **Asia/Kolkata (`IST`) Expiry & RBAC:** Server handlers evaluate trip dates against `IST` calendar midnight—blocking edits or cancellations with `"Trip has expired"` on past trips—and verify Admin endpoints against both JWT `app_metadata.role` and server-side allowlists.

---

## 6. Performance & Responsive Verification

- **Immutable Caching:** `vercel.json` serves `/assets/*` and `/fonts/*` with long-lived `immutable` cache headers alongside `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, and a locked-down CSP (`frame-ancestors 'self'`).
- **Automated Audit Discipline:** Every major iteration passes 9 automated test suites covering deep security (38 checks), 10-pillar site health (20 checks), account/family/i18n coverage (61 checks), global cross-page sync (32 checks), ticket expiry & actions (27 checks), motion trajectories (38 checks), A4 voucher print CSS isolation, XML sitemap & JSON-LD SEO (28 checks), and a `200`-checkpoint responsive overflow scan from `320×568` to `2560×1440`.

---

## 7. Real Problems Solved During Development

| Symptom / Failure Mode | Root Cause | Production Fix Implemented |
| :--- | :--- | :--- |
| **Mobile Browser Toolbar Gap in Slide-Out Drawer** | Mobile Chrome/Safari dynamic URL bars shift `100vh`, letting underlying page content peek or scroll behind the menu. | Pinned `Navbar.tsx` drawer with `fixed top-0 bottom-0 h-[100dvh] flex flex-col overflow-hidden`, `overscroll-contain` inner scroll region, `touch-none` backdrop, and dual `html` + `body` overflow locks. |
| **30s Share Hang on Headless / Windows Browsers** | Treating every `navigator.share()` promise rejection as failure caused stalls or swallowed genuine errors when desktop browsers threw `AbortError: Share failed`. | Separated explicit user `"cancel"` detection from OS/headless `AbortError` failures in `MyBookingsPage.tsx` and fell back immediately to auto-downloading the generated `1080×1350` PNG E-Ticket. |
| **CI Pricing Security Test (`Test 28`) Failed Without `.env`** | Backend price route initialized a remote client unconditionally even when CI lacked cloud credentials, preventing fallback catalog pricing from overriding tampered client amounts. | Guarded remote client instantiation behind trimmed env validation so unconfigured/offline environments deterministically enforce catalog seed prices (`Manali > ₹1,000`). |
| **A4 PDF Voucher Background Bleed** | Printing from inside React's main DOM tree inherited dark headers, floating concierges, and fixed navbars across page breaks. | Portaled print markup to `#voucher-portal-wrapper`, added `@media print` `body.has-printable-voucher #root { display: none }`, and set `break-inside: avoid` on `.voucher-section-card`. |
| **Horizontal Overflow on `320px` Filter Bars** | Horizontal flex filter strips with `overflow-x-auto` forced subtle document widening on narrow `320px–375px` viewports. | Converted gallery and budget filter ribbons to `flex-wrap justify-center` + root `overflow-x: clip`, achieving `200/200` `0px` horizontal overflow across `320px–2560px`. |
| **Cross-Timezone Travel Date Off-by-One Shift** | Parsing `YYYY-MM-DD` dates with `new Date(isoString)` interpreted UTC midnight as the previous evening in negative offsets or shifted IST cutoffs. | Parsed integer `year/month/day` components directly into local calendar comparisons on the client and standardized `Asia/Kolkata` (`IST`) date cutoffs on the API. |
