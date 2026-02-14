## PRD – Food Delivery Platform V1 (Basic Orders)

### 1. Summary

Build a **basic food ordering platform** where customers can browse restaurants, place orders, and restaurants can receive and process those orders. Focus on core order flow without advanced features.

### 2. Goals

- Enable customers to **browse restaurants and menus**.
- Allow customers to **place orders** for food items.
- Enable restaurants to **receive and manage orders**.
- Provide basic **order status** (placed, confirmed, preparing, ready).

### 3. Non-goals

- No real-time tracking or location services.
- No dynamic pricing or surge pricing.
- No delivery driver assignment or tracking.
- No payment processing (assume external payment gateway).
- No multi-city or geographic optimization.

### 4. Users & Use Cases

- **Customers**
  - Browse restaurants and menus.
  - Add items to cart and place orders.
  - View order status.

- **Restaurants**
  - Receive new orders.
  - Update order status (confirm, preparing, ready).
  - View order history.

### 5. Functional Requirements

- **Restaurant & Menu Management**
  - Restaurants can register and create profiles.
  - Restaurants can add menu items with:
    - name, description, price, availability status.
  - Customers can browse restaurants and view menus.

- **Order Placement**
  - Customers can:
    - add items to cart,
    - specify quantities,
    - place an order with delivery address.
  - System generates a unique order ID.
  - Order includes: items, quantities, total price, customer info, delivery address, timestamp.

- **Order Management**
  - Restaurants can view new orders.
  - Restaurants can update order status:
    - confirmed,
    - preparing,
    - ready for pickup.
  - Customers can view their order status.

- **Basic Notifications**
  - Customers receive confirmation when order is placed.
  - Restaurants receive notification of new orders.

### 6. Non-functional Requirements & Constraints

- **Traffic & Scale (V1)**
  - Suitable for a single city or region.
  - Moderate number of restaurants and customers.
  - Assume hundreds to low thousands of orders per day.

- **Performance**
  - Order placement should complete within a few seconds.
  - Menu browsing should be responsive.

- **Reliability**
  - Orders must not be lost once placed.
  - Order status updates should be durable.

- **Data Consistency**
  - Order state should be consistent (no duplicate orders, correct totals).

### 7. Success Metrics

- Orders are successfully placed and received by restaurants.
- Order status updates are reflected accurately.
- System handles expected daily order volume without issues.

### 8. Open Questions (for you to decide)

- How do you model restaurant availability (open/closed hours)?
- How do you handle concurrent order modifications?
- What happens if a restaurant is unavailable when an order is placed?
