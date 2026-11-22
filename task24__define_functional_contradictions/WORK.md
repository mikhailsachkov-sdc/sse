# Functional Contradictions: Online Food Delivery Platform

## 1. Function Structure of the System

The analysis uses the function structure from Tasks 21–23:

- **Super-system parts:** Customers, Restaurants, Couriers
- **Platform components:** Customer interface · Restaurant management · Order and dispatch backend · Payment module · Logistics and routing · Communication · Data and analytics

Negative function types (Task 23): **H** harmful · **I** insufficient · **E** excessive · **PC** poorly controllable · **M** missing

---

## 2. Interrelated Pairs of Positive and Negative Functions

A pair is *interrelated* when the negative function is caused by the same action that delivers the positive function --> strengthening one strengthens the other.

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

### Contradiction 1 --> Status notifications

> **If** the communication component sends notifications about every order status change,
> **then** customers always know what is happening with their order,
> **but** they are overloaded with messages and start ignoring or disabling notifications --> including important ones.

**Physical contradiction:** Notifications must be **frequent** (to keep the customer informed) **and rare** (to avoid overload).

**Possible resolution (separation by condition):** Notify only on status changes that require attention or action (courier arriving, delay, problem); show all other updates silently in the app.

---

### Contradiction 2 --> Payment verification

> **If** the payment module applies strict verification to every payment,
> **then** fraudulent transactions are prevented,
> **but** honest customers face extra steps, slower checkout and abandoned orders.

**Physical contradiction:** Verification must be **strict** (to stop fraud) **and light** (to keep checkout fast).

**Possible resolution (separation by condition):** Risk-based verification --> strong checks only for risky transactions (new device, unusual amount); trusted repeat payments pass with minimal friction.

---

### Contradiction 3 --> Route re-optimisation

> **If** logistics and routing recalculates the courier's route every time traffic data changes,
> **then** the courier always follows the fastest route,
> **but** frequent route changes confuse couriers, distract them while riding, and can make the trip slower.

**Physical contradiction:** The route must **change** (to stay optimal) **and stay stable** (to be followed safely).

**Possible resolution (separation by condition):** Change the route only when the time saved exceeds a threshold (e.g., more than 3 minutes), and never during a manoeuvre.

---

### Contradiction 4 --> Timing of courier assignment

> **If** the order and dispatch backend assigns a courier as soon as the order is accepted,
> **then** a courier is guaranteed to be at the restaurant when the food is ready,
> **but** the courier often arrives too early and waits idle, losing earnings and blocking the restaurant entrance.

(Assigning late has the opposite effect: no waiting courier, but the food waits and cools down.)

**Physical contradiction:** The courier must be assigned **early** (so food is picked up immediately) **and late** (so the courier does not wait).

**Possible resolution (separation in time):** Assign the courier so that the predicted arrival time matches the restaurant's predicted ready time, using preparation-time estimates from restaurant management.

---

### Contradiction 5 --> Customer data collection

> **If** data and analytics collects detailed customer data (location, order history, behaviour),
> **then** the platform can give accurate, personalised recommendations,
> **but** large amounts of personal data increase privacy risks, regulatory exposure (GDPR) and the impact of a data breach.

**Physical contradiction:** Customer data must be **detailed** (for personalisation) **and minimal** (for privacy).

**Possible resolution (separation in space):** Keep detailed behavioural data on the customer's device for personalisation, and send only aggregated or anonymised data to central analytics.

---

## 4. Summary

| # | Contradiction | Must be… | …and also | Separation principle |
|---|---|---|---|---|
| 1 | Status notifications | Frequent | Rare | By condition |
| 2 | Payment verification | Strict | Light | By condition |
| 3 | Route re-optimisation | Changing | Stable | By condition |
| 4 | Courier assignment timing | Early | Late | In time |
| 5 | Customer data collection | Detailed | Minimal | In space |

**Observation:** In every pair the negative function is not a bug that can simply be removed --> it is the price of the positive function. Increasing the useful effect (more notifications, stricter checks, more data) automatically increases the harmful one. Resolving the contradiction means changing *when*, *where* or *under which condition* the function acts, rather than choosing a compromise value.

