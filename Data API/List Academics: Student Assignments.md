> [Home](../Home) · [Concepts](../Concepts/General%20Principles) · [Guides](../Guides/Making%20a%20Data%20API%20Request) · [Diagrams](../Diagrams/OAuth%20SSO%20Login%20Flow) · [Changelog](../Changelog/Data%20API) · [Data API](../Data%20API) · [Authorization API](../Authorization%20API) · [Files API](../Files%20API)
>
> Data API / Academics: Student Assignments / List Academics: Student Assignments · [source site](https://api-docs.veracross.com/)

---


# List Academics: Student Assignments


## GET `/academics/student_assignments`


List Academics: Student Assignments


**Query parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `assignment_id` | integer |  | Class Assignment ID |
| `internal_class_id` | integer |  | Internal Class ID |
| `grading_period_id` | integer |  | Grading Period |
| `assignment_type` | integer |  | Assignment Type  The type of assignment: for ex. Homework, Quiz, Exam, etc. |
| `date_assigned` | string |  | Date Assigned  The date on which this assignment was assigned |
| `due_date` | string |  | Due Date  The due date, if one was entered, otherwise the date the assignment was assigned |
| `display_status` | integer |  | Display Status |
| `student_id` | integer |  | Person ID |
| `completion_status` | integer |  | Completion Status |
| `last_modified_date` | string |  | Last Modified Date |
| `school_year` | integer |  | School Year |
| `on_or_before_date_assigned` | string |  | Date Assigned  The date on which this assignment was assigned |
| `on_or_after_date_assigned` | string |  | Date Assigned  The date on which this assignment was assigned |
| `on_or_before_due_date` | string |  | Due Date  The due date, if one was entered, otherwise the date the assignment was assigned |
| `on_or_after_due_date` | string |  | Due Date  The due date, if one was entered, otherwise the date the assignment was assigned |
| `on_or_before_last_modified_date` | string |  | Last Modified Date |
| `on_or_after_last_modified_date` | string |  | Last Modified Date |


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
| `id` | integer <small>read-only</small> | yes | Class Assignment Person ID |
| `assignment` | object | yes |  |
| `student_id` | integer <small>read-only</small> | yes | Person ID |
| `completion_status` | integer | yes | Completion Status |
| `raw_score` | number | yes | Raw Score |
| `private_notes_for_teacher` | string <small>max 1500</small> | yes | Private Notes for Teacher |
| `last_modified_date` | string <small>read-only</small> | yes | Last Modified Date |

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
