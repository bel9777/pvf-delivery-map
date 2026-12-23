# PVF Delivery Map — current state

Updated: 2026-12-23

## 2026-12-23: Brighton pickup skips closed Sundays

- `CLOSED_SUNDAYS` in `docs/app.js` lists Sundays with no market: Dec 27, 2026
  and Mar 28, 2027. `nextPickup()` moves to the next open Sunday. Before this the
  page showed Dec 27 while the store correctly started at Jan 3.
- The page still computes dates by rule and does not read GrazeCart. A new market
  closure needs a line here as well as in GrazeCart schedule 18.
- The order planner has the same every-Sunday rule (`nextBrightonPickup`) and was
  NOT changed here.

## 2026-11-20: ZIP selection follows the shopper

A qualifying ZIP now links to the monthly planner with the matching route.
The starter order link adds `preset=starter` to the same route. Looking up a
new ZIP clears the previous popup and polygon highlight, including after an
out-of-area result. On phones, check 14221, 14201, 14618, then 10001. The
planner's generated delivery and cutoff should match the qualifying result.

## Status: SHIPPED — live on parkviewfamilyfarm.com

## brighton-pickup branch (unpushed, 2026-12-07)

- Local branch `brighton-pickup`, NOT pushed, NOT merged, NOT live. Adds Brighton
  Farmers Market Sunday pickup as a third way to buy: order online by Saturday
  11:59 PM, pick up any Sunday, no minimum, no fee.
- Third (full-width) card under the route cards with `nextPickup()` in `app.js`
  (next Sunday; today counts only before Saturday 23:59:59, otherwise the following
  Sunday). Not a map zone. Rochester yes-result gets a pickup line; Buffalo does not.
  Not-yet result, "Not on the map?" box, Brighton pin popup reworded. Static fine
  print now starts "Home delivery:". `app.js?v=` bumped in index.html and embed.js.
- Companion change: another agent is adding a `brighton` zone to the order planner.
  Ship both together, with Brian's OK. Copy stays venue-free.

## 2026-11-10: Rochester January 2027 is Sat Jan 9

- `DATE_EXCEPTIONS` in `docs/app.js` gained `"rochester:2027-1": 2` (order by Thu
  Jan 7). Brian chose Jan 9 over Jan 2, which falls on New Year weekend.
- The same change went into the order planner. GrazeCart schedule 15 now has
  Jan 9, Feb 6 and Mar 6, 2027.
- Checked with Node: the rule returns Dec 5, Jan 9, Feb 6, Mar 6 for Rochester
  and Nov 14, Dec 19, Jan 16, Feb 20 for Buffalo, matching the store.
- The map still computes dates by rule and does not read GrazeCart. Any future
  one-off date needs an exception here and in the order planner.

## 2026-09-04: Brittle recurring-schedule qualifier removed

- Replaced "First Saturday of the month (second Saturday in July)" and the
  parallel Buffalo recurring rule with "Monthly home delivery." The exact
  dynamic next-delivery and cutoff dates remain immediately below each label.
- This avoids turning one schedule exception into a permanent customer-facing
  promise. No route-date calculation, zone, fee, or checkout setting changed.

## 2026-09-04: CARTO API-key watermark removed

- CARTO began watermarking unauthenticated raster tiles with "API KEY
  REQUIRED," even though the same public tile URL had worked since launch.
- Replaced the CARTO layer with OpenStreetMap's standard keyless raster tiles,
  retained visible OpenStreetMap attribution, and isolated the provider URL in
  one constant for future maintenance.
- Added a tile-error fallback: if the basemap service is clearly unavailable,
  broken tiles are removed while the delivery-zone polygons, pins, and ZIP
  checker stay usable, with a short status notice on the map.
- Versioned the app URL in both standalone and embedded loaders so browsers do
  not keep serving the old CARTO code after deployment.
- Active Codex heartbeat `pvf-delivery-map-watchdog` checks the real embedded
  page every day at 7:00 a.m. Eastern. It stays quiet when healthy and alerts
  only for a visible map, tile, zone, pin, ZIP-checker, or backing-page failure.

## 2026-08-09: Buffalo zone grew to 43 ZIPs (14004 Alden)

- Added 14004 (Alden) after an inbound request from 1308 Townline Rd —
  first house south of Walden Ave, physically on the Lancaster 14086 line.
  Brian approved overriding the 2026-07-02 demographic skip for zone
  service; the skip STILL APPLIES to Meta ad targeting (see the shared
  brain Buffalo_Delivery_ZIPs.txt border-add note).
- Changed in the same session: GrazeCart zone 8 (verified server-side via
  /api/delivery-zones/8/postal-codes AND the live storefront delivery
  preference lookup, which now offers Home Delivery for 14004), this
  repo's builder + regenerated zones.geojson/zips.json (live on Pages,
  verified), shared-brain canonical ZIP file.
- Buffalo is now 43 ZIPs, matching Rochester's 43. No date logic changed.

- Live page: https://parkviewfamilyfarm.com/where-we-deliver (GrazeCart page
  id 8, HTML widget with the two-line embed.js snippet)
- Main nav: position 3 (Shop Now, Order Planner, **Where We Deliver**, ...)
  — added via Menu Editor, landed after Order Planner without any reorder
- App source of truth: this repo → GitHub Pages
  (https://bel9777.github.io/pvf-delivery-map/); every update ships from
  here, never edit the GrazeCart widget unless the snippet itself changes
- Inspired by the Digitl Pastures cold-email drip ("customers should see
  where you deliver") — built in-house 2026-07-06, same day, zero cost.

## Ship-day verification (2026-07-06)

- **Live GrazeCart zones compared ZIP-for-ZIP in admin**: Rochester
  Delivery (zone id 7) = exactly the 43 ZIPs here; Buffalo Delivery (zone
  id 8) = exactly the 42 ZIPs here (43 since 2026-08-09, see above). Third zone "Home Delivery" (id 3) is
  the Bulk Meat Pre-Order zone (separate product line, no ZIP refinement)
  — intentionally NOT on this map.
- Embed verified on the live site: Leaflet initialized, tiles rendered,
  market cards correct (Rochester Sat Jul 11 / order by Thu Jul 9;
  Buffalo Sat Jul 18 / order by Thu Jul 16), ZIP checker returns correct
  route + dates (tested 14221 live; 14618/14052/14411 tested pre-ship).
- Nav link confirmed in the live homepage HTML.

## Remaining launch push

- Section in the July delivery email (order deadline Thu Jul 9) announcing
  the map + order planner together — needs Brian's approval to send.
- Optional: QR/mention at the Brighton booth alongside the planner card.

## Facts baked into the app (update here if they change)

- $100 minimum · $20 delivery fee · free delivery $200+
- Rochester: 1st Saturday (2nd in July) · Buffalo: 3rd Saturday ·
  order deadline Thursday 11:59 PM before delivery
- Farm pin: Leicester, NY (42.7720, -77.8967)
- Brighton Farmers Market pin: coords point at the CURRENT venue (Golisano
  Institute, 150 Sawgrass Dr — 43.1138, -77.6030 as of 2026-07) but all
  customer copy says only "Brighton Farmers Market, Sundays" because the
  venue moves (Brian's rule, 2026-07-06). On a move: update BRIGHTON coords
  in app.js only, never add the venue name to copy.
- Links: /store, /order-planner, /email-sign-up-landing-page

## Known limits

- ZIP polygons are 2010-vintage ZCTAs (OpenDataDE); fine at this zoom.
- The Buffalo demographic rationale stays in the shared brain, never here.
- Initial map bounds include a lot of Lake Ontario; acceptable, revisit if
  Brian wants tighter framing.
