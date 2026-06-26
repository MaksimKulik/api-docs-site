---
hide:
  - toc
---

# Get Gate Payin Orders by Reference ID

Returns gate payin orders by the merchant-side order reference identifier.

Use this endpoint when you need to retrieve one or more gate payin orders associated with the same `reference_id` value in the merchant system.

<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/gate-payin-orders?reference_id={reference_id}`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
method="POST",
path="/a/gate-payin-orders?reference_id=string",
default_label="HTTP",
  aside=True) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
POST /a/gate-payin-orders?reference_id=string HTTP/1.1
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
default_text="OK. Gate payin orders returned successfully.",
default_content_type="application/json",
  aside=True) %}

{% call api_code_option(
label="200",
language="json",
active=True,
status=200,
status_text="OK. Gate payin orders returned successfully.",
content_type="application/json"
) %}
{% raw %}
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "string",
    "status": "CREATED",
    "payment_source": "CARD",
    "currency": "USD",
    "amount": 0,
    "fee_percent": 0,
    "fee_fixed": 0,
    "fee_min": 0,
    "fee_max": 0,
    "hold_amount": 0,
    "rolling_percent": 0,
    "rolling_amount": 0,
    "fee_total": 0,
    "total": 0,
    "company_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "merchant_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "gate_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "payment_method_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "payment_method_data": {
      "bank_id": "mbfygyvigwi3-yocoiesaybodexliswi0h0rkz97uinw0misx-sw5t",
      "cpf": "02093598630",
      "date_of_birth": "2026-06-09",
      "iban": "VEVX1P1UYSDY7GI3UP5QOM",
      "ifsc": "1o-pj0h9as8q5onjrnjbms7ouwd0u-h_98i8",
      "payment_url": "string",
      "pix_key": "string",
      "tckn": "37319194678"
    },
    "terminal_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "routing_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "comment_internal": "string",
    "comment_external": "string",
    "customer": {
      "reference_id": "1pNcDFSrhLcGSURvJEMv0HfhOAO3ZrB5GK6FUgDdCV4RBl",
      "first_name": "- .{.p}LL}-p}L{'p'}Lpp{ppL}{pL{LL.}{.p ...'{}''p}.",
      "last_name": "}{L}--{L}LpL }'L. - '''{",
      "email": "[user@example.com](mailto:user@example.com)",
      "phone": "+46138753016",
      "address": {
        "country": "FR",
        "city": "}pp. { {pL}{}}}.'L{}{p}L .-p'--{ p'L{'L 'L.pp'.---",
        "street": "string",
        "post_code": "string"
      }
    },
    "pay_url": "string",
    "return_url": "string",
    "create_date": "2026-06-09T13:41:58.588Z",
    "update_date": "2026-06-09T13:41:58.588Z"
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
description="Merchant-side order reference identifier. Use this parameter to retrieve gate payin orders created with the specified reference value."
) }}

{% endcall %}

<!-- ===================== REQUEST BODY SCHEMA ===================== -->

{% call api_body(
description="Request body for retrieving gate payin orders by reference ID. This retrieval mode uses an empty JSON object (`{}`). The `X-Signature` header must be generated from this empty JSON object."
) %}

{% endcall %}

<!-- ===================== RESPONSE SCHEMA ===================== -->

{% call api_responses() %}

{% call api_response(
status=200,
description="OK. Gate payin orders returned successfully.",
content_type="application/json"
) %}

{{ api_response_description("Returns an array of gate payin order objects matching the provided reference ID.") }}

{% call api_array(
name="Items",
item_type="object",
requirement="",
description="Gate payin order object returned in the response array."
) %}

{{ api_field(
name="id",
field_type="string",
format="uuid",
requirement="",
description="Unique gate payin order identifier generated in Sensus."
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
description="Current status of the gate payin order.",
enum=["CREATED", "IN_PROGRESS", "PROCESS_PENDING", "SUCCESS", "FAILED", "CLOSED"]
) }}

{{ api_field(
name="payment_source",
field_type="string",
format="enum",
requirement="",
description="Payment source used for the order. The value identifies the payment flow or source type used to process the payin order.",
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
name="fee_percent",
field_type="number",
requirement="",
description="Percentage-based fee applied to the order amount."
) }}

{{ api_field(
name="fee_fixed",
field_type="number",
requirement="",
description="Fixed fee amount applied to the order."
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
name="hold_amount",
field_type="number",
requirement="",
description="Amount placed on hold for the order."
) }}

{{ api_field(
name="rolling_percent",
field_type="number",
requirement="",
description="Rolling reserve percentage applied to the order."
) }}

{{ api_field(
name="rolling_amount",
field_type="number",
requirement="",
description="Rolling reserve amount calculated for the order."
) }}

{{ api_field(
name="fee_total",
field_type="number",
requirement="",
description="Final fee amount applied to the order after fee rules are calculated."
) }}

{{ api_field(
name="total",
field_type="number",
requirement="",
description="Total order amount after the applicable order calculations are applied."
) }}

{{ api_field(
name="company_id",
field_type="string",
format="uuid",
requirement="",
description="Identifier of the company associated with the merchant."
) }}

{{ api_field(
name="merchant_id",
field_type="string",
format="uuid",
requirement="",
description="Merchant identifier."
) }}

{{ api_field(
name="gate_id",
field_type="string",
format="uuid",
requirement="",
description="Identifier of the gate through which the order is processed."
) }}

{{ api_field(
name="payment_method_id",
field_type="string",
format="uuid",
requirement="",
description="Payment method identifier."
) }}

{% call api_object(
name="payment_method_data",
requirement="",
description="Payment method-specific data returned for the order."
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
description="Customer date of birth."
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

{{ api_field(
name="terminal_id",
field_type="string",
format="uuid",
requirement="",
description="Terminal identifier."
) }}

{{ api_field(
name="routing_id",
field_type="string",
format="uuid",
requirement="",
description="Routing identifier."
) }}

{{ api_field(
name="comment_internal",
field_type="string",
requirement="",
description="Internal comment associated with the order."
) }}

{{ api_field(
name="comment_external",
field_type="string",
requirement="",
description="External comment associated with the order."
) }}

{% call api_object(
name="customer",
requirement="",
description="Customer information associated with the order."
) %}

{{ api_field(
name="reference_id",
field_type="string",
requirement="",
description="Customer reference identifier provided by the merchant system.",
constraints="matches ^[a-zA-Z0-9_-]{1,64}$"
) }}

{{ api_field(
name="first_name",
field_type="string",
requirement="",
description="Customer first name. Use Latin letters, spaces, hyphens, and apostrophes only.",
constraints="0-50 characters"
) }}

{{ api_field(
name="last_name",
field_type="string",
requirement="",
description="Customer last name. Use Latin letters, spaces, hyphens, and apostrophes only.",
constraints="0-50 characters"
) }}

{{ api_field(
name="email",
field_type="string",
format="email",
requirement="",
description="Customer email address. The value must be a valid email address format and include a local part, the @ symbol, and a domain."
) }}

{{ api_field(
name="phone",
field_type="string",
requirement="",
description="Customer phone number in international format.",
constraints="matches ^\+[0-9]{5,30}$"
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
description="Customer city. Use Latin letters, digits, spaces, hyphens, and dots only.",
constraints="0-100 characters"
) }}

{{ api_field(
name="street",
field_type="string",
requirement="",
description="Customer street address. Use Latin letters, digits, spaces, hyphens, and dots only.",
constraints="0-255 characters"
) }}

{{ api_field(
name="post_code",
field_type="string",
requirement="",
description="Customer postal code.",
constraints="0-50 characters"
) }}

{% endcall %}

{% endcall %}

{{ api_field(
name="pay_url",
field_type="string",
requirement="",
description="URL of the payment page where the merchant should redirect the customer to complete the payment."
) }}

{{ api_field(
name="return_url",
field_type="string",
requirement="",
description="Return URL associated with the order payment flow."
) }}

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

{% endcall %}

{% endcall %}

{% endcall %}

<div class="api-reference-clear"></div>
