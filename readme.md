---

## 12. Complete Frontend API Call Mapping

| API Called (URL/Pattern) | Method | Data Sent (query/body) | Data Received | Frontend File(s) |
|--------------------------|--------|-----------------------|---------------|------------------|
| `/api/{collection}/list` | GET    | filters, pagination, sort (query) | Array of records, pagination info | composables/stores.js, realm.js, pages/*.vue |
| `/api/{collection}/count`| GET    | filters (query)        | count (number) | composables/stores.js, realm.js |
| `/api/{collection}`      | POST   | new record (body)      | inserted record/result | composables/stores.js, realm.js |
| `/api/{collection}/{id}` | PUT    | updated record (body)  | update result  | composables/stores.js, realm.js |
| `/api/{collection}/{id}` | PATCH  | partial update (body)  | update result  | composables/stores.js, realm.js |
| `/api/{collection}/{id}` | DELETE | id (path)              | delete result  | composables/stores.js, realm.js |
| `/api/{collection}/bulk-update` | PATCH | filter, update data (body) | update result | composables/stores.js, realm.js |
| `/api/{collection}/bulk-delete` | DELETE | filter (body)        | delete result  | composables/stores.js, realm.js |
| `/api/{collection}/find` | GET    | field, value (query)   | record         | composables/stores.js, realm.js |
| `https://api.company-information.service.gov.uk/advanced-search/companies` | GET | name (query) | company search results | server/api/company/index.js |
| `{CSV_TO_MONGO_URL}/?campaignId=...` | POST | campaignId (query), file (form-data) | upload result message | server/api/csvToMongo.post.js |
| `{GENERATE_LEADS_API}/?type=...&city=...&country=...` | GET | type, city, country (query) | lead data | server/api/generate-leads.get.js |
| `{SEND_EMAIL_API}/?...` | GET | emailId, templateId, companyId, accountId, campaignId, employeeId, applicationId (query) | email send result | server/api/send-email.get.js |
| `{VERIFY_EMAIL}/?email=...` | GET | emailId (query) | verification result | server/api/verify-email.get.js |
| `https://api.getAddress.io/autocomplete/{postalCode}` | GET | postalCode (path), api-key (query) | address suggestions | composables/address.js |
| `https://api.getAddress.io/get/{addressID}` | GET | addressID (path), api-key (query) | address details | composables/address.js |

---

**How to use this table:**
- For each API, see what data is sent/received and which frontend file(s) call it.
- When migrating, ensure your Rust backend provides the same data contract for each endpoint.
- Update frontend code to use the new Rust backend URLs and data formats as needed.

# Full Migration & Integration Plan: JS Backend to Rust Backend

---

## 1. Overview

This document is your complete migration and integration guide for replacing the Nuxt/Nitro JS backend APIs with your Rust (Actix) backend. It covers:

- **API mapping** (which JS API maps to which Rust endpoint)
- **Authentication setup** (frontend & backend)
- **Frontend file responsibilities** (which file calls which API)
- **How to attach APIs in code**
- **Diagrams** for architecture and flow
- **Step-by-step migration plan**

---

## 2. System Architecture Diagram

```mermaid
graph TD
    A[Frontend (Vue/Nuxt)] -- API Calls --> B(Rust Backend - Actix)
    B -- DB Queries --> C[(MongoDB/LMDB)]
    A -- Auth (JWT/Session) --> B
    B -- Auth Check --> C
```

---

## 3. API Mapping Table

| JS API Path                  | Rust API Path (to implement/call) | Method | Data Needed (query/body)         | Frontend File(s) (calls)         |
|------------------------------|-----------------------------------|--------|----------------------------------|----------------------------------|
| `/api/company`               | `/company/search`                 | GET    | `name` (query)                   | `composables/company.js`, `pages/companies.vue` |
| `/api/csvToMongo`            | `/campaign/upload_csv`            | POST   | `campaignId` (query), file (body)| `pages/campaigns.vue`            |
| `/api/generate-leads`        | `/leads/generate`                 | GET    | `type`, `city`, `country` (query)| `pages/campaigns.vue`            |
| `/api/send-email`            | `/email/send`                     | GET    | all query params                 | `pages/emailtemplates.vue`       |
| `/api/verify-email`          | `/email/verify`                   | GET    | `emailId` (query)                | `pages/emailtemplates.vue`       |

---

## 4. Authentication Setup

### Frontend
- Use a composable (e.g. `composables/auth.js`) for login/logout/register.
- Store JWT or session token in localStorage or cookies after login.
- Attach token to all API requests (using `fetch`, `axios`, or Nuxt composables).
- Protect routes using Nuxt middleware (see `middleware/default.global.js`).

### Backend (Rust)
- Implement JWT/session authentication middleware in Actix.
- Expose `/auth/login`, `/auth/register`, `/auth/logout` endpoints.
- On successful login, return JWT/session token.
- Validate token on every protected API call.

**Diagram:**
```mermaid
    participant B as Rust Backend
    F->>B: POST /auth/login (credentials)
    B-->>F: JWT/Session Token
    F->>B: API Call (with token)
    B-->>F: Data (if token valid)
```

---

## 5. File Responsibilities & API Attachments

### Example: companies.vue & company.js
- `pages/companies.vue` uses `composables/company.js` to fetch and manage company data.
- `company.js` should call `/company/search` on the Rust backend (using `fetch`/`axios` with auth token).

### Example: campaigns.vue
- Handles CSV upload and lead generation.
- Calls `/campaign/upload_csv` and `/leads/generate` on Rust backend.

### Example: emailtemplates.vue
- Calls `/email/send` and `/email/verify` on Rust backend.

### Authentication
- `composables/auth.js` handles login/register/logout and token storage.
## 6. Migration Steps (Checklist)

1. **Implement Rust endpoints** for all mapped APIs (see table above).
5. **Test all flows** (login, CRUD, uploads, etc.) end-to-end.
6. **Document any new endpoints or flows** in this file.

```js
import { useAuth } from './auth';
const { getToken } = useAuth();

async function fetchCompanies(name) {
  const token = getToken();
  const res = await fetch('http://localhost:8080/company/search?name=' + name, {
    headers: { Authorization: `Bearer ${token}` }
  });
  return await res.json();
}

---

- Adjust Rust endpoint paths to match your actual Actix routes.
- Use environment variables for backend URLs and secrets.
- Keep this file updated as you migrate features.

---

**For any missing details or help with a specific step, ask GitHub Copilot!**
