# Intersected Processes: Online Food Delivery Platform

## 1. Main Process

**Main process:** Food order fulfilment - from order placement to delivery.

| Step | Activity |
|---|---|
| 1 | Customer places the order |
| 2 | Restaurant accepts the order |
| 3 | Restaurant prepares the food |
| 4 | Courier picks up the order |
| 5 | Courier delivers the order to the customer |

---

## 2. Intersected Processes

Processes that run independently of the main process but intersect with it at a specific step, sharing resources, data or participants.

| # | Intersected process | Owner | Intersects at step | Shared element |
|---|---|---|---|---|
| 1 | **Payment processing** | Payment module / payment provider | 1 Order placement, 5 Delivery (capture) | Order amount, transaction |
| 2 | **Menu and availability management** | Restaurant | 1 Order placement | Menu items and their availability |
| 3 | **Restaurant dine-in service** | Restaurant | 3 Food preparation | Kitchen staff and equipment |
| 4 | **Courier shift management** | Courier / platform | 4 Pickup | Courier availability |
| 5 | **Other deliveries of the same courier** (batching) | Order and dispatch backend | 4 Pickup, 5 Delivery | Courier's time and route |
| 6 | **City traffic** | City (external) | 5 Delivery | Roads and travel time |
| 7 | **Customer support** | Support team | Any step (when a problem occurs) | Order status and customer |
| 8 | **Data collection and analytics** | Data and analytics | All steps | Order events and timestamps |

```mermaid
flowchart LR
    S1["1. Place order"] --> S2["2. Accept order"] --> S3["3. Prepare food"] --> S4["4. Pick up"] --> S5["5. Deliver"]

    P1[Payment processing] -.-> S1
    P1 -.-> S5
    P2[Menu and availability management] -.-> S1
    P3[Restaurant dine-in service] -.-> S3
    P4[Courier shift management] -.-> S4
    P5[Other deliveries of the same courier] -.-> S4
    P5 -.-> S5
    P6[City traffic] -.-> S5
    P7[Customer support] -.-> S2
    P8[Data collection and analytics] -.-> S3
```

*Solid arrows = main process · dashed arrows = intersection points. Customer support and data collection can intersect at any step; one representative intersection is shown for each.*

