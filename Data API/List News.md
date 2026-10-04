> [Home](../Home) · [Concepts](../Concepts/General%20Principles) · [Guides](../Guides/Making%20a%20Data%20API%20Request) · [Diagrams](../Diagrams/OAuth%20SSO%20Login%20Flow) · [Changelog](../Changelog/Data%20API) · [Data API](../Data%20API) · [Authorization API](../Authorization%20API) · [Files API](../Files%20API)
>
> Data API / News / List News · [source site](https://api-docs.veracross.com/)

---


# List News


## GET `/news`


List News


**Query parameters:**

| Name | Type | Required | Description |
|---|---|---|---|
| `composer_page_type` | integer |  | Composer Page Type |
| `tags` | string |  | Tag List |
| `subscription_channel` | integer |  | Subscription Channel |
| `subscription_channel_category` | integer |  | Category |
| `on_or_after_input_date` | string |  | Input Date |
| `on_or_after_update_date` | string |  | Update Date |
| `on_or_before_input_date` | string |  | Input Date |
| `on_or_before_update_date` | string |  | Update Date |
| `on_or_after_publish_date` | string |  | Publish Date |
| `on_or_before_publish_date` | string |  | Publish Date |
| `external_news_feed` | integer |  | External News Feed  This field denotes news stories to be included in the public news feed of a Digistorm Website. |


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
| `id` | integer <small>read-only</small> | yes | Composer Email ID |
| `composer_page_type` | integer | yes | Composer Page Type |
| `title` | string <small>max 200</small> | yes | Description |
| `summary` | string <small>max 500</small> | yes | Summary |
| `tags` | string <small>read-only</small> | yes | Tag List |
| `subscription_channel` | integer | yes | Subscription Channel |
| `subscription_channel_category` | integer | yes | Category |
| `update_date` | string | yes | Update Date |
| `publish_date` | string | yes | Publish Date |
| `content` | string | yes | Content HTML |
| `preview_image` | string <small>max 500</small> | yes | Image URL |
| `external_news_feed` | integer | yes | External News Feed  This field denotes news stories to be included in the public news feed of a Digistorm Website. |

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
