# ServiceNow Table API Integration Lab (Postman)

A hands-on inbound REST API integration lab built on a ServiceNow Personal Developer Instance (PDI) using Postman. This project demonstrates end-to-end CRUD operations against the `incident` Table API using a dedicated least-privilege integration account, dynamic request chaining, HTTP status validation, and real-world API troubleshooting.

---

## Project Objective

* Configure a secure, dedicated integration user instead of authenticating as `admin`.
* Test and validate **GET**, **POST**, **PATCH**, **PUT**, and **DELETE** operations against ServiceNow's out-of-the-box Table API (`/api/now/table/incident`).
* Automate request chaining in Postman by dynamically capturing the generated `sys_id` from a `POST` response into an environment variable (`inc_sys_id`).
* Document common integration failure modes (`401`, `400`, `404`, `405`) and audit inbound requests via ServiceNow transaction logs (`syslog_transaction`).

---

## Architecture & Security Setup

Rather than using `admin` credentials with Basic Auth, this lab follows least-privilege integration practices:

| Component | Configuration |
| :--- | :--- |
| **Integration User** | `postman.intg` |
| **Access Restriction** | `Web service access only` enabled (prevents interactive UI login) |
| **Assigned Roles** | `itil` (incident CRUD access), `rest_api_explorer` |
| **Authentication** | Collection-level Basic Auth using Postman environment variables (`{{username}}`, `{{password}}`) |
| **Credential Safety** | Passwords marked as `Secret` in Postman; only sanitized `.example.json` environment files are committed |

> **Production Note:** While Basic Auth is used here for PDI sandbox testing, production integrations should use **OAuth 2.0** (token-based authentication) or mutual TLS (mTLS), enforce **REST API Access Policies**, and leverage custom **Scripted REST APIs** where complex business logic or validation is required.

---

## Repository Structure

```text
servicenow-table-api-postman-lab/
├── README.md
├── postman/
│   ├── SN_Table_API_Incidents.postman_collection.json
│   └── My_PDI.postman_environment.example.json
└── screenshots/
    ├── 01_get_incidents_200.png
    ├── 02_post_create_incident_201.png
    ├── 03_patch_update_200.png
    ├── 04_error_handling_400_405.png
    └── 05_syslog_transaction_audit.png
