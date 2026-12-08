<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0B5ED7,50:0A2A66,100:0A2240&height=230&section=header&text=Travroidd&fontSize=62&fontColor=FFFFFF&fontAlignY=38&desc=Your%20Travel%20Partner%20-%20All-India%20Holiday%20Concierge%20%26%20Booking%20Platform&descSize=18&descAlignY=62&animation=fadeIn"
    alt="Travroidd — Your Travel Partner"
    width="100%"
  />

  <a href="https://www.travroidd.in">
    <img
      src="https://readme-typing-svg.herokuapp.com?font=Poppins&weight=600&size=20&duration=3200&pause=900&color=0B5ED7&center=true&vCenter=true&width=820&lines=Authoritative+Paise+Pricing+%26+Razorpay+HMAC+Checkout;Perforated+Two-Stub+E-Tickets+%26+Retina+Canvas+PNG+Share;Scroll-Driven+3-Phase+Parametric+Flight+Companion;English%2C+Tamil+%26+Hindi+Switch+with+0px+Mobile+Overflow"
      alt="Travroidd Technical Highlights"
    />
  </a>

  <p>
    <a href="https://www.travroidd.in">
      <img src="https://img.shields.io/badge/LIVE%20PLATFORM-www.travroidd.in-0B5ED7?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Platform" />
    </a>
    <img src="https://img.shields.io/badge/React%2019-19.3-0A2240?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-6.0-0B5ED7?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-8.3-0A2A66?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite 8" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-v4.3-0B5ED7?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
    <img src="https://img.shields.io/badge/Express-5.3-0A2240?style=for-the-badge&logo=express&logoColor=white" alt="Express 5" />
    <img src="https://img.shields.io/badge/PostgreSQL-RLS%20%2B%20RPC-0A2A66?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL RLS" />
    <img src="https://img.shields.io/badge/Razorpay-HMAC--SHA256-0B5ED7?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay Verified" />
    <img src="https://img.shields.io/badge/Puppeteer-E2E%20Verified-0A2240?style=for-the-badge&logo=puppeteer&logoColor=white" alt="Puppeteer E2E" />
  </p>

  <p>
    <a href="#live-walkthrough">Live Walkthrough</a> •
    <a href="#system-architecture">System Architecture</a> •
    <a href="#features">Features</a> •
    <a href="#visual-gallery">Visual Gallery</a> •
    <a href="#making-of-blueprint">Making-Of Blueprint</a>
  </p>
</div>

---

**Travroidd** (`https://www.travroidd.in`) is a full-stack Indian holiday planning, group tour pricing, and instant e-ticket platform engineered with a zero-trust backend, strict integer paise accounting, multi-language support (**English, Tamil, Hindi**), and a high-craft luxury boarding-pass UX across desktop (`2560px`) and mobile (`320px`).

> [!NOTE]
> This showcase repository presents the public architecture, design tokens, prompt engineering workflow, and system pseudocode behind Travroidd without exposing private environment credentials, database URIs, or proprietary runtime source files.

---

<h2 id="live-walkthrough">🎬 Live Walkthrough</h2>

<div align="center">
  <img src="./assets/demo.gif" alt="Travroidd Live Interactive Walkthrough" width="100%" />
  <br />
  <sub><em>Interactive flow: Destination discovery → Authoritative price calculation → Boarding-pass e-ticket → Retina PNG Share & A4 Voucher PDF</em></sub>
</div>

> **Setup note for portfolio maintainers:** Capture a 12–18 second 60fps screen recording of the live booking and boarding-pass share flow on [www.travroidd.in](https://www.travroidd.in) and save it directly as `./assets/demo.gif` to activate the hero preview above. See [`GIT_PUBLISH_COMMANDS.txt`](./GIT_PUBLISH_COMMANDS.txt) for exact framing suggestions.

---

<h2 id="system-architecture">🏗️ System Architecture</h2>

<div align="center">
  <img src="./assets/architecture.svg" alt="Travroidd Animated 4-Tier System Architecture" width="100%" />
</div>

<details>
<summary><strong>Explore the 5 Core Engineering Pillars behind Travroidd</strong> (Click to expand)</summary>

<br />

| Pillar | Architectural Implementation | Engineering Payoff |
| :--- | :--- | :--- |
| **1. Consolidated 4-Function API Gateway** | Groups 20+ domain handlers under `/api/bookings`, `/api/payments`, `/api/admin`, and `/api/maintenance` with route-specific rate limits, `CircuitBreaker`, `TtlCache`, and `X-Request-Id` tracing. | Full Express 5 local/Docker parity alongside Serverless deployment within Hobby 12-function ceilings. |
| **2. Zero-Trust Server Pricing Engine** | Integer-paise computation (`adult`, `child` at 70%, `infant` free/flat), institutional 30%–40% tour slabs, volume discounts (5%/8%/10%), promo validation, and 7-day mandatory full payment rule. | Eliminates IEEE-754 floating-point drift and neutralizes client-tampered checkout payloads (`Test 28`). |
| **3. Atomic Seat Lock & Razorpay HMAC** | Timing-safe HMAC-SHA256 signature verification feeds `fn_process_payment_inventory_transition` stored procedures in PostgreSQL under Row-Level Security. | Prevents double-booking race conditions during concurrent batch departures. |
| **4. Dual-Mode Print & Canvas PNG Tickets** | Client-side 1080×1350 retina HTML5 `<canvas>` ticket renderer plus a `#voucher-portal-wrapper` print CSS isolation tree. | Instant WhatsApp/Web Share Level 2 PNG sharing and crisp paginated A4 PDF vouchers with zero background bleed. |
| **5. Physics-Calibrated Motion & Overflow Guard** | Viewport-bounded 3-phase parametric SVG `FlightCompanion`, `100dvh` finger-follow mobile drawer, and global `overflow-x: clip` guards. | Silky 60fps scroll choreography and `0px` horizontal overflow across `320px` to `2560px` viewports. |

</details>

---

<h2 id="features">✨ Features</h2>

- **Compact & Executive My Account Hub:** Unified account concierge (`/my-account`) linking Personal Info, Co-Traveller Passenger Roster, Wishlist, Trip Cart, Collector Offers, Preferences, and Guest Ticket Lookup without visual clutter.
- **Two-Stub Boarding-Pass E-Tickets:** Compact `/my-bookings` cards displaying route, `TRV-YYYYMMDD-XXXX` booking code, date, guest count, and dual brand-colored stub actions (**Takeoff Share** & **Landing Download**) plus expandable `View Details`.
- **1080×1350 Movie-Style PNG Ticket Share:** Pure `<canvas>` renderer drawing perforated ticket notches, Travroidd gradient header, masked phone privacy, and deterministic barcode into a shareable `File` with automatic download fallback.
- **Full-Website Multilingual Concierge:** Instant **English**, **Tamil**, and **Hindi** runtime switching across navigation, booking controls, passenger labels, and boarding-pass stubs.
- **3-Phase Scroll-Driven Flight Companion:** Viewport-calibrated cubic/sine flight path transitioning seamlessly through Takeoff, Clockwise Cruise Banking, and Glideslope Landing Flare with real-time pitch attitude.
- **Strict Asia/Kolkata (`IST`) Expiry & Owner Guards:** Server-enforced trip expiry comparisons (`Trip has expired`), ticket + phone verification for guest access, and double-cancel prevention.
- **Automated 9-Suite Verification Culture:** Security audit (38/38), 10-pillar quality audit, responsive `320px–2560px` 200-check overflow audit, travel-motion checks, i18n coverage, and SEO sitemap validation.

---

<h2 id="visual-gallery">🖼️ Visual Gallery</h2>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/01-home-hero-search.png">
        <img src="./screenshots/01-home-hero-search.png" alt="Desktop Home Hero and Destination Search" width="100%" />
      </a>
      <br />
      <strong>01 · Hero Concierge & Search Bar</strong>
      <br />
      <sub>Royal Blue & Deep Navy hero framing, instant search, and EN/TA/HI language switcher.</sub>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/02-destinations-and-detail.png">
        <img src="./screenshots/02-destinations-and-detail.png" alt="Destinations Grid and Tour Detail View" width="100%" />
      </a>
      <br />
      <strong>02 · Destination Discovery & Itineraries</strong>
      <br />
      <sub>Filterable All-India packages, dynamic batch dates, and scroll-synced flight companion.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/03-budget-trips-calculator.png">
        <img src="./screenshots/03-budget-trips-calculator.png" alt="Group & Institutional Budget Trip Planner" width="100%" />
      </a>
      <br />
      <strong>03 · Group & Institutional Trip Planner</strong>
      <br />
      <sub>Live server-verified pricing for Family, College IV (30% off), and School Tours (40% off).</sub>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/04-booking-checkout-razorpay.png">
        <img src="./screenshots/04-booking-checkout-razorpay.png" alt="Booking Checkout and Authoritative Pricing" width="100%" />
      </a>
      <br />
      <strong>04 · Server-Authoritative Booking Flow</strong>
      <br />
      <sub>Passenger classification, 7-day advance split logic, and HMAC-verified Razorpay checkout.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/05-boarding-pass-tickets.png">
        <img src="./screenshots/05-boarding-pass-tickets.png" alt="Two-Stub Boarding-Pass E-Tickets on My Bookings" width="100%" />
      </a>
      <br />
      <strong>05 · Two-Stub Boarding-Pass E-Tickets</strong>
      <br />
      <sub>Compact ticket cards with expandable financial details and Takeoff Share / Landing Download.</sub>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/06-retina-eticket-share-png.png">
        <img src="./screenshots/06-retina-eticket-share-png.png" alt="Generated 1080x1350 Retina PNG E-Ticket Card" width="100%" />
      </a>
      <br />
      <strong>06 · Generated 1080×1350 PNG E-Ticket</strong>
      <br />
      <sub>Zero-dependency HTML5 Canvas perforated pass generated locally for instant WhatsApp sharing.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./screenshots/07-executive-my-account.png">
        <img src="./screenshots/07-executive-my-account.png" alt="Compact Executive My Account Concierge" width="100%" />
      </a>
      <br />
      <strong>07 · Compact Executive Account Hub</strong>
      <br />
      <sub>Clean hierarchy across Personal Info, Co-Traveller Roster, Wishlist, Cart, and Offers.</sub>
    </td>
    <td width="50%" align="center">
      <a href="./screenshots/08-mobile-drawer-320px.png">
        <img src="./screenshots/08-mobile-drawer-320px.png" alt="Mobile 320px Drawer and Zero Overflow Layout" width="100%" />
      </a>
      <br />
      <strong>08 · 320px Mobile Drawer & Zero Overflow</strong>
      <br />
      <sub>Swipe-dismissible 100dvh slide-out menu locked cleanly inside small mobile viewports.</sub>
    </td>
  </tr>
</table>

---

<h2 id="making-of-blueprint">📘 Making-Of Blueprint</h2>

Dive deeper into the architecture, engineering tradeoffs, prompt workflow, and domain algorithms:

| Document | Purpose | Key Contents |
| :--- | :--- | :--- |
| [**`HOW-WE-MADE.md`**](./HOW-WE-MADE.md) | Engineering Deep Dive | Color tokens, font stack, route-splitting strategy, 3-phase motion math, API Gateway pattern, security model, and real Problem → Fix retrospective. |
| [**`PROMPTS.md`**](./PROMPTS.md) | AI Prompt Blueprint | Ordered architectural brief, UI/API build prompts, and multi-pass refinement prompts used to iterate Travroidd to production quality. |
| [**`PSEUDOCODE.md`**](./PSEUDOCODE.md) | Core Algorithm Specs | Structured logic for paise group pricing, 3-phase flight curve, swipe-to-close `100dvh` drawer, Retina PNG e-ticket canvas, Razorpay HMAC transition, and IST expiry guard. |
| [`GIT_PUBLISH_COMMANDS.txt`](./GIT_PUBLISH_COMMANDS.txt) | Publication Checklist | Exact screenshot capture list (`01`–`08` + `demo.gif`) and standalone `git init` → `git push` publishing commands. |

---

<div align="center">
  <sub>Built with care by Travroidd • Live at <a href="https://www.travroidd.in">travroidd.in</a></sub>
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2240,50:0A2A66,100:0B5ED7&height=120&section=footer"
    alt="Travroidd Footer Wave"
    width="100%"
  />
</div>
