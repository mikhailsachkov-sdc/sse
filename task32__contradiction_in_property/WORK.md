# Contradiction in Property: Live Courier Tracking

## 1. Pair of Contradictions in Requirements

Based on the contradiction from Task 11 (live courier tracking in the courier app).

| # | Contradiction in requirements |
|---|---|
| TC1 | **If** the courier app sends its location often (every 2 seconds), **then** customers get accurate, smooth live tracking and a reliable ETA, **but** the courier's phone battery drains fast and backend load grows. |
| TC2 | **If** the courier app sends its location rarely (every 30 seconds), **then** the courier's battery lasts the whole shift and backend load stays low, **but** the courier marker jumps on the map and the ETA is inaccurate. |

| Requirement | Description |
|---|---|
| **Requirement 1** | Provide accurate, smooth live tracking for the customer |
| **Requirement 2** | Save the courier's phone battery and backend capacity |

## 2. Object and Property

| | |
|---|---|
| **Object** | Courier app location reporting |
| **Property** | Location update interval |

## 3. Values

| | Value | Serves |
|---|---|---|
| **Value 1** | Short (≈ 2 seconds) | Requirement 1 — accurate tracking |
| **Value 2** | Long (≈ 30 seconds) | Requirement 2 — battery and backend savings |

## 4. Contradiction in Property

> The **location update interval** of the **courier app location reporting** must be **short**, to **provide accurate, smooth live tracking for the customer**, and
> the **location update interval** of the **courier app location reporting** must be **long**, to **save the courier's phone battery and backend capacity**.


