# SBMRM Admin Panel - Entity Relationship Diagram

**Version:** 1.0  
**Last Updated:** October 23, 2025  
**Database:** Firebase Firestore

---

## Complete ER Diagram

```mermaid
erDiagram
    USERS ||--o{ LOADS : creates
    USERS ||--o{ PROCESSES : starts
    USERS ||--o{ INVOICES : generates
    
    PADDY_TYPES ||--o{ LOADS : "has type"
    
    LOADS ||--o{ LOAD_EXPENSES : contains
    LOADS ||--o| PROCESSES : "linked to"
    LOADS ||--o| INVOICES : "generates"
    
    PROCESSES ||--o{ LOADS : "processes multiple"
    PROCESSES ||--o{ PROCESS_EXPENSES : contains
    PROCESSES ||--|| DISTRIBUTION_RESULTS : "creates"
    
    METADATA ||--|| LOAD_COUNTER : manages
    METADATA ||--|| PROCESS_COUNTER : manages
    METADATA ||--|| INVOICE_COUNTER : manages

    USERS {
        string uid PK "Firebase Auth UID"
        string name "Full name"
        string email UK "Email address"
        string phone "Contact number"
        string role "viewer|loadEditor|fullEditor|admin"
        boolean admin "Admin flag"
        string status "Active|Inactive"
        boolean disabled "Account disabled"
        datetime createdAt "Account creation"
        string lastLogin "Last login time"
    }

    PADDY_TYPES {
        string id PK "Auto-generated"
        string name UK "Paddy variety name"
        string description "Optional description"
    }

    LOADS {
        string id PK "L1, L2, L3..."
        string farmerName "Farmer full name"
        string farmerPhone "10-digit phone"
        string town "Village/Town"
        datetime date "Load date"
        string paddyType FK "Reference to PADDY_TYPES"
        string lotNo "LOT tracking number"
        number loadWeight "Loaded weight (kg)"
        string loadWeightBillId "Weighbridge bill"
        number emptyWeight "Empty weight (kg)"
        string emptyWeightBillId "Weighbridge bill"
        number netWeight "Calculated weight"
        number noOfBags "Calculated bags"
        number noOfUnits "Manual entry"
        string status "Ready to Process|Processing|Ready for Delivery|Delivered"
        datetime createdAt "Creation timestamp"
        string createdBy FK "Reference to USERS"
        string linkedProcess FK "Reference to PROCESSES"
        json outputAssigned "Distributed outputs"
        datetime deliveredDate "Delivery timestamp"
    }

    LOAD_EXPENSES {
        string id PK "Expense ID"
        string loadId FK "Parent load"
        string name "Expense description"
        number amount "Amount in rupees"
        string date "Expense date"
        string source "manual|process|invoice"
        string processId FK "If from process"
        number percentage "Distribution %"
        datetime createdAt "Creation time"
    }

    PROCESSES {
        string processId PK "P1, P2, P3..."
        string date "Process date"
        datetime createdAt "Creation timestamp"
        array loadIds "Array of load IDs"
        number netWeight "Total weight"
        string status "Processing|Completed"
        string startedBy FK "Reference to USERS"
        string remarks "Additional notes"
        json outputSummary "Total outputs"
        json distributionResults "Per-load distribution"
        array expenses "Process expenses"
    }

    PROCESS_EXPENSES {
        string id PK "Expense ID"
        string processId FK "Parent process"
        string name "Expense description"
        number amount "Amount in rupees"
        string date "Expense date"
    }

    DISTRIBUTION_RESULTS {
        string loadId FK "Load identifier"
        string farmer "Farmer name"
        number netWeight "Load weight"
        string percentage "Distribution %"
        json outputs "Distributed outputs"
    }

    INVOICES {
        string invoiceId PK "INV1, INV2, INV3..."
        string loadId FK "Reference to LOADS"
        string farmerName "From load"
        string farmerPhone "From load"
        string town "From load"
        datetime date "Load date"
        string paddyType "From load"
        string lotNo "From load"
        number netWeight "From load"
        number loadWeight "From load"
        number emptyWeight "From load"
        array selectedOutputs "Output keys"
        json outputs "Output data"
        array expenses "Combined expenses"
        number totalExpenses "Calculated total"
        datetime createdAt "Generation time"
        string createdBy FK "Reference to USERS"
    }

    METADATA {
        string id PK "Counter identifier"
    }

    LOAD_COUNTER {
        number nextId "Next load number"
    }

    PROCESS_COUNTER {
        number nextId "Next process number"
    }

    INVOICE_COUNTER {
        number nextId "Next invoice number"
    }
```

---

## Detailed Relationship Descriptions

### 1. USERS → LOADS (One-to-Many)
- **Relationship:** "creates"
- **Cardinality:** One user can create multiple loads
- **Foreign Key:** `LOADS.createdBy` references `USERS.uid`
- **Business Rule:** Every load must have a creator

### 2. USERS → PROCESSES (One-to-Many)
- **Relationship:** "starts"
- **Cardinality:** One user can start multiple processes
- **Foreign Key:** `PROCESSES.startedBy` references `USERS.uid`
- **Business Rule:** Every process must have an initiator

### 3. USERS → INVOICES (One-to-Many)
- **Relationship:** "generates"
- **Cardinality:** One user can generate multiple invoices
- **Foreign Key:** `INVOICES.createdBy` references `USERS.uid`
- **Business Rule:** Every invoice must have a generator

### 4. PADDY_TYPES → LOADS (One-to-Many)
- **Relationship:** "has type"
- **Cardinality:** One paddy type can be used in multiple loads
- **Foreign Key:** `LOADS.paddyType` references `PADDY_TYPES.name`
- **Business Rule:** Every load must specify a paddy type

### 5. LOADS → LOAD_EXPENSES (One-to-Many, Sub-collection)
- **Relationship:** "contains"
- **Cardinality:** One load can have multiple expenses
- **Path:** `loads/{loadId}/expenses/{expenseId}`
- **Business Rule:** Expenses are scoped to their parent load

### 6. LOADS → PROCESSES (Many-to-One)
- **Relationship:** "linked to"
- **Cardinality:** Multiple loads belong to one process
- **Foreign Key:** `LOADS.linkedProcess` references `PROCESSES.processId`
- **Business Rule:** A load can only be linked to one process at a time

### 7. PROCESSES → LOADS (One-to-Many)
- **Relationship:** "processes multiple"
- **Cardinality:** One process can include multiple loads
- **Foreign Key:** `PROCESSES.loadIds[]` contains multiple `LOADS.id`
- **Business Rule:** A process must have at least one load

### 8. PROCESSES → PROCESS_EXPENSES (One-to-Many, Embedded)
- **Relationship:** "contains"
- **Cardinality:** One process can have multiple expenses
- **Storage:** Embedded array in `PROCESSES.expenses[]`
- **Business Rule:** Expenses are distributed to linked loads

### 9. PROCESSES → DISTRIBUTION_RESULTS (One-to-Many, Embedded)
- **Relationship:** "creates"
- **Cardinality:** One process creates distribution for each load
- **Storage:** Embedded array in `PROCESSES.distributionResults[]`
- **Business Rule:** Created when process is completed

### 10. LOADS → INVOICES (One-to-One)
- **Relationship:** "generates"
- **Cardinality:** One load can generate one invoice (primary)
- **Foreign Key:** `INVOICES.loadId` references `LOADS.id`
- **Business Rule:** Multiple invoices can reference same load (for regeneration)

### 11. METADATA → COUNTERS (One-to-One)
- **Relationship:** "manages"
- **Cardinality:** Three counter documents
- **Purpose:** Auto-increment ID generation
- **Business Rule:** Atomically updated using transactions

---

## Data Flow Diagram

```mermaid
flowchart TD
    A[Create User] --> B[User Authentication]
    B --> C{User Role}
    
    C -->|Admin| D[Manage Master Data]
    C -->|Editor| E[Create Load]
    C -->|Viewer| F[View Only]
    
    D --> G[Add Paddy Types]
    G --> E
    
    E --> H[Load: Ready to Process]
    H --> I[Create Process]
    
    I --> J{Select Loads}
    J --> K[Process: Processing]
    
    K --> L[Add Process Expenses]
    L --> M[Enter Outputs]
    
    M --> N[Calculate Distribution]
    N --> O[Update Loads]
    
    O --> P[Load: Ready for Delivery]
    P --> Q[Generate Invoice]
    
    Q --> R[Invoice Created]
    
    P --> S[Mark Delivered]
    S --> T[Load: Delivered]
    
    style A fill:#e1f5ff
    style E fill:#fff4e1
    style K fill:#ffe1f5
    style P fill:#e1ffe1
    style R fill:#f5e1ff
    style T fill:#e1e1e1
```

---

## Database Collection Structure

```mermaid
graph TB
    subgraph "Firestore Database"
        ROOT[Firestore Root]
        
        ROOT --> LOADS_COLL[loads/]
        ROOT --> PROC_COLL[processes/]
        ROOT --> INV_COLL[invoices/]
        ROOT --> USERS_COLL[users/]
        ROOT --> PADDY_COLL[paddy_types/]
        ROOT --> META_COLL[metadata/]
        
        LOADS_COLL --> LOAD_DOC["{loadId}"]
        LOAD_DOC --> LOAD_EXP_COLL[expenses/]
        LOAD_EXP_COLL --> LOAD_EXP_DOC["{expenseId}"]
        
        PROC_COLL --> PROC_DOC["{processId}"]
        
        INV_COLL --> INV_DOC["{invoiceId}"]
        
        USERS_COLL --> USER_DOC["{userId}"]
        
        PADDY_COLL --> PADDY_DOC["{typeId}"]
        
        META_COLL --> LOAD_CTR["load_counter"]
        META_COLL --> PROC_CTR["process_counter"]
        META_COLL --> INV_CTR["invoice_counter"]
    end
    
    style ROOT fill:#4a90e2
    style LOADS_COLL fill:#7ed321
    style PROC_COLL fill:#f5a623
    style INV_COLL fill:#bd10e0
    style USERS_COLL fill:#50e3c2
    style PADDY_COLL fill:#d0021b
    style META_COLL fill:#9013fe
```

---

## Status Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> ReadyToProcess : Create Load
    
    ReadyToProcess --> Processing : Add to Process
    Processing --> ReadyToProcess : Remove from Process
    
    Processing --> ReadyForDelivery : Complete Process
    
    ReadyForDelivery --> Delivered : Mark Delivered
    
    Delivered --> [*]
    
    note right of ReadyToProcess
        Can edit load details
        Can add to process
        Can add manual expenses
    end note
    
    note right of Processing
        Cannot edit load
        Linked to process
        Process can add expenses
    end note
    
    note right of ReadyForDelivery
        Cannot edit load
        Has outputAssigned
        Can generate invoice
        Can mark delivered
    end note
    
    note right of Delivered
        Final state
        Has deliveredDate
        Can still generate invoices
    end note
```

---

## Process Workflow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant L as Loads Collection
    participant P as Processes Collection
    participant LE as Load Expenses
    participant M as Metadata
    
    U->>M: Get next process ID
    M-->>U: P1
    
    U->>L: Query loads (status=Ready to Process)
    L-->>U: [L1, L2, L3]
    
    U->>P: Create process with loadIds
    P-->>U: Process created
    
    U->>L: Update L1.status = Processing
    U->>L: Update L1.linkedProcess = P1
    U->>L: Update L2.status = Processing
    U->>L: Update L2.linkedProcess = P1
    U->>L: Update L3.status = Processing
    U->>L: Update L3.linkedProcess = P1
    
    U->>P: Add expenses
    P-->>U: Expenses added
    
    U->>P: Enter output summary
    P-->>U: Outputs recorded
    
    U->>P: Complete process
    
    P->>P: Calculate distribution
    P->>P: Update distributionResults
    
    P->>L: Update L1.outputAssigned
    P->>L: Update L1.status = Ready for Delivery
    P->>LE: Create L1 expense (distributed)
    
    P->>L: Update L2.outputAssigned
    P->>L: Update L2.status = Ready for Delivery
    P->>LE: Create L2 expense (distributed)
    
    P->>L: Update L3.outputAssigned
    P->>L: Update L3.status = Ready for Delivery
    P->>LE: Create L3 expense (distributed)
    
    P->>P: Update status = Completed
    P-->>U: Process completed
```

---

## Invoice Generation Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant L as Load
    participant LE as Load Expenses
    participant I as Invoices
    participant M as Metadata
    
    U->>L: Select load (status=Ready for Delivery)
    L-->>U: Load data
    
    U->>LE: Get all expenses for load
    LE-->>U: Expenses list
    
    U->>U: Add additional expenses
    U->>U: Select output types
    
    U->>M: Get next invoice ID
    M-->>U: INV1
    
    U->>I: Create invoice
    Note over I: Copy load data
    Note over I: Copy selected outputs
    Note over I: Combine all expenses
    Note over I: Calculate total
    
    I-->>U: Invoice created
    
    U->>I: Navigate to invoice
    I-->>U: Display invoice
```

---

## Output Distribution Algorithm

```mermaid
flowchart TD
    A[Process Completed] --> B[Get All Linked Loads]
    B --> C[Calculate Total Net Weight]
    
    C --> D{For Each Load}
    D --> E[Calculate Load Percentage]
    E --> F[Load % = Load Weight / Total Weight]
    
    F --> G{For Each Output Type}
    G --> H[Get Process Output Total]
    
    H --> I[Distribute Whole Bags]
    I --> J[count25kg = floor total × load %]
    I --> K[count26kg = floor total × load %]
    I --> L[count50kg = floor total × load %]
    I --> M[count75kg = floor total × load %]
    
    J --> N[Calculate Fractional Weights]
    K --> N
    L --> N
    M --> N
    
    N --> O[fractional = decimal parts × bag weight]
    
    O --> P[Distribute Leftover]
    P --> Q[leftover share = total leftover × load %]
    
    Q --> R[Combine]
    R --> S[total leftover = fractional + leftover share]
    R --> T[total weight = whole bags + total leftover]
    
    T --> U[Save to Load.outputAssigned]
    
    U --> V{More Output Types?}
    V -->|Yes| G
    V -->|No| W{More Loads?}
    
    W -->|Yes| D
    W -->|No| X[Distribution Complete]
    
    style A fill:#e1f5ff
    style X fill:#e1ffe1
```

---

## Expense Distribution Flow

```mermaid
flowchart TD
    A[Process Expenses Added/Updated] --> B{Process Status}
    
    B -->|Processing| C[Store in Process.expenses]
    C --> D[Wait for Completion]
    
    B -->|Completed| E[Calculate Total Expense]
    E --> F[totalExpense = sum of all expenses]
    
    F --> G[Calculate Total Net Weight]
    G --> H[totalWeight = sum of all load weights]
    
    H --> I{For Each Load}
    I --> J[Calculate Load Percentage]
    J --> K[percentage = load.weight / totalWeight]
    
    K --> L[Calculate Allocated Amount]
    L --> M[allocatedAmount = totalExpense × percentage]
    
    M --> N[Create Expense Document]
    N --> O[Path: loads/loadId/expenses/processId]
    
    O --> P{More Loads?}
    P -->|Yes| I
    P -->|No| Q[Distribution Complete]
    
    style A fill:#e1f5ff
    style Q fill:#e1ffe1
```

---

## User Role Access Matrix

```mermaid
flowchart LR
    subgraph Viewer
        V1[View Loads]
        V2[View Processes]
        V3[View Invoices]
    end
    
    subgraph "Load Editor"
        L1[View Loads]
        L2[Create/Edit Loads]
        L3[View Processes]
        L4[View Invoices]
        L5[Generate Invoices]
    end
    
    subgraph "Full Editor"
        F1[View Loads]
        F2[Create/Edit Loads]
        F3[View Processes]
        F4[Create/Edit Processes]
        F5[Complete Processes]
        F6[View Invoices]
        F7[Generate Invoices]
        F8[View Activity Logs]
    end
    
    subgraph Admin
        A1[Full Editor Access]
        A2[Manage Users]
        A3[Manage Paddy Types]
        A4[View All Logs]
        A5[System Configuration]
    end
    
    style Viewer fill:#e1f5ff
    style "Load Editor" fill:#fff4e1
    style "Full Editor" fill:#ffe1f5
    style Admin fill:#ffe1e1
```

---

## Data Integrity Constraints

```mermaid
mindmap
  root((Data Integrity))
    Primary Keys
      Auto-generated IDs
      Unique per collection
      Atomic increment
    Foreign Keys
      User references
      Load-Process links
      Process-Load arrays
      Invoice-Load reference
    Validation Rules
      Weight calculations
      Status transitions
      Date formats
      Phone format
      Email format
    Business Rules
      Load edit restrictions
      Process completion
      Expense distribution
      Output calculations
    Referential Integrity
      Cascade updates
      Orphan prevention
      Link consistency
```

---

## Collection Size Estimates

| Collection | Estimated Docs/Year | Avg Doc Size | Storage/Year |
|-----------|---------------------|--------------|--------------|
| **loads** | 10,000 | 2 KB | 20 MB |
| **load_expenses** | 30,000 | 0.5 KB | 15 MB |
| **processes** | 500 | 50 KB | 25 MB |
| **invoices** | 8,000 | 5 KB | 40 MB |
| **users** | 50 | 1 KB | 50 KB |
| **paddy_types** | 20 | 0.5 KB | 10 KB |
| **metadata** | 3 | 0.1 KB | 0.3 KB |
| **TOTAL** | - | - | **~100 MB/year** |

---

## Query Patterns

### Most Common Queries

```mermaid
graph TD
    Q1[Get Loads by Status] -->|High Frequency| DB[(Firestore)]
    Q2[Get Load Details] -->|High Frequency| DB
    Q3[Get Process Details] -->|Medium Frequency| DB
    Q4[Get Load Expenses] -->|Medium Frequency| DB
    Q5[Get Invoice Details] -->|Medium Frequency| DB
    Q6[Get Available Loads] -->|Low Frequency| DB
    Q7[Get User List] -->|Low Frequency| DB
    Q8[Get Paddy Types] -->|Low Frequency| DB
    
    style Q1 fill:#ff6b6b
    style Q2 fill:#ff6b6b
    style Q3 fill:#ffd93d
    style Q4 fill:#ffd93d
    style Q5 fill:#ffd93d
    style Q6 fill:#6bcf7f
    style Q7 fill:#6bcf7f
    style Q8 fill:#6bcf7f
```

---

## Real-time Listeners

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant FS as Firestore
    
    UI->>FS: onSnapshot(loads collection)
    FS-->>UI: Initial data
    
    Note over FS: Document changes
    
    FS->>UI: Real-time update
    UI->>UI: Re-render UI
    
    Note over FS: Document added
    
    FS->>UI: Real-time update
    UI->>UI: Add to list
    
    Note over FS: Document deleted
    
    FS->>UI: Real-time update
    UI->>UI: Remove from list
```

---

## Backup Strategy

```mermaid
flowchart TD
    A[Production Database] --> B{Backup Type}
    
    B -->|Daily| C[Automated Backup]
    B -->|Weekly| D[Full Export]
    B -->|On-Demand| E[Manual Export]
    
    C --> F[Cloud Storage]
    D --> F
    E --> F
    
    F --> G[Retention: 30 days]
    F --> H[Retention: 90 days]
    F --> I[Retention: Permanent]
    
    G --> J{Recovery}
    H --> J
    I --> J
    
    J -->|Restore| K[Point-in-time Recovery]
    J -->|Import| L[Selective Restore]
    
    style A fill:#e1f5ff
    style F fill:#fff4e1
    style J fill:#ffe1e1
```

---

## Performance Optimization

### Indexed Fields

```mermaid
graph LR
    subgraph "loads collection"
        L1[status]
        L2[date]
        L3[paddyType]
        L4[farmerName]
        L5[linkedProcess]
    end
    
    subgraph "processes collection"
        P1[status]
        P2[date]
        P3[startedBy]
    end
    
    subgraph "invoices collection"
        I1[loadId]
        I2[createdAt]
        I3[farmerName]
    end
    
    subgraph "users collection"
        U1[email]
        U2[role]
        U3[status]
    end
    
    L1 --> IDX1[Composite Index]
    L2 --> IDX1
    
    P1 --> IDX2[Composite Index]
    P2 --> IDX2
    
    style IDX1 fill:#4a90e2
    style IDX2 fill:#4a90e2
```

---

## Security Rules Structure

```mermaid
graph TD
    A[Request] --> B{Authenticated?}
    
    B -->|No| C[DENY]
    B -->|Yes| D{Get User Role}
    
    D --> E{Collection?}
    
    E -->|loads| F{Operation?}
    F -->|read| G[ALLOW]
    F -->|write| H{Role >= loadEditor?}
    
    E -->|processes| I{Operation?}
    I -->|read| J[ALLOW]
    I -->|write| K{Role >= fullEditor?}
    
    E -->|invoices| L{Operation?}
    L -->|read| M[ALLOW]
    L -->|create| N{Role >= loadEditor?}
    L -->|update/delete| O{Role = admin?}
    
    E -->|users| P{Operation?}
    P -->|read| Q{Own data OR admin?}
    P -->|write| R{Role = admin?}
    
    H -->|Yes| S[ALLOW]
    H -->|No| T[DENY]
    
    K -->|Yes| U[ALLOW]
    K -->|No| V[DENY]
    
    N -->|Yes| W[ALLOW]
    N -->|No| X[DENY]
    
    O -->|Yes| Y[ALLOW]
    O -->|No| Z[DENY]
    
    Q -->|Yes| AA[ALLOW]
    Q -->|No| AB[DENY]
    
    R -->|Yes| AC[ALLOW]
    R -->|No| AD[DENY]
    
    style G fill:#e1ffe1
    style J fill:#e1ffe1
    style M fill:#e1ffe1
    style S fill:#e1ffe1
    style U fill:#e1ffe1
    style W fill:#e1ffe1
    style Y fill:#e1ffe1
    style AA fill:#e1ffe1
    style AC fill:#e1ffe1
    
    style C fill:#ffe1e1
    style T fill:#ffe1e1
    style V fill:#ffe1e1
    style X fill:#ffe1e1
    style Z fill:#ffe1e1
    style AB fill:#ffe1e1
    style AD fill:#ffe1e1
```

---

**End of ER Diagram Documentation**
