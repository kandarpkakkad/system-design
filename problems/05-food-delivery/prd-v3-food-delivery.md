## PRD – Food Delivery Platform V3 (Surge Pricing)

### 1. Summary

Introduce **dynamic surge pricing** to balance supply and demand during peak hours, ensuring delivery capacity is available when demand is high.

### 2. Goals

- Implement **dynamic pricing** that adjusts based on demand and supply.
- Balance order volume with available delivery capacity.
- Provide transparency to customers about pricing changes.

### 3. Non-goals

- No complex machine learning models for price optimization (can be rule-based initially).
- No per-item surge pricing (focus on delivery fee or order-level surge).

### 4. New/Updated Functional Requirements (on top of V1–V2)

- **Surge Pricing Engine**
  - Calculate surge multiplier based on:
    - current order volume in an area,
    - available delivery capacity,
    - time of day/day of week.
  - Apply surge to delivery fee or order total.

- **Pricing Display**
  - Show customers:
    - base price,
    - surge multiplier (e.g., 1.5x),
    - final price with surge.
  - Display surge reason (e.g., "High demand in your area").

- **Surge Zones**
  - Define geographic zones for surge pricing.
  - Different zones can have different surge multipliers.
  - Surge can change dynamically (e.g., every 15 minutes).

- **Surge History & Transparency**
  - Log surge pricing decisions for audit.
  - Show customers when surge pricing is active.

### 5. Non-functional Requirements & Constraints

- **Performance**
  - Surge calculation should be fast (not delay order placement).
  - Pricing should be consistent for orders placed at the same time.

- **Fairness**
  - Surge pricing should be transparent and not feel arbitrary.
  - Customers should understand why surge is applied.

### 6. Success Metrics

- Surge pricing effectively balances demand with available capacity.
- Order completion rate remains high even during peak hours.
- Customer complaints about pricing are manageable.

### 7. Open Questions (for you to decide)

- How do you define surge zones (by city, neighborhood, zip code)?
- How frequently do you recalculate surge multipliers?
- How do you prevent surge pricing from driving away too many customers?
