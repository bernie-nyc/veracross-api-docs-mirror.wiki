> [Home](Home) · [Concepts](General-Principles) · [Guides](Making-a-Data-API-Request) · [Diagrams](OAuth-SSO-Login-Flow) · [Changelog](Data-API-Changelog) · [Data API](Data-API) · [Authorization API](Authorization-API) · [Files API](Files-API)
>
> Data API / Person Accounts / Update Person Accounts · [source site](https://api-docs.veracross.com/)

---


# Update Person Accounts


## PATCH `/person_accounts/{id}`


Update Person Accounts


**Path parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | Person ID  A person record must exist before creating a user account for the person record. |


**Header parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `X-API-Revision` | string |  | API Revision |


### Request body


**Content type:** `application/json`


| Field | Type | Required | Description |
|---|---|---|---|
| `data` | object | yes |  |

<details><summary><code>data</code> — nested object fields</summary>

| Field | Type | Required | Description |
|---|---|---|---|
| `person_id` | integer <small>read-only</small> |  | Person ID  A person record must exist before creating a user account for the person record. |
| `username` | string <small>max 128</small> |  | Username |
| `external_username` | string <small>max 255</small> <small>read-only</small> |  | External Username  The username in your external login provider. If you are not using an external provider, leave blank and the system will generate a username for the user based on username configuration set up in Axiom. |
| `account_type` | integer <small>read-only</small> |  | Account Type |
| `status` | integer |  | Account Status  For Veracross accounts without associated external accounts. |
| `mfa_status` | integer |  | MFA Status |
| `primary_portal` | string <small>max 200</small> <small>read-only</small> |  | Primary Portal |
| `security_roles` | string <small>read-only</small> |  | Security Roles |
| `last_login_date` | string <small>read-only</small> |  | Last Login Date  The last time this user successfully logged in to Veracross (excludes impersonated logins). |

</details>

### Responses


**204** — No Content


- `X-API-Revision`: API Revision


**4XX** — > Note: Be sure to check the HTTP response code for these errors as well



Content type: `application/json`


| Field | Type | Required | Description |
|---|---|---|---|
| `error` | string | yes | The description of the error |
| `error_id` | string | yes | A unique ID for this specific error. Please provide this error id when you ask for help with an error. |

**5XX** — > Note: Be sure to check the HTTP response code for these errors as well



Content type: `application/json`


| Field | Type | Required | Description |
|---|---|---|---|
| `error` | string | yes | The description of the error |
| `error_id` | string | yes | A unique ID for this specific error. Please provide this error id when you ask for help with an error. |

---

*Auto-mirrored from [https://api-docs.veracross.com/](https://api-docs.veracross.com/). Raw OpenAPI spec: [repo](https://github.com/bernie-nyc/veracross-api-docs-mirror).*
