---
hide:
  - toc
---

# Get Gate Payout Orders by Reference ID

Returns gate payout orders by the merchant-side order reference identifier.

Use this endpoint when you need to retrieve one or more gate payout orders associated with the same `reference_id` value in the merchant system.

<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/gate-payout-orders?reference_id={reference_id}`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
method="POST",
path="/a/gate-payout-orders?reference_id=merchant-payout-12345",
default_label="HTTP",
  aside=True) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
POST /a/gate-payout-orders?reference_id=merchant-payout-12345 HTTP/1.1
X-Merchant-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
X-Signature: <generated-signature>
Content-Type: application/json
Accept: application/json

{}
{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE EXAMPLE ===================== -->

{% call api_response_code_group(
default_status="200",
default_text="OK. Gate payout orders returned successfully.",
default_content_type="application/json",
  aside=True) %}

{% call api_code_option(
label="200",
language="json",
active=True,
status=200,
status_text="OK. Gate payout orders returned successfully.",
content_type="application/json"
) %}
{% raw %}
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "merchant-payout-12345",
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
      "first_name": "John",
      "last_name": "Doe",
      "email": "[user@example.com](mailto:user@example.com)",
      "phone": "+06303162984503070617644474",
      "address": {
        "country": "AF",
        "city": "New York",
        "street": "Main Street 10",
        "post_code": "10001"
      }
    },
    "create_date": "2026-06-19T10:40:51.093Z",
    "update_date": "2026-06-19T10:40:51.093Z",
    "comment": "string"
  }
]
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
    This endpoint requires the `X-Signature` header. For this retrieval mode, the request body is `{}`. The signature must be generated from `{}`. For signature generation rules, see [Request Signature Authentication](../../authentication/).

<!-- ===================== QUERY PARAMETERS ===================== -->

{% call api_parameters("Query parameters") %}

{{ api_param(
name="reference_id",
field_type="string",
requirement="required",
description="Merchant-side order reference identifier. Use this parameter to retrieve gate payout orders created with the specified reference value."
) }}

{% endcall %}

<!-- ===================== REQUEST BODY SCHEMA ===================== -->

{% call api_body(
description="Request body for retrieving gate payout orders by reference ID. This retrieval mode uses an empty JSON object (`{}`). The `X-Signature` header must be generated from this empty JSON object."
) %}

{% endcall %}

<!-- ===================== RESPONSE SCHEMA ===================== -->

{% call api_responses() %}

{% call api_response(
status=200,
description="OK. Gate payout orders returned successfully.",
content_type="application/json"
) %}

{{ api_response_description("Returns an array of gate payout order objects matching the provided reference ID.") }}

{% call api_array(
name="Items",
item_type="object",
requirement="",
description="Gate payout order object returned in the response array."
) %}

{{ api_field(
name="id",
field_type="string",
format="uuid",
requirement="",
description="Unique gate payout order identifier generated in Sensus."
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
constraints="Matches ^\+[0-9]{5,30}$"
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
example="AF"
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

{% endcall %}

<div class="api-reference-clear"></div>
