> [Home](../Home) · [Concepts](../Concepts/General%20Principles) · [Guides](../Guides/Making%20a%20Data%20API%20Request) · [Diagrams](../Diagrams/OAuth%20SSO%20Login%20Flow) · [Changelog](../Changelog/Data%20API) · [Data API](../Data%20API) · [Authorization API](../Authorization%20API) · [Files API](../Files%20API)
>
> Data API / Households / List Households · [source site](https://api-docs.veracross.com/)

---


# List Households


## GET `/households`


List Households


**Query parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `on_or_after_last_modified_date` | string |  | Last Modified Date |
| `on_or_before_last_modified_date` | string |  | Last Modified Date |


**Header parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `X-Page-Number` | integer |  | Page number |
| `X-Page-Size` | integer |  | Number of records per page (for collection endpoints) |
| `X-API-Value-Lists` | string |  | Include Value Lists in response |
| `X-API-Revision` | string |  | API Revision |


### Responses


**200** — OK


- `X-API-Revision`: API Revision

Content type: `application/json`


| Field | Type | Required | Description |
|---|---|---|---|
| `data` | array<object> | yes |  |
| `value_lists` | array<object> <small>read-only</small> |  | Present only with header `X-API-Value-Lists = include` |

<details><summary><code>data</code> — array item fields</summary>

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | integer <small>read-only</small> | yes | Household ID |
| `name` | string <small>max 50</small> | yes | Name |
| `address_line_1` | string <small>read-only</small> | yes | Address 1  Household Address 1 |
| `address_line_2` | string <small>read-only</small> | yes | Address 2  Household Address 2 |
| `address_line_3` | string <small>read-only</small> | yes | Address 3 |
| `city` | string <small>read-only</small> | yes | City |
| `state_or_province` | string <small>read-only</small> | yes | State |
| `zip` | string <small>read-only</small> | yes | Postal Code |
| `country` | integer <small>read-only</small> | yes | Country |
| `phone` | string <small>read-only</small> | yes | Phone  Will be copied to the household members&#39; Home Phone fields overnight if (a) the member is a student or (b) the member&#39;s Home Phone is not already populated. |
| `last_modified_date` | string <small>read-only</small> | yes | Last Modified Date |
| `active_address` | integer | yes | Active Address  Used to designate the address to be used for mailings to this household. |
| `primary_address_line_1` | string <small>max 200</small> | yes | Address 1 A |
| `primary_address_line_2` | string <small>max 200</small> | yes | Address 2 A |
| `primary_address_line_3` | string <small>max 200</small> | yes | Address 3 A |
| `primary_address_city` | string <small>max 50</small> | yes | City A |
| `primary_address_state_or_province` | string <small>max 50</small> | yes | State A |
| `primary_address_zip` | string <small>max 20</small> | yes | Postal Code A |
| `primary_address_country` | integer | yes | Country A |
| `primary_address_phone` | string <small>max 30</small> | yes | Phone  Will be copied to the household members&#39; Home Phone fields overnight if (a) the member is a student or (b) the member&#39;s Home Phone is not already populated. |
| `secondary_address_1_line_1` | string <small>max 200</small> | yes | Address 1 B |
| `secondary_address_1_line_2` | string <small>max 200</small> | yes | Address 2 B |
| `secondary_address_1_line_3` | string <small>max 200</small> | yes | Address 3 B |
| `secondary_address_1_city` | string <small>max 50</small> | yes | City B |
| `secondary_address_1_state_or_province` | string <small>max 50</small> | yes | State B |
| `secondary_address_1_zip` | string <small>max 20</small> | yes | Postal Code B |
| `secondary_address_1_country` | integer | yes | Country B |
| `secondary_address_1_phone` | string <small>max 30</small> | yes | Phone B |
| `secondary_address_2_line_1` | string <small>max 200</small> | yes | Address 1 C |
| `secondary_address_2_line_2` | string <small>max 200</small> | yes | Address 2 C |
| `secondary_address_2_line_3` | string <small>max 200</small> | yes | Address 3 C |
| `secondary_address_2_city` | string <small>max 50</small> | yes | City C |
| `secondary_address_2_state_or_province` | string <small>max 50</small> | yes | State C |
| `secondary_address_2_zip` | string <small>max 20</small> | yes | Postal Code C |
| `secondary_address_2_country` | integer | yes | Country C |
| `secondary_address_2_phone` | string <small>max 30</small> | yes | Phone C |

</details>

<details><summary><code>value_lists</code> — array item fields</summary>

| Field | Type | Required | Description |
|---|---|---|---|
| `fields` | array<string> | yes | An array of field names from `data` that this value list goes with |
| `items` | array<object> | yes | An array of value list items whose `id` field matches the value in the response data |
| `categories` | array<object> | yes | An array of "category" objects, which allow you to partition the value list items according to their category field |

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
