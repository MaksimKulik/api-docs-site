
# Create Gate Payin Order

Creates a new gate payin order for a merchant.

A gate payin order represents an incoming payment from an external customer through a merchant gate payment method. After the order is created, it receives the initial `CREATED` status and can be processed further according to the configured payment method, gate, service, or routing logic.

## Endpoint

<span class="api-method post">POST</span> `/api/v1/orders/payin`

## Authentication

The request must include merchant identification and request signature headers.

| Header | Type | Required | Description |
|---|---|---|---|
| <code>X-Merchant-Id</code> | string | Yes | Merchant identifier used to define the merchant context for the request. |
| <code>S-Signature</code> | string | Yes | Request signature generated from the request body and merchant secret key. |

!!! note
    The merchant ID from the request header must correspond to the merchant context used in the request body and signature verification.

## Request Body

| Field | Type | Required | Description |
|---|---|---:|---|
| <code>currency</code> | string | Yes | Order currency. Use a supported currency code, for example <code>USD</code>. |
| <code>amount</code> | number | Yes | Payin order amount. |
| <code>merchant_gate_method_id</code> | string | Yes | ID of the merchant gate payment method used to create the order. |
| <code>payment_method_data</code> | object | No | Additional payment method data required by the selected payment method or provider. |
| <code>comment_external</code> | string | No | External comment related to the order. |
| <code>customer</code> | object | Yes | Customer information associated with the payin order. |
| <code>callback_url</code> | string | No | URL used to receive payment status callbacks. |
| <code>return_urls</code> | object | No | URLs used to redirect the customer after payment processing. |

## Payment Method Data Object

The `payment_method_data` object contains provider-specific or payment-method-specific fields. The required fields may differ depending on the selected payment method.

| Field | Type | Required | Description |
|---|---|---:|---|
| <code>bank_id</code> | string | No | Bank identifier. |
| <code>cpf</code> | string | No | CPF number, used for payment methods that require Brazilian customer identification. |
| <code>date_of_birth</code> | string | No | Customer date of birth in <code>YYYY-MM-DD</code> format. |
| <code>iban</code> | string | No | Customer IBAN. |
| <code>ifsc</code> | string | No | IFSC code, used for supported bank payment methods. |
| <code>payment_url</code> | string | No | Payment URL if required by the payment method. |
| <code>pix_key</code> | string | No | PIX key used for PIX-based payments. |
| <code>tckn</code> | string | No | Turkish national identification number, if required by the payment method. |

## Customer Object

| Field | Type | Required | Description |
|---|---|---:|---|
| <code>reference_id</code> | string | Yes | Customer reference ID in the merchant system. |
| <code>first_name</code> | string | Yes | Customer first name. |
| <code>last_name</code> | string | Yes | Customer last name. |
| <code>email</code> | string | Yes | Customer email address. |
| <code>phone</code> | string | No | Customer phone number in international format. |
| <code>address</code> | object | No | Customer address information. |

## Customer Address Object

| Field | Type | Required | Description |
|---|---|---:|---|
| <code>country</code> | string | No | Customer country code. |
| <code>city</code> | string | No | Customer city. |
| <code>street</code> | string | No | Customer street address. |
| <code>post_code</code> | string | No | Customer postal code. |

## Return URLs Object

| Field | Type | Required | Description |
|---|---|---:|---|
| <code>success</code> | string | No | URL where the customer is redirected after a successful payment. |
| <code>pending</code> | string | No | URL where the customer is redirected when payment processing is pending. |
| <code>fail</code> | string | No | URL where the customer is redirected after a failed payment. |

## Example Request

```json
{
  "currency": "USD",
  "amount": 100,
  "merchant_gate_method_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payment_method_data": {
    "bank_id": "vg-7j246aw50ltep3usr-",
    "cpf": "51844623233",
    "date_of_birth": "2026-05-21",
    "iban": "CPJEFB0FF13K1CB",
    "ifsc": "g0bzbijum0nwat3k9",
    "payment_url": "https://payment.example.com/session/123",
    "pix_key": "customer@example.com",
    "tckn": "80208456416"
  },
  "comment_external": "Payin order from checkout",
  "customer": {
    "reference_id": "customer_12345",
    "first_name": "John",
    "last_name": "Doe",
    "email": "user@example.com",
    "phone": "+61650759572",
    "address": {
      "country": "AF",
      "city": "Kabul",
      "street": "Example Street 1",
      "post_code": "1001"
    }
  },
  "callback_url": "https://merchant.example.com/payment/callback",
  "return_urls": {
    "success": "https://merchant.example.com/payment/success",
    "pending": "https://merchant.example.com/payment/pending",
    "fail": "https://merchant.example.com/payment/fail"
  }
}
```

## Responses

### 200 OK

Returns the created gate payin order.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "group_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": "CREATED",
  "payment_source": "CARD",
  "currency": "USD",
  "amount": 100,
  "fee_percent": 0,
  "fee_fixed": 0,
  "fee_min": 0,
  "fee_max": 0,
  "hold_amount": 0,
  "rolling_percent": 0,
  "rolling_amount": 0,
  "fee_total": 0,
  "total": 100,
  "company_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "merchant_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "gate_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payment_method_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payment_method_data": {
    "bank_id": "aq-ihizltxd460j_yu8ria2y3dsf5pcp_n8-pa8239_k7jd",
    "cpf": "86738750159",
    "date_of_birth": "2026-05-21",
    "iban": "JK9TZU5MVJ1SCXNA",
    "ifsc": "9-plsz481apxjzuja1e3qonoj_ru1j2supsyxpvm-d6wa8ir9oah-smqvghq",
    "payment_url": "string",
    "pix_key": "string",
    "tckn": "30976107885"
  },
  "terminal_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "routing_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "comment_internal": "string",
  "comment_external": "string",
  "pay_url": "string",
  "return_url": "string",
  "create_date": "2026-05-21T13:16:29.253Z",
  "update_date": "2026-05-21T13:16:29.253Z"
}
```

{{ api_authorizations(
  scheme="basicAuth",
  description="Merchant API uses Basic Authentication. Include your account username and password, encoded in Base64, within the Authorization header."
) }}

{% call api_request_code_group(
  method="POST",
  path="/payment-invoices/{id}/refund",
  default_label="HTTP"
) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
POST /payment-invoices/{id}/refund HTTP/1.1
Authorization: Basic username:password
Content-Type: application/json
Accept: */*
Content-Length: 95

{
  "data": {
    "id": "cpi_NB2CYngxrRNgpw6H",
    "type": "refund-operation",
    "attributes": {
      "amount": 123.45
    }
  }
}
{% endcall %}

{% call api_code_option(label="cURL", language="bash") %}
curl -X POST "/payment-invoices/{id}/refund" \
  -H "Authorization: Basic username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "data": {
      "id": "cpi_NB2CYngxrRNgpw6H",
      "type": "refund-operation",
      "attributes": {
        "amount": 123.45
      }
    }
  }'
{% endcall %}

{% call api_code_option(label="JavaScript", language="javascript") %}
const response = await fetch("/payment-invoices/{id}/refund", {
  method: "POST",
  headers: {
    "Authorization": "Basic username:password",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    data: {
      id: "cpi_NB2CYngxrRNgpw6H",
      type: "refund-operation",
      attributes: {
        amount: 123.45
      }
    }
  })
});
{% endcall %}

{% call api_code_option(label="Python", language="python") %}
import requests

response = requests.post(
    "/payment-invoices/{id}/refund",
    headers={
        "Authorization": "Basic username:password",
        "Content-Type": "application/json",
    },
    json={
        "data": {
            "id": "cpi_NB2CYngxrRNgpw6H",
            "type": "refund-operation",
            "attributes": {
                "amount": 123.45
            }
        }
    },
)
{% endcall %}

{% endcall %}

{% call api_response_code_group(
  default_status="200",
  default_text="OK. The refund was successfully processed.",
  default_content_type="application/json"
) %}

{% call api_code_option(
  label="200",
  language="json",
  active=True,
  status=200,
  status_text="OK. The refund was successfully processed.",
  content_type="application/json"
) %}
{
  "data": {
    "type": "payment-invoices",
    "id": "cpi_XLZfQth7iIFmMEer",
    "attributes": {
      "reference_id": "PAYMENT_ID",
      "test_mode": true,
      "status": "process_pending",
      "resolution": "ok",
      "amount": 123.45
    }
  }
}
{% endcall %}

{% call api_code_option(
  label="404",
  language="json",
  status=404,
  status_text="Not Found. The specified payment invoice was not found.",
  content_type="application/json"
) %}
{
  "errors": [
    {
      "status": "404",
      "title": "Not Found",
      "detail": "The specified payment invoice was not found."
    }
  ]
}
{% endcall %}

{% call api_code_option(
  label="422",
  language="json",
  status=422,
  status_text="Unprocessable Entity. The request data failed validation.",
  content_type="application/json"
) %}
{
  "errors": [
    {
      "status": "422",
      "title": "Validation error",
      "detail": "The request data failed validation."
    }
  ]
}
{% endcall %}

{% endcall %}

{% call api_parameters("Path parameters") %}

{{ api_param(
  name="id",
  field_type="string",
  requirement="required",
  description="The unique identifier of the payment invoice operation for which the void action is being performed.",
  example="cpi_nBS12OcfadAICXxvT"
) }}

{% endcall %}

</div>

{% call api_body(
  description="Request for refunding a payment invoice."
) %}

{% call api_object(
  name="data",
  requirement="optional",
  description="Request data for refunding the payment invoice."
) %}

{{ api_field(
  name="id",
  field_type="string",
  requirement="optional",
  description="The unique identifier of the payment invoice to refund provided by Spoynt.",
  example="cpi_NB2CYngxrRNgpw6H"
) }}

{{ api_field(
  name="type",
  field_type="string",
  requirement="optional",
  description="The type of resource. Should always be 'refund-operation'.",
  example="refund-operation"
) }}

{% call api_object(
  name="attributes",
  requirement="optional",
  description="Attributes for the refund operation."
) %}

{{ api_field(
  name="amount",
  field_type="number",
  format="float",
  requirement="optional",
  description="The amount to refund.",
  example="123.45"
) }}

{% endcall %}

{% endcall %}

{% endcall %}

{% call api_responses() %}

{% call api_response(
  status=201,
  description="The gate payin order was successfully created.",
  content_type="application/json",
) %}

{{ api_response_description("Returns the created gate payin order.") }}

{% call api_object(
  name="data",
  requirement="optional",
  description="Represents the created gate payin order, including its status, amount, fees, related entities, and payment URLs.",
) %}
  
{{ api_field(
  name="id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="Unique order identifier."
) }}

{{ api_field(
  name="group_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="Identifier of the order group associated with this order."
) }}

{{ api_field(
  name="status",
  field_type="string",
  format="enum",
  requirement="optional",
  description="Current order status.",
  example="CREATED",
  enum=["CREATED", "IN_PROGRESS", "PROCESS_PENDING", "SUCCESS", "FAILED", "CLOSED"]
) }}

{{ api_field(
  name="payment_source",
  field_type="string",
  format="enum",
  requirement="optional",
  description="Payment source used by the payment method.",
  example="CARD",
  enum=["CARD", "P2P", "CRYPTO", "PHONE", "PIX", "BLIK"]
) }}

{{ api_field(
  name="currency",
  field_type="string",
  format="enum",
  requirement="optional",
  description="Order currency.",
  example="USD",
  enum=["USD", "EUR", "UAH", "KZT", "USDT_TRON"]
) }}

{{ api_field(
  name="amount",
  field_type="number",
  requirement="optional",
  description="Original order amount.",
  example="100"
) }}

{{ api_field(
  name="fee_percent",
  field_type="number",
  requirement="optional",
  description="Percentage fee applied to the order.",
  example="0"
) }}

{{ api_field(
  name="fee_fixed",
  field_type="number",
  requirement="optional",
  description="Fixed fee applied to the order.",
  example="0"
) }}

{{ api_field(
  name="fee_min",
  field_type="number",
  requirement="optional",
  description="Minimum possible fee for the order.",
  example="0"
) }}

{{ api_field(
  name="fee_max",
  field_type="number",
  requirement="optional",
  description="Maximum possible fee for the order.",
  example="0"
) }}

{{ api_field(
  name="hold_amount",
  field_type="number",
  requirement="optional",
  description="Amount placed on hold.",
  example="0"
) }}

{{ api_field(
  name="rolling_percent",
  field_type="number",
  requirement="optional",
  description="Rolling reserve percentage applied to the order.",
  example="0"
) }}

{{ api_field(
  name="rolling_amount",
  field_type="number",
  requirement="optional",
  description="Amount allocated to the rolling reserve.",
  example="0"
) }}

{{ api_field(
  name="fee_total",
  field_type="number",
  requirement="optional",
  description="Total calculated fee.",
  example="0"
) }}

{{ api_field(
  name="total",
  field_type="number",
  requirement="optional",
  description="Final order total after applying configured fee logic.",
  example="100"
) }}

{{ api_field(
  name="company_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the company related to the merchant."
) }}

{{ api_field(
  name="merchant_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the merchant for which the order was created."
) }}

{{ api_field(
  name="gate_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the gate used for the order."
) }}

{{ api_field(
  name="payment_method_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the payment method used for the order."
) }}

{% call api_object(
  name="payment_method_data",
  requirement="optional",
  description="Payment-method-specific data returned for the created order."
) %}

{{ api_field("bank_id", "string", "optional", "Bank identifier.", example="aq-ihizltxd460j_yu8ria2y3dsf5pcp_n8-pa8239_k7jd") }}

{{ api_field("cpf", "string", "optional", "CPF number.", example="86738750159") }}

{{ api_field(
  name="date_of_birth",
  field_type="string",
  format="date",
  requirement="optional",
  description="Customer date of birth.",
  example="2026-05-21"
) }}

{{ api_field("iban", "string", "optional", "Customer IBAN.", example="JK9TZU5MVJ1SCXNA") }}

{{ api_field("ifsc", "string", "optional", "IFSC code.", example="9-plsz481apxjzuja1e3qonoj_ru1j2supsyxpvm-d6wa8ir9oah-smqvghq") }}

{{ api_field("payment_url", "string", "optional", "Payment URL returned or stored for the selected payment method.", example="string") }}

{{ api_field("pix_key", "string", "optional", "PIX key.", example="string") }}

{{ api_field("tckn", "string", "optional", "Turkish national identification number.", example="30976107885") }}

{% endcall %}

{{ api_field(
  name="terminal_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the terminal used to process the order."
) }}

{{ api_field(
  name="routing_id",
  field_type="string",
  format="uuid",
  requirement="optional",
  description="ID of the routing schema used to select the processing route."
) }}

{{ api_field("comment_internal", "string", "optional", "Internal order comment.", example="string") }}

{{ api_field("comment_external", "string", "optional", "External order comment.", example="string") }}

{{ api_field("pay_url", "string", "optional", "Payment URL returned for customer payment completion.", example="string") }}

{{ api_field("return_url", "string", "optional", "Return URL selected for the payment flow.", example="string") }}

{{ api_field(
  name="create_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Date and time when the order was created.",
  example="2026-05-21T13:16:29.253Z"
) }}

{{ api_field(
  name="update_date",
  field_type="string",
  format="date-time",
  requirement="optional",
  description="Date and time when the order was last updated.",
  example="2026-05-21T13:16:29.253Z"
) }}

{% endcall %}

{% endcall %}

{% call api_response(
  status=401,
  description="Unauthorized. The request lacks valid authentication credentials.",
  content_type="application/json"
) %}

{{ api_response_description("The request does not contain valid authentication headers, or the provided signature cannot be verified.") }}

{% endcall %}

{% call api_response(
  status=403,
  description="Forbidden. The merchant does not have permission to perform this operation.",
  content_type="application/json"
) %}

{{ api_response_description("The merchant is authenticated, but access to the selected gate, payment method, or related configuration is not allowed.") }}

{% endcall %}

{% call api_response(
  status=409,
  description="Conflict. The request could not be completed due to the current configuration.",
  content_type="application/json"
) %}

{{ api_response_description("The order cannot be created because of a configuration or processing conflict.") }}

{% endcall %}

{% call api_response(
  status=422,
  description="Validation error. The request contains invalid or incomplete data.",
  content_type="application/json"
) %}

{{ api_response_description("One or more request fields failed validation.") }}

{% endcall %}

{% endcall %}