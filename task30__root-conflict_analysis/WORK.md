# Root-Conflict Analysis: Online Food Delivery

Based on the cause-effect diagram from Task 29 (undesirable effect: **customer receives cold food**).

## 1. Positive Results of Each Effect

Each effect on the diagram is checked for whether it also produces a positive result. An effect with a positive result is a source of contradiction.

| ID | Effect on the diagram | Positive result? | Positive result |
|---|---|:-:|---|
| C1 | Food waits too long between cooking and pickup | ✅ | The courier never has to wait for the food |
| C2 | Delivery trip takes too long | ❌ | — |
| C3 | Packaging does not keep the food hot | ✅ | Packaging is cheap and light |
| C1.1 | Courier arrives after the food is ready | ✅ | The courier does not wait idle at the restaurant |
| C1.2 | Kitchen starts cooking as soon as the order is accepted | ✅ | The food is ready as early as possible |
| C2.1 | Courier makes a detour for a batched order | ✅ | Fewer couriers needed; lower delivery cost |
| C2.2 | Courier spends time finding the entrance and apartment | ❌ | — |
| C3.1 | Containers not designed for transport | ✅ | Restaurants save on packaging cost |
| C3.2 | Courier's insulated bag is worn out | ✅ | The courier saves on replacing the bag |
| R1 | Too few free couriers nearby at peak hours | ✅ | Couriers are not idle and earn more per hour; lower labour cost |
| R2 | Cooking not synchronised with courier arrival | ✅ | Simple kitchen workflow — no prediction needed |
| R3 | Dispatch prioritises courier utilisation over food temperature | ✅ | Lower cost per delivery |
| R4 | No delivery instructions from the customer | ✅ | Faster checkout |
| R5 | No packaging standards from the platform | ✅ | Easy restaurant onboarding; freedom to choose packaging |
| R6 | Couriers maintain their own bags without checks | ✅ | No equipment cost or control effort for the platform |

---

## 2. Contradictions

Effects with the same underlying conflict are combined.

| # | Based on | Contradiction |
|---|---|---|
| K1 | C1, C1.1 | **If** the courier arrives after the food is ready, **then** the courier does not wait idle, **but** the food waits on the counter and cools down. |
| K2 | C1.2, R2 | **If** the kitchen starts cooking as soon as the order is accepted, **then** the food is ready as early as possible with a simple workflow, **but** the food may be ready long before the courier arrives and cools down. |
| K3 | C2.1, R3 | **If** one courier carries two orders, **then** fewer couriers are needed and delivery is cheaper, **but** the first order takes a detour and arrives colder. |
| K4 | R1 | **If** the platform keeps few couriers on shift, **then** couriers are busy and labour cost is low, **but** at peak hours no courier is free when the food is ready. |
| K5 | R4 | **If** customers are not asked for delivery instructions, **then** checkout is fast, **but** couriers lose time finding the entrance and the food cools down. |
| K6 | C3, C3.1, R5 | **If** restaurants use cheap packaging of their own choice, **then** packaging cost is low and onboarding is easy, **but** the packaging does not keep the food hot. |
| K7 | C3.2, R6 | **If** couriers maintain their own bags without checks, **then** the platform has no equipment cost, **but** worn-out bags do not keep the food hot. |

---

## 3. Check of Contradiction Pairs

Each contradiction is checked with its **inverse**: if the cause is reversed, the undesirable effect disappears, but the positive result is lost (or the opposite problem appears). If the inverse also holds, the pair is valid — it is a real contradiction, not just a defect.

| # | Direct | Inverse | Valid pair |
|---|---|---|:-:|
| K1 | Courier arrives late --> no idle courier, but food cools | Courier arrives early --> food picked up hot, but **courier waits idle** | ✅ |
| K2 | Cook immediately --> food ready early, but cools while waiting | Cook later --> food fresh at pickup, but **risk of late food and more complex workflow** | ✅ |
| K3 | Batch orders --> cheaper, but first order colder | One order per courier --> food hot, but **more couriers and higher cost** | ✅ |
| K4 | Few couriers --> low cost, but none free at peak | Many couriers --> always someone free, but **couriers idle and earn less off-peak** | ✅ |
| K5 | No instructions --> fast checkout, but courier searches | Mandatory instructions --> courier finds door fast, but **slower checkout and abandoned orders** | ✅ |
| K6 | Cheap packaging --> low cost, but food cools | Thermal packaging --> food stays hot, but **higher cost and harder onboarding** | ✅ |
| K7 | Own bags, no checks --> no cost, but worn bags | Platform supplies and checks bags --> good bags, but **equipment cost and control effort** | ✅ |

All seven pairs are valid: in each case, removing the cause of cold food costs the system a positive result.

