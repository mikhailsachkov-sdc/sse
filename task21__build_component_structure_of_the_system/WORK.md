# Component Structure: Online Food Delivery Platform

## Prompts Used

**Prompt 1**

> Generate functional model for online food delivery platform where the super-system is an urban food service ecosystem that includes the food delivery platform, restaurants, couriers and customers. Decompose the food delivery platform to components.

**Prompt 2**

> Decompose the order and dispatch backend and the payment module.

---

## Hierarchy Overview

| Level | Element |
|---|---|
| **0 - Super-system** | Urban food service ecosystem |
| **1 - System** | Online food delivery platform |
| **2 - Components** | 8 platform components |
| **3 - Sub-components** | Decomposition of the Order and Dispatch Backend and the Payment Module (6 each) |
| **4 - Functions** | Lower-level functions of each sub-component |

```mermaid
flowchart TB
    SS["LEVEL 0 · SUPER-SYSTEM<br/>Urban food service ecosystem"]

    CU([Customers])
    RE([Restaurants])
    CO([Couriers])
    P["LEVEL 1 · SYSTEM<br/>Online food delivery platform"]

    SS --> CU & RE & CO & P

    C1["1. Customer interface"]
    C2["2. Restaurant management"]
    C3["3. Order management"]
    C4["4. Courier management"]
    C5["5. Payment management"]
    C6["6. Logistics and routing"]
    C7["7. Communication"]
    C8["8. Data and analytics"]

    P --> C1 & C2 & C3 & C4 & C5 & C6 & C7 & C8

    subgraph ODB["Order and Dispatch Backend (level 3 decomposition)"]
        C3
        C4
        C6
    end

    subgraph PM["Payment Module (level 3 decomposition)"]
        C5
    end
```

---

## Level 0 - Super-system

**Super-system:** Urban food service ecosystem

| Element | Type | Role in the ecosystem |
|---|---|---|
| **Customers** | Stakeholder (customer) | Browse restaurants, order food, pay and receive deliveries |
| **Restaurants** | Stakeholder | Prepare food, manage menus, accept and fulfil orders |
| **Couriers** | Stakeholder | Collect prepared orders and deliver them to customers |
| **Food delivery platform** | System under analysis | Coordinates transactions, information, payments and delivery logistics |

**Overall function of the super-system:** Transform customer food requirements, restaurant resources and courier capacity into successfully delivered food orders and completed financial transactions.

### External actors interfacing with the platform

| External actor | Interface | Exchanged |
|---|---|---|
| Customers | Customer interface | Orders, preferences, payments, feedback |
| Restaurants | Restaurant management interface | Menus, availability, order acceptance, preparation status |
| Couriers | Courier app | Availability, location, delivery status |
| Banks and payment providers | Payment API | Payment authorisation and settlement |
| Mapping and navigation providers | Logistics API | Maps, traffic, routes |
| Notification providers | Communication API | SMS, email, push notifications |
| Regulatory authorities | Compliance and reporting interfaces | Operational and financial information |

---

## Level 1 - System

**System:** Online food delivery platform - the central coordination system. It does not prepare food or physically deliver it; it connects the ecosystem participants and manages the processes required to complete an order.

**Shared technical infrastructure:** Database · APIs · Security · Cloud infrastructure

---

## Level 2 - Components

| # | Component | Purpose | Key functions |
|---|---|---|---|
| 1 | **Customer interface** | Let customers interact with the platform | Registration, authentication, profile, restaurant search, menu browsing, cart, order submission, addresses, order tracking, ratings |
| 2 | **Restaurant management** | Let restaurants participate in the ecosystem | Registration, menu and price management, availability updates, order acceptance/rejection, preparation time estimates, status updates |
| 3 | **Order management** | Coordinate the complete order lifecycle | Order creation, validation, confirmation, transmission to restaurant, status management, cancellation, modification, history |
| 4 | **Courier management** | Coordinate the couriers | Registration and verification, availability, delivery assignment, acceptance/rejection, pickup confirmation, proof of delivery |
| 5 | **Payment management** | Manage financial transactions | Payment methods, authorisation, processing, refunds, settlement, courier compensation, commissions, fraud detection |
| 6 | **Logistics and routing** | Optimise the physical movement of orders | Courier-order matching, location tracking, route calculation, ETA calculation, prioritisation, multi-order coordination |
| 7 | **Communication** | Exchange information between participants | Order notifications, restaurant alerts, courier notifications, customer–courier messaging, support requests, delay alerts |
| 8 | **Data and analytics** | Analyse operations to improve performance | Data collection, order and performance analysis, customer behaviour, demand forecasting, reporting |

### Interactions between components

| From | To | Information exchanged |
|---|---|---|
| Customer interface | Order management | Order details and customer requirements |
| Order management | Restaurant management | New order requests |
| Restaurant management | Order management | Acceptance, rejection, preparation status |
| Order management | Payment management | Order value and payment request |
| Payment management | Order management | Payment authorisation or failure |
| Order management | Courier management | Delivery request |
| Courier management | Logistics and routing | Courier availability and location |
| Logistics and routing | Courier management | Assignment and route instructions |
| Courier management | Order management | Pickup and delivery status |
| Communication | All components | Notifications and messages |
| All components | Data and analytics | Operational and transaction data |

---

## Level 3 and 4 - Sub-components and Functions

Two components were decomposed further:

| Level 3 module | Covers level 2 components |
|---|---|
| **Order and Dispatch Backend** | 3. Order management · 4. Courier management · 6. Logistics and routing |
| **Payment Module** | 5. Payment management |

### A. Order and Dispatch Backend

**Purpose:** Manage the food order lifecycle and coordinate the assignment and delivery of orders by couriers.

```mermaid
flowchart TB
    ODB["Order and Dispatch Backend"]
    ODB --> A1["1. Order intake<br/>and validation"]
    ODB --> A2["2. Order lifecycle<br/>management"]
    ODB --> A3["3. Restaurant order<br/>coordination"]
    ODB --> A4["4. Courier assignment<br/>and dispatch"]
    ODB --> A5["5. Delivery tracking<br/>and monitoring"]
    ODB --> A6["6. Exception and<br/>cancellation management"]
```

| # | Sub-component (level 3) | Purpose | Functions (level 4) |
|---|---|---|---|
| A1 | **Order intake and validation** | Receive orders and check they are valid | Receive submission · validate customer, address and items · check availability · calculate subtotal, fee and total · check minimum order and restrictions · generate order ID · create order record |
| A2 | **Order lifecycle management** | Control the order from creation to completion | Initialise status · confirm submission · update status · verify valid transitions · record timestamps · maintain history · confirm completion |
| A3 | **Restaurant order coordination** | Coordinate with restaurants | Identify restaurant · transmit order · notify restaurant · receive acceptance/rejection · receive preparation time · monitor preparation · notify dispatch when ready |
| A4 | **Courier assignment and dispatch** | Select and assign a courier | Get available couriers · check location and distance to restaurant · evaluate capacity · estimate arrival · rank couriers · send delivery offer · receive acceptance · reassign if needed |
| A5 | **Delivery tracking and monitoring** | Monitor the physical delivery | Receive GPS location · track movement · confirm arrival and pickup · estimate delivery time · detect delays · record proof of delivery · confirm completion |
| A6 | **Exception and cancellation management** | Handle events that interrupt fulfilment | Receive and validate cancellations · process restaurant rejection · detect courier unavailability · reassign courier · handle delays and failed deliveries · escalate · request refunds · record failure reasons |

**Order lifecycle (managed by A2):**

```mermaid
stateDiagram-v2
    state "Payment authorised" as Authorised
    state "Sent to restaurant" as Sent
    state "Ready for pickup" as Ready
    state "Picked up" as PickedUp
    state "In delivery" as InDelivery

    [*] --> Created
    Created --> Authorised
    Authorised --> Sent
    Sent --> Accepted
    Accepted --> Preparing
    Preparing --> Ready
    Ready --> PickedUp
    PickedUp --> InDelivery
    InDelivery --> Delivered
    Delivered --> [*]

    Created --> Cancelled
    Sent --> Cancelled
    Accepted --> Cancelled
    InDelivery --> Failed
    Cancelled --> [*]
    Failed --> [*]
```

### B. Payment Module

**Purpose:** Manage financial transactions for food orders - authorisation, capture, refunds and settlement.

```mermaid
flowchart TB
    PM["Payment Module"]
    PM --> B1["1. Payment request<br/>management"]
    PM --> B2["2. Payment method<br/>management"]
    PM --> B3["3. Payment<br/>processing"]
    PM --> B4["4. Refund and<br/>reversal management"]
    PM --> B5["5. Financial distribution<br/>and settlement"]
    PM --> B6["6. Transaction monitoring<br/>and security"]
```

| # | Sub-component (level 3) | Purpose | Functions (level 4) |
|---|---|---|---|
| B1 | **Payment request management** | Receive and validate payment requests | Receive request from order backend · get order ID and amount · validate amount and order–payment link · check transaction status · generate transaction ID · create payment record |
| B2 | **Payment method management** | Manage customers' payment methods | Register method · store payment token securely · validate · retrieve saved methods · set default · update preferences · remove · check compatibility |
| B3 | **Payment processing** | Execute transactions via payment providers | Select provider · send request · authenticate where required · request authorisation · capture payment · handle declines and errors · confirm payment · update status |
| B4 | **Refund and reversal management** | Return funds when orders are cancelled | Receive refund request · validate eligibility · find original transaction · calculate amount · process full or partial refund · void/reverse · confirm · notify order backend and customer |
| B5 | **Financial distribution and settlement** | Split money between restaurant, courier and platform | Calculate restaurant payable, commission, delivery fee and courier pay · apply discounts · account for taxes · generate settlement records · initiate payouts · reconcile with provider |
| B6 | **Transaction monitoring and security** | Protect transactions and data integrity | Monitor activity · detect suspicious patterns · assess fraud risk · prevent duplicate payments · keep logs · monitor provider availability · reconcile · audit reports · enforce data security |

*Note: sensitive card details should be handled by a compliant payment provider; the platform stores only payment tokens.*

### Interaction between the two modules

| Step | Order and Dispatch Backend | Payment Module |
|---|---|---|
| 1 | Creates customer order | - |
| 2 | Sends payment request | Receives payment request |
| 3 | Waits for payment result | Authorises payment |
| 4 | Receives payment confirmation | Returns authorisation result |
| 5 | Sends order to restaurant | - |
| 6 | Coordinates preparation and dispatch | - |
| 7 | Confirms delivery completion | Captures payment (if only authorised) |
| 8 | Sends refund request if necessary | Processes refund |
| 9 | Records completed order | Records transaction and settlement |

### Responsibility boundaries

| Responsibility | Module |
|---|---|
| Validate order contents and calculate order total | Order and Dispatch Backend |
| Control order status | Order and Dispatch Backend |
| Handle restaurant responses | Order and Dispatch Backend |
| Assign courier and calculate route | Order and Dispatch Backend |
| Track delivery progress | Order and Dispatch Backend |
| Authorise and capture payment | Payment Module |
| Calculate platform commission | Payment Module |
| Process refunds | Payment Module |
| Pay restaurants and couriers | Payment Module |
| Keep financial transaction records | Payment Module |

- **Order and Dispatch Backend** controls the **operational flow**: orders, restaurants, couriers.
- **Payment Module** controls the **financial flow**: payments, refunds, commissions, settlement.

