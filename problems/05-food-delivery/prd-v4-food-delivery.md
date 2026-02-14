## PRD – Food Delivery Platform V4 (Live Location Tracking)

### 1. Summary

Add **live GPS location tracking** for delivery drivers so customers can see the real-time location of their order and get accurate ETAs.

### 2. Goals

- Provide **real-time GPS tracking** of delivery drivers.
- Show customers the **live location** of their order on a map.
- Calculate **accurate ETAs** based on current location and traffic.

### 3. Non-goals

- No route optimization for drivers (they choose their own routes).
- No multi-stop batching or driver assignment algorithms (can be simplified).

### 4. New/Updated Functional Requirements (on top of V1–V3)

- **Driver Location Tracking**
  - Delivery drivers share their GPS location periodically (e.g., every 10–30 seconds).
  - Store location updates for active deliveries.
  - Track driver location from restaurant pickup to customer delivery.

- **Live Tracking UI**
  - Customers see:
    - map view with driver's current location,
    - customer's delivery address,
    - restaurant location,
    - estimated route.
  - Location updates in near real-time.

- **Dynamic ETA**
  - Calculate ETA based on:
    - driver's current location,
    - destination address,
    - real-time traffic data (if available),
    - historical delivery times.
  - Update ETA as driver moves.

- **Driver App Integration**
  - Drivers use mobile app to:
    - accept delivery assignments,
    - share location,
    - mark order as picked up,
    - mark order as delivered.

### 5. Non-functional Requirements & Constraints

- **Real-time Performance**
  - Location updates should appear to customers within seconds.
  - Support many concurrent active deliveries being tracked.

- **Battery & Data Efficiency**
  - Location sharing should be efficient (not drain driver's phone battery excessively).
  - Minimize data usage for location updates.

- **Privacy**
  - Drivers' location should only be shared with relevant customers.
  - Location data should be deleted after delivery completion (or after retention period).

### 6. Success Metrics

- Customers can see driver location updates within a few seconds.
- ETA accuracy improves compared to static estimates.
- System handles hundreds of concurrent active deliveries being tracked.

### 7. Open Questions (for you to decide)

- How do you handle location updates when drivers are offline or have poor connectivity?
- How do you balance update frequency with battery/data usage?
- How do you handle edge cases (driver takes wrong route, traffic accidents, etc.)?
