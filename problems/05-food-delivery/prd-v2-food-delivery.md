## PRD – Food Delivery Platform V2 (Order Tracking)

### 1. Summary

Extend the food delivery platform to provide **real-time order tracking** so customers can see the status of their orders and estimated delivery times.

### 2. Goals

- Provide **real-time order status updates** to customers.
- Show **estimated delivery time** based on order progress.
- Enable customers to track orders from placement to delivery.

### 3. Non-goals

- No live GPS tracking of delivery drivers yet.
- No dynamic ETA recalculation based on traffic.
- No multi-restaurant orders or complex routing.

### 4. New/Updated Functional Requirements (on top of V1)

- **Enhanced Order Status**
  - Add more granular statuses:
    - placed,
    - confirmed,
    - preparing,
    - ready,
    - out for delivery,
    - delivered.
  - Track status change timestamps.

- **Order Tracking**
  - Customers can view:
    - current order status,
    - status history with timestamps,
    - estimated time remaining for each stage.
  - Real-time updates when status changes.

- **Estimated Delivery Time**
  - Calculate and display estimated delivery time:
    - based on restaurant prep time,
    - estimated delivery duration,
    - current order status.

- **Notifications**
  - Push notifications or SMS when order status changes.
  - Notify customers when order is out for delivery and delivered.

### 5. Non-functional Requirements & Constraints

- **Real-time Updates**
  - Status changes should be visible to customers within seconds.
  - Support for multiple customers tracking orders simultaneously.

- **Scalability**
  - Handle many concurrent order tracking requests.
  - Efficiently push updates to connected clients.

### 6. Success Metrics

- Customers receive order status updates within a few seconds of changes.
- Estimated delivery times are reasonably accurate.
- Order tracking feature does not degrade overall system performance.

### 7. Open Questions (for you to decide)

- How do you push real-time updates to customers (WebSockets, polling, server-sent events)?
- How do you calculate estimated delivery times?
- How do you handle customers who close the app and return later?
