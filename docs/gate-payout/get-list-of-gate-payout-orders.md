---
hide:
  - toc
---

# List Gate Payout Orders

Returns a paginated list of gate payout orders for the merchant context.

Use this endpoint to retrieve gate payout orders by filter criteria such as order ID, group ID, reference ID, date range, update date range, status, account, and currency.

<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/gate-payout-orders/list`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
  method="POST",
  path="/a/gate-payout-orders/list?page=1&size=10&sort=createDate,asc",
  default_label="HTTP",
  aside=True
) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
{% raw %}
POST /a/gate-payout-orders/list?page=1&size=10&sort=createDate,asc HTTP/1.1
X-Merchant-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
X-Signature: <generated-signature>
Content-Type: application/json
Accept: application/json

{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "reference_id": "string",
  "start_date": "2026-06-19T13:05:45.285Z",
  "end_date": "2026-06-19T13:05:45.285Z",
  "start_update_date": "2026-06-19T13:05:45.285Z",
  "end_update_date": "2026-06-19T13:05:45.285Z",
  "statuses": [
    "CREATED"
  ],
  "accounts": [
    "string"
  ],
  "currencies": [
    "USD"
  ]
}
{% endraw %}
{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE EXAMPLE ===================== -->

{% call api_response_code_group(
  default_status="200",
  default_text="OK. Gate payout orders returned successfully.",
  default_content_type="application/json",
  aside=True
) %}

{% call api_code_option(
  label="200",
  language="json",
  active=True,
  status=200,
  status_text="OK. Gate payout orders returned successfully.",
  content_type="application/json"
) %}
{% raw %}
{
  "total_elements": 0,
  "total_pages": 0,
  "first": true,
  "pageable": {
    "paged": true,
    "unpaged": true,
    "page_number": 0,
    "sort": {
      "unsorted": true,
      "sorted": true,
      "empty": true
    },
    "offset": 0,
    "page_size": 0
  },
  "number_of_elements": 0,
  "last": true,
  "sort": {
    "unsorted": true,
    "sorted": true,
    "empty": true
  },
  "size": 0,
  "content": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "reference_id": "string",
      "status": "CREATED",
      "resolution": "OK",
      "resolution_message": "string",
      "provider_error_message": "string",
      "payment_source": "CARD",
      "currency": "USD",
      "amount": 0,
      "destination_account": "string",
      "fee_percent": 0,
      "fee_fixed": 0,
      "fee_min": 0,
      "fee_max": 0,
      "fee_total": 0,
      "total": 0,
      "payment_method_data": {
        "bank_id": "4-671xnqu90eo0tqrqshh_g1khcx6zaa",
        "cpf": "49830171702",
        "date_of_birth": "2026-06-19",
        "iban": "LE79WQBK2A2Q4P9Q7DO4",
        "ifsc": "3_mjxl653e51f46a9em",
        "payment_url": "string",
        "pix_key": "string",
        "tckn": "52756848861"
      },
      "customer": {
        "reference_id": "WA_4kg-wrWPKu55sHILzNjSiT4wUgKdQSLzRF8fCJ_YHUNH",
        "first_name": " }.'.{L - {.{.LpL}}L''-.}.L }}L}p} -Lp{  LLp.{ {'-",
        "last_name": "-{pp-  - }'.{{.L '..{'{{{L-Lp  p.{L'-L L{ -.''{.p.",
        "email": "user@example.com",
        "phone": "+06303162984503070617644474",
        "address": {
          "country": "FR",
          "city": "L.'LL  }{L'{-{}'L'L- pp{} -}{}.L{}p}{} -.{.L",
          "street": "string",
          "post_code": "string"
        }
      },
      "create_date": "2026-06-19T10:40:51.093Z",
      "update_date": "2026-06-19T10:40:51.093Z",
      "comment": "string"
    }
  ],
  "number": 0,
  "empty": true
}
{% endraw %}
{% endcall %}

{% endcall %}

<!-- ===================== HEADERS ===================== -->

{% call api_parameters("Headers") %}

{{ api_param(
  name="X-Merchant-Id",
  field_type="string",
  format="uuid",
  requirement="required",
  description="Identifies the merchant context for the request."
) }}

{{ api_param(
  name="X-Signature",
  field_type="string",
  requirement="required",
  description="Request signature generated from the raw request body using the shared secret key."
) }}

{% endcall %}

!!! note "Request signature"
    This endpoint requires the `X-Signature` header. For signature generation rules, see [Request Signature Authentication](../../authentication/).

<!-- ===================== QUERY PARAMETERS ===================== -->

{% call api_parameters("Query parameters") %}

{% call api_object(
  name="pageable",
  requirement="required",
  description="Pagination and sorting parameters used to define which page of matching gate payout orders is returned. In the request URL, pageable is represented by the page, size, and sort query parameters."
) %}

{{ api_param(
  name="page",
  field_type="integer",
  requirement="required",
  description="Page number to retrieve. Use `1` for the first page.",
  example="1"
) }}

{{ api_param(
  name="size",
  field_type="integer",
  requirement="required",
  description="Number of orders to include in each page.",
  example="10"
) }}

{{ api_param(
  name="sort",
  field_type="string",
  requirement="optional",
  description="Sorting rule for the returned list. Use the format `field,direction`, where `direction` is `asc` or `desc`.",
  example="createDate,asc"
) }}

{% endcall %}

{% endcall %}

!!! note "Using pagination"
    Use `page` and `size` to control which page of results is returned.

    The `page` parameter is 1-based. Use `page=1` to retrieve the first page, `page=2` for the second page, and so on.

    Use `sort` to define the sorting field and direction. The value uses the format `field,direction`, for example `createDate,asc` or `createDate,desc`.

    To retrieve the next page of results, increase the `page` value while keeping the same `size`, `sort`, and filter request body.

<!-- ===================== REQUEST BODY SCHEMA ===================== -->

{% call api_body(
  description="Request body for filtering gate payout orders."
) %}

{{ api_field(
  name="id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="Filters the list by the unique payout order identifier generated in Sensus."
) }}

{{ api_field(
  name="group_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="Filters the list by order group identifier. If multiple orders are created together, they share the same group identifier. If the order is created separately, the group identifier is the same as the order ID."
) }}

{{ api_field(
  name="reference_id",
  field_type="string",
  requirement="optional",
  description="Filters the list by the merchant-side order identifier used to match the Sensus payout order with the corresponding order in the merchant system."
) }}

{{ api_field(
  name="start_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Filters the list by the start of the payout order creation date range."
) }}

{{ api_field(
  name="end_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Filters the list by the end of the payout order creation date range."
) }}

{{ api_field(
  name="start_update_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Filters the list by the start of the payout order update date range."
) }}

{{ api_field(
  name="end_update_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Filters the list by the end of the payout order update date range."
) }}

{% call api_array(
  name="statuses",
  item_type="string",
  requirement="optional",
  description="Filters the list by one or more payout order statuses."
) %}

{{ api_field(
  name="Items",
  field_type="string",
  format="enum",
  requirement="",
  description="Payout order status value.",
  enum=["CREATED", "IN_PROGRESS", "PROCESS_PENDING", "SUCCESS", "FAILED", "CLOSED"]
) }}

{% endcall %}

{% call api_array(
  name="accounts",
  item_type="string",
  requirement="optional",
  description="Filters the list by one or more destination account values used in payout orders."
) %}

{{ api_field(
  name="Items",
  field_type="string",
  requirement="",
  description="Destination account value."
) }}

{% endcall %}

{% call api_array(
  name="currencies",
  item_type="string",
  requirement="optional",
  description="Filters the list by one or more currencies in which the payout order amount is processed."
) %}

{{ api_field(
  name="Items",
  field_type="string",
  format="enum",
  requirement="",
  description="Currency value.",
  enum=["USD", "EUR", "UAH", "KZT", "USDT_TRON"]
) }}

{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE SCHEMA ===================== -->

{% call api_responses() %}

{% call api_response(
  status=200,
  description="OK. Gate payout orders returned successfully.",
  content_type="application/json"
) %}

{{ api_response_description("Returns a paginated list of gate payout orders matching the provided filter criteria.") }}

{{ api_field(
  name="total_elements",
  field_type="integer",
  format="int64",
  requirement="",
  description="Total number of matching gate payout orders across all pages."
) }}

{{ api_field(
  name="total_pages",
  field_type="integer",
  format="int32",
  requirement="",
  description="Total number of pages available for the applied filters and pagination settings."
) }}

{{ api_field(
  name="first",
  field_type="boolean",
  requirement="",
  description="Indicates whether the current page is the first page of the result set."
) }}

{% call api_object(
  name="pageable",
  requirement="",
  description="Pagination information for the returned page."
) %}

{{ api_field(
  name="paged",
  field_type="boolean",
  requirement="",
  description="Indicates whether pagination is applied to the response."
) }}

{{ api_field(
  name="unpaged",
  field_type="boolean",
  requirement="",
  description="Indicates whether the response is returned without pagination."
) }}

{{ api_field(
  name="page_number",
  field_type="integer",
  format="int32",
  requirement="",
  description="Number of the returned page."
) }}

{% call api_object(
  name="sort",
  requirement="",
  description="Sorting information applied to the pageable request."
) %}

{{ api_field(
  name="unsorted",
  field_type="boolean",
  requirement="",
  description="Indicates whether the pageable request is unsorted."
) }}

{{ api_field(
  name="sorted",
  field_type="boolean",
  requirement="",
  description="Indicates whether the pageable request is sorted."
) }}

{{ api_field(
  name="empty",
  field_type="boolean",
  requirement="",
  description="Indicates whether sorting information is empty."
) }}

{% endcall %}

{{ api_field(
  name="offset",
  field_type="integer",
  format="int64",
  requirement="",
  description="Zero-based offset of the returned page within the full result set."
) }}

{{ api_field(
  name="page_size",
  field_type="integer",
  format="int32",
  requirement="",
  description="Number of elements requested for each page."
) }}

{% endcall %}

{{ api_field(
  name="number_of_elements",
  field_type="integer",
  format="int32",
  requirement="",
  description="Number of gate payout orders returned on the current page."
) }}

{{ api_field(
  name="last",
  field_type="boolean",
  requirement="",
  description="Indicates whether the current page is the last page of the result set."
) }}

{% call api_object(
  name="sort",
  requirement="",
  description="Sorting information applied to the returned result set."
) %}

{{ api_field(
  name="unsorted",
  field_type="boolean",
  requirement="",
  description="Indicates whether the returned result set is unsorted."
) }}

{{ api_field(
  name="sorted",
  field_type="boolean",
  requirement="",
  description="Indicates whether the returned result set is sorted."
) }}

{{ api_field(
  name="empty",
  field_type="boolean",
  requirement="",
  description="Indicates whether sorting information is empty."
) }}

{% endcall %}

{{ api_field(
  name="size",
  field_type="integer",
  format="int32",
  requirement="",
  description="Configured page size for the returned page."
) }}

{% call api_array(
  name="content",
  item_type="object",
  requirement="",
  description="List of gate payout orders returned for the current page."
) %}

{% call api_object(
  name="Items",
  requirement="",
  description="Gate payout order object."
) %}

{{ api_field(
  name="id",
  field_type="string",
  format="uuid",
  requirement="",
  description="Unique order identifier generated in Sensus."
) }}

{{ api_field(
  name="group_id",
  field_type="string",
  format="uuid",
  requirement="",
  description="Order group identifier. If multiple orders are created together, they share the same group identifier. If the order is created separately, the group identifier is the same as the order ID."
) }}

{{ api_field(
  name="reference_id",
  field_type="string",
  requirement="",
  description="Order reference identifier provided by the merchant system."
) }}

{{ api_field(
  name="status",
  field_type="string",
  format="enum",
  requirement="",
  description="Current status of the payout order.",
  enum=["CREATED", "IN_PROGRESS", "PROCESS_PENDING", "SUCCESS", "FAILED", "CLOSED"]
) }}

{{ api_field(
  name="resolution",
  field_type="string",
  format="enum",
  requirement="",
  description="Final processing resolution for the payout order. The value indicates whether the operation was completed successfully or failed because of a system-side or provider-side issue.",
  enum=["OK", "SYSTEM_ERROR", "PROVIDER_ERROR"]
) }}

{{ api_field(
  name="resolution_message",
  field_type="string",
  requirement="",
  description="Additional resolution message returned for the payout order."
) }}

{{ api_field(
  name="provider_error_message",
  field_type="string",
  requirement="",
  description="Error message returned by the provider, if the payout order failed on the provider side."
) }}

{{ api_field(
  name="payment_source",
  field_type="string",
  format="enum",
  requirement="",
  description="Payment source used for the order. The value identifies the payment flow or source type used to process the payout order.",
  enum=["CARD", "P2P", "CRYPTO", "PHONE", "PIX", "BLIK"]
) }}

{{ api_field(
  name="currency",
  field_type="string",
  format="enum",
  requirement="",
  description="Order currency.",
  enum=["USD", "EUR", "UAH", "KZT", "USDT_TRON"]
) }}

{{ api_field(
  name="amount",
  field_type="number",
  requirement="",
  description="Order amount. Use a dot as the decimal separator. The value can include up to two digits after the decimal point."
) }}

{{ api_field(
  name="destination_account",
  field_type="string",
  requirement="",
  description="Destination account value used for the payout."
) }}

{{ api_field(
  name="fee_percent",
  field_type="number",
  requirement="",
  description="Percentage-based fee rate applied to the order amount."
) }}

{{ api_field(
  name="fee_fixed",
  field_type="number",
  requirement="",
  description="Fixed fee amount charged in the currency of the order."
) }}

{{ api_field(
  name="fee_min",
  field_type="number",
  requirement="",
  description="Minimum fee amount that can be applied to the order."
) }}

{{ api_field(
  name="fee_max",
  field_type="number",
  requirement="",
  description="Maximum fee amount that can be applied to the order."
) }}

{{ api_field(
  name="fee_total",
  field_type="number",
  requirement="",
  description="Total fee amount calculated for the order after applying the fee configuration."
) }}

{{ api_field(
  name="total",
  field_type="number",
  requirement="",
  description="Total order amount after applying applicable fee calculations."
) }}

{% call api_object(
  name="payment_method_data",
  requirement="",
  description="Payment method data returned for the order."
) %}

{{ api_field(
  name="bank_id",
  field_type="string",
  requirement="",
  description="Bank identifier.",
  constraints="matches ^[a-z0-9_-]{1,200}$"
) }}

{{ api_field(
  name="cpf",
  field_type="string",
  requirement="",
  description="CPF value.",
  constraints="matches ^[0-9]{11}$"
) }}

{{ api_field(
  name="date_of_birth",
  field_type="string",
  format="date",
  requirement="",
  description="Date of birth."
) }}

{{ api_field(
  name="iban",
  field_type="string",
  requirement="",
  description="IBAN value.",
  constraints="matches ^[A-Z0-9]{15,36}$"
) }}

{{ api_field(
  name="ifsc",
  field_type="string",
  requirement="",
  description="IFSC value.",
  constraints="matches ^[a-z0-9_-]{1,200}$"
) }}

{{ api_field(
  name="payment_url",
  field_type="string",
  requirement="",
  description="URL of the merchant website or payment page associated with the payment.",
  constraints="0-2048 characters"
) }}

{{ api_field(
  name="pix_key",
  field_type="string",
  requirement="",
  description="PIX key.",
  constraints="0-1024 characters"
) }}

{{ api_field(
  name="tckn",
  field_type="string",
  requirement="",
  description="TCKN value.",
  constraints="matches ^[0-9]{11}$"
) }}

{% endcall %}

{% call api_object(
  name="customer",
  requirement="",
  description="Customer information associated with the payout order."
) %}

{{ api_field(
  name="reference_id",
  field_type="string",
  requirement="",
  description="Customer identifier in the merchant system.",
  constraints="Matches ^[a-zA-Z0-9_-]{1,64}$"
) }}

{{ api_field(
  name="first_name",
  field_type="string",
  requirement="",
  description="Customer first name. Use Latin letters and supported special characters only.",
  constraints="0-50 characters; Latin letters, spaces, hyphens and apostrophes only."
) }}

{{ api_field(
  name="last_name",
  field_type="string",
  requirement="",
  description="Customer last name. Use Latin letters and supported special characters only.",
  constraints="0-50 characters; Latin letters, spaces, hyphens and apostrophes only."
) }}

{{ api_field(
  name="email",
  field_type="string",
  format="email",
  requirement="",
  description="Customer email address in a standard email format, such as local-part@domain. The value must contain a local part, the @ symbol, and a valid domain."
) }}

{{ api_field(
  name="phone",
  field_type="string",
  requirement="",
  description="Customer phone number in international format. The value must start with + and contain digits after the country calling code.",
  constraints="Matches ^\\+[0-9]{5,30}$"
) }}

{% call api_object(
  name="address",
  requirement="",
  description="Customer address information."
) %}

{{ api_field(
  name="country",
  field_type="string",
  requirement="",
  description="Two-letter country code in ISO 3166-1 alpha-2 format.",
  example="FR"
) }}

{{ api_field(
  name="city",
  field_type="string",
  requirement="",
  description="Customer city name.",
  constraints="0-100 characters; Latin letters, digits, spaces, hyphens, and dots only."
) }}

{{ api_field(
  name="street",
  field_type="string",
  requirement="",
  description="Customer street address.",
  constraints="0-255 characters; Latin letters, digits, spaces, hyphens, and dots only."
) }}

{{ api_field(
  name="post_code",
  field_type="string",
  requirement="",
  description="Customer postal or ZIP code.",
  constraints="0-50 characters"
) }}

{% endcall %}

{% endcall %}

{{ api_field(
  name="create_date",
  field_type="string",
  format="date-time",
  requirement="",
  description="Date and time when the order was created."
) }}

{{ api_field(
  name="update_date",
  field_type="string",
  format="date-time",
  requirement="",
  description="Date and time when the order was last updated."
) }}

{{ api_field(
  name="comment",
  field_type="string",
  requirement="",
  description="Comment associated with the payout order."
) }}

{% endcall %}

{% endcall %}

{{ api_field(
  name="number",
  field_type="integer",
  format="int32",
  requirement="",
  description="Number of the current page in the paginated result."
) }}

{{ api_field(
  name="empty",
  field_type="boolean",
  requirement="",
  description="Indicates whether the current page contains no gate payout orders."
) }}

{% endcall %}

{% endcall %}

<div class="api-reference-clear"></div>
