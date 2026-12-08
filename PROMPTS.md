# AI Prompt Engineering Blueprint

Building **Travroidd** across architecture, security hardening, multilingual UI polish, and mobile ticket generation required structured, boundary-driven prompts rather than generic one-shot generation. Below is the ordered prompt progression that shaped the platform.

---

## Prompt 1 — Architectural & Brand Foundation Brief

> **Goal:** Establish stack parity, strict brand tokens, and route layout before generating UI components.

```text
Act as a principal full-stack engineer building Travroidd — "Your Travel Partner", an All-India tour booking and travel concierge web app.

Brand & Visual System:
- Primary palette: Royal Blue (#0B5ED7), Deep Navy (#0A2240 / #0A2A66), Soft Sky Ice (#EEF4FF / #EAF3FF), clean #FFFFFF cards on #F8FAFC canvas.
- Fonts: Poppins/Inter for executive legibility; selective travel accents only.
- Enforce global 0px horizontal overflow across 320px–2560px viewports (`overflow-x: clip`).

Architecture Requirements:
- Frontend: React 19, TypeScript, Vite 8 (`vendor-*` manualChunks + route-level React.lazy).
- Backend: Express 5 local server + Vercel serverless compatibility consolidating 20+ domain handlers behind 4 top-level `/api/*` gateways (`bookings`, `payments`, `admin`, `maintenance`).
- Security: Strict server-side pricing in integer paise, fail-closed missing-config screens, CORS allowlist, and role-based Admin guards.
- Produce a clean project scaffold and route map first without leaking environment secrets.
```

---

## Prompt 2 — Authoritative Paise Pricing & Payment Integrity

> **Goal:** Guarantee zero-trust price computation, seat-lock concurrency, and CI fallback parity.

```text
Implement the server-side booking and payment verification engine for Travroidd (`_bookingEngine.js`, pricing handler, and Razorpay verification):

1. Compute every fare strictly in integer paise (`Math.round(rupees * 100)`), converting back to rupees only at API serialization.
2. Never trust client-submitted prices: resolve base rates from live destination records when configured, or fall back deterministically to the official catalog rates (for offline CI/headless verification) whenever database credentials are absent.
3. Implement passenger classification (`adult >= 12`, `child 3..11` at 70% default, `infant 0..2` free unless institutional flat pricing), College IV (30% discount), School Tour (40% discount), group volume slabs (5%/8%/10%), and mandatory 100% payment when departure is <= 7 days away.
4. Verify Razorpay checkout signatures with constant-time HMAC-SHA256 before executing atomic database RPC `fn_process_payment_inventory_transition`.
5. Enforce Asia/Kolkata (`IST`) date cutoffs so rescheduling or cancelling past trips returns "Trip has expired".
```

---

## Prompt 3 — Scroll-Driven Flight Companion & Interactive Planning

> **Goal:** Add signature spatial travel motion without sacrificing mobile CPU budgets or layout stability.

```text
Design `<FlightCompanion />` using pure SVG + requestAnimationFrame / passive scroll mapping without external animation bloat:

1. Calibrate dynamic flight bounds via `getFlightBounds(viewportWidth, viewportHeight)` across 320px–2560px viewports.
2. Route progress `t` (0.0 -> 1.0) through three continuous segments:
   - Takeoff (`0.00 -> 0.24`): smooth climb curve
   - Cruise (`0.24 -> 0.68`): gentle clockwise banking sweep
   - Landing (`0.68 -> 1.00`): decelerating glideslope flare onto the footer runway
3. Compute analytical forward vector pitch (`atan2(dy, dx)`) so the aircraft nose follows the curve naturally.
4. Respect `prefers-reduced-motion` and ensure zero horizontal overflow regardless of banking amplitude.
```

---

## Prompt 4 — Compact Executive Account Hub & EN / TA / HI Localization

> **Goal:** Strip decorative bloat, unify hierarchy, and wire full-site multilingual coverage cleanly.

```text
Refactor `AccountSubpageShell.tsx`, `MyAccountPage.tsx`, Wishlist, Cart, Passengers, and Preferences:

1. Replace oversized multi-stop gradient hero banners and repetitive status pills (`Verified Traveller`, `Account Synced`, `❤️ email`) with a compact executive white header (`py-4 sm:py-5`, crisp `<- Back` action, concise subtitle).
2. Keep `/my-account` hub rows clean with topic-only `>` navigation links and tap-to-expand passenger details on `/my-account/passengers`.
3. Wire `LanguageContext` (`en`, `ta`, `hi`) across every navbar label, account tile, booking filter, modal control, and empty state with zero untranslated fallback keys and zero internal infrastructure jargon (`Supabase`, `Vercel`, `Database`, `Hosting`).
```

---

## Prompt 5 — Two-Stub Boarding-Pass Tickets & Retina Canvas PNG Share

> **Goal:** Transform `/my-bookings` into compact boarding-pass tickets with instant WhatsApp-ready PNG sharing.

```text
Redesign each booking card on `/my-bookings` into a two-stub perforated Travroidd Boarding Pass (`#0A2240` Deep Navy + `#0B5ED7` Royal Blue + `#EEF4FF` Sky tint):

1. Left Main Section: Destination title, single status pill (`Confirmed`, `Pending`, `Cancelled`, or `Trip has expired`), monospace `TRV-YYYYMMDD-XXXX` booking code with 1-click copy, Travel Date, Guest Count, and `View Details` toggle revealing financial breakdown & passenger manifest.
2. Right Action Stub: Clean vertical dashed tear divider with brand-colored Airplane Takeoff (`Share`) and Airplane Landing (`Download`) SVG buttons.
3. Build `generateTicketShareImage(booking, options)` using pure HTML5 `<canvas>` at `1080x1350` resolution: draw semicircular ticket punch-out notches, gradient header (`Travroidd` + `Your Travel Partner`), route summary grid, masked guest phone privacy, and deterministic barcode into a shareable `File`.
4. Share via Web Share Level 2 (`navigator.canShare({ files })`), catching OS/desktop share aborts cleanly and falling back to automatic PNG download.
```

---

## Prompt 6 — Mobile `100dvh` Lock, SEO Identity & 9-Suite Audit Gate

> **Goal:** Guarantee rock-solid mobile drawers, accurate Google brand metadata, and full regression proof.

```text
Run final production polish across navigation, SEO, and automated verification:

1. Pin the mobile navigation drawer to `100dvh` with `flex flex-col overflow-hidden`, `overscroll-contain` link list, `touch-none` scrim, dual `html`/`body` overflow lock, and smooth finger-follow swipe-to-dismiss (`> 10px` threshold, horizontal slope ratio `> 1.35`, velocity `>= 0.32`).
2. Update homepage SEO `<title>` to `Travroidd — Your Travel Partner`, set `og:site_name="Travroidd"`, concise non-truncated meta description, and schema.org JSON-LD sitelink markup.
3. Verify the finished build with security, 10-pillar health, responsive `320px–2560px` zero-overflow, i18n, ticket-expiry, voucher print portal, and live deployment checks before releasing.
```
