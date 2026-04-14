# Prototype & Design Specifications

**Derived from:** Solution Design (Step 04)

---

## 1. GlowTide Sentinel — IoT Sensor Buoy

### Physical Specifications

```
Form Factor:       Spherical buoy, 22 cm diameter
Weight:            1.4 kg (air) / 0.3 kg (buoyant)
Housing:           Marine-grade recycled HDPE, UV-resistant
Colour:            Ocean grey with reflective safety strip
Mooring:           3 m stainless-steel cable + mushroom anchor (5 kg)
Operating Depth:   Sensor array submerged 15-40 cm below waterline
```

### Electronics

```
Microcontroller:   ESP32-S3 (Wi-Fi + BLE)
Power:             2W solar panel + 3,000 mAh LiFePO4 battery
Sensors:
  - Temperature:   DS18B20 waterproof (+-0.5 C, range -10 to 85 C)
  - Salinity:      Analog TDS probe (0-5000 ppm)
  - Turbidity:     SEN0189 infrared (0-3000 NTU)
  - pH:            PH-4502C analog probe (0-14 pH)
  - Bioluminescence proxy: TSL2591 high-sensitivity lux sensor
                   (measures stimulated emission via gentle impeller agitation)
  - Boat traffic:  Piezoelectric hydrophone (detects motor vibration signatures)
Connectivity:      LoRa 915 MHz to shore gateway -> 4G LTE backhaul
Data interval:     Every 15 minutes (configurable)
Uptime target:     72 hrs without sun
```

### Glow Score Algorithm (v1)

```
GlowScore = w1*DinoflagellateDensity + w2*(1/Turbidity) + w3*TemperatureOptimality + w4*SalinityOptimality

Where:
  w1 = 0.45  (primary driver)
  w2 = 0.25  (water clarity multiplier)
  w3 = 0.20  (optimal range: 24-28 C, Gaussian decay)
  w4 = 0.10  (optimal range: 32-36 ppt, Gaussian decay)

Output: Normalised 1-10 integer score
Confidence band: +/- 1.5 points (improving with data accumulation)
```

### Unit Cost Breakdown (BOM at 500 units)

| Component | Cost |
|---|---|
| ESP32-S3 module | $8.50 |
| Solar panel + charge controller | $14.00 |
| LiFePO4 battery | $12.00 |
| Sensor array (5 sensors) | $47.00 |
| LoRa radio module | $11.00 |
| HDPE housing (injection moulded) | $18.00 |
| PCB + assembly | $22.00 |
| Mooring hardware | $15.00 |
| Packaging + QC | $8.00 |
| **Total BOM** | **$155.50** |
| Retail price | $180.00 |
| Gross margin | 14% (sold near cost; value captured via data subscription) |

---

## 2. GlowTide Platform — Mobile-First Web App

### Technology Stack

```
Frontend:    Next.js 15 + React 19 + Tailwind CSS + Framer Motion
Backend:     Node.js + Hono framework on Cloudflare Workers
Database:    Supabase (PostgreSQL + Realtime subscriptions)
Payments:    Stripe Connect (split payouts to operators)
Maps:        Mapbox GL JS (bioluminescence heatmap overlay)
IoT Ingest:  MQTT broker -> Cloudflare Pub/Sub -> Supabase
Auth:        Supabase Auth (email + Google + Apple)
Hosting:     Cloudflare Pages (global edge)
```

### Core Screens (Tourist Flow)

```
1. HOME
   - Hero: Animated map of Bahamas with pulsing "glow dots" at active bays
   - Tonight's Top Glow Scores (ranked bay cards)
   - "Book a Glow Experience" CTA

2. EXPLORE BAY
   - Bay photo gallery
   - Live Glow Score (1-10) with 7-day forecast chart
   - Available experiences (kayak / swim / glass boat)
   - Certified guide profiles with ratings
   - Capacity indicator (slots remaining tonight)

3. BOOK
   - Date/time picker (filtered by Glow Score threshold)
   - Party size (max 12 per tour)
   - Experience tier selection
   - Price breakdown (base + conservation fund contribution)
   - Stripe checkout

4. EXPERIENCE
   - Pre-trip: What to bring, meeting point map, guide contact
   - During: (Phones away — we encourage presence)
   - Post-trip: Rate & review, photo sharing, conservation impact receipt
```

### Core Screens (Operator Dashboard)

```
1. MY BAYS        — Sentinel data, Glow Scores, historical trends
2. SCHEDULE       — Calendar with bookings, capacity utilisation
3. EARNINGS       — Revenue, payouts, commission breakdown
4. GUESTS         — Upcoming parties, contact info, special requests
5. CERTIFICATION  — Training modules, renewal status, badges
```

### Wireframe — Tourist Home Screen

```
+------------------------------------------+
|  [Logo]  Explore  My Trips  Profile      |
+------------------------------------------+
|                                          |
|   +---------------------------------+    |
|   |                                 |    |
|   |     [ANIMATED MAP OF BAHAMAS]   |    |
|   |     Pulsing glow dots on bays   |    |
|   |     "Tap a bay to explore"      |    |
|   |                                 |    |
|   +---------------------------------+    |
|                                          |
|   TONIGHT'S GLOW                         |
|                                          |
|   +-------------+  +-------------+       |
|   | Exuma Cays  |  | Andros      |       |
|   | Score: 8/10 |  | Score: 7/10 |       |
|   | 4 slots left|  | 8 slots left|       |
|   | [Book Now]  |  | [Book Now]  |       |
|   +-------------+  +-------------+       |
|                                          |
|   +-------------+  +-------------+       |
|   | Eleuthera   |  | Long Island |       |
|   | Score: 6/10 |  | Score: 9/10 |       |
|   | 2 slots left|  | 6 slots left|       |
|   | [Book Now]  |  | [Book Now]  |       |
|   +-------------+  +-------------+       |
|                                          |
+------------------------------------------+
```

---

## 3. Certification Programme — Curriculum Outline

### Module Structure (40 hours total)

| Module | Hours | Delivery | Content |
|---|---|---|---|
| 1. Bioluminescence Science | 6 | In-person | Dinoflagellate biology, ecosystem dependencies, threats |
| 2. Conservation Practices | 6 | In-person | Carrying capacity, no-light protocols, waste management |
| 3. Tour Operations | 8 | In-person | Safety, equipment, weather, first aid, emergency protocols |
| 4. Guest Experience Design | 8 | Hybrid | Storytelling, cultural narrative, accessibility, pacing |
| 5. Digital Skills | 6 | Mobile app | Platform usage, photos, reviews, communication |
| 6. Business Fundamentals | 4 | Mobile app | Pricing, accounting, tax, reinvestment |
| 7. Field Practicum | 2 | On-water | Assessed live tour with evaluator |

### Certification Tiers

- **Bronze:** Completed Modules 1-3 (can assist on tours)
- **Silver:** Completed all modules (can lead tours)
- **Gold:** 50+ five-star reviews + conservation contribution (featured guide status)

---

## 4. Design Language

### Brand Identity

```
Primary:     #0A1628  (Deep Ocean Navy)
Accent:      #00E5FF  (Bioluminescent Cyan)
Secondary:   #00897B  (Mangrove Teal)
Warm:        #F5E6C8  (Sand)
Text:        #FFFFFF on dark / #0A1628 on light
Error:       #FF5252

Typography:
  Headlines:  "Plus Jakarta Sans", 700 weight
  Body:       "Inter", 400/500 weight
  Accent:     "Space Grotesk", 500 weight (numbers, data)

Logo:        Stylised wave with integrated bioluminescent dot pattern
Imagery:     High-contrast night photography, teal-cyan colour grading
Tone:        Wonder-driven, community-first, scientifically grounded
```
