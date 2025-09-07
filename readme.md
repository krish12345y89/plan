# JS Backend API to Rust Backend Migration Plan

## 1. List of JS Backend APIs (to be replaced)

**Located in:** `frontend/sales-funnel-main/server/api/`

| JS API File                        | HTTP Method | Path/Usage Example                | What it Does / Needs         |
|-------------------------------------|------------|-----------------------------------|------------------------------|
| company/index.js                    | GET        | `/api/company?name=...`           | Needs: `name` (query param). Calls UK Company House API. |
| csvToMongo.post.js                  | POST       | `/api/csvToMongo?campaignId=...`  | Needs: `campaignId` (query), file upload (form-data). Proxies to CSV-to-Mongo backend. |
| generate-leads.get.js               | GET        | `/api/generate-leads?type=...&city=...&country=...` | Needs: `type`, `city`, `country` (query). Proxies to lead gen backend. |
| send-email.get.js                   | GET        | `/api/send-email?...`             | Needs: `emailId`, `templateId`, `companyId`, `accountId`, `campaignId`, `employeeId`, `applicationId` (all query). Proxies to email backend. |
| verify-email.get.js                 | GET        | `/api/verify-email?emailId=...`   | Needs: `emailId` (query). Proxies to email verification backend. |

---

## 2. What Each API Needs

- **company/index.js**:  
  - Query: `name` (company name string)

- **csvToMongo.post.js**:  
  - Query: `campaignId` (string)
  - Body: File upload (CSV, form-data)

- **generate-leads.get.js**:  
  - Query: `type`, `city`, `country` (all strings)

- **send-email.get.js**:  
  - Query: `emailId`, `templateId`, `companyId`, `accountId`, `campaignId`, `employeeId`, `applicationId` (all strings, some optional)

- **verify-email.get.js**:  
  - Query: `emailId` (string)

---

## 3. Migration Plan

### Step 1: Identify/Implement Rust Endpoints

- For each JS API, ensure your Rust backend (`app`) exposes a matching endpoint.
- The Rust endpoint should accept the same data (query/body) and return the expected response.

### Step 2: Update Frontend API Calls

- Change frontend code to call the Rust backend endpoints directly (update URLs, methods, and data format as needed).

### Step 3: Remove/Disable JS API Handlers

- Delete or comment out the JS files in `server/api/` to avoid conflicts.

### Step 4: Test End-to-End

- Test each frontend feature to ensure it works with the new Rust backend.

---

## 4. Example Mapping Table

| JS API Path                  | Rust API Path (to implement/call) | Method | Data Needed (query/body)         |
|------------------------------|-----------------------------------|--------|----------------------------------|
| `/api/company`               | `/company/search`                 | GET    | `name` (query)                   |
| `/api/csvToMongo`            | `/campaign/upload_csv`            | POST   | `campaignId` (query), file (body)|
| `/api/generate-leads`        | `/leads/generate`                 | GET    | `type`, `city`, `country` (query)|
| `/api/send-email`            | `/email/send`                     | GET    | all query params                 |
| `/api/verify-email`          | `/email/verify`                   | GET    | `emailId` (query)                |

*(Adjust Rust paths to match your actual Actix routes.)*

---

## 5. Next Steps

1. Confirm which Rust endpoints already exist and which need to be added.
2. For each JS API, provide the corresponding Rust handler (or request it).
3. Update frontend code to use the new Rust endpoints.

---

If you want, I can:
- List which Rust endpoints already exist for these APIs.
- Generate Rust handler stubs for any missing endpoints.
- Show you how to update the frontend code for one or more APIs.

Let me know which step you want to do next!
