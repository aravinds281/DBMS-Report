# SBMRM Admin Panel - Database Structure Documentation

**Version:** 1.0  
**Last Updated:** October 30, 2025  
**Database:** Firebase Firestore  
**Project:** SBMRM Load Management System

---

## Table of Contents

1. [Overview](#overview)
2. [Database Architecture](#database-architecture)
3. [Collections](#collections)
   - [Loads Collection](#1-loads-collection)
   - [Processes Collection](#2-processes-collection)
   - [Invoices Collection](#3-invoices-collection)
   - [Users Collection](#4-users-collection)
   - [Paddy Types Collection](#5-paddy-types-collection)
   - [Metadata Collection](#6-metadata-collection)
4. [Data Types & Interfaces](#data-types--interfaces)
5. [Relationships & Data Flow](#relationships--data-flow)
6. [Status Workflows](#status-workflows)
7. [Business Logic](#business-logic)
8. [Security Considerations](#security-considerations)
9. [Indexing Requirements](#indexing-requirements)
10. [Backup & Maintenance](#backup--maintenance)

---

## Overview

The Balaji Rice Admin Panel manages the complete lifecycle of paddy processing operations, from receiving loads from farmers to delivering processed rice products. The database is structured to track:

- **Load Management**: Paddy loads received from farmers
- **Process Management**: Batch processing of multiple loads
- **Output Distribution**: Proportional distribution of processed outputs
- **Expense Tracking**: Load-level and process-level expenses
- **Invoice Generation**: Final billing and documentation
- **User Management**: Role-based access control

### Key Features
- Real-time data synchronization using Firestore listeners
- Auto-incrementing IDs for loads, processes, and invoices
- Proportional distribution of process outputs to loads
- Hierarchical expense tracking (load → process → invoice)
- Comprehensive audit trail

---

## Database Architecture

### Technology Stack
- **Database:** Google Cloud Firestore (NoSQL Document Database)
- **Authentication:** Firebase Authentication
- **Real-time Updates:** Firestore `onSnapshot()` listeners
- **Transactions:** Used for atomic counter increments

### Connection Configuration
```typescript
// src/lib/firebase.ts
const firebaseConfig = {
  apiKey: "AIzaSyDB4vFWK0aT07X-04iWIEKAoBGNGvPQQQw",
  authDomain: "sbmrm-load.firebaseapp.com",
  projectId: "sbmrm-load",
  storageBucket: "sbmrm-load.firebasestorage.app",
  messagingSenderId: "986350503136",
  appId: "1:986350503136:web:c56613b2bae89b17febc85"
};
```

### Database Structure Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                        FIRESTORE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📁 loads/ (collection)                                     │
│     └─ {loadId}/ (document)                                 │
│         └─ expenses/ (sub-collection)                       │
│             └─ {expenseId}/ (document)                      │
│                                                             │
│  📁 processes/ (collection)                                 │
│     └─ {processId}/ (document)                              │
│                                                             │
│  📁 invoices/ (collection)                                  │
│     └─ {invoiceId}/ (document)                              │
│                                                             │
│  📁 users/ (collection)                                     │
│     └─ {userId}/ (document)                                 │
│                                                             │
│  📁 paddy_types/ (collection)                               │
│     └─ {typeId}/ (document)                                 │
│                                                             │
│  📁 metadata/ (collection)                                  │
│     ├─ load_counter (document)                              │
│     ├─ process_counter (document)                           │
│     └─ invoice_counter (document)                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Collections

## 1. LOADS COLLECTION

**Collection Path:** `loads/{loadId}`  
**Purpose:** Stores information about paddy loads received from farmers  
**Document ID Format:** Auto-generated (L1, L2, L3, ... L100, L101, ...)

### Document Structure

```typescript
interface Load {
  // ============ Basic Information ============
  id: string;                    // Document ID (e.g., "L1", "L2")
  farmerName: string;            // Farmer's full name
  farmerPhone: string;           // Contact number (10 digits)
  town: string;                  // Village/Town name
  date: string;                  // Load date (ISO 8601 format)
  paddyType: string;             // Type of paddy (from paddy_types)
  lotNo: string;                 // LOT number for tracking
  
  // ============ Weight Information ============
  loadWeight: number;            // Loaded vehicle weight (kg)
  loadWeightBillId: string;      // Weighbridge bill ID for loaded
  emptyWeight: number;           // Empty vehicle weight (kg)
  emptyWeightBillId: string;     // Weighbridge bill ID for empty
  netWeight: number;             // Calculated: loadWeight - emptyWeight
  noOfBags: number;              // Calculated: ceil(netWeight / 77)
  noOfUnits: string;             // Number of units (manually entered)
  
  // ============ Status & Workflow ============
  status: LoadStatus;            // Current status in workflow
  createdAt: string;             // Creation timestamp (ISO 8601)
  createdBy: string;             // User who created the load
  
  // ============ Process Linking (added when linked) ============
  linkedProcess?: string;        // Process ID (e.g., "P1")
  
  // ============ Output Distribution (added after processing) ============
  outputAssigned?: OutputDistribution;  // Distributed outputs
  
  // ============ Delivery (added when delivered) ============
  deliveredDate?: string;        // Delivery timestamp (ISO 8601)
}

type LoadStatus = 
  | "Ready to Process"           // Initial status
  | "Processing"                 // Linked to a process
  | "Ready for Delivery"         // Processing completed
  | "Delivered";                 // Delivered to farmer

interface OutputDistribution {
  rice?: BagWeightData;
  brokenRice?: BagWeightData;
  blackRice?: BagWeightData;
  norukku?: BagWeightData;
  moottaRice?: BagWeightData;
  branWhitener?: BagWeightData;
  branSilky?: BagWeightData;
}

interface BagWeightData {
  count25kg: number;             // Number of 25kg bags
  count26kg: number;             // Number of 26kg bags
  count50kg: number;             // Number of 50kg bags
  count75kg: number;             // Number of 75kg bags
  leftoverKg: number;            // Remaining weight in kg
  totalWeight: number;           // Total calculated weight
}
```

### Example Document

```json
{
  "id": "L1",
  "farmerName": "Rajesh Kumar",
  "farmerPhone": "9876543210",
  "town": "Thanjavur",
  "date": "2025-10-15T00:00:00.000Z",
  "paddyType": "IR 20",
  "lotNo": "LOT001",
  "loadWeight": 8000,
  "loadWeightBillId": "WB12345",
  "emptyWeight": 300,
  "emptyWeightBillId": "WB12346",
  "noOfUnits": 100,
  "netWeight": 7700,
  "noOfBags": 100,
  "status": "Ready for Delivery",
  "createdAt": "2025-10-15T08:30:00.000Z",
  "createdBy": "admin@sbmrm.com",
  "linkedProcess": "P1",
  "outputAssigned": {
    "rice": {
      "count25kg": 50,
      "count26kg": 20,
      "count50kg": 10,
      "count75kg": 5,
      "leftoverKg": 15.5,
      "totalWeight": 2840.5
    },
    "brokenRice": {
      "count25kg": 20,
      "count26kg": 10,
      "count50kg": 5,
      "count75kg": 2,
      "leftoverKg": 8.3,
      "totalWeight": 948.3
    }
  }
}
```

### Sub-collection: Expenses

**Collection Path:** `loads/{loadId}/expenses/{expenseId}`  
**Purpose:** Track expenses associated with individual loads

```typescript
interface LoadExpense {
  id: string;                    // Expense document ID
  name: string;                  // Expense description
  amount: number;                // Amount in ₹ (Indian Rupees)
  date: string;                  // Expense date (YYYY-MM-DD)
  source: ExpenseSource;         // Origin of expense
  processId?: string;            // If from process distribution
  percentage?: number;           // Distribution percentage (0-100)
  createdAt: string;             // Creation timestamp
}

type ExpenseSource = 
  | "manual"                     // Manually added to load
  | "process"                    // Distributed from process
  | "invoice";                   // Added during invoice generation
```

### Example Expense Document

```json
{
  "id": "PE1",
  "name": "Process P1 Expenses",
  "amount": 385.50,
  "date": "2025-10-16",
  "source": "process",
  "processId": "P1",
  "percentage": 33.3,
  "createdAt": "2025-10-16T14:30:00.000Z"
}
```

### Load Lifecycle

```
┌─────────────────┐
│ Create Load     │ → status: "Ready to Process"
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Add to Process  │ → status: "Processing"
└────────┬────────┘   linkedProcess: "P1"
         │
         v
┌─────────────────┐
│ Complete Process│ → status: "Ready for Delivery"
└────────┬────────┘   outputAssigned: { ... }
         │            expenses: distributed
         v
┌─────────────────┐
│ Mark Delivered  │ → status: "Delivered"
└─────────────────┘   deliveredDate: timestamp
```

### Fields Explained

| Field | Type | Required | Description | Calculation |
|-------|------|----------|-------------|-------------|
| `id` | string | Yes | Unique identifier | Auto-generated (L1, L2...) |
| `farmerName` | string | Yes | Farmer's name | User input |
| `farmerPhone` | string | Yes | Contact number | User input |
| `town` | string | Yes | Location | User input |
| `date` | string | Yes | Load date | User selected |
| `paddyType` | string | Yes | Paddy variety | Selected from `paddy_types` |
| `lotNo` | string | Yes | LOT number | User input |
| `loadWeight` | number | Yes | Loaded weight in kg | User input |
| `loadWeightBillId` | string | Yes | Bill ID | User input |
| `emptyWeight` | number | Yes | Empty weight in kg | User input |
| `emptyWeightBillId` | string | Yes | Bill ID | User input |
| `netWeight` | number | Yes | Net weight | `loadWeight - emptyWeight` |
| `noOfBags` | number | Yes | Bag count | `Math.ceil(netWeight / 77)` |
| `noOfUnits` | number | Yes | Unit count | User input |
| `status` | string | Yes | Current status | System managed |
| `linkedProcess` | string | No | Process ID | Set when added to process |
| `outputAssigned` | object | No | Output details | Set after process completion |
| `deliveredDate` | string | No | Delivery time | Set when delivered |

### Validation Rules

- `loadWeight` must be greater than `emptyWeight`
- `netWeight` must be positive
- `farmerPhone` should be 10 digits
- `status` can only transition in defined order
- Cannot edit load if status is not "Ready to Process"

---

## 2. PROCESSES COLLECTION

**Collection Path:** `processes/{processId}`  
**Purpose:** Manages batch processing of multiple loads  
**Document ID Format:** Auto-generated (P1, P2, P3, ... P100, P101, ...)

### Document Structure

```typescript
interface Process {
  // ============ Basic Information ============
  processId: string;             // Same as document ID
  date: string;                  // Process date (YYYY-MM-DD format)
  createdAt: string;             // Creation timestamp (ISO 8601)
  startedBy: string;             // User who started the process
  remarks: string;               // Additional notes/comments
  
  // ============ Load Linking ============
  loadIds: string[];             // Array of load IDs (e.g., ["L1", "L2"])
  netWeight: number;             // Total weight (sum of all loads)
  
  // ============ Status ============
  status: ProcessStatus;         // Current status
  
  // ============ Output Summary (added when completed) ============
  outputSummary?: ProcessOutputSummary;  // Total outputs
  
  // ============ Distribution Results (added when completed) ============
  distributionResults?: LoadDistribution[];  // Per-load distribution
  
  // ============ Expenses ============
  expenses: ProcessExpense[];    // Process-level expenses
}

type ProcessStatus = 
  | "Processing"                 // Active processing
  | "Completed";                 // Processing finished

interface ProcessOutputSummary {
  rice?: BagWeightData;
  brokenRice?: BagWeightData;
  blackRice?: BagWeightData;
  norukku?: BagWeightData;
  moottaRice?: BagWeightData;
  branWhitener?: BagWeightData;
  branSilky?: BagWeightData;
}

interface LoadDistribution {
  loadId: string;                // Load identifier
  farmer: string;                // Farmer name (for reference)
  netWeight: number;             // Load's net weight
  percentage: string;            // Distribution percentage (e.g., "33.3")
  outputs: {                     // Distributed outputs for this load
    rice?: BagWeightData;
    brokenRice?: BagWeightData;
    blackRice?: BagWeightData;
    norukku?: BagWeightData;
    moottaRice?: BagWeightData;
    branWhitener?: BagWeightData;
    branSilky?: BagWeightData;
  };
}

interface ProcessExpense {
  id: string;                    // Expense identifier
  name: string;                  // Expense description
  amount: number;                // Amount in ₹
  date: string;                  // Expense date (YYYY-MM-DD)
}
```

### Example Document

```json
{
  "processId": "P1",
  "date": "2025-10-16",
  "createdAt": "2025-10-16T09:00:00.000Z",
  "loadIds": ["L1", "L2", "L3"],
  "netWeight": 23100,
  "status": "Completed",
  "startedBy": "John Manager",
  "remarks": "Good quality paddy batch",
  "outputSummary": {
    "rice": {
      "count25kg": 150,
      "count26kg": 60,
      "count50kg": 30,
      "count75kg": 15,
      "leftoverKg": 45.5,
      "totalWeight": 8520.5
    },
    "brokenRice": {
      "count25kg": 60,
      "count26kg": 30,
      "count50kg": 15,
      "count75kg": 6,
      "leftoverKg": 24.9,
      "totalWeight": 2844.9
    },
    "norukku": {
      "count25kg": 40,
      "count26kg": 20,
      "count50kg": 10,
      "count75kg": 4,
      "leftoverKg": 16.6,
      "totalWeight": 1896.6
    }
  },
  "distributionResults": [
    {
      "loadId": "L1",
      "farmer": "Rajesh Kumar",
      "netWeight": 7700,
      "percentage": "33.3",
      "outputs": {
        "rice": {
          "count25kg": 50,
          "count26kg": 20,
          "count50kg": 10,
          "count75kg": 5,
          "leftoverKg": 15.5,
          "totalWeight": 2840.5
        },
        "brokenRice": {
          "count25kg": 20,
          "count26kg": 10,
          "count50kg": 5,
          "count75kg": 2,
          "leftoverKg": 8.3,
          "totalWeight": 948.3
        }
      }
    }
  ],
  "expenses": [
    {
      "id": "PE1",
      "name": "Labor Cost",
      "amount": 1500.00,
      "date": "2025-10-16"
    },
    {
      "id": "PE2",
      "name": "Electricity Charges",
      "amount": 800.00,
      "date": "2025-10-16"
    },
    {
      "id": "PE3",
      "name": "Machine Maintenance",
      "amount": 350.00,
      "date": "2025-10-16"
    }
  ]
}
```

### Process Lifecycle

```
┌──────────────────┐
│ Create Process   │ → Select loads with "Ready to Process"
└────────┬─────────┘   Update loads: status = "Processing"
         │              Set loadIds[], calculate netWeight
         v
┌──────────────────┐
│ Processing       │ → Add expenses (optional)
└────────┬─────────┘   Edit loads in process (optional)
         │              status: "Processing"
         v
┌──────────────────┐
│ Enter Outputs    │ → Enter bag counts for each output type
└────────┬─────────┘   Calculate outputSummary
         │
         v
┌──────────────────┐
│ Complete Process │ → Calculate proportional distribution
└────────┬─────────┘   Update distributionResults[]
         │              Distribute expenses to loads
         │              Update each load: outputAssigned
         │              Update loads: status = "Ready for Delivery"
         v
┌──────────────────┐
│ Completed        │ → status: "Completed"
└──────────────────┘   All loads ready for delivery
```

### Distribution Algorithm

When a process is completed, outputs are distributed proportionally:

```typescript
// For each load in the process
const loadPercentage = load.netWeight / totalNetWeight;

// For each output type (rice, brokenRice, etc.)
for (const outputType in outputSummary) {
  const totalOutput = outputSummary[outputType];
  
  // Calculate proportional bags
  count25kg = floor(totalOutput.count25kg * loadPercentage);
  count26kg = floor(totalOutput.count26kg * loadPercentage);
  count50kg = floor(totalOutput.count50kg * loadPercentage);
  count75kg = floor(totalOutput.count75kg * loadPercentage);
  
  // Calculate fractional weights
  fractional25 = (totalOutput.count25kg * loadPercentage - count25kg) * 25;
  fractional26 = (totalOutput.count26kg * loadPercentage - count26kg) * 26;
  fractional50 = (totalOutput.count50kg * loadPercentage - count50kg) * 50;
  fractional75 = (totalOutput.count75kg * loadPercentage - count75kg) * 75;
  
  // Distribute leftover proportionally
  leftoverShare = totalOutput.leftoverKg * loadPercentage;
  
  // Total leftover for this load
  totalLeftover = fractional25 + fractional26 + fractional50 + 
                  fractional75 + leftoverShare;
  
  // Total weight
  totalWeight = (count25kg * 25) + (count26kg * 26) + 
                (count50kg * 50) + (count75kg * 75) + totalLeftover;
}
```

### Expense Distribution

Process expenses are distributed to loads proportionally:

```typescript
// For each load
const loadPercentage = load.netWeight / totalNetWeight;
const allocatedExpense = totalProcessExpense * loadPercentage;

// Create expense document in loads/{loadId}/expenses/{processId}
{
  name: `Process ${processId}`,
  amount: allocatedExpense,
  percentage: loadPercentage * 100,
  date: processDate,
  source: "process",
  processId: processId
}
```

### Business Rules

1. **Load Selection**
   - Only loads with status "Ready to Process" can be added
   - Minimum 1 load required
   - Maximum unlimited (practical limit ~50)

2. **Editing**
   - Can add/remove loads while status is "Processing"
   - Cannot edit after status is "Completed"
   - Removing a load reverts its status to "Ready to Process"

3. **Expenses**
   - Can add/edit/delete while "Processing"
   - Can add/edit/delete after "Completed" (auto-redistributes)
   - Automatically distributed to all linked loads

4. **Output Entry**
   - All bag counts must be non-negative integers
   - Leftover must be non-negative decimal
   - At least one output type must have data

---

## 3. INVOICES COLLECTION

**Collection Path:** `invoices/{invoiceId}`  
**Purpose:** Final billing documents for loads  
**Document ID Format:** Auto-generated (INV1, INV2, INV3, ...)

### Document Structure

```typescript
interface Invoice {
  // ============ Invoice Identity ============
  invoiceId: string;             // Same as document ID
  loadId: string;                // Reference to load
  createdAt: string;             // Generation timestamp
  createdBy: string;             // User who generated
  
  // ============ Farmer & Load Information ============
  farmerName: string;
  farmerPhone: string;
  town: string;
  date: string;                  // Load date
  paddyType: string;
  lotNo: string;
  netWeight: number;
  loadWeight: number;
  emptyWeight: number;
  
  // ============ Selected Outputs ============
  selectedOutputs: string[];     // Array of output keys
  outputs: {                     // Output data for selected types
    [key: string]: BagWeightData;
  };
  
  // ============ Expenses ============
  expenses: InvoiceExpense[];    // Combined expenses
  totalExpenses: number;         // Sum of all expenses
  roundOffAmount: number;        // Round-off adjustment
  grandTotal: number;            // Rounded final total
}

interface InvoiceExpense {
  id: string;
  name: string;
  amount: number;
  source: "manual" | "process" | "invoice";
  processId?: string;            // If from process
}
```

### Example Document

```json
{
  "invoiceId": "INV1",
  "loadId": "L1",
  "farmerName": "Rajesh Kumar",
  "farmerPhone": "9876543210",
  "town": "Thanjavur",
  "date": "2025-10-15T00:00:00.000Z",
  "paddyType": "IR 20",
  "lotNo": "LOT001",
  "netWeight": 7700,
  "loadWeight": 8000,
  "emptyWeight": 300,
  "selectedOutputs": ["rice", "brokenRice"],
  "outputs": {
    "rice": {
      "count25kg": 50,
      "count26kg": 20,
      "count50kg": 10,
      "count75kg": 5,
      "leftoverKg": 15.5,
      "totalWeight": 2840.5
    },
    "brokenRice": {
      "count25kg": 20,
      "count26kg": 10,
      "count50kg": 5,
      "count75kg": 2,
      "leftoverKg": 8.3,
      "totalWeight": 948.3
    }
  },
  "expenses": [
    {
      "id": "exp1",
      "name": "Transport Charges",
      "amount": 500.00,
      "source": "manual"
    },
    {
      "id": "PE1",
      "name": "Process P1 Expenses",
      "amount": 385.50,
      "source": "process",
      "processId": "P1"
    },
    {
      "id": "IE1",
      "name": "Loading Charges",
      "amount": 200.00,
      "source": "invoice"
    }
  ],
  "totalExpenses": 1085.50,
  "roundOffAmount": -0.50,
  "grandTotal": 1085,
  "createdAt": "2025-10-20T12:00:00.000Z",
  "createdBy": "admin@sbmrm.com"
}
```

### Invoice Generation Process

```
┌──────────────────┐
│ Select Load      │ → Must be "Ready for Delivery" or "Delivered"
└────────┬─────────┘
         │
         v
┌──────────────────┐
│ Configure Invoice│ → 1. Add additional expenses (optional)
└────────┬─────────┘   2. Select output types to include
         │              3. Validation: min 1 output selected
         v
┌──────────────────┐
│ Generate Invoice │ → 1. Get next invoice ID (auto-increment)
└────────┬─────────┘   2. Copy load data
         │              3. Combine all expenses:
         │                 - Load expenses (manual)
         │                 - Process expenses (distributed)
         │                 - Additional invoice expenses
         │              4. Calculate totalExpenses
         │              5. Copy selected outputs
         │              6. Save to invoices collection
         v
┌──────────────────┐
│ Invoice Created  │ → Navigate to invoice detail page
└──────────────────┘   Print-ready format
```

### Expense Aggregation

```typescript
// 1. Load Expenses (from loads/{loadId}/expenses)
const loadExpenses = await getDocs(
  collection(db, "loads", loadId, "expenses")
);

// 2. Additional Expenses (entered in invoice dialog)
const additionalExpenses = [
  { name: "Loading", amount: 200, source: "invoice" }
];

// 3. Combine
const allExpenses = [
  ...loadExpenses.map(exp => ({
    id: exp.id,
    name: exp.name,
    amount: exp.amount,
    source: exp.source,
    processId: exp.processId  // if exists
  })),
  ...additionalExpenses.map(exp => ({
    id: generateId(),
    name: exp.name,
    amount: exp.amount,
    source: "invoice"
  }))
];

// 4. Calculate Total
const totalExpenses = allExpenses.reduce(
  (sum, exp) => sum + exp.amount, 
  0
);
```

### Business Rules

1. **Generation Eligibility**
   - Load status must be "Ready for Delivery" or "Delivered"
   - Load must have `outputAssigned` data

2. **Output Selection**
   - At least one output type must be selected
   - Only output types with data > 0 can be selected
   - Selected outputs are copied (not referenced)

3. **Expenses**
   - All load expenses are included automatically
   - Additional expenses can be added during generation
   - Expenses are copied (not referenced)
   - Total is calculated at generation time
   - Round-off is calculated (rounded total - actual total)
   - Grand total is the rounded final amount

4. **Immutability**
   - Invoices cannot be edited after generation
   - To make changes, generate a new invoice
   - Old invoice remains in database for audit

---

## 4. USERS COLLECTION

**Collection Path:** `users/{userId}`  
**Purpose:** User account and access control  
**Document ID Format:** Firebase Auth UID

### Document Structure

```typescript
interface User {
  // ============ Identity ============
  uid: string;                   // Firebase Auth UID (same as doc ID)
  name: string;                  // Full name
  email: string;                 // Email address (unique)
  phone: string;                 // Contact number
  
  // ============ Access Control ============
  role: UserRole;                // User role
  admin: boolean;                // Admin flag
  status: UserStatus;            // Account status
  disabled: boolean;             // Account disabled flag
  
  // ============ Metadata ============
  createdAt: string;             // Account creation time
  lastLogin: string;             // Last login time or "Never"
}

type UserRole = 
  | "viewer"                     // Read-only access
  | "loadEditor"                 // Can edit loads only
  | "fullEditor"                 // Can edit loads and processes
  | "admin";                     // Full access

type UserStatus = 
  | "Active"                     // Can access system
  | "Inactive";                  // Cannot access system
```

### Example Document

```json
{
  "uid": "firebase_auth_uid_12345",
  "name": "John Manager",
  "email": "john@sbmrm.com",
  "phone": "9876543210",
  "role": "admin",
  "admin": true,
  "status": "Active",
  "disabled": false,
  "createdAt": "2025-01-01T00:00:00.000Z",
  "lastLogin": "2025-10-30T08:15:00.000Z"
}
```

### Role Permissions

| Feature | Viewer | Load Editor | Full Editor | Admin |
|---------|--------|-------------|-------------|-------|
| View Loads | ✅ | ✅ | ✅ | ✅ |
| Create/Edit Loads | ❌ | ✅ | ✅ | ✅ |
| Delete Loads | ❌ | ❌ | ✅ | ✅ |
| View Processes | ✅ | ✅ | ✅ | ✅ |
| Create/Edit Processes | ❌ | ❌ | ✅ | ✅ |
| Complete Processes | ❌ | ❌ | ✅ | ✅ |
| View Invoices | ✅ | ✅ | ✅ | ✅ |
| Generate Invoices | ❌ | ✅ | ✅ | ✅ |
| Manage Users | ❌ | ❌ | ❌ | ✅ |
| Manage Master Data | ❌ | ❌ | ❌ | ✅ |
| View Activity Logs | ❌ | ❌ | ✅ | ✅ |

### User Management

**Creating User:**
```typescript
// 1. Create Firebase Auth account
const userCredential = await createUserWithEmailAndPassword(
  auth, 
  email, 
  password
);

// 2. Create Firestore user document
await setDoc(doc(db, "users", userCredential.user.uid), {
  uid: userCredential.user.uid,
  name: name,
  email: email,
  phone: phone,
  role: role,
  admin: role === "admin",
  status: "Active",
  disabled: false,
  createdAt: new Date().toISOString(),
  lastLogin: "Never"
});
```

**Updating User:**
```typescript
await updateDoc(doc(db, "users", userId), {
  name: newName,
  phone: newPhone,
  role: newRole,
  admin: newRole === "admin"
});
```

**Deactivating User:**
```typescript
await updateDoc(doc(db, "users", userId), {
  status: "Inactive",
  disabled: true
});
```

---

## 5. PADDY TYPES COLLECTION

**Collection Path:** `paddy_types/{typeId}`  
**Purpose:** Master data for paddy varieties  
**Document ID Format:** Auto-generated by Firestore

### Document Structure

```typescript
interface PaddyType {
  name: string;                  // Paddy variety name
  description: string;           // Optional description
}
```

### Example Documents

```json
[
  {
    "name": "IR 20",
    "description": "High yield variety, popular in South India"
  },
  {
    "name": "Ponni",
    "description": "Premium quality rice, widely cultivated in Tamil Nadu"
  },
  {
    "name": "Sona Masuri",
    "description": "Medium grain rice, aromatic"
  },
  {
    "name": "Basmati",
    "description": "Long grain aromatic rice"
  }
]
```

### Usage

- Dropdown selection in Load creation form
- Filter option in Load listing page
- Can be added/edited by Admin users
- Used for categorizing loads and analysis

---

## 6. METADATA COLLECTION

**Collection Path:** `metadata/{counterId}`  
**Purpose:** Auto-increment counters for ID generation  

### Documents

#### Load Counter
**Document ID:** `load_counter`

```json
{
  "nextId": 1
}
```

- Generates: L1, L2, L3, ...
- Updated atomically using Firestore transactions
- Initialized to 1 (can be reset for new system)

#### Process Counter
**Document ID:** `process_counter`

```json
{
  "nextId": 1
}
```

- Generates: P1, P2, P3, ...
- Updated atomically using Firestore transactions
- Initialized to 1

#### Invoice Counter
**Document ID:** `invoice_counter`

```json
{
  "nextId": 1
}
```

- Generates: INV1, INV2, INV3, ...
- Updated atomically using Firestore transactions
- Initialized to 1

### Counter Implementation

```typescript
const getNextLoadId = async (): Promise<string> => {
  const counterRef = doc(db, "metadata", "load_counter");

  const nextId = await runTransaction(db, async (transaction) => {
    const counterDoc = await transaction.get(counterRef);
    
    if (!counterDoc.exists()) {
      throw new Error("Load counter document does not exist.");
    }

    const current = counterDoc.data().nextId || 1;
    transaction.update(counterRef, { nextId: current + 1 });

    return current;
  });

  return `L${nextId}`;
};
```

### Initialization

To initialize counters (run once):

```typescript
// Initialize all counters
await setDoc(doc(db, "metadata", "load_counter"), { nextId: 1 });
await setDoc(doc(db, "metadata", "process_counter"), { nextId: 1 });
await setDoc(doc(db, "metadata", "invoice_counter"), { nextId: 1 });
```

---

## Data Types & Interfaces

### BagWeightData Interface

Used throughout the system for output weight tracking:

```typescript
interface BagWeightData {
  count25kg: number;             // Number of 25kg bags
  count26kg: number;             // Number of 26kg bags
  count50kg: number;             // Number of 50kg bags
  count75kg: number;             // Number of 75kg bags
  leftoverKg: number;            // Remaining weight in kg
  totalWeight: number;           // Calculated total weight
}

// Calculation:
totalWeight = (count25kg × 25) + (count26kg × 26) + 
              (count50kg × 50) + (count75kg × 75) + leftoverKg
```

### Output Types

Standard output types across the system:

```typescript
const OUTPUT_TYPES = [
  { key: 'rice', label: 'Rice' },
  { key: 'brokenRice', label: 'Broken Rice' },
  { key: 'blackRice', label: 'Black Rice' },
  { key: 'norukku', label: 'Norukku' },
  { key: 'moottaRice', label: 'Mootta Rice' },
  { key: 'branWhitener', label: 'Rice Bran Whitener' },
  { key: 'branSilky', label: 'Rice Bran Silky' }
];
```

### Date Formats

```typescript
// Storage Format (ISO 8601)
createdAt: "2025-10-30T08:15:23.456Z"  // Full timestamp
date: "2025-10-30T00:00:00.000Z"       // Date only

// Display Format (YYYY-MM-DD)
date: "2025-10-30"                      // For input fields

// Firestore automatically handles timezone conversion
```

---

## Relationships & Data Flow

### Entity Relationship Diagram

```
┌────────────┐
│   USERS    │
│  {userId}  │
└────────────┘
      │
      │ createdBy
      │ startedBy
      ▼
┌─────────────────┐         ┌──────────────────┐
│     LOADS       │◄────────┤  PADDY_TYPES     │
│   {loadId}      │  type   │   {typeId}       │
└────────┬────────┘         └──────────────────┘
         │
         │ Sub-collection
         │
         ├──► expenses/{expenseId}
         │
         │ linkedProcess
         │
         ▼
┌─────────────────┐
│   PROCESSES     │
│  {processId}    │
└────────┬────────┘
         │
         │ distributes outputs
         │ distributes expenses
         │
         ▼
┌─────────────────┐
│     LOADS       │
│ outputAssigned  │
└────────┬────────┘
         │
         │ generate from
         │
         ▼
┌─────────────────┐
│    INVOICES     │
│  {invoiceId}    │
└─────────────────┘
```

### Data Flow Sequence

```
1. CREATE LOAD
   ├─ Get nextId from metadata/load_counter
   ├─ Create document in loads/
   └─ Status: "Ready to Process"

2. CREATE PROCESS
   ├─ Get nextId from metadata/process_counter
   ├─ Select loads (status = "Ready to Process")
   ├─ Create document in processes/
   ├─ Update selected loads:
   │  ├─ linkedProcess = processId
   │  └─ status = "Processing"
   └─ Status: "Processing"

3. ADD PROCESS EXPENSES
   ├─ Add to processes/{processId}.expenses[]
   └─ Update document

4. COMPLETE PROCESS
   ├─ Enter output summary
   ├─ Calculate proportional distribution
   ├─ For each load:
   │  ├─ Calculate distributed outputs
   │  ├─ Update load.outputAssigned
   │  ├─ Distribute expenses to loads/{loadId}/expenses/
   │  └─ Update load.status = "Ready for Delivery"
   ├─ Save distributionResults
   └─ Update process.status = "Completed"

5. GENERATE INVOICE
   ├─ Get nextId from metadata/invoice_counter
   ├─ Select load (status = "Ready for Delivery" or "Delivered")
   ├─ Add additional expenses (optional)
   ├─ Select output types
   ├─ Combine all expenses:
   │  ├─ Load expenses (from sub-collection)
   │  └─ Additional expenses
   ├─ Calculate totalExpenses
   ├─ Create document in invoices/
   └─ Copy load data + outputs + expenses

6. MARK DELIVERED
   ├─ Update load.status = "Delivered"
   └─ Set load.deliveredDate = timestamp
```

---

## Status Workflows

### Load Status Workflow

```
┌─────────────────────┐
│  Ready to Process   │  ← Initial status
└──────────┬──────────┘
           │
           │ Added to process
           │
           ▼
┌─────────────────────┐
│    Processing       │  ← Linked to process
└──────────┬──────────┘
           │
           │ Process completed
           │ Outputs distributed
           │
           ▼
┌─────────────────────┐
│ Ready for Delivery  │  ← Can generate invoice
└──────────┬──────────┘
           │
           │ Marked as delivered
           │
           ▼
┌─────────────────────┐
│     Delivered       │  ← Final status
└─────────────────────┘
```

### Process Status Workflow

```
┌─────────────────────┐
│    Processing       │  ← Initial status
└──────────┬──────────┘   Can add/edit loads
           │               Can add expenses
           │
           │ Submit outputs
           │ Distribute to loads
           │
           ▼
┌─────────────────────┐
│     Completed       │  ← Final status
└─────────────────────┘   Cannot edit loads
                          Can still edit expenses
```

### User Status Workflow

```
┌─────────────────────┐
│      Active         │  ← Can access system
└──────────┬──────────┘
           │
           │ Admin deactivates
           │
           ▼
┌─────────────────────┐
│     Inactive        │  ← Cannot access system
└──────────┬──────────┘
           │
           │ Admin reactivates
           │
           ▼
┌─────────────────────┐
│      Active         │  ← Can access again
└─────────────────────┘
```

---

## Business Logic

### Weight Calculations

**Net Weight:**
```typescript
netWeight = loadWeight - emptyWeight;
// Must be positive
```

**Number of Bags:**
```typescript
noOfBags = Math.ceil(netWeight / 77);
// Default bag weight = 77 kg
// Always rounds up
```

**Total Output Weight:**
```typescript
totalWeight = (count25kg × 25) + 
              (count26kg × 26) + 
              (count50kg × 50) + 
              (count75kg × 75) + 
              leftoverKg;
```

### Proportional Distribution

When distributing process outputs to loads:

```typescript
// Step 1: Calculate each load's percentage
for (const load of loads) {
  load.percentage = load.netWeight / totalNetWeight;
}

// Step 2: For each output type
for (const outputType of outputTypes) {
  const totalOutput = processOutputSummary[outputType];
  
  for (const load of loads) {
    // Distribute whole bags (floor)
    distributedBags = {
      count25kg: Math.floor(totalOutput.count25kg × load.percentage),
      count26kg: Math.floor(totalOutput.count26kg × load.percentage),
      count50kg: Math.floor(totalOutput.count50kg × load.percentage),
      count75kg: Math.floor(totalOutput.count75kg × load.percentage)
    };
    
    // Calculate fractional weights
    fractionalWeights = 
      ((totalOutput.count25kg × load.percentage) - distributedBags.count25kg) × 25 +
      ((totalOutput.count26kg × load.percentage) - distributedBags.count26kg) × 26 +
      ((totalOutput.count50kg × load.percentage) - distributedBags.count50kg) × 50 +
      ((totalOutput.count75kg × load.percentage) - distributedBags.count75kg) × 75;
    
    // Distribute leftover
    distributedLeftover = totalOutput.leftoverKg × load.percentage;
    
    // Combine
    load.outputs[outputType] = {
      ...distributedBags,
      leftoverKg: fractionalWeights + distributedLeftover,
      totalWeight: calculateTotalWeight(distributedBags, fractionalWeights + distributedLeftover)
    };
  }
}
```

### Expense Distribution

Process expenses are distributed proportionally:

```typescript
// Total expense for the process
totalExpense = expenses.reduce((sum, exp) => sum + exp.amount, 0);

// For each load
for (const load of loads) {
  const percentage = load.netWeight / totalNetWeight;
  const allocatedExpense = totalExpense × percentage;
  
  // Create expense document in load's sub-collection
  await setDoc(doc(db, "loads", load.id, "expenses", processId), {
    name: `Process ${processId}`,
    amount: parseFloat(allocatedExpense.toFixed(2)),
    percentage: parseFloat((percentage × 100).toFixed(1)),
    date: processDate,
    source: "process",
    processId: processId,
    createdAt: new Date().toISOString()
  });
}
```

### Validation Rules

**Load Validation:**
```typescript
// Required fields
if (!farmerName || !farmerPhone || !town || !paddyType || 
    !lotNo || !loadWeight || !emptyWeight || !noOfUnits) {
  throw new Error("All fields are required");
}

// Weight validation
if (loadWeight <= emptyWeight) {
  throw new Error("Load weight must be greater than empty weight");
}

// Phone validation
if (!/^\d{10}$/.test(farmerPhone)) {
  throw new Error("Phone number must be 10 digits");
}
```

**Process Validation:**
```typescript
// At least one load required
if (selectedLoads.length === 0) {
  throw new Error("Select at least one load");
}

// All selected loads must be "Ready to Process"
for (const loadId of selectedLoads) {
  const load = await getDoc(doc(db, "loads", loadId));
  if (load.data().status !== "Ready to Process") {
    throw new Error(`Load ${loadId} is not ready to process`);
  }
}
```

**Output Validation:**
```typescript
// At least one output type must have data
const hasData = Object.values(outputSummary).some(
  output => output.totalWeight > 0
);

if (!hasData) {
  throw new Error("Enter at least one output type");
}

// All values must be non-negative
for (const output of Object.values(outputSummary)) {
  if (output.count25kg < 0 || output.count26kg < 0 || 
      output.count50kg < 0 || output.count75kg < 0 || 
      output.leftoverKg < 0) {
    throw new Error("All values must be non-negative");
  }
}
```

**Invoice Validation:**
```typescript
// Load must be ready for delivery or delivered
if (!["Ready for Delivery", "Delivered"].includes(load.status)) {
  throw new Error("Load must be processed before generating invoice");
}

// At least one output must be selected
if (selectedOutputs.length === 0) {
  throw new Error("Select at least one output type");
}

// Selected outputs must have data
for (const outputKey of selectedOutputs) {
  if (!load.outputAssigned?.[outputKey]) {
    throw new Error(`Output ${outputKey} has no data`);
  }
}
```

---

## Security Considerations

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper function to check if user is authenticated
    function isAuthenticated() {
      return request.auth != null;
    }
    
    // Helper function to get user role
    function getUserRole() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role;
    }
    
    // Helper function to check if user is admin
    function isAdmin() {
      return isAuthenticated() && 
             get(/databases/$(database)/documents/users/$(request.auth.uid)).data.admin == true;
    }
    
    // Helper function to check if user can edit
    function canEdit() {
      let role = getUserRole();
      return role in ["loadEditor", "fullEditor", "admin"];
    }
    
    // Helper function to check if user has full edit access
    function hasFullEdit() {
      let role = getUserRole();
      return role in ["fullEditor", "admin"];
    }
    
    // LOADS COLLECTION
    match /loads/{loadId} {
      // Everyone can read if authenticated
      allow read: if isAuthenticated();
      
      // Can create/update if editor or above
      allow create: if canEdit();
      allow update: if canEdit();
      
      // Can delete if full editor or admin
      allow delete: if hasFullEdit();
      
      // LOAD EXPENSES SUB-COLLECTION
      match /expenses/{expenseId} {
        allow read: if isAuthenticated();
        allow write: if canEdit();
      }
    }
    
    // PROCESSES COLLECTION
    match /processes/{processId} {
      // Everyone can read if authenticated
      allow read: if isAuthenticated();
      
      // Can create/update/delete if full editor or admin
      allow create: if hasFullEdit();
      allow update: if hasFullEdit();
      allow delete: if hasFullEdit();
    }
    
    // INVOICES COLLECTION
    match /invoices/{invoiceId} {
      // Everyone can read if authenticated
      allow read: if isAuthenticated();
      
      // Can create if editor or above
      allow create: if canEdit();
      
      // Cannot update or delete (immutable)
      allow update: if false;
      allow delete: if isAdmin();
    }
    
    // USERS COLLECTION
    match /users/{userId} {
      // Users can read their own data
      allow read: if isAuthenticated() && request.auth.uid == userId;
      
      // Admins can read all users
      allow read: if isAdmin();
      
      // Only admins can create/update/delete users
      allow create: if isAdmin();
      allow update: if isAdmin();
      allow delete: if isAdmin();
    }
    
    // PADDY TYPES COLLECTION
    match /paddy_types/{typeId} {
      // Everyone can read if authenticated
      allow read: if isAuthenticated();
      
      // Only admins can modify
      allow write: if isAdmin();
    }
    
    // METADATA COLLECTION
    match /metadata/{document} {
      // Everyone can read if authenticated
      allow read: if isAuthenticated();
      
      // Only authenticated users can update counters (for ID generation)
      allow update: if isAuthenticated();
      
      // Only admins can create/delete
      allow create: if isAdmin();
      allow delete: if isAdmin();
    }
  }
}
```

### Authentication

- Uses Firebase Authentication
- Email/password authentication
- User must be authenticated to access system
- Role-based access control enforced

### Data Validation

- Client-side validation in forms
- Server-side validation in Firestore rules
- Transaction-based ID generation prevents conflicts
- Atomic operations for critical updates

---

## Indexing Requirements

### Composite Indexes

```javascript
// LOADS COLLECTION
// Index for filtering by status and sorting by date
{
  collection: "loads",
  fields: [
    { fieldPath: "status", order: "ASCENDING" },
    { fieldPath: "date", order: "DESCENDING" }
  ]
}

// Index for filtering by paddyType and status
{
  collection: "loads",
  fields: [
    { fieldPath: "paddyType", order: "ASCENDING" },
    { fieldPath: "status", order: "ASCENDING" }
  ]
}

// PROCESSES COLLECTION
// Index for filtering by status and sorting by date
{
  collection: "processes",
  fields: [
    { fieldPath: "status", order: "ASCENDING" },
    { fieldPath: "date", order: "DESCENDING" }
  ]
}

// INVOICES COLLECTION
// Index for sorting by creation date
{
  collection: "invoices",
  fields: [
    { fieldPath: "createdAt", order: "DESCENDING" }
  ]
}

// USERS COLLECTION
// Index for filtering by role and status
{
  collection: "users",
  fields: [
    { fieldPath: "role", order: "ASCENDING" },
    { fieldPath: "status", order: "ASCENDING" }
  ]
}
```

### Single Field Indexes

Firestore automatically creates single-field indexes. Ensure these are enabled:

- `loads`: `status`, `date`, `paddyType`, `farmerName`
- `processes`: `status`, `date`, `startedBy`
- `invoices`: `loadId`, `farmerName`, `createdAt`
- `users`: `email`, `role`, `status`

---

## Backup & Maintenance

### Backup Strategy

**Automated Backups:**
```bash
# Daily automatic backups (configured in Firebase Console)
# Retention: 30 days
# Location: gs://sbmrm-load-backups/
```

**Manual Export:**
```bash
# Export entire database
gcloud firestore export gs://sbmrm-load-backups/manual-export-$(date +%Y%m%d)

# Export specific collections
gcloud firestore export gs://sbmrm-load-backups/loads-export \
  --collection-ids=loads
```

### Data Maintenance

**Counter Reset (if needed):**
```typescript
// Reset load counter
await setDoc(doc(db, "metadata", "load_counter"), { nextId: 1 });

// Reset process counter
await setDoc(doc(db, "metadata", "process_counter"), { nextId: 1 });

// Reset invoice counter
await setDoc(doc(db, "metadata", "invoice_counter"), { nextId: 1 });
```

**Cleanup Old Data:**
```typescript
// Archive delivered loads older than 1 year
const oneYearAgo = new Date();
oneYearAgo.setFullYear(oneYearAgo.getFullYear() - 1);

const q = query(
  collection(db, "loads"),
  where("status", "==", "Delivered"),
  where("deliveredDate", "<", oneYearAgo.toISOString())
);

// Move to archive collection or export to Cloud Storage
```

### Monitoring

**Key Metrics to Monitor:**
- Total loads created per day
- Average processing time (Load creation → Delivered)
- Number of active processes
- Expense distribution accuracy
- User activity logs
- Error rates
- Query performance

**Firestore Metrics:**
- Document reads/writes per day
- Storage size
- Index usage
- Concurrent connections

---

## Appendix

### Common Queries

**Get all loads ready to process:**
```typescript
const q = query(
  collection(db, "loads"),
  where("status", "==", "Ready to Process")
);
const snapshot = await getDocs(q);
```

**Get loads for a specific farmer:**
```typescript
const q = query(
  collection(db, "loads"),
  where("farmerName", "==", "Rajesh Kumar")
);
const snapshot = await getDocs(q);
```

**Get completed processes for a date range:**
```typescript
const q = query(
  collection(db, "processes"),
  where("status", "==", "Completed"),
  where("date", ">=", "2025-10-01"),
  where("date", "<=", "2025-10-31")
);
const snapshot = await getDocs(q);
```

**Get total expenses for a load:**
```typescript
const expensesSnap = await getDocs(
  collection(db, "loads", loadId, "expenses")
);
const total = expensesSnap.docs.reduce(
  (sum, doc) => sum + doc.data().amount, 
  0
);
```

### Migration Guide

If migrating data from another system:

1. **Prepare CSV/JSON data** with required fields
2. **Initialize counters** in metadata collection
3. **Import paddy_types** first (master data)
4. **Import users** with Firebase Auth
5. **Import loads** with proper status
6. **Import processes** and link to loads
7. **Verify relationships** and data integrity
8. **Test workflows** end-to-end

### Troubleshooting

**Counter Mismatch:**
```typescript
// Find highest ID in use
const loadsSnap = await getDocs(collection(db, "loads"));
const maxId = Math.max(...loadsSnap.docs.map(
  doc => parseInt(doc.id.replace('L', ''))
));

// Update counter
await setDoc(doc(db, "metadata", "load_counter"), 
  { nextId: maxId + 1 }
);
```

**Expense Distribution Error:**
- Check that process exists
- Verify load is linked to process
- Ensure expenses array is valid
- Check for circular references

**Output Distribution Mismatch:**
- Verify total percentages = 100%
- Check for rounding errors
- Ensure all loads have netWeight > 0
- Validate BagWeightData structure

---

**End of Database Structure Documentation**
