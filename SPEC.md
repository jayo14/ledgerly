
📋 Ledgerly Schools — GitHub Copilot Build Prompt
# Ledgerly Schools — V1 Engineering Specification

## Project Overview
Ledgerly Schools is a multi-tenant SaaS platform for Nigerian private schools to manage student fee payments, generate termly invoices, and reconcile bank transactions from uploaded CSV statements. Each tenant is a school. Each school has one admin (V1). The system eliminates manual SMS-alert-based payment verification by giving admins a centralized, intelligent payment tracking dashboard.

---

## Stack
- **Framework**: Next.js 16 with App Router and TypeScript
- **Backend-as-a-Service**: Appwrite Cloud (Auth, Databases, Storage)
- **Styling**: TailwindCSS + shadcn/ui
- **Forms**: React Hook Form + Zod
- **Tables**: TanStack Table (via shadcn DataTable pattern)
- **Charts**: Recharts
- **CSV Parsing**: PapaParse (client-side only)
- **State**: Zustand for global auth/school state, React Query for server state
- **Currency**: Nigerian Naira (₦). Always format amounts as: `₦45,000.00`

---

## Environment Variables
```env
NEXT_PUBLIC_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
NEXT_PUBLIC_APPWRITE_PROJECT_ID=
NEXT_PUBLIC_APPWRITE_DATABASE_ID=ledgerly_db
```

---

## Appwrite Setup

### Auth
- Use Appwrite Email/Password authentication.
- On successful registration, immediately create a `schools` document with `owner_id` set to the new user's `$id`.
- On login, fetch the school document where `owner_id === user.$id` and store it in Zustand global state.
- Protect all `/dashboard/**` routes with a middleware check using Appwrite's `account.get()`.

### Client Setup — `/lib/appwrite.ts`
```ts
import { Client, Account, Databases, Storage } from "appwrite";

const client = new Client()
  .setEndpoint(process.env.NEXT_PUBLIC_APPWRITE_ENDPOINT!)
  .setProject(process.env.NEXT_PUBLIC_APPWRITE_PROJECT_ID!);

export const account = new Account(client);
export const databases = new Databases(client);
export const storage = new Storage(client);
export { client };
```

### Constants — `/lib/constants.ts`
Export every collection ID and the database ID as named string constants. Reference only these constants in all query files — never hardcode IDs inline.

```ts
export const DB_ID = process.env.NEXT_PUBLIC_APPWRITE_DATABASE_ID!;
export const COLLECTIONS = {
  SCHOOLS: "schools",
  SESSIONS: "academic_sessions",
  TERMS: "terms",
  CLASSES: "classes",
  FEE_STRUCTURES: "fee_structures",
  PARENTS: "parents",
  STUDENTS: "students",
  INVOICES: "invoices",
  INVOICE_LINE_ITEMS: "invoice_line_items",
  PAYMENTS: "payments",
  BANK_IMPORTS: "bank_statement_imports",
  BANK_TRANSACTIONS: "bank_transactions",
};
```

---

## Database Schema

All collections live in the `ledgerly_db` database. Every collection includes Appwrite's default `$id`, `$createdAt`, `$updatedAt` fields — do not redefine these. Every document must carry a `school_id` string attribute for tenant scoping. All queries must filter by `school_id`.

### `schools`
| Attribute | Type | Notes |
|---|---|---|
| name | string | required |
| address | string | |
| email | string | |
| phone | string | |
| logo_url | string | optional |
| owner_id | string | Appwrite Auth user $id |

### `academic_sessions`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | required |
| name | string | e.g. "2024/2025 Academic Session" |
| is_active | boolean | only one active session per school |

### `terms`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| session_id | string | FK → academic_sessions |
| name | string | "First Term" / "Second Term" / "Third Term" |
| start_date | string | ISO date |
| end_date | string | ISO date |
| is_active | boolean | |

### `classes`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| name | string | e.g. "JSS 1A", "Primary 3" |
| level | string | e.g. "Junior Secondary", "Primary" |

### `fee_structures`
One document per fee line item per class per term.
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| class_id | string | FK → classes |
| term_id | string | FK → terms |
| label | string | e.g. "Tuition", "Development Levy" |
| amount | number | in Naira |

### `parents`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| full_name | string | |
| phone | string | |
| email | string | optional |

### `students`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| full_name | string | |
| admission_number | string | unique per school |
| class_id | string | FK → classes |
| parent_id | string | FK → parents |
| gender | string | "Male" or "Female" |
| date_of_birth | string | optional ISO date |
| is_active | boolean | default true |

### `invoices`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| student_id | string | FK → students |
| term_id | string | FK → terms |
| total_amount | number | |
| amount_paid | number | default 0 |
| outstanding_balance | number | total_amount - amount_paid |
| status | string | "unpaid" / "partial" / "paid" |
| due_date | string | optional ISO date |

### `invoice_line_items`
| Attribute | Type | Notes |
|---|---|---|
| invoice_id | string | FK → invoices |
| school_id | string | |
| label | string | |
| amount | number | |

### `payments`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| invoice_id | string | FK → invoices |
| student_id | string | FK → students |
| amount | number | |
| payment_method | string | "bank_transfer" / "cash" / "pos" / "other" |
| payment_date | string | ISO date |
| narration | string | original bank narration if from CSV |
| reference | string | bank transaction ref, optional |
| recorded_by | string | admin user $id |
| source | string | "manual" / "csv_import" |

### `bank_statement_imports`
| Attribute | Type | Notes |
|---|---|---|
| school_id | string | |
| uploaded_by | string | admin user $id |
| filename | string | |
| bank_name | string | optional |
| total_rows | number | |
| matched_count | number | |
| unmatched_count | number | |
| status | string | "pending" / "completed" |

### `bank_transactions`
| Attribute | Type | Notes |
|---|---|---|
| import_id | string | FK → bank_statement_imports |
| school_id | string | |
| transaction_date | string | ISO date |
| narration | string | |
| amount | number | |
| reference | string | optional |
| match_status | string | "unmatched" / "suggested" / "confirmed" / "ignored" |
| suggested_student_id | string | optional |
| confirmed_invoice_id | string | optional |
| confirmed_payment_id | string | optional |

---

## Project Structure

```
/app
  /auth
    /login/page.tsx
    /register/page.tsx
  /dashboard
    /page.tsx
    /students
      /page.tsx
      /new/page.tsx
      /[id]/page.tsx
    /classes/page.tsx
    /fees/page.tsx
    /invoices
      /page.tsx
      /[id]/page.tsx
    /payments
      /page.tsx
      /new/page.tsx
    /imports
      /page.tsx
      /[importId]/page.tsx
    /reports/page.tsx
    /settings/page.tsx
  /layout.tsx
  /page.tsx               ← redirect to /dashboard or /auth/login

/components
  /ui/                    ← shadcn/ui primitives only
  /shared/
    Sidebar.tsx
    TopNav.tsx
    PageHeader.tsx
    CurrencyDisplay.tsx   ← always renders ₦ formatted amounts
    StatusBadge.tsx       ← renders invoice status with color coding
  /students/
    StudentTable.tsx
    StudentForm.tsx
    StudentCard.tsx
  /invoices/
    InvoiceTable.tsx
    InvoiceDetail.tsx
    GenerateInvoicesModal.tsx
  /payments/
    PaymentForm.tsx
    PaymentTable.tsx
  /imports/
    CSVUploader.tsx
    TransactionMatchTable.tsx
    MatchConfirmModal.tsx

/lib
  /appwrite.ts
  /constants.ts
  /queries/
    schools.ts
    students.ts
    parents.ts
    classes.ts
    terms.ts
    sessions.ts
    fee-structures.ts
    invoices.ts
    payments.ts
    imports.ts
    transactions.ts
  /csv-parser.ts
  /matching.ts
  /invoice-generator.ts
  /utils.ts

/types
  /index.ts

/store
  /auth.store.ts          ← Zustand: current user + school
  /import.store.ts        ← Zustand: active import session state

/middleware.ts            ← route protection
```

---

## TypeScript Types — `/types/index.ts`

Define interfaces that mirror the schema above exactly. Key types:

```ts
export type InvoiceStatus = "unpaid" | "partial" | "paid";
export type PaymentMethod = "bank_transfer" | "cash" | "pos" | "other";
export type PaymentSource = "manual" | "csv_import";
export type MatchStatus = "unmatched" | "suggested" | "confirmed" | "ignored";
export type ImportStatus = "pending" | "completed";

export interface School { $id: string; name: string; owner_id: string; /* ... */ }
export interface Student { $id: string; school_id: string; full_name: string; admission_number: string; class_id: string; parent_id: string; is_active: boolean; /* ... */ }
export interface Invoice { $id: string; student_id: string; term_id: string; total_amount: number; amount_paid: number; outstanding_balance: number; status: InvoiceStatus; /* ... */ }
export interface Payment { $id: string; invoice_id: string; amount: number; payment_method: PaymentMethod; source: PaymentSource; /* ... */ }
export interface BankTransaction { $id: string; import_id: string; narration: string; amount: number; match_status: MatchStatus; suggested_student_id?: string; confirmed_invoice_id?: string; /* ... */ }
// Define all remaining interfaces following the same pattern
```

---

## Core Feature Logic

### Invoice Generation — `/lib/invoice-generator.ts`

Function signature:
```ts
async function generateInvoicesForTerm(
  schoolId: string,
  termId: string,
  adminUserId: string
): Promise<{ created: number; skipped: number }>
```

Logic:
1. Fetch all active students where `school_id === schoolId`
2. For each student, check if an invoice already exists for `student_id + term_id` — skip if it does
3. Fetch fee structure documents where `class_id === student.class_id && term_id === termId`
4. Sum all fee amounts → `total_amount`
5. Create the `invoices` document with `amount_paid: 0`, `outstanding_balance: total_amount`, `status: "unpaid"`
6. Create one `invoice_line_items` document per fee structure row
7. Return counts of created vs skipped

### Payment Recording — `/lib/queries/payments.ts`

When recording a payment:
1. Create the `payments` document
2. Fetch the associated invoice
3. Compute new `amount_paid = invoice.amount_paid + payment.amount`
4. Compute new `outstanding_balance = invoice.total_amount - new amount_paid`
5. Derive new status: `outstanding_balance <= 0` → "paid", `amount_paid > 0` → "partial", else "unpaid"
6. Update the invoice document atomically (use Appwrite's `databases.updateDocument`)

Never allow a payment to exceed the invoice's outstanding balance. Validate this before creating the payment document.

### CSV Parsing — `/lib/csv-parser.ts`

```ts
export interface NormalizedTransaction {
  date: string;        // ISO string
  narration: string;
  amount: number;      // credit amount only, in Naira
  reference?: string;
}

export interface BankFormat {
  dateColumn: string;
  narrationColumn: string;
  creditColumn: string;      // some banks use separate debit/credit columns
  referenceColumn?: string;
  amountMultiplier?: number; // handle formats where amounts include kobo
}

export const BANK_FORMATS: Record<string, BankFormat> = {
  gtbank: {
    dateColumn: "Transaction Date",
    narrationColumn: "Details",
    creditColumn: "Credit",
    referenceColumn: "Reference",
  },
  access: {
    dateColumn: "Date",
    narrationColumn: "Narration",
    creditColumn: "Deposits",
    referenceColumn: "Trans ID",
  },
  zenith: {
    dateColumn: "TRAN DATE",
    narrationColumn: "REMARKS",
    creditColumn: "CREDIT",
  },
  uba: {
    dateColumn: "Date",
    narrationColumn: "Narration",
    creditColumn: "CR Amount",
    referenceColumn: "Reference",
  },
};

export function parseCSV(file: File, bankFormat: BankFormat): Promise<NormalizedTransaction[]>
```

Use PapaParse with `header: true`. After parsing, normalize each row using the `BankFormat` column mappings. Filter out rows where `creditColumn` is empty or zero. Parse dates into ISO strings. Strip currency symbols and commas from amounts before `parseFloat`.

### Payment Matching — `/lib/matching.ts`

```ts
export interface MatchResult {
  student: Student | null;
  invoice: Invoice | null;
  confidence: "high" | "medium" | "low" | "none";
  reason: string;
}

export async function matchTransaction(
  transaction: NormalizedTransaction,
  schoolId: string
): Promise<MatchResult>
```

Matching priority order:
1. **Admission number match** — search narration for any token that matches any student's `admission_number` (case-insensitive). Confidence: `"high"`.
2. **Full name match** — tokenize `transaction.narration` into words. Check if any student's name tokens (split by space) all appear in the narration tokens. Confidence: `"high"` if all tokens match, `"medium"` if 2+ tokens match.
3. **Amount match** — find invoices where `outstanding_balance === transaction.amount`. If exactly one match exists, suggest it. Confidence: `"medium"`.
4. If no match: confidence `"none"`, return nulls.

**Never auto-confirm a match.** Always set `match_status: "suggested"`. Only move to `"confirmed"` on explicit admin action.

### Import Review UI — `/app/dashboard/imports/[importId]/page.tsx`

Fetch all `bank_transactions` for the `importId`. Render a TanStack Table with columns: Date, Narration, Amount, Suggested Match, Status, Actions.

Actions per row:
- **Confirm** (only if `match_status === "suggested"`) → opens `MatchConfirmModal`, on confirm: create payment, update invoice, set `match_status: "confirmed"`
- **Reassign** → opens student search modal to manually select student + invoice
- **Ignore** → sets `match_status: "ignored"`, no payment created

Show a summary bar at the top: `X confirmed / Y suggested / Z unmatched / W ignored out of N total`.

---

## Page-by-Page Feature Scope

### `/dashboard` — Overview
- Cards: Total Expected This Term, Total Collected, Total Outstanding, % Collected
- Bar chart (Recharts): Collections by week for current term
- Table: Last 10 payments with student name, amount, date, method
- Quick links: Generate Invoices, Upload Statement, Add Student

### `/dashboard/students`
- Searchable, filterable table (by class, status: active/inactive)
- Columns: Admission No., Name, Class, Parent, Outstanding Balance, Actions
- "Add Student" button → `/students/new`
- Click row → `/students/[id]`

### `/dashboard/students/[id]`
- Student profile header: name, class, admission number, parent contact
- Invoices section: table of all invoices across terms with status badges
- Payment history: all payments recorded for this student
- Edit student button

### `/dashboard/fees`
- Fee structure manager: select class + term → list fee line items
- Add / edit / delete line items inline
- Show total fee sum for selected class/term

### `/dashboard/invoices`
- Filter by term, class, status
- "Generate Invoices" button → `GenerateInvoicesModal` (select term, confirm)
- Table: Student, Class, Term, Total, Paid, Outstanding, Status

### `/dashboard/invoices/[id]`
- Invoice header: student, term, status badge
- Line items table
- Payment history for this invoice
- "Record Payment" button → inline form or modal

### `/dashboard/payments/new`
- Form: select student (searchable dropdown) → auto-loads their unpaid/partial invoices → select invoice → enter amount, method, date, optional reference
- Validate: amount cannot exceed outstanding balance
- On submit: create payment, update invoice

### `/dashboard/imports`
- List of all past imports: filename, date, bank, matched/total, status
- "Upload Statement" button → `CSVUploader` component

### `CSVUploader` Component
- Drag-and-drop or click to upload CSV
- Dropdown to select bank format (GTBank, Access, Zenith, UBA, Other)
- On upload: PapaParse → normalize → create `bank_statement_imports` document → create all `bank_transactions` documents → run matching logic on each → redirect to `/imports/[importId]`
- Show progress during batch document creation

### `/dashboard/reports`
- Term selector
- Cards: Total invoiced, Total collected, Total outstanding, Collection rate %
- Bar chart: Revenue collected per term (all terms)
- Table: Outstanding balances grouped by class
- Table: Top 10 outstanding students (most owed)

### `/dashboard/settings`
- School profile form: name, address, email, phone, logo upload (Appwrite Storage)
- Academic sessions: list, create, set active
- Terms: list per session, create, set active
- Classes: list, add, edit, delete

---

## UI Design System

- **Primary color**: `#0F172A` (deep navy)
- **Accent color**: `#10B981` (emerald)
- **Danger**: `#EF4444`
- **Warning**: `#F59E0B`
- **Background**: `#F8FAFC`
- **Font**: `DM Sans` for UI text, `DM Mono` for all currency and numeric values
- **Invoice status colors**: unpaid → red badge, partial → amber badge, paid → green badge
- **Match status colors**: unmatched → red, suggested → amber, confirmed → green, ignored → gray

All currency values must pass through a shared `formatNaira(amount: number): string` utility in `/lib/utils.ts`.

---

## Validation Rules (Zod Schemas)

Define Zod schemas in `/lib/schemas/` for every form. Key rules:
- `admission_number`: required, min 2 chars, must be unique per school (validate async against Appwrite)
- `payment amount`: number, positive, must not exceed `invoice.outstanding_balance`
- `fee amount`: number, positive, max 10,000,000
- `term dates`: `end_date` must be after `start_date`
- `email` fields: valid email format where present

---

## Error Handling Conventions

- All Appwrite calls must be wrapped in try/catch
- Use a shared `handleAppwriteError(error: unknown): string` utility that extracts the Appwrite error message for display
- Show toast notifications (shadcn/ui `useToast`) for all success and error states
- Never expose raw Appwrite error objects to the UI

---

## What NOT to Build in V1

Do not build any of the following — they are post-V1:
- WhatsApp receipt notifications
- PDF invoice/receipt generation
- Multi-admin or bursar role
- Parent portal
- Bulk student CSV import
- Appwrite Functions / server-side triggers
- Automatic bank format detection

