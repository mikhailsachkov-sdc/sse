# Interaction Matrix: Online Food Delivery Platform

## Prompt Used

> Build interactions matrix for the example - online food delivery platform. The matrix includes super-system, system and other super-system parts, components of the system and components of the order and dispatch backend.

---

## 1. System, Subsystems and Components

| Level | ID | Element | Main role / interactions |
|---|---|---|---|
| Super-system | **SS** | Urban food service ecosystem | Connects customers, restaurants, couriers and the platform |
| System | **S** | Online food delivery platform | Coordinates food ordering, payment and delivery |
| Super-system part | **E1** | Customers | Interact with the customer interface and order backend |
| Super-system part | **E2** | Restaurants | Interact with restaurant management and order backend |
| Super-system part | **E3** | Couriers | Interact with courier dispatch and tracking |
| Component | **C1** | Customer interface | Communicates with order backend and payment module |
| Component | **C2** | Restaurant management | Communicates with order backend |
| Component | **C3** | Order and dispatch backend | Coordinates all order and delivery operations |
| Component | **C4** | Payment module | Processes payments and refunds |
| Component | **C5** | Logistics and routing | Supports courier allocation and navigation |
| Component | **C6** | Communication | Distributes notifications and messages |
| Component | **C7** | Data and analytics | Collects data from all platform components |
| Sub-component | **O1** | Order intake and validation | Receives and validates customer orders |
| Sub-component | **O2** | Order lifecycle management | Controls order status and progress |
| Sub-component | **O3** | Restaurant order coordination | Sends orders and receives restaurant updates |
| Sub-component | **O4** | Courier assignment and dispatch | Selects and assigns couriers |
| Sub-component | **O5** | Delivery tracking and monitoring | Tracks delivery progress |
| Sub-component | **O6** | Exception and cancellation management | Handles cancellations, failures and delays |

*Note: in this model the order and dispatch backend (C3) groups the order management and courier management components from Task 21, so the platform has 7 components instead of 8.*

**Legend for all matrices:** ● = direct interaction · - = no significant direct interaction

---

## 2. Super-system Level Matrix

| | SS | S | E1 | E2 | E3 |
|---|:-:|:-:|:-:|:-:|:-:|
| **SS** Ecosystem | - | ● | ● | ● | ● |
| **S** Platform | ● | - | ● | ● | ● |
| **E1** Customers | ● | ● | - | ● | ● |
| **E2** Restaurants | ● | ● | ● | - | ● |
| **E3** Couriers | ● | ● | ● | ● | - |

| Interaction | Description |
|---|---|
| Platform ↔ Customers | Customers submit orders, payments, delivery details and feedback; the platform provides menus, confirmations and tracking |
| Platform ↔ Restaurants | The platform sends orders and receives acceptance, availability and preparation updates |
| Platform ↔ Couriers | The platform assigns deliveries and receives availability, location and delivery status |
| Customers ↔ Restaurants | Customers communicate food preferences or special instructions |
| Customers ↔ Couriers | Customers receive food and give delivery instructions |
| Restaurants ↔ Couriers | Couriers collect prepared orders from restaurants |

Some of these interactions happen outside the platform, directly between ecosystem participants.

---

## 3. System Level Matrix - Platform Components

| | C1 | C2 | C3 | C4 | C5 | C6 | C7 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **C1** Customer interface | - | - | ● | ● | - | ● | ● |
| **C2** Restaurant management | - | - | ● | - | - | ● | ● |
| **C3** Order and dispatch backend | ● | ● | - | ● | ● | ● | ● |
| **C4** Payment module | ● | - | ● | - | - | ● | ● |
| **C5** Logistics and routing | - | - | ● | - | - | ● | ● |
| **C6** Communication | ● | ● | ● | ● | ● | - | ● |
| **C7** Data and analytics | ● | ● | ● | ● | ● | ● | - |

| Interaction | Information exchanged |
|---|---|
| C1 ↔ C3 | Order submissions, order status, delivery information |
| C1 ↔ C4 | Payment details and payment results |
| C2 ↔ C3 | Order requests, acceptance, preparation status |
| C3 ↔ C4 | Payment authorisation requests, payment results, refund requests |
| C3 ↔ C5 | Courier assignments, locations, routes, delivery estimates |
| C3 ↔ C6 | Order events and status notifications |
| C5 ↔ C6 | Courier location and estimated delivery time notifications |
| All ↔ C7 | Operational data, transaction data, performance indicators |

---

## 4. Sub-system Level Matrix - Order and Dispatch Backend

| | O1 | O2 | O3 | O4 | O5 | O6 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **O1** Order intake and validation | - | ● | - | - | - | ● |
| **O2** Order lifecycle management | ● | - | ● | ● | ● | ● |
| **O3** Restaurant order coordination | - | ● | - | ● | - | ● |
| **O4** Courier assignment and dispatch | - | ● | ● | - | ● | ● |
| **O5** Delivery tracking and monitoring | - | ● | - | ● | - | ● |
| **O6** Exception and cancellation management | ● | ● | ● | ● | ● | - |

| Interaction | Description |
|---|---|
| O1 ↔ O2 | Validated orders go to lifecycle management, which controls their status |
| O1 ↔ O6 | Invalid orders or validation failures trigger exception handling |
| O2 ↔ O3 | Lifecycle management sends orders to restaurants and receives their responses |
| O2 ↔ O4 | Order status and restaurant readiness trigger courier dispatch |
| O2 ↔ O5 | Delivery events update the overall order status |
| O2 ↔ O6 | Cancellation and failure events change the order lifecycle |
| O3 ↔ O4 | Preparation information and food readiness coordinate courier assignment |
| O3 ↔ O6 | Restaurant rejection or preparation problems trigger exception handling |
| O4 ↔ O5 | Courier assignment is followed by location and delivery monitoring |
| O4 ↔ O6 | Courier rejection or unavailability triggers reassignment or exception handling |
| O5 ↔ O6 | Delivery delays and failed delivery attempts trigger exception handling |

```mermaid
flowchart LR
    O1["O1 Order intake<br/>and validation"]
    O2["O2 Order lifecycle<br/>management"]
    O3["O3 Restaurant order<br/>coordination"]
    O4["O4 Courier assignment<br/>and dispatch"]
    O5["O5 Delivery tracking<br/>and monitoring"]
    O6["O6 Exception and<br/>cancellation management"]

    O1 --- O2
    O1 --- O6
    O2 --- O3
    O2 --- O4
    O2 --- O5
    O2 --- O6
    O3 --- O4
    O3 --- O6
    O4 --- O5
    O4 --- O6
    O5 --- O6
```

---

## 5. Observations

1. **Hierarchical interaction:** the ecosystem contains the platform, which contains its components and sub-components. Each matrix shows one level of this hierarchy.
2. **Central coordinators:** the order and dispatch backend (C3) interacts with every other component at the system level. Inside it, lifecycle management (O2) and exception management (O6) interact with all other sub-components - they are the hubs of the backend.
3. **Cross-boundary interaction:** the platform depends on external participants. Customers, restaurants and couriers supply the information and resources the platform needs to fulfil its purpose.

