# Core Algorithms & System Pseudocode

This reference documents the exact decision logic and invariants powering **Travroidd** across pricing integrity, cryptographic checkout, physics motion, mobile gesture UX, offline e-ticket rendering, and timezone-safe booking actions.

---

## 1. Authoritative Integer-Paise Pricing Engine (`calculateGroupPrice`)

All monetary calculations occur strictly on the server in integer **paise** (`1 INR = 100 paise`) to prevent floating-point rounding bugs and block tampered client prices.

```text
FUNCTION calculateGroupPrice(destinationInput, passengerList, groupType, travelDate, promoRule):
  // 1. Resolve authoritative catalog rate (Supabase row or deterministic seed fallback)
  baseAdultRupees <- lookupAuthoritativeRate(destinationInput)
  baseAdultPaise  <- ROUND(baseAdultRupees * 100)

  // 2. Classify travellers accurately
  counts <- { adult: 0, child: 0, infant: 0 }
  FOR EACH passenger IN passengerList:
    age <- computeAgeAtDeparture(passenger.ageOrDob)
    IF age <= 2:
      counts.infant += 1
    ELSE IF age <= 11:
      counts.child += 1
    ELSE:
      counts.adult += 1

  // 3. Apply institutional flat-rate overrides or standard age ratio pricing
  IF groupType == "college_iv":
    perPersonPaise <- ROUND(baseAdultPaise * 0.70)        // 30% Institutional Discount
    totalPax       <- counts.adult + counts.child + counts.infant
    subtotalPaise  <- totalPax * perPersonPaise
    volumeDiscount <- 0
  ELSE IF groupType == "school_tour":
    perPersonPaise <- ROUND(baseAdultPaise * 0.60)        // 40% Institutional Discount
    totalPax       <- counts.adult + counts.child + counts.infant
    subtotalPaise  <- totalPax * perPersonPaise
    volumeDiscount <- 0
  ELSE:
    childPaise     <- ROUND(baseAdultPaise * 0.70)        // 30% Child Concession
    adultTotal     <- counts.adult * baseAdultPaise
    childTotal     <- counts.child * childPaise
    subtotalPaise  <- adultTotal + childTotal
    totalSeats     <- counts.adult + counts.child
    volumeRate     <- SELECT_SLAB(totalSeats: >=16 -> 0.10, >=8 -> 0.08, >=4 -> 0.05, ELSE 0)
    volumeDiscount <- ROUND(subtotalPaise * volumeRate)

  // 4. Promo code deduction & last-minute full-payment rule
  afterVolumePaise <- MAX(0, subtotalPaise - volumeDiscount)
  promoDiscount    <- evaluatePromoCode(promoRule, afterVolumePaise)
  finalTotalPaise  <- MAX(0, afterVolumePaise - promoDiscount)

  daysUntilTrip    <- calendarDaysBetweenIST(todayIST(), travelDate)
  IF daysUntilTrip <= 7:
    advanceDuePaise <- finalTotalPaise                    // Full upfront payment within 7 days
  ELSE:
    advanceDuePaise <- ROUND(finalTotalPaise * 0.30)      // 30% booking advance

  RETURN {
    finalTotalRupees: finalTotalPaise / 100,
    advanceDueRupees: advanceDuePaise / 100,
    balanceRupees:    (finalTotalPaise - advanceDuePaise) / 100
  }
```

---

## 2. Razorpay HMAC Verification & Atomic Seat Transition

Seat allocation only finalizes after cryptographic verification passes and a single PostgreSQL stored procedure commits payment state and decrements inventory together.

```text
FUNCTION verifyPaymentAndConfirmSeats(requestPayload, gatewayConfig):
  { bookingId, orderId, paymentId, signature } <- validateSchema(requestPayload)

  // 1. Constant-time HMAC-SHA256 verification against the provider signing key
  expectedDigest <- HMAC_SHA256(key = gatewayConfig.signingKey, data = orderId + "|" + paymentId)
  IF NOT constantTimeEqual(expectedDigest, signature):
    LOG_SECURITY_EVENT("invalid_payment_signature", bookingId)
    THROW HttpError(400, "Invalid payment signature")

  // 2. Mark ledger payment row as captured (idempotent guard on duplicate webhooks/calls)
  paymentRecord <- DB.payments.markCaptured(bookingId, orderId, paymentId, signature)

  // 3. Single ACID transaction inside PostgreSQL RPC
  rpcResult <- DB.rpc("fn_process_payment_inventory_transition", {
    p_booking_id:     bookingId,
    p_payment_id:     paymentRecord.id,
    p_captured_paise: paymentRecord.amountPaise
  })

  IF rpcResult.error == "INSUFFICIENT_SEATS":
    FLAG_REFUND_NEEDED(paymentRecord)
    THROW HttpError(409, "Batch sold out during payment")

  RETURN { status: "confirmed", bookingCode: rpcResult.bookingCode }
```

---

## 3. Scroll-Driven 3-Phase `FlightCompanion` Motion Curve

Computes responsive coordinates inside any `320px–2560px` viewport while aligning the aircraft icon seamlessly along its velocity vector.

```text
FUNCTION evaluateFlightPose(scrollProgress t IN [0, 1], viewportWidth w, viewportHeight h):
  bounds <- calibrateBounds(w, h)   // Reserves safe left/right margins on mobile vs desktop

  IF t < 0.24:
    // Phase 1: Takeoff Climb
    localT <- easeOutCubic(t / 0.24)
    x      <- lerp(bounds.startX, bounds.cruiseEntryX, localT)
    y      <- lerp(bounds.groundY, bounds.cruiseAltitudeY, localT)
  ELSE IF t < 0.68:
    // Phase 2: Clockwise Cruise & Banking Sweep
    localT <- (t - 0.24) / 0.44
    x      <- bounds.rightRailX + SIN(localT * PI) * bounds.bankAmplitudeX
    y      <- lerp(bounds.cruiseAltitudeY, bounds.approachAltitudeY, localT)
  ELSE IF t < 0.94:
    // Phase 3A: Glideslope Descent & Flare
    localT <- easeInOutSine((t - 0.68) / 0.26)
    x      <- lerp(bounds.rightRailX, bounds.runwayTouchdownX, localT)
    y      <- lerp(bounds.approachAltitudeY, bounds.runwayY, localT)
  ELSE:
    // Phase 3B: Runway Rollout
    localT <- (t - 0.94) / 0.06
    x      <- lerp(bounds.runwayTouchdownX, bounds.parkedX, localT)
    y      <- bounds.runwayY

  // Numerical derivative for smooth nose tangent pitch
  nextPos      <- evaluatePositionOnly(MIN(1.0, t + 0.005), bounds)
  pitchDegrees <- ATAN2(nextPos.y - y, nextPos.x - x) * (180 / PI)

  RETURN { x, y, pitchDegrees }
```

---

## 4. Mobile `100dvh` Finger-Follow Swipe-to-Close Drawer

Eliminates mobile browser URL-bar height gaps and accidental diagonal scroll dismissals.

```text
STATE drawerState = "idle" | "pending" | "dragging" | "abandoned"
CONST DRAG_THRESHOLD_PX = 10
CONST HORIZONTAL_SLOPE  = 1.35
CONST DISMISS_VELOCITY  = 0.32   // px per ms
CONST DISMISS_RATIO     = 0.25   // 25% of drawer width

ON_OPEN():
  lockScroll(document.documentElement, document.body)
  renderDrawer(fixed top:0 bottom:0 right:0 height:"100dvh", overflow:"hidden")

ON_POINTER_DOWN(e):
  startX <- e.clientX; startY <- e.clientY; startTime <- NOW()
  drawerState <- "pending"

ON_POINTER_MOVE(e):
  dx <- e.clientX - startX
  dy <- ABS(e.clientY - startY)

  IF drawerState == "pending":
    IF ABS(dx) < DRAG_THRESHOLD_PX AND dy < DRAG_THRESHOLD_PX: RETURN
    IF dx > 0 AND dx > dy * HORIZONTAL_SLOPE:
      drawerState <- "dragging"
    ELSE:
      drawerState <- "abandoned"   // Preserve vertical link scrolling inside drawer
      RETURN

  IF drawerState == "dragging":
    translateX(CLAMP(dx, 0, drawerWidth))

ON_POINTER_UP(e):
  IF drawerState == "dragging":
    dx       <- MAX(0, e.clientX - startX)
    velocity <- dx / MAX(1, NOW() - startTime)
    IF dx >= drawerWidth * DISMISS_RATIO OR velocity >= DISMISS_VELOCITY:
      closeDrawerAndUnlockScroll()
    ELSE:
      springBackToZero()
  drawerState <- "idle"
```

---

## 5. Offline 1080×1350 Retina Canvas E-Ticket & Safe Share

Builds a crisp movie-style E-Ticket PNG locally with zero server round-trips or Puppeteer overhead.

```text
FUNCTION shareBoardingPassImage(booking):
  canvas <- CREATE_CANVAS(width = 1080, height = 1350)
  ctx    <- canvas.getContext("2d")

  // 1. Draw rounded ticket shell with left/right semicircular tear notches
  traceTicketShellPath(ctx, width = 960, height = 1230, notchRadius = 24, tearY = 890)
  ctx.clip()

  // 2. Render Deep Navy -> Royal Blue header band + "Travroidd / Your Travel Partner"
  fillHeaderGradient(ctx, "#0A2240", "#0B5ED7")
  drawBookingCodeAndStatusPill(ctx, booking.bookingCode, booking.status)

  // 3. Draw 2x2 Trip Details + masked privacy contact
  maskedPhone <- maskPhoneForShare(booking.contactPhone)   // e.g. +91 ******1948
  drawTripSummaryGrid(ctx, booking.destination, booking.travelDate, booking.guests, maskedPhone)

  // 4. Perforated dashed tear line & deterministic barcode from bookingCode
  drawDashedTearDivider(ctx, y = 890)
  drawDeterministicBarcode(ctx, seed = booking.bookingCode)

  // 5. Export PNG File and execute safe native share -> instant download fallback
  pngBlob <- AWAIT canvasToBlob(canvas, "image/png")
  pngFile <- NEW File([pngBlob], "travroidd-ticket-" + booking.bookingCode + ".png")

  TRY:
    IF navigator.canShare AND navigator.canShare({ files: [pngFile] }):
      AWAIT navigator.share({ files: [pngFile], title: "Travroidd E-Ticket" })
      RETURN "shared"
  CATCH err:
    IF err.isExplicitUserDismissal(): RETURN "cancelled"
    // Otherwise fall through gracefully when desktop/headless Share fails

  triggerBrowserDownload(pngFile)
  RETURN "downloaded"
```

---

## 6. Asia/Kolkata (`IST`) Expiry & Ticket Access Guard

Prevents stale bookings from being rescheduled or cancelled across timezone boundaries while keeping guest lookup responses minimal prior to authentication.

```text
FUNCTION validateBookingAction(actionType, requestCredentials, storedBooking):
  // 1. Ownership verification (Signed-in user match OR Ticket Code + Phone match)
  IF requestCredentials.authenticatedUserId != storedBooking.userId:
    IF NOT verifyTicketPhoneMatch(requestCredentials.bookingCode, requestCredentials.phone, storedBooking):
      THROW HttpError(403, "Unauthorized booking access")

  // 2. Prevent duplicate mutations
  IF storedBooking.status == "cancelled" AND actionType == "cancel":
    THROW HttpError(400, "Booking is already cancelled")

  // 3. Authoritative IST (Asia/Kolkata) calendar cutoff
  todayIST <- FORMAT_DATE_IN_TZ(NOW(), "Asia/Kolkata", "YYYY-MM-DD")
  IF storedBooking.travelDate < todayIST OR storedBooking.status == "completed":
    THROW HttpError(400, "Trip has expired")

  // 4. Filter response shape based on auth level
  IF requestCredentials.isAuthenticatedOwner:
    RETURN fullOwnerBookingPayload(storedBooking)
  ELSE:
    RETURN sanitizeMinimalPreLoginSummary(storedBooking)
```
