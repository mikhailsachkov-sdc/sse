# Negative Functions: Online Food Delivery Platform

## Prompts Used

**Main prompt**

> Return to the functional model of the online food delivery platform. For the interactions between the components and the super-system parts, define the negative functions:
>
> 1. Harmful functions
> 2. Insufficient functions
> 3. Excessive functions
> 4. Poorly controllable functions
> 5. Missing functions
>
> For each negative function specify: carrier component --> action --> target component, the type of negative function, and a short explanation.
>
> Represent results in the table format: Carrier ! Action ! Target ! Type ! Explanation

**Additional prompt**

> Generate the code for Mermaid Online Editor to display the functional diagram of the online food delivery platform. Show useful functions as normal arrows and mark each type of negative function with a different arrow style or color, with a legend.

---

## 1. Function Structure of the System

The analysis uses the function structure from Tasks 21–22:

- **Super-system parts:** Customers, Restaurants, Couriers
- **Platform components:** C1 Customer interface · C2 Restaurant management · C3 Order and dispatch backend · C4 Payment module · C5 Logistics and routing · C6 Communication · C7 Data and analytics

## 2. Types of Negative Functions

| Code | Type | Definition |
|---|---|---|
| **H** | Harmful | Directly causes damage, losses, errors or undesirable effects |
| **I** | Insufficient | Exists but does not perform adequately or gives too little output |
| **E** | Excessive | Operates beyond what is necessary, creating unnecessary cost or workload |
| **PC** | Poorly controllable | Execution or results cannot be reliably controlled or predicted |
| **M** | Missing | A necessary function that does not exist or is not sufficiently implemented |

---

## 3. Overview: Component × Type

Each cell shows the target affected by that type of negative function.

| Component | H | I | E | PC | M |
|---|---|---|---|---|---|
| **C1** Customer interface | Customers | Customers | Customers | Customers | Customers |
| **C2** Restaurant management | Restaurants | Restaurants | Restaurants | Restaurants | Restaurants |
| **C3** Order and dispatch backend | Restaurants | Customers | Restaurants | Couriers | Restaurants |
| **C4** Payment module | Customers | Customers | Customers | Customers | Customers |
| **C5** Logistics and routing | Couriers | Couriers | Couriers | Customers | Couriers |
| **C6** Communication | Customers | Customers | Couriers | Restaurants | Couriers |
| **C7** Data and analytics | Restaurants | Restaurants | Customers | Customers | Couriers |

---

## 4. Negative Functions: Components --> Super-system Parts

### C1 Customer interface

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Exposes incorrect prices / delivery estimates to | Customers | H | Misleading information leads to poor customer decisions |
| Provides insufficient information to | Customers | I | Not enough information about ingredients, allergens or delivery conditions |
| Sends excessive notifications to | Customers | E | Too many promotional and status messages cause information overload |
| Fails to restrict unauthorised access by | Customers | PC | Weak authentication or session management allows account takeover |
| Omits accessibility support for | Customers | M | No support for users with visual, hearing or motor impairments |

### C2 Restaurant management

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Transmits incorrect orders to | Restaurants | H | Wrong order details cause food waste, preparation errors and losses |
| Provides insufficient demand information to | Restaurants | I | Restaurants lack reliable data for planning preparation and inventory |
| Sends excessive order requests to | Restaurants | E | Duplicate or unnecessary requests increase restaurant workload |
| Fails to control menu availability updates from | Restaurants | PC | Outdated availability leads to orders for unavailable food |
| Omits inventory synchronisation with | Restaurants | M | No automatic stock sync, so unavailable items can be ordered |

### C3 Order and dispatch backend

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Sends incorrect orders to | Restaurants | H | Wrong meals are prepared |
| Provides insufficient order status information to | Customers | I | Customers cannot understand the progress of their orders |
| Generates excessive order updates for | Restaurants | E | Unnecessary updates interrupt restaurant operations |
| Fails to control courier assignment to | Couriers | PC | Unpredictable assignments cause inefficient or conflicting deliveries |
| Omits automatic order recovery for | Restaurants | M | No automated recovery when restaurant communication fails |

### C4 Payment module

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Charges incorrect amounts to | Customers | H | Wrong payment calculations cause financial losses and disputes |
| Provides insufficient transaction information to | Customers | I | Payment status, fees or transaction details are unclear |
| Performs excessive payment verification on | Customers | E | Repeated verification slows payment and frustrates customers |
| Fails to control duplicate transactions involving | Customers | PC | Uncontrolled retries or errors cause duplicate charges |
| Omits automatic refund processing for | Customers | M | Eligible refunds wait for manual intervention |

### C5 Logistics and routing

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Assigns inefficient routes to | Couriers | H | Poor routes increase delivery time and transport costs |
| Provides insufficient navigation information to | Couriers | I | Couriers lack adequate route or destination information |
| Generates excessive route changes for | Couriers | E | Frequent unnecessary changes confuse couriers and reduce efficiency |
| Fails to control estimated delivery times for | Customers | PC | Inaccurate, unpredictable ETAs reduce customer trust |
| Omits traffic-aware route optimisation for | Couriers | M | Changing traffic conditions are not taken into account |

### C6 Communication

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Sends misleading notifications to | Customers | H | Customers miss deliveries or misunderstand order status |
| Provides insufficient delivery updates to | Customers | I | Customers are not informed about delays or courier progress |
| Sends excessive notifications to | Couriers | E | Too many alerts distract couriers and endanger safe driving |
| Fails to control notification delivery to | Restaurants | PC | Notifications are delayed, duplicated or inconsistent |
| Omits an emergency communication channel for | Couriers | M | No dedicated channel for urgent delivery or safety issues |

### C7 Data and analytics

| Action | Target | Type | Explanation |
|---|---|:-:|---|
| Provides incorrect performance reports to | Restaurants | H | Wrong data leads to poor business decisions |
| Provides insufficient demand forecasts to | Restaurants | I | Restaurants cannot plan inventory and staffing |
| Collects excessive personal information from | Customers | E | Unnecessary data collection increases privacy risks |
| Fails to control access to data of | Customers | PC | Poor access control risks unauthorised disclosure of customer data |
| Omits courier performance and safety indicators for | Couriers | M | Delivery safety and working conditions are not evaluated |

---

## 5. Negative Functions Between Platform Components

| Carrier | Action | Target | Type | Explanation |
|---|---|---|:-:|---|
| C1 Customer interface | Transmits incomplete order data to | C3 Order and dispatch backend | I | Missing delivery instructions or details complicate processing |
| C3 Order and dispatch backend | Sends duplicate payment requests to | C4 Payment module | H | Multiple authorisations or charges for one order |
| C4 Payment module | Delays payment confirmation to | C3 Order and dispatch backend | I | Slow confirmation delays restaurant order processing |
| C2 Restaurant management | Sends outdated menu information to | C1 Customer interface | H | Customers order unavailable items |
| C3 Order and dispatch backend | Assigns multiple couriers to one delivery for | Couriers | H | Duplicate assignments cause resource conflicts and confusion |
| C5 Logistics and routing | Provides outdated location information to | C3 Order and dispatch backend | I | Courier assignment is based on inaccurate locations |
| C6 Communication | Sends excessive event notifications to | C7 Data and analytics | E | Unnecessary event records increase processing and storage load |
| C7 Data and analytics | Provides uncontrolled access to operational data to | Other components | PC | Weak data governance creates security and integrity risks |
| C4 Payment module | Omits payment reconciliation with | C7 Data and analytics | M | Payment records cannot be reliably matched with completed orders |
| C3 Order and dispatch backend | Fails to notify cancellation events to | C4 Payment module | M | Payments stay authorised or get captured despite cancellation |
| C6 Communication | Delivers delayed status updates to | C1 Customer interface | I | The customer interface shows outdated order information |
| C3 Order and dispatch backend | Fails to synchronise order states with | C2 Restaurant management | PC | Conflicting statuses cause duplicate preparation or missed orders |

---

## 6. Summary by Type

| Type | Examples | Potential consequences |
|---|---|---|
| **Harmful** | Incorrect payments, duplicate orders, misleading notifications | Financial losses, food waste, customer dissatisfaction |
| **Insufficient** | Inadequate tracking, poor demand forecasts, unclear transaction information | Delays, inefficient operations, uncertainty |
| **Excessive** | Too many notifications, unnecessary verification, excessive data collection | Workload, frustration, resource consumption |
| **Poorly controllable** | Unpredictable courier assignment, duplicate payment processing, uncontrolled data access | Operational instability, security risks, errors |
| **Missing** | No automatic refunds, no traffic-aware routing, no emergency communication | Unresolved failures, inefficient delivery, safety risks |

---

## 7. Recommendations

| Component | Required improvements |
|---|---|
| **Order and dispatch backend** | Reliable order-state synchronisation, duplicate assignment prevention, automated exception handling |
| **Payment module** | Duplicate transaction prevention, payment reconciliation, automated refunds |
| **Logistics and routing** | Accurate location data, traffic-aware routing, reliable delivery estimates |
| **Communication** | Controlled notification frequency, timely status updates, emergency channel |
| **Data and analytics** | Data quality controls, privacy protection, courier safety monitoring |

**Note on missing functions:** a missing function is not an action an existing component performs. The *carrier* shows where the function should be implemented, the *action* describes the absent capability, and the *target* is the element affected by its absence.

---

## 8. Functional Diagram with Negative Functions

| Function type | Arrow appearance |
|---|---|
| Useful | Default grey arrow |
| **Harmful (H)** | Red solid |
| **Insufficient (I)** | Orange dashed |
| **Excessive (E)** | Purple dotted |
| **Poorly controllable (PC)** | Blue dash-dot, cross end |
| **Missing (M)** | Grey thick line, no arrowhead |

```mermaid
flowchart TB

    %% SUPER-SYSTEM
    subgraph SS["SUPER-SYSTEM: URBAN FOOD SERVICE ECOSYSTEM"]
        CU["Customers"]
        RE["Restaurants"]
        CO["Couriers"]
    end

    %% SYSTEM
    subgraph SYS["SYSTEM: ONLINE FOOD DELIVERY PLATFORM"]

        CI["Customer Interface"]
        RM["Restaurant Management"]
        OD["Order and Dispatch Backend"]
        PM["Payment Module"]
        LR["Logistics and Routing"]
        CM["Communication"]
        DA["Data and Analytics"]

        subgraph ODS["ORDER AND DISPATCH BACKEND - DECOMPOSITION"]
            O1["Order Intake and Validation"]
            O2["Order Lifecycle Management"]
            O3["Restaurant Order Coordination"]
            O4["Courier Assignment and Dispatch"]
            O5["Delivery Tracking and Monitoring"]
            O6["Exception and Cancellation Management"]
        end

        %% INTERNAL USEFUL FUNCTIONS (0-9)
        CI -->|Order details| OD
        CI -->|Payment request| PM
        RM -->|Restaurant data| OD
        OD -->|Order processing| PM
        OD -->|Delivery requests| LR
        OD -->|Status events| CM
        LR -->|Route information| OD
        CM -->|Notifications| CI
        CM -->|Notifications| RM
        CM -->|Notifications| LR

        %% BACKEND DECOMPOSITION (10-18)
        OD --> O1
        O1 --> O2
        O2 --> O3
        O3 --> O2
        O2 --> O4
        O4 --> O5
        O5 --> O2
        O2 --> O6
        O6 --> O2

        %% DATA COLLECTION (19-24)
        CI --> DA
        RM --> DA
        OD --> DA
        PM --> DA
        LR --> DA
        CM --> DA
    end

    %% USEFUL EXTERNAL INTERACTIONS (25-34)
    CU -->|Orders and preferences| CI
    CI -->|Menus and order status| CU
    RM -->|Menu and availability| RE
    OD -->|Order requests| RE
    RE -->|Acceptance and preparation status| OD
    O4 -->|Delivery assignments| CO
    CO -->|Availability and location| O4
    O5 -->|Delivery progress| CU
    CO -->|Pickup and delivery confirmation| O5
    PM -->|Payment results| CU

    %% HARMFUL (35-39)
    CI -->|Incorrect prices / information| CU
    OD -->|Incorrect orders| RE
    PM -->|Incorrect charges| CU
    LR -->|Inefficient routes| CO
    CM -->|Misleading notifications| CU

    %% INSUFFICIENT (40-44)
    CI -.->|Insufficient order information| OD
    OD -.->|Insufficient status updates| CU
    PM -.->|Insufficient transaction details| CU
    LR -.->|Insufficient navigation data| CO
    CM -.->|Insufficient delivery updates| CU

    %% EXCESSIVE (45-48)
    CI ==>|Excessive notifications| CU
    PM ==>|Excessive verification| CU
    CM ==>|Excessive alerts| CO
    DA ==>|Excessive data collection| CU

    %% POORLY CONTROLLABLE (49-52)
    OD --x|Uncontrolled courier assignment| CO
    PM --x|Uncontrolled duplicate transactions| CU
    LR --x|Uncontrolled delivery estimates| CU
    DA --x|Uncontrolled data access| CU

    %% MISSING (53-57)
    O6 ===|Missing automated recovery| RE
    PM ===|Missing automatic refunds| CU
    LR ===|Missing traffic-aware optimization| CO
    CM ===|Missing emergency channel| CO
    DA ===|Missing safety indicators| CO

    %% NODE STYLES
    classDef external fill:#E8F0FE,stroke:#356AC3,color:#172B4D,stroke-width:2px
    classDef component fill:#E6F4EA,stroke:#39845B,color:#163D29,stroke-width:1.5px
    classDef order fill:#FFF3D6,stroke:#C18A24,color:#553B0B,stroke-width:1.5px

    class CU,RE,CO external
    class CI,RM,OD,PM,LR,CM,DA component
    class O1,O2,O3,O4,O5,O6 order

    %% NEGATIVE FUNCTION STYLES
    linkStyle 35,36,37,38,39 stroke:#DC2626,stroke-width:3px
    linkStyle 40,41,42,43,44 stroke:#EA8A16,stroke-width:3px,stroke-dasharray:6 4
    linkStyle 45,46,47,48 stroke:#9333EA,stroke-width:3px,stroke-dasharray:2 4
    linkStyle 49,50,51,52 stroke:#2563EB,stroke-width:3px,stroke-dasharray:10 3 2 3
    linkStyle 53,54,55,56,57 stroke:#64748B,stroke-width:4px
```

*Mermaid's `linkStyle` refers to edges by their position (counted from 0). The comments in the code show the index range of each group; if arrows are added or removed, the indices must be updated.*

