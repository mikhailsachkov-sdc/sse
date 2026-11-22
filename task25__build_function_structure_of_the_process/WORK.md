# Functional Contradictions: Online Food Delivery Platform

## 1. Function Structure of the System

The analysis uses the function structure from Tasks 21–23:

- **Super-system parts:** Customers, Restaurants, Couriers
- **Platform components:** Customer interface · Restaurant management · Order and dispatch backend · Payment module · Logistics and routing · Communication · Data and analytics

Negative function types (Task 23): **H** harmful · **I** insufficient · **E** excessive · **PC** poorly controllable · **M** missing

---

## 2. Interrelated Pairs of Positive and Negative Functions

| # | Carrier | Positive function | Negative function | Type | Target |
|---|---|---|---|:-:|---|
| 1 | Communication | Informs customers about order status | Overloads customers with notifications | E | Customers |
| 2 | Payment module | Verifies payments to prevent fraud | Slows down and frustrates checkout | E | Customers |
| 3 | Logistics and routing | Re-optimises routes with fresh traffic data | Confuses couriers with frequent route changes | E | Couriers |
| 4 | Order and dispatch backend | Assigns a courier early so food is picked up immediately | Makes the courier wait idle at the restaurant | H | Couriers |
| 5 | Data and analytics | Collects customer data for personalised recommendations | Collects excessive personal data, creating privacy risk | E | Customers |

```mermaid
flowchart LR
    CM[Communication] -->|"✅ informs about status"| CU([Customers])
    CM -.->|"❌ overloads with notifications"| CU

    PM[Payment module] -->|"✅ prevents fraud"| CU
    PM -.->|"❌ slows checkout"| CU

    LR[Logistics and routing] -->|"✅ optimises routes"| CO([Couriers])
    LR -.->|"❌ frequent route changes"| CO

    OD[Order and dispatch backend] -->|"✅ early assignment, fast pickup"| CO
    OD -.->|"❌ idle waiting"| CO

    DA[Data and analytics] -->|"✅ personalisation"| CU
    DA -.->|"❌ privacy risk"| CU
```

*Solid arrow = positive function · dashed arrow = paired negative function*

---

## 3. Functional Contradictions

1. **If** the communication component sends notifications about every order status change, **then** customers always know what is happening with their order, **but** they are overloaded with messages and start ignoring or disabling notifications.

2. **If** the payment module applies strict verification to every payment, **then** fraudulent transactions are prevented, **but** honest customers face extra steps, slower checkout and abandoned orders.

3. **If** logistics and routing recalculates the courier's route every time traffic data changes, **then** the courier always follows the fastest route, **but** frequent route changes confuse and distract the courier.

4. **If** the order and dispatch backend assigns a courier as soon as the order is accepted, **then** a courier is at the restaurant when the food is ready, **but** the courier often arrives too early and waits idle, losing earnings.

5. **If** data and analytics collects detailed customer data, **then** the platform can give accurate, personalised recommendations, **but** large amounts of personal data increase privacy risks and GDPR exposure.

