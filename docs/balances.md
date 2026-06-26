---
hide:
  - toc
---

# Balances

Returns balance data for the merchant context.

Use this endpoint to retrieve wallet-level and gate-level balances grouped by currency.

<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/balances`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
method="POST",
path="/a/balances",
default_label="HTTP",
  aside=True) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
POST /a/balances HTTP/1.1
X-Merchant-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
X-Signature: <generated-signature>
Accept: application/json
{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE EXAMPLE ===================== -->


{% call api_response_code_group(
  default_status="200",
  default_text="OK. Balances returned successfully.",
  default_content_type="*/*",
  aside=True) %}

{% call api_code_option(
  label="200",
  language="json",
  active=True,
  status=200,
  status_text="OK. Balances returned successfully.",
  content_type="*/*"
) %}
{% raw %}
[
  {
    "currency": "USD",
    "wallet_balance": 0,
    "gate_balances": [
      {
        "merchant_gate_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "available_balance": 0,
        "hold_balance": 0,
        "rolling_balance": 0,
        "total_balance": 0
      }
    ]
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
    This endpoint requires the `X-Signature` header. The endpoint does not define a request body. For signature generation rules, see [Request Signature Authentication](../authentication/).

<!-- ===================== RESPONSE SCHEMA ===================== -->

{% call api_responses() %}

{% call api_response(
status=200,
description="OK. Balances returned successfully.",
content_type="application/json"
) %}

{{ api_response_description("Returns an array of balance objects. Each object contains balance information for one currency in the merchant context.") }}

{% call api_array(
name="Items",
item_type="object",
requirement="",
description="Balance object for one currency.",
open=True
) %}

{{ api_field(
name="currency",
field_type="string",
format="enum",
requirement="",
description="Currency for which the wallet and gate balances are returned.",
enum=["USD", "EUR", "UAH", "KZT", "USDT_TRON"]
) }}

{{ api_field(
name="wallet_balance",
field_type="number",
requirement="",
description="Wallet-level balance amount for the currency in the merchant context."
) }}

{% call api_array(
name="gate_balances",
item_type="object",
requirement="",
description="List of gate-level balance objects for the currency."
) %}

{{ api_field(
name="merchant_gate_id",
field_type="string",
format="uuid",
requirement="",
description="Identifier of the merchant gate for which the gate-level balance values are returned."
) }}

{{ api_field(
name="available_balance",
field_type="number",
requirement="",
description="Gate balance amount available for new operations."
) }}

{{ api_field(
name="hold_balance",
field_type="number",
requirement="",
description="Gate balance amount currently held or reserved and not available for new operations."
) }}

{{ api_field(
name="rolling_balance",
field_type="number",
requirement="",
description="Gate balance amount kept as rolling reserve."
) }}

{{ api_field(
name="total_balance",
field_type="number",
requirement="",
description="Total gate balance amount returned for the merchant gate."
) }}

{% endcall %}

{% endcall %}

{% endcall %}

{% endcall %}

<div class="api-reference-clear"></div>
