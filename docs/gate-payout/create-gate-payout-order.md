---
hide:
  - toc
---

# Create Gate Payout Order

Creates a new gate payout order.

!!! info "Gate Payout Order"
    A gate payout order is a payout operation created for a merchant gate payment method. In Sensus, payout orders represent outgoing funds from a merchant or gate balance to a destination account.

!!! warning "Idempotency"

    Idempotency prevents duplicate payout requests by using the unique `reference_id` value.

    Each `reference_id` should identify one payout request and must be unique within the merchant context. If the same `reference_id` is submitted again for the same context, the system can detect the request as a duplicate.

    Use a newly generated UUID or another stable unique value for each new payout request, especially when generating `reference_id` values automatically.

<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/gate-payout-orders`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
  method="POST",
  path="/a/gate-payout-orders",
  default_label="HTTP",
  aside=True) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
{% raw %}
POST /a/gate-payout-orders HTTP/1.1
X-Merchant-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
X-Signature: <generated-signature>
Content-Type: application/json
Accept: application/json

{
  "reference_id": "merchant-payout-12345",
  "currency": "USD",
  "amount": 100.00,
  "destination_account": "destination-account-12345",
  "merchant_gate_method_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payment_method_data": {
    "payment_url": "https://merchant.example/payment/12345"
  },
  "customer": {
    "reference_id": "customer-12345",
    "first_name": "John",
    "last_name": "Doe",
    "email": "user@example.com",
    "phone": "+12025550123",
    "address": {
      "country": "FR",
      "city": "New York",
      "street": "Main Street 10",
      "post_code": "10001"
    }
  },
  "comment": "Payout order comment"
}
{% endraw %}
{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE EXAMPLE ===================== -->

{% call api_response_code_group(
  default_status="200",
  default_text="OK. Payout order created successfully.",
  default_content_type="application/json",
  aside=True) %}

{% call api_code_option(
  label="200",
  language="json",
  active=True,
  status=200,
  status_text="OK. Payout order created successfully.",
  content_type="application/json"
) %}
{% raw %}
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "reference_id": "merchant-payout-12345",
    "status": "CREATED",
    "payment_source": "CARD",
    "currency": "USD",
    "amount": 100.00,
    "destination_account": "destination-account-12345",
    "payment_method_data": {
      "payment_url": "https://merchant.example/payment/12345"
    },
    "customer": {
      "reference_id": "customer-12345",
      "first_name": "John",
      "last_name": "Doe",
      "email": "user@example.com",
      "phone": "+12025550123",
      "address": {
        "country": "FR",
        "city": "New York",
        "street": "Main Street 10",
        "post_code": "10001"
      }
    },
    "create_date": "2026-06-16T20:27:34.506Z",
    "update_date": "2026-06-16T20:27:34.506Z",
    "comment": "Payout order comment"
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
    This endpoint requires the `X-Signature` header. For signature generation rules, see [Request Signature Authentication](../../authentication/).

<!-- ===================== REQUEST BODY SCHEMA ===================== -->

{% call api_schema(
  title="Request body",
  content_type="application/json",
  description="Request body for creating a gate payout order."
) %}

{{ api_field(
  name="reference_id",
  field_type="string",
  requirement="required",
  description="Merchant-side order identifier. Use this value to match the Sensus payout order with the corresponding order in the merchant system and to prevent duplicate payout requests.",
  constraints="0-255 characters; matches [A-Za-z0-9.=-]*"
) }}

{{ api_field(
  name="currency",
  field_type="string",
  requirement="required",
  description="Currency in which the payout order amount is processed.",
  enum=["USD", "EUR", "UAH", "KZT", "USDT_TRON"]
) }}

{{ api_field(
  name="amount",
  field_type="number",
  requirement="required",
  description="Payout order amount.",
  constraints="Use a dot as the decimal separator; maximum 2 decimal places."
) }}

{{ api_field(
  name="destination_account",
  field_type="string",
  requirement="required",
  description="Destination account value used for the payout.",
  constraints="0-255 characters"
) }}

{{ api_field(
  name="merchant_gate_method_id",
  field_type="string",
  format="uuid",
  requirement="required",
  description="Identifier of the merchant gate payment method used to create and process the payout order."
) }}

{% call api_object(
  name="payment_method_data",
  requirement="optional",
  description="Additional payment method data used for the selected merchant gate payment method."
) %}

{{ api_field(
  name="payment_url",
  field_type="string",
  requirement="optional",
  description="URL of the merchant website or payment page associated with the payment.",
  constraints="0-2048 characters"
) }}

{% endcall %}

{% call api_object(
  name="customer",
  requirement="required",
  description="Customer information associated with the payout order."
) %}

{{ api_field(
  name="reference_id",
  field_type="string",
  requirement="optional",
  description="Customer identifier in the merchant system.",
  constraints="Matches ^[a-zA-Z0-9_-]{1,64}$"
) }}

{{ api_field(
  name="first_name",
  field_type="string",
  requirement="optional",
  description="Customer first name. Use Latin letters and supported special characters only.",
  constraints="0-50 characters; Latin letters, spaces, hyphens and apostrophes only."
) }}

{{ api_field(
  name="last_name",
  field_type="string",
  requirement="optional",
  description="Customer last name. Use Latin letters and supported special characters only.",
  constraints="0-50 characters; Latin letters, spaces, hyphens and apostrophes only."
) }}

{{ api_field(
  name="email",
  field_type="string",
  format="email",
  requirement="optional",
  description="Customer email address in a standard email format, such as local-part@domain. The value must contain a local part, the @ symbol, and a valid domain."
) }}

{{ api_field(
  name="phone",
  field_type="string",
  requirement="optional",
  description="Customer phone number in international format. The value must start with + and contain digits after the country calling code.",
  constraints="Matches ^\\+[0-9]{5,30}$"
) }}

{% call api_object(
  name="address",
  requirement="optional",
  description="Customer address information."
) %}

{{ api_field(
  name="country",
  field_type="string",
  requirement="optional",
  description="Two-letter country code in ISO 3166-1 alpha-2 format.",
  example="FR"
) }}

{{ api_field(
  name="city",
  field_type="string",
  requirement="optional",
  description="Customer city name.",
  constraints="0-100 characters; Latin letters, digits, spaces, hyphens, and dots only."
) }}

{{ api_field(
  name="street",
  field_type="string",
  requirement="optional",
  description="Customer street address.",
  constraints="0-255 characters; Latin letters, digits, spaces, hyphens, and dots only."
) }}

{{ api_field(
  name="post_code",
  field_type="string",
  requirement="optional",
  description="Customer postal or ZIP code.",
  constraints="0-50 characters"
) }}

{% endcall %}

{% endcall %}

{{ api_field(
  name="comment",
  field_type="string",
  requirement="optional",
  description="Comment associated with the payout order.",
  constraints="0-255 characters"
) }}

{% endcall %}

<!-- ===================== RESPONSE SCHEMA ===================== -->

{% call api_responses() %}

{% call api_response(
  status=200,
  description="OK. Payout order created successfully.",
  content_type="application/json"
) %}

{{ api_response_description("Returns the created gate payout order data.") }}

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

{% call api_object(
  name="payment_method_data",
  requirement="",
  description="Payment method data returned for the order."
) %}

{{ api_field(
  name="payment_url",
  field_type="string",
  requirement="",
  description="URL of the merchant website or payment page associated with the payment.",
  constraints="0-2048 characters"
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
  description="Date and time when the order was last updated. For this endpoint, the value is the same as create_date when the order is created."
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
