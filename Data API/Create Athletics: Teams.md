> [Home](Home) · [Concepts](General-Principles) · [Guides](Making-a-Data-API-Request) · [Diagrams](OAuth-SSO-Login-Flow) · [Changelog](Data-API-Changelog) · [Data API](Data-API) · [Authorization API](Authorization-API) · [Files API](Files-API)
>
> Data API / Athletics: Teams / Create Athletics: Teams · [source site](https://api-docs.veracross.com/)

---


# Create Athletics: Teams


## POST `/athletics/teams`


Create Athletics: Teams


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
| `internal_class_id` | integer <small>read-only</small> |  | Internal Class ID |
| `school_level` | integer |  | School Level |
| `campus_id` | integer |  | Campus |
| `internal_sport_id` | integer | yes | Sport ID |
| `team_id` | string <small>max 20</small> | yes | Team ID |
| `description` | string <small>max 80</small> | yes | Description |
| `sport_id` | integer | yes | Sport |
| `head_coach_id` | integer |  | Coach ID |
| `assistant_coach_id` | integer |  | Assistant Coach ID |
| `begin_date` | string |  | Begin Date |
| `end_date` | string |  | End Date |
| `overall_record` | string <small>read-only</small> |  | Overall Record |
| `internal_team_id` | integer |  | System Group ID |

</details>

### Responses


**201** — Created


- `X-API-Revision`: API Revision

Content type: `application/json`


| Field | Type | Required | Description |
|---|---|---|---|
| `data` | object | yes |  |

<details><summary><code>data</code> — nested object fields</summary>

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

</details>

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
