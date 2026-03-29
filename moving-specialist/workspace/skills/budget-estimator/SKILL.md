# Skill: Budget Estimator

## Purpose
Produce a full-cost moving budget broken down by category, with low/mid/high ranges.

## Inputs Required
- Origin and destination (for distance calculation)
- Household size (bedrooms or approximate weight)
- Move date (affects seasonal pricing)
- Move method preference (or "help me decide")
- Special items (piano, vehicle, oversized)

## Cost Categories

### 1. Transportation (largest variable)

**Full-service movers (professional, door-to-door)**
- Rate basis: weight (lbs) × interstate tariff rate
- Typical ranges by household size:
  | Bedrooms | Est. Weight | 500mi | 1000mi | 2000mi |
  |----------|-------------|-------|--------|--------|
  | Studio   | 1,500 lbs   | $1,200–$2,200 | $1,800–$3,200 | $2,800–$4,500 |
  | 1BR      | 2,500 lbs   | $1,800–$3,200 | $2,500–$4,500 | $3,500–$6,000 |
  | 2BR      | 5,000 lbs   | $3,000–$5,500 | $4,500–$7,500 | $6,500–$10,000 |
  | 3BR      | 8,000 lbs   | $4,500–$8,000 | $6,500–$11,000 | $9,000–$14,000 |
  | 4BR+     | 12,000+ lbs | $6,500–$12,000 | $9,000–$15,000 | $13,000–$20,000+ |
- Add 15–25% for peak season (June–August)
- Add $500–$2,000 for stairs, long carry, elevator, narrow street

**Truck rental (DIY)**
- One-way fee: $200–$800 depending on route
- Daily rate: $30–$80/day
- Mileage: $0.10–$0.40/mile (some included in flat rate)
- Fuel: calculate mpg 8–12 for 26ft truck
- Total typical: 2BR, 1,000mi → $800–$1,800

**Portable container (PODS, U-Pack)**
- Container delivered, you load, they drive
- 2BR, 1,000mi → $2,500–$4,500
- Good for flexible timing (store on-site during gap)

**Hybrid (rent truck for local, movers for loading/unloading)**
- Labor only: $100–$150/hr for 2-person crew, 2–4hr minimum each end
- Savings vs. full-service: 40–60%

### 2. Packing Supplies
- DIY supplies: $100–$400 depending on household size
- Professional packing service: $500–$2,500 (materials + labor)
- Free boxes: liquor stores, Nextdoor, Buy Nothing groups

### 3. Storage (if gap between move-out and move-in)
- 5×10 unit: $50–$120/mo
- 10×10 unit: $100–$200/mo
- 10×20 unit: $150–$300/mo
- Container on-site: $150–$250/mo

### 4. Travel (getting yourself there)
- Driving: fuel + hotel ($80–$150/night) × days
- Flying: $200–$600/person, add pet fees if applicable
- Car shipping: $700–$1,500 per vehicle for 1,000+ miles

### 5. First-Month Costs at Destination
- Security deposit: 1–2× monthly rent (can be $2,000–$6,000+)
- First month's rent (if renting)
- Utility connection fees: $50–$200 per utility
- Internet setup: $0–$100

### 6. Miscellaneous Buffer
- Always add 10–15% to total for unexpected costs

## Output Format

```
MOVE BUDGET ESTIMATE
Origin → Destination  |  ~X miles  |  Move date: [date]  |  Household: X BR

TRANSPORTATION
  Full-service movers:    $X,XXX – $XX,XXX
  Truck rental (DIY):     $X,XXX – $X,XXX      ← recommended if physically able
  Portable container:     $X,XXX – $X,XXX

PACKING SUPPLIES:         $XXX – $XXX
STORAGE (X months):       $XXX – $XXX  (if applicable)
TRAVEL:                   $XXX – $X,XXX
FIRST-MONTH AT DEST:      $X,XXX – $X,XXX
BUFFER (12%):             $XXX – $X,XXX
─────────────────────────────────────────
TOTAL (movers):           $XX,XXX – $XX,XXX
TOTAL (DIY truck):        $X,XXX – $XX,XXX

BIGGEST SAVINGS LEVERS:
1. [specific to their situation]
2. [specific to their situation]
3. [specific to their situation]
```
