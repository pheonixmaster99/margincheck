# MarginCheck

MarginCheck is a full-stack job-profitability application for small contractors. It brings job estimates, labour, expenses, receipts, and actual margins into one workflow so contractors can see whether a job is performing as expected before the work is complete.

The application also provides AI-assisted receipt entry. A signed-in user can upload a JPG, PNG, or PDF receipt, review structured suggestions extracted by OpenAI, and decide whether to apply them. AI output never saves an expense automatically: the user can reject it, correct it, or continue with manual entry.

**Live application:** [margincheck.vercel.app](https://margincheck.vercel.app/)

## What I built

| Feature | Implementation | Tools and technologies |
| --- | --- | --- |
| Authentication and protected routes | Added email/password signup, login, logout, client-side auth state, and redirects that prevent unauthenticated access to job pages. | Firebase Authentication, React context, Next.js App Router |
| Job and cost management | Built user-scoped CRUD workflows for jobs, labour entries, and expenses, including editing, deletion, filtering, and activity views. | Cloud Firestore, Firebase Web SDK, React, TypeScript |
| Profitability calculations | Implemented deterministic calculations for estimated and actual costs, profit, margin, category variance, profit per labour hour, dashboard summaries, and risk indicators. Calculated values stay derived rather than being duplicated in the database. | TypeScript utility functions, React UI |
| Receipt storage and viewing | Added private JPG, PNG, and PDF uploads, file validation, Firebase Storage metadata, receipt replacement/removal, and authenticated receipt viewing. | Firebase Storage, Storage Security Rules, browser File APIs |
| Secure AI receipt analysis | Built authenticated server endpoints that verify the caller's Firebase ID token, validate receipt ownership, download the private file on the server, and submit it to OpenAI for structured extraction. | Next.js Route Handlers, Firebase Admin SDK, OpenAI Responses API, JSON Schema |
| AI review experience | Added upload and analysis progress, extracted vendor/date/amount/category/notes, confidence, uncertain fields, warnings, retry handling, and an explicit **Apply suggestions** action. | React client components, TypeScript state lifecycle |
| User-controlled autofill | Kept analysis separate from persistence. Suggestions fill only detected fields after approval, remain editable, and never trigger an automatic expense save. | React controlled forms, typed transformation utilities |
| Safe receipt lifecycle | Uploads are temporary during analysis. Successful expense writes retain the selected receipt; failed saves keep it available for retry; cancelled, removed, and replaced temporary files are queued for cleanup. Duplicate saves and conflicting close actions are blocked. | Firebase Storage, Firestore, React hooks, cleanup queue |
| Legacy-data migration | Added an explicit, retry-safe import for jobs and entries stored by the earlier browser-only version, including IndexedDB receipt recovery. | `localStorage`, IndexedDB, Firebase migration services |
| Security and validation | Enforced per-user Firestore and Storage paths, validated MIME type and the 10 MB size limit in both application code and Firebase rules, checked server-side ownership, and returned stable public API errors. | Firebase Security Rules, Firebase Admin, TypeScript validation |
| Automated verification | Added unit coverage for calculations, authentication headers, structured AI responses, file/path validation, suggestion application, error mapping, cleanup, and save behaviour, plus emulator-based security-rule tests. | Node test runner, TSX, Firebase Emulator Suite, ESLint, TypeScript |
| Deployment | Configured separate public browser variables and server-only Firebase Admin/OpenAI secrets, Preview deployments for branch testing, and automatic Production deployment from `main`. | Vercel, GitHub pull requests, environment-scoped secrets |

## Engineering highlights

- **User approval is part of the data model:** AI analysis produces a proposal, not a database write. Only the values visible in the form when the user selects **Save Expense** are persisted.
- **Private files stay private:** the browser sends receipt identifiers and a short-lived Firebase ID token to MarginCheck's server route. The server verifies the user and ownership before reading the receipt from Firebase Storage.
- **Structured output is validated twice:** OpenAI is asked for a strict schema, and the returned object is parsed and validated again before it reaches the form.
- **Failures remain recoverable:** analysis can be retried, manual entry remains available, and a failed expense save does not discard the uploaded receipt.
- **Derived financial data has one source of truth:** Firestore stores input records while totals, margins, variances, and risk states are calculated by typed utilities.
- **Deployment defects are documented and isolated:** a scoped npm override keeps `jwks-rsa` on the CommonJS-compatible `jose` release required by the Firebase Admin dependency path in Vercel Functions.

## Architecture

```text
Browser (React client components)
  |-- Firebase Authentication --> Firebase Auth
  |-- jobs, labour, expenses ---> Cloud Firestore
  |-- temporary receipt upload -> Firebase Storage
  |
  `-- Firebase ID token + receipt identifiers
          |
          v
Next.js server route: POST /api/ai/receipts/analyze
  |-- verifies ID token ----------> Firebase Admin Auth
  |-- verifies job + file owner --> Firestore / Storage metadata
  |-- downloads private receipt --> Firebase Admin Storage
  `-- requests typed extraction --> OpenAI Responses API
          |
          v
Structured suggestions -> review -> Apply suggestions -> user edits -> Save Expense
```

### Receipt save and cleanup lifecycle

1. The browser validates the selected file and uploads it to the signed-in user's private Storage path.
2. The authenticated analysis endpoint verifies the ID token, job ID, Storage path, MIME type, size, and ownership.
3. OpenAI returns a structured expense proposal with confidence, uncertain fields, and warnings.
4. Nothing changes until the user explicitly applies the suggestions.
5. The user can edit every applied value before saving.
6. The expense is written to Firestore before the temporary receipt is released from cleanup responsibility.
7. A failed save retains the receipt for retry; cancelling, removing, or replacing it triggers safe cleanup.

## Technology stack

### Frontend

- Next.js 16 App Router
- React 19 client components and hooks
- TypeScript
- Tailwind CSS 4

### Application and data services

- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Firebase Web SDK
- Firebase Admin SDK for trusted server operations

### AI integration

- OpenAI Responses API
- Configurable model through `OPENAI_MODEL` (`gpt-6-luna` by default)
- Strict structured output schema and application-side validation

### Testing and delivery

- Node.js test runner with TSX
- Firebase Emulator Suite and Rules Unit Testing
- ESLint and TypeScript
- Git and GitHub pull requests
- Vercel Preview and Production deployments

## Routes and API endpoints

### Application routes

- `/login` — email/password login
- `/signup` — account creation
- `/dashboard` — job overview and performance summaries
- `/jobs/new` — new job form
- `/jobs/[id]` — job profitability, labour, expenses, and receipts
- `/` — redirects to the dashboard

### Authenticated server routes

- `GET /api/ai/status` — verifies the Firebase ID token and reports whether the server-side AI integration is configured
- `POST /api/ai/receipts/analyze` — verifies the user and receipt, then returns structured receipt suggestions

Both endpoints are dynamic Node.js routes and return `Cache-Control: no-store` responses.

## Data model

```text
users/{userId}/jobs/{jobId}
users/{userId}/jobs/{jobId}/labourEntries/{entryId}
users/{userId}/jobs/{jobId}/expenses/{expenseId}
users/{userId}/migrations/local-v1
```

Receipts use the following Firebase Storage path:

```text
users/{userId}/jobs/{jobId}/receipts/{receiptId}/{filename}
```

Firestore stores source records only. Estimated totals, actual totals, profit, margin, variances, risk status, insights, and profit per labour hour are derived by the TypeScript utilities in `lib/calculations.ts`.

## Local setup

### Prerequisites

- Node.js and npm
- A Firebase project with Authentication, Firestore, and Storage enabled
- An OpenAI API key with API billing/credits available
- Java when running the Firebase Emulator Suite tests

### 1. Install dependencies

```powershell
npm install
Copy-Item .env.example .env.local
```

### 2. Configure the Firebase browser SDK

Copy the Firebase web-app configuration into `.env.local`:

```text
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

These values initialize Firebase in the browser. Firebase Security Rules—not secrecy—protect the underlying data.

### 3. Configure server-only services

Add the Firebase service-account fields and OpenAI configuration:

```text
FIREBASE_ADMIN_PROJECT_ID=
FIREBASE_ADMIN_CLIENT_EMAIL=
FIREBASE_ADMIN_PRIVATE_KEY=
OPENAI_API_KEY=
OPENAI_MODEL=gpt-6-luna
```

Never prefix these variables with `NEXT_PUBLIC_`, commit `.env.local`, or expose the private key/API key to browser code. When storing the Firebase private key in an environment variable, preserve its newline escapes as `\n`.

### 4. Start the application

```powershell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Unauthenticated users who visit private routes are redirected to `/login`.

## Service and workflow checks

The repository includes focused integration checks in addition to the automated test suite:

```powershell
npm run check:openai
npm run check:firebase-admin
npm run check:receipt-analysis -- "C:\path\to\receipt.jpg" CAD
```

`check:receipt-analysis` accepts JPG, JPEG, PNG, or PDF files and an optional job currency.

## Full verification

```powershell
npx next typegen
npx tsc --noEmit
npm run lint
npm test
npm run test:rules
npm run build
git diff --check
```

`npm run test:rules` launches temporary Authentication, Firestore, and Storage emulators. Java is required.

## Firebase rules deployment

`firestore.rules` and `storage.rules` restrict data to the authenticated user's `users/{userId}` paths. Storage also limits receipts to JPEG, PNG, or PDF files no larger than 10 MB.

```powershell
npx firebase-tools login
npx firebase-tools use --add
npx firebase-tools deploy --only firestore:rules,storage
```

Rules are not deployed automatically by application startup or test commands.

## Vercel deployment

The Firebase browser variables and all five server-only variables must be configured for every Vercel environment that will run the complete workflow. MarginCheck uses:

- **Preview** for pull-request and feature-branch validation
- **Production** for deployments from `main`

Environment-variable changes require a new deployment. Server-only secrets remain encrypted in Vercel and are never committed to Git.

## Legacy browser-data import

After sign-in, the Dashboard detects records from the browser-only version in the `margincheck_jobs`, `margincheck_labour_entries`, and `margincheck_expense_entries` localStorage keys. It offers an explicit import and attempts to upload referenced receipt blobs from the `margincheck_receipts` IndexedDB database.

The import preserves record IDs, skips records that already exist, and writes a per-user completion marker only after all writes finish. It does not delete local data. If a receipt reference exists but its IndexedDB blob is unavailable, the expense metadata is preserved and the missing file is reported when viewed.

## Current limitations

- AI suggestions may be incomplete or incorrect and require user review.
- Ambiguous receipt dates are flagged rather than guessed.
- Currency mismatches generate a warning; MarginCheck does not automatically convert currencies.
- Accounting-platform integrations are not included.
- Receipt analysis requires configured OpenAI API access and available usage credit.

## Project status

The current release includes Firebase persistence and the complete AI receipt-autofill workflow. Planned follow-up work includes improving long-modal scrolling, making the successful **Apply suggestions** state more visually obvious, and strengthening currency-mismatch handling.
