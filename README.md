<div align="center">
  <img<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 720" width="1200" height="720" role="img" aria-label="Travroidd Full-Stack System Architecture">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#061226" />
      <stop offset="55%" stop-color="#0A2240" />
      <stop offset="100%" stop-color="#0D1B38" />
    </linearGradient>
    <linearGradient id="cardBlue" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#112C54" stop-opacity="0.95" />
      <stop offset="100%" stop-color="#0A1D3B" stop-opacity="0.98" />
    </linearGradient>
    <linearGradient id="accentGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38BDF8" />
      <stop offset="50%" stop-color="#0B5ED7" />
      <stop offset="100%" stop-color="#34D399" />
    </linearGradient>
    <linearGradient id="pipeBlue" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38BDF8" />
      <stop offset="100%" stop-color="#0B5ED7" />
    </linearGradient>
    <linearGradient id="pipeEmerald" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#0B5ED7" />
      <stop offset="100%" stop-color="#10B981" />
    </linearGradient>
    <filter id="glowBlue" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="4" result="blur" />
      <feMerge>
        <feMergeNode in="blur" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
    <filter id="cardShadow" x="-10%" y="-10%" width="120%" height="125%">
      <feDropShadow dx="0" dy="10" stdDeviation="14" flood-color="#020817" flood-opacity="0.55" />
    </filter>
    <style>
      .title { font: 800 26px 'Segoe UI', Inter, -apple-system, sans-serif; fill: #F8FAFC; letter-spacing: -0.4px; }
      .subtitle { font: 500 13px 'Segoe UI', Inter, -apple-system, sans-serif; fill: #93C5FD; letter-spacing: 0.4px; }
      .tierLabel { font: 700 11px 'Segoe UI', Inter, sans-serif; fill: #38BDF8; letter-spacing: 1.5px; text-transform: uppercase; }
      .cardTitle { font: 700 15px 'Segoe UI', Inter, sans-serif; fill: #FFFFFF; }
      .cardSub { font: 500 11.5px 'Segoe UI', Inter, sans-serif; fill: #CBD5E1; }
      .badgeText { font: 700 10px ui-monospace, SFMono-Regular, Menlo, monospace; fill: #E0F2FE; }
      .pillEmerald { font: 700 10px ui-monospace, monospace; fill: #6EE7B7; }
      .pillAmber { font: 700 10px ui-monospace, monospace; fill: #FCD34D; }
      .flowLabel { font: 700 10px ui-monospace, Menlo, monospace; fill: #93C5FD; }

      .dashPipe {
        stroke-dasharray: 8 7;
        animation: flowRight 1.4s linear infinite;
      }
      .dashPipeSlow {
        stroke-dasharray: 10 8;
        animation: flowRight 2.2s linear infinite;
      }
      .dashReturn {
        stroke-dasharray: 6 6;
        animation: flowReverse 1.8s linear infinite;
      }
      .statusPulse {
        animation: pulseGlow 2.4s ease-in-out infinite;
      }
      .statusPulseDelay {
        animation: pulseGlow 2.4s ease-in-out 1.2s infinite;
      }
      .planeFloat {
        animation: glidePlane 4.5s ease-in-out infinite;
      }

      @keyframes flowRight {
        0% { stroke-dashoffset: 30; }
        100% { stroke-dashoffset: 0; }
      }
      @keyframes flowReverse {
        0% { stroke-dashoffset: 0; }
        100% { stroke-dashoffset: 24; }
      }
      @keyframes pulseGlow {
        0%, 100% { opacity: 0.45; r: 4.5; }
        50% { opacity: 1; r: 6.5; }
      }
      @keyframes glidePlane {
        0%, 100% { transform: translate(0px, 0px); }
        50% { transform: translate(6px, -4px); }
      }
    </style>
  </defs>

  <!-- Canvas Backdrop -->
  <rect width="1200" height="720" rx="22" fill="url(#bgGrad)" />
  <!-- Subtle ambient tech grid -->
  <g stroke="#1E3A6E" stroke-opacity="0.22" stroke-width="1">
    <line x1="0" y1="120" x2="1200" y2="120" />
    <line x1="0" y1="240" x2="1200" y2="240" />
    <line x1="0" y1="360" x2="1200" y2="360" />
    <line x1="0" y1="480" x2="1200" y2="480" />
    <line x1="0" y1="600" x2="1200" y2="600" />
    <line x1="300" y1="90" x2="300" y2="660" />
    <line x1="600" y1="90" x2="600" y2="660" />
    <line x1="900" y1="90" x2="900" y2="660" />
  </g>
  <circle cx="1050" cy="80" r="180" fill="#0B5ED7" fill-opacity="0.12" />
  <circle cx="140" cy="640" r="210" fill="#38BDF8" fill-opacity="0.08" />

  <!-- Top Brand Header Strip -->
  <rect x="32" y="24" width="1136" height="62" rx="14" fill="#081730" stroke="#1E40AF" stroke-opacity="0.55" stroke-width="1.2" />
  <rect x="32" y="24" width="1136" height="4" rx="2" fill="url(#accentGrad)" />
  <g transform="translate(56, 55)" class="planeFloat">
    <circle cx="0" cy="0" r="16" fill="#0B5ED7" fill-opacity="0.24" stroke="#38BDF8" stroke-width="1.5" />
    <path d="M-7 1 L-1 0.5 L-3 -5 L0 -5 L3 0.2 L8 0 C9 0.5 9 1.5 8 2 L3 1.8 L0 7 L-3 7 L-1 1.6 L-7 1.3 Z" fill="#FFFFFF" />
  </g>
  <text x="86" y="52" class="title">Travroidd System Architecture</text>
  <text x="86" y="72" class="subtitle">FRONTEND EXPERIENCE  →  CONSOLIDATED API GATEWAY  →  AUTH / PRICING / PAYMENTS  →  ATOMIC RLS STORE</text>

  <!-- Live Operational Status Indicator -->
  <rect x="964" y="39" width="184" height="32" rx="16" fill="#052E16" stroke="#10B981" stroke-opacity="0.6" stroke-width="1" />
  <circle cx="984" cy="55" r="5" fill="#10B981" class="statusPulse" filter="url(#glowBlue)" />
  <text x="998" y="59" class="pillEmerald">E2E VERIFIED PIPELINE</text>

  <!-- ================= COLUMN HEADERS ================= -->
  <text x="48" y="122" class="tierLabel">01 / CLIENT APPLICATION</text>
  <text x="342" y="122" class="tierLabel">02 / API GATEWAY &amp; EDGE</text>
  <text x="642" y="122" class="tierLabel">03 / CORE DOMAIN &amp; TRUST</text>
  <text x="936" y="122" class="tierLabel">04 / POSTGRES &amp; RLS DATA</text>

  <!-- ================= TIER 1: FRONTEND ================= -->
  <g filter="url(#cardShadow)">
    <rect x="38" y="138" width="246" height="164" rx="14" fill="url(#cardBlue)" stroke="#2563EB" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="262" cy="160" r="4.5" fill="#38BDF8" class="statusPulse" />
    <text x="56" y="164" class="cardTitle">React 19 + Vite 8 SPA</text>
    <text x="56" y="186" class="cardSub">• Route-split pages + Skeleton fallback</text>
    <text x="56" y="206" class="cardSub">• Auth, Booking &amp; EN/TA/HI Contexts</text>
    <text x="56" y="226" class="cardSub">• Scoped Local Cache Hydration</text>
    <text x="56" y="246" class="cardSub">• Zero-Leak Environment Lock</text>
    <rect x="56" y="264" width="102" height="22" rx="6" fill="#0B5ED7" fill-opacity="0.35" stroke="#38BDF8" stroke-opacity="0.5" />
    <text x="65" y="279" class="badgeText">Tailwind CSS v4</text>
    <rect x="166" y="264" width="98" height="22" rx="6" fill="#0B5ED7" fill-opacity="0.35" stroke="#38BDF8" stroke-opacity="0.5" />
    <text x="174" y="279" class="badgeText">React Router 7</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="38" y="326" width="246" height="162" rx="14" fill="url(#cardBlue)" stroke="#2563EB" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="262" cy="348" r="4.5" fill="#38BDF8" class="statusPulseDelay" />
    <text x="56" y="352" class="cardTitle">Ticket &amp; Motion Engine</text>
    <text x="56" y="374" class="cardSub">• 60fps FlightCompanion Curves</text>
    <text x="56" y="394" class="cardSub">• 2x Retina Canvas E-Ticket PNG</text>
    <text x="56" y="414" class="cardSub">• Web Share Level 2 File API</text>
    <text x="56" y="434" class="cardSub">• @media print A4 PDF Portal</text>
    <rect x="56" y="450" width="96" height="22" rx="6" fill="#0A2240" stroke="#60A5FA" stroke-opacity="0.5" />
    <text x="64" y="465" class="badgeText">1080×1350 PNG</text>
    <rect x="160" y="450" width="104" height="22" rx="6" fill="#0A2240" stroke="#60A5FA" stroke-opacity="0.5" />
    <text x="169" y="465" class="badgeText">100dvh Drawer</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="38" y="512" width="246" height="114" rx="14" fill="url(#cardBlue)" stroke="#1D4ED8" stroke-opacity="0.55" stroke-width="1.4" />
    <text x="56" y="540" class="cardTitle">Security &amp; SEO Edge</text>
    <text x="56" y="562" class="cardSub">• Strict CSP &amp; Frame Ancestors</text>
    <text x="56" y="582" class="cardSub">• WebSite &amp; Sitelinks JSON-LD</text>
    <text x="56" y="602" class="cardSub">• 320px–2560px Zero Overflow</text>
  </g>

  <!-- ================= TIER 2: API GATEWAY ================= -->
  <g filter="url(#cardShadow)">
    <rect x="334" y="156" width="248" height="236" rx="14" fill="url(#cardBlue)" stroke="#38BDF8" stroke-opacity="0.65" stroke-width="1.5" />
    <circle cx="560" cy="178" r="5" fill="#10B981" class="statusPulse" />
    <text x="352" y="182" class="cardTitle">Central API Gateway</text>
    <text x="352" y="205" class="cardSub">• Origin Allowlist CORS Defense</text>
    <text x="352" y="225" class="cardSub">• Sliding-Window Rate Limits</text>
    <text x="352" y="245" class="cardSub">• Request-ID Trace Attribution</text>
    <text x="352" y="265" class="cardSub">• Circuit Breaker + TTL Cache</text>
    <text x="352" y="285" class="cardSub">• Sanitized Error Responses</text>
    <rect x="352" y="305" width="212" height="26" rx="7" fill="#06142B" stroke="#38BDF8" stroke-opacity="0.45" />
    <text x="362" y="322" class="badgeText">/api/bookings/*  •  /api/payments/*</text>
    <rect x="352" y="340" width="212" height="26" rx="7" fill="#06142B" stroke="#38BDF8" stroke-opacity="0.45" />
    <text x="362" y="357" class="badgeText">/api/admin/*     •  /api/maintenance</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="334" y="420" width="248" height="190" rx="14" fill="url(#cardBlue)" stroke="#2563EB" stroke-opacity="0.55" stroke-width="1.4" />
    <circle cx="560" cy="442" r="4.5" fill="#F59E0B" class="statusPulseDelay" />
    <text x="352" y="446" class="cardTitle">Hybrid Dual Runtime</text>
    <text x="352" y="468" class="cardSub">• 4 Consolidated Edge Functions</text>
    <text x="352" y="488" class="cardSub">• Express 5 Local API Server</text>
    <text x="352" y="508" class="cardSub">• Static SPA + Asset Caching</text>
    <text x="352" y="528" class="cardSub">• Resilient Catalog Seed Fallback</text>
    <rect x="352" y="554" width="212" height="32" rx="8" fill="#451A03" fill-opacity="0.55" stroke="#F59E0B" stroke-opacity="0.55" />
    <text x="364" y="574" class="pillAmber">4 / 12 Serverless Budget</text>
  </g>

  <!-- ================= TIER 3: AUTH / PRICING / PAYMENTS ================= -->
  <g filter="url(#cardShadow)">
    <rect x="632" y="138" width="248" height="148" rx="14" fill="url(#cardBlue)" stroke="#38BDF8" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="858" cy="160" r="4.5" fill="#10B981" class="statusPulse" />
    <text x="650" y="164" class="cardTitle">Authoritative Pricing</text>
    <text x="650" y="186" class="cardSub">• Integer Paise Arithmetic</text>
    <text x="650" y="206" class="cardSub">• Age Classification &amp; Volume Slabs</text>
    <text x="650" y="226" class="cardSub">• 30% College / 40% School Rules</text>
    <rect x="650" y="246" width="212" height="24" rx="6" fill="#064E3B" fill-opacity="0.55" stroke="#10B981" stroke-opacity="0.5" />
    <text x="662" y="262" class="pillEmerald">Zero Client Price Trust</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="632" y="308" width="248" height="148" rx="14" fill="url(#cardBlue)" stroke="#38BDF8" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="858" cy="330" r="4.5" fill="#10B981" class="statusPulseDelay" />
    <text x="650" y="334" class="cardTitle">Razorpay Crypto Trust</text>
    <text x="650" y="356" class="cardSub">• Signed Orders &amp; Webhooks</text>
    <text x="650" y="376" class="cardSub">• HMAC-SHA256 Constant-Time</text>
    <text x="650" y="396" class="cardSub">• 30% Advance vs 7-Day Full Gate</text>
    <rect x="650" y="416" width="212" height="24" rx="6" fill="#064E3B" fill-opacity="0.55" stroke="#10B981" stroke-opacity="0.5" />
    <text x="662" y="432" class="pillEmerald">timingSafeEqual Verified</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="632" y="478" width="248" height="148" rx="14" fill="url(#cardBlue)" stroke="#2563EB" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="858" cy="500" r="4.5" fill="#38BDF8" class="statusPulse" />
    <text x="650" y="504" class="cardTitle">Auth &amp; Ticket Guards</text>
    <text x="650" y="526" class="cardSub">• JWT + Role-Scoped Admin Gates</text>
    <text x="650" y="546" class="cardSub">• Admin Session Concurrency Cap</text>
    <text x="650" y="566" class="cardSub">• Phone + Ticket Ownership Match</text>
    <text x="650" y="586" class="cardSub">• Asia/Kolkata IST ExpiryCutoff</text>
    <text x="650" y="606" class="cardSub">• Double-Cancel Blocking</text>
  </g>

  <!-- ================= TIER 4: DATABASE & RPC ================= -->
  <g filter="url(#cardShadow)">
    <rect x="928" y="156" width="234" height="218" rx="14" fill="url(#cardBlue)" stroke="#10B981" stroke-opacity="0.65" stroke-width="1.5" />
    <circle cx="1142" cy="178" r="5" fill="#10B981" class="statusPulse" />
    <text x="946" y="182" class="cardTitle">PostgreSQL + RLS</text>
    <text x="946" y="206" class="cardSub">• bookings &amp; booking_travellers</text>
    <text x="946" y="226" class="cardSub">• payments &amp; financial ledger</text>
    <text x="946" y="246" class="cardSub">• profiles &amp; saved_passengers</text>
    <text x="946" y="266" class="cardSub">• destinations, offers &amp; tiers</text>
    <text x="946" y="286" class="cardSub">• Per-user strict row isolation</text>
    <rect x="946" y="314" width="198" height="34" rx="8" fill="#064E3B" fill-opacity="0.5" stroke="#10B981" stroke-opacity="0.55" />
    <text x="960" y="335" class="pillEmerald">Zero Cross-Tenant Leaks</text>
  </g>

  <g filter="url(#cardShadow)">
    <rect x="928" y="402" width="234" height="208" rx="14" fill="url(#cardBlue)" stroke="#38BDF8" stroke-opacity="0.6" stroke-width="1.4" />
    <circle cx="1142" cy="424" r="4.5" fill="#38BDF8" class="statusPulseDelay" />
    <text x="946" y="428" class="cardTitle">Atomic Inventory RPC</text>
    <text x="946" y="452" class="cardSub">• package_departures capacity</text>
    <text x="946" y="472" class="cardSub">• inventory_holds TTL locks</text>
    <text x="946" y="492" class="cardSub">• Auto hold-release sweep</text>
    <text x="946" y="512" class="cardSub">• Atomic Hold → Confirmed</text>
    <rect x="946" y="544" width="198" height="36" rx="8" fill="#06142B" stroke="#38BDF8" stroke-opacity="0.45" />
    <text x="955" y="566" class="badgeText">fn_process_payment_inventory</text>
  </g>

  <!-- ================= ANIMATED DATA PIPELINES ================= -->
  <!-- Frontend -> Gateway -->
  <path d="M 284 220 C 310 220, 308 240, 334 240" fill="none" stroke="url(#pipeBlue)" stroke-width="2.5" class="dashPipe" />
  <path d="M 284 405 C 310 405, 308 320, 334 320" fill="none" stroke="url(#pipeBlue)" stroke-width="2.2" class="dashPipeSlow" />
  <rect x="288" y="200" width="44" height="16" rx="4" fill="#06142B" stroke="#1E40AF" />
  <text x="293" y="212" class="flowLabel">HTTPS</text>

  <!-- Gateway -> Pricing / Payments / Auth -->
  <path d="M 582 225 C 608 225, 606 212, 632 212" fill="none" stroke="url(#pipeBlue)" stroke-width="2.5" class="dashPipe" />
  <path d="M 582 280 C 608 280, 606 382, 632 382" fill="none" stroke="url(#pipeEmerald)" stroke-width="2.5" class="dashPipe" />
  <path d="M 582 340 C 608 340, 606 545, 632 545" fill="none" stroke="url(#pipeBlue)" stroke-width="2.2" class="dashPipeSlow" />
  <rect x="586" y="262" width="42" height="16" rx="4" fill="#06142B" stroke="#1E40AF" />
  <text x="593" y="274" class="flowLabel">JSON</text>

  <!-- Domain -> Database / RPC -->
  <path d="M 880 212 C 906 212, 904 238, 928 238" fill="none" stroke="url(#pipeEmerald)" stroke-width="2.5" class="dashPipe" />
  <path d="M 880 382 C 906 382, 904 496, 928 496" fill="none" stroke="url(#pipeEmerald)" stroke-width="2.5" class="dashPipe" />
  <path d="M 880 545 C 906 545, 904 316, 928 316" fill="none" stroke="url(#pipeBlue)" stroke-width="2.2" class="dashPipeSlow" />
  <rect x="884" y="366" width="40" height="16" rx="4" fill="#06142B" stroke="#065F46" />
  <text x="892" y="378" class="pillEmerald">RPC</text>

  <!-- Return confirmation glow line bottom -->
  <path d="M 928 576 C 720 658, 420 658, 284 570" fill="none" stroke="#38BDF8" stroke-opacity="0.55" stroke-width="1.8" class="dashReturn" />
  <rect x="514" y="624" width="212" height="22" rx="11" fill="#06142B" stroke="#38BDF8" stroke-opacity="0.45" />
  <text x="528" y="639" class="flowLabel">TRV Reference + E-Voucher + PNG</text>

  <!-- Bottom Legend Bar -->
  <text x="48" y="690" class="cardSub">Travroidd Architecture Diagram  •  Pure CSS SVG Keyframe Telemetry  •  Zero External Dependencies</text>
  <text x="955" y="690" class="pillEmerald">9 Automated Test Suites</text>
</svg>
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
  <img src="./assets/walkthrough.svg" alt="Travroidd Animated 4-Stage Booking & E-Ticket Pipeline" width="100%" />
  <br />
  <sub><em>Interactive flow: Destination discovery &amp; EN/TA/HI → Authoritative paise quote → Razorpay HMAC + Seat Lock → Boarding-pass &amp; Retina PNG Share</em></sub>
</div>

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
| [`GIT_PUBLISH_COMMANDS.txt`](./GIT_PUBLISH_COMMANDS.txt) | Publication Checklist | Screenshot capture specifications (`01`–`08`) and standalone `git init` → `git push` publishing commands. |

---

<div align="center">
  <sub>Built with care by Travroidd • Live at <a href="https://www.travroidd.in">travroidd.in</a></sub>
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2240,50:0A2A66,100:0B5ED7&height=120&section=footer"
    alt="Travroidd Footer Wave"
    width="100%"
  />
</div>
