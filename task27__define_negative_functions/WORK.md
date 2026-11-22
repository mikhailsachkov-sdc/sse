# Negative Functions of the Process: Online Food Delivery

## 1. Main Process

**Main process:** Food order fulfilment (same as Task 26).

| Step | Activity |
|---|---|
| 1 | Customer places the order |
| 2 | Restaurant accepts the order |
| 3 | Restaurant prepares the food |
| 4 | Courier picks up the order |
| 5 | Courier delivers the order to the customer |

---

## 2. Negative Functions

Actions in the process that cause harm.

| # | Step | Negative function |
|---|---|---|
| 1 | 1 Place order | App shows an item as available although the restaurant has run out |
| 2 | 2 Accept order | Restaurant rejects the order after the customer has already paid |
| 3 | 3 Prepare food | Kitchen prioritises dine-in guests and delays delivery orders |
| 4 | 4 Pick up | Courier picks up the wrong order at a busy restaurant |
| 5 | 5 Deliver | Insulated bag fails to keep the food hot during a long trip |

## 3. Negative Results

Unwanted outputs of the process.

| # | Negative result | Caused at step |
|---|---|---|
| 1 | Order cancelled and refunded | 1, 2 |
| 2 | Cold or soggy food | 3, 5 |
| 3 | Missing or wrong items in the order | 3, 4 |
| 4 | Late delivery | 3, 4, 5 |
| 5 | Spilled or damaged food | 5 |

## 4. Non-Added-Value Operations

Operations that take time or resources but add no value for the customer.

| # | Step | Operation |
|---|---|---|
| 1 | 2 Accept order | Order waits for the restaurant to notice and accept it manually |
| 2 | 4 Pick up | Courier waits idle at the restaurant because the food is not ready |
| 3 | 4 Pick up | Food waits on the counter because no courier has arrived yet |
| 4 | 5 Deliver | Detour to deliver another batched order first |
| 5 | 5 Deliver | Courier searches for the entrance and calls the customer at the door |

## 5. Bottlenecks

Steps that limit the speed of the whole process.

| # | Step | Bottleneck | Why it limits the process |
|---|---|---|---|
| 1 | 3 Prepare food | **Kitchen capacity at peak hours** | All orders queue for the same cooks and equipment at lunch and dinner time |
| 2 | 4 Pick up | **Courier availability at peak hours** | Too few free couriers nearby when demand spikes, so ready food waits |
| 3 | 5 Deliver | **Last 50 metres** | Finding the building, entrance and apartment takes disproportionate time |

```mermaid
flowchart LR
    S1["1. Place order"] --> S2["2. Accept order"] --> S3["3. Prepare food<br/>⚠ kitchen capacity"] --> S4["4. Pick up<br/>⚠ courier availability"] --> S5["5. Deliver<br/>⚠ last 50 metres"]

    style S3 stroke:#DC2626,stroke-width:3px
    style S4 stroke:#DC2626,stroke-width:3px
    style S5 stroke:#DC2626,stroke-width:3px
```

*Red outline = bottleneck step*

