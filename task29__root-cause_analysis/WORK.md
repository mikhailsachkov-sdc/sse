# Root-Cause Analysis: Online Food Delivery

## 1. Object for Analysis

**Object:** Food order fulfilment process (Tasks 26–28) - from food preparation to handover to the customer.

## 2. Undesirable Effect

**Undesirable effect:** The customer receives **cold food**.

---

## 3–4. Cause-Effect Chains

| Undesirable effect | Cause (level 1) | Cause (level 2) | Cause (level 3) |
|---|---|---|---|
| Customer receives cold food | **C1. Food waits too long between cooking and pickup** | C1.1 Courier arrives after the food is ready | Too few free couriers nearby at peak hours |
| | | C1.2 Kitchen starts cooking as soon as the order is accepted | Cooking start is not synchronised with the courier's arrival time |
| | **C2. Delivery trip takes too long** | C2.1 Courier makes a detour for a second, batched order | Dispatch prioritises courier utilisation over food temperature |
| | | C2.2 Courier spends time finding the entrance and apartment | Customer did not provide delivery instructions |
| | **C3. Packaging does not keep the food hot** | C3.1 Restaurant uses containers not designed for transport | Platform sets no packaging standards for restaurants |
| | | C3.2 Courier's insulated bag is worn out | Couriers buy and maintain their own bags without checks |

```mermaid
flowchart RL
    E["❌ Customer receives cold food"]

    C1["C1. Food waits too long<br/>between cooking and pickup"] --> E
    C2["C2. Delivery trip<br/>takes too long"] --> E
    C3["C3. Packaging does not<br/>keep the food hot"] --> E

    C11["C1.1 Courier arrives after<br/>the food is ready"] --> C1
    C12["C1.2 Cooking starts as soon<br/>as the order is accepted"] --> C1
    C21["C2.1 Detour for a<br/>batched order"] --> C2
    C22["C2.2 Time spent finding<br/>entrance and apartment"] --> C2
    C31["C3.1 Containers not designed<br/>for transport"] --> C3
    C32["C3.2 Worn-out<br/>insulated bag"] --> C3

    R1["Too few free couriers<br/>at peak hours"] --> C11
    R2["Cooking not synchronised<br/>with courier arrival"] --> C12
    R3["Dispatch prioritises courier<br/>utilisation over food temperature"] --> C21
    R4["No delivery instructions<br/>from the customer"] --> C22
    R5["No packaging standards<br/>from the platform"] --> C31
    R6["Couriers maintain own bags<br/>without checks"] --> C32
```

*Arrows point from cause to effect. The rightmost column holds the deepest causes in each chain.*


