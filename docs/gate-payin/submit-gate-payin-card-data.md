---
hide:
  - toc
---

# Submit Gate Payin Card Data

Submits card data for an existing gate payin order in a host-to-host card integration flow.

Use this endpoint after creating a gate payin order. The request must include the created order ID and the card, customer, and browser data required for card payment processing.

<!-- ===================== OVERVIEW ===================== -->

## Overview

In a host-to-host card integration, the merchant first creates a gate payin order using the **Create Gate Payin Order** endpoint.

After the order is created, the merchant sends card data for this order using the **Submit Gate Payin Card Data** endpoint.

This endpoint does not create a new order. It submits card data for an existing gate payin order.

{{ api_page_link(
title="Create Gate Payin Order",
href="../create-gate-payin-order/",
icon="payment-gateway"
) }}

!!! warning "Card data handling"
    This endpoint is intended for host-to-host card integrations where the merchant system submits card data directly.

    The merchant should handle card data only in a secure environment that follows applicable card data security requirements.


<!-- ===================== ENDPOINT ===================== -->

## Endpoint

<span class="api-method post">POST</span> `/a/gate-payin-orders/card`

<!-- ===================== REQUEST EXAMPLE ===================== -->

{% call api_request_code_group(
method="POST",
path="/a/gate-payin-orders/card",
default_label="HTTP",
  aside=True) %}

{% call api_code_option(label="HTTP", language="http", active=True) %}
{% raw %}
POST /a/gate-payin-orders/card HTTP/1.1
X-Merchant-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
X-Signature: <generated-signature>
Content-Type: application/json
Accept: application/json

{
  "order_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "card_number": "string",
  "first_name": "string",
  "last_name": "string",
  "cvv": "4206",
  "customer": {
    "reference_id": "wYOOf7Kp2WYijJtem2RC3ZqHRN2YJJdMCZZbgfQtV_3i7ttxLNTFmtk3FEjf",
    "first_name": " ''--} }'.'pLp'-.}p{.{ }'} {-}.p'}- .{..L{L-'-.'L{",
    "last_name": "  .{ {L'.-'-.{L'}p.}''-{.L}Lp }L--'",
    "email": "user@example.com",
    "phone": "+3599597573",
    "address": {
      "country": "AF",
      "city": "''L}.''p' '}p-{ }p-p''L-   }{'.}{}L{-p-{p'{p'{LLL{' L    p- {Lp'.{p'p L{.LLL p{ }.{}L LL  {- p}",
      "street": "string",
      "post_code": "string"
    }
  },
  "browser_info": {
    "color_depth": "15",
    "java_enabled": true,
    "screen_height": "7865",
    "screen_width": "1",
    "timezone": "8227",
    "device_channel": "03",
    "window_height": "6026",
    "window_width": "30188"
  },
  "exp_month": "05",
  "exp_year": "07"
}
{% endraw %}
{% endcall %}

{% endcall %}

<!-- ===================== RESPONSE EXAMPLE ===================== -->

{% call api_response_code_group(
default_status="200",
default_text="OK. Card data submitted successfully.",
  aside=True) %}

{% call api_code_option(
label="200",
language="http",
active=True,
status=200,
status_text="OK. Card data submitted successfully."
) %}
HTTP/1.1 200 OK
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
    This endpoint requires the `X-Signature` header. The signature must be generated from the raw request body.

    For signature generation rules, see [Request Signature Authentication](../../authentication/).


<!-- ===================== REQUEST BODY ===================== -->

{% call api_body(
title="Request body",
description="Request body for submitting card data for an existing gate payin order."
) %}

{{ api_field(
name="order_id",
field_type="string",
format="uuid",
requirement="required",
description="Unique identifier of the gate payin order created by the Create Gate Payin Order endpoint.",
example="3fa85f64-5717-4562-b3fc-2c963f66afa6"
) }}

{{ api_field(
name="card_number",
field_type="string",
requirement="required",
description="Card number used for the host-to-host card payment.",
example="4111111111111111"
) }}

{{ api_field(
name="first_name",
field_type="string",
requirement="optional",
description="Cardholder first name.",
constraints="0-255 characters",
example="John"
) }}

{{ api_field(
name="last_name",
field_type="string",
requirement="optional",
description="Cardholder last name.",
constraints="0-255 characters",
example="Doe"
) }}

{{ api_field(
name="cvv",
field_type="string",
requirement="required",
description="Card security code.",
constraints="Matches ^\d{3,4}$",
example="4206"
) }}

{% call api_object(
name="customer",
requirement="required",
description="Customer information associated with the gate payin order."
) %}

{{ api_field(
name="reference_id",
field_type="string",
requirement="optional",
description="Customer identifier in the merchant system.",
constraints="Matches ^[a-zA-Z0-9_-]{1,64}$",
example="customer-12345"
) }}

{{ api_field(
name="first_name",
field_type="string",
requirement="optional",
description="Customer first name. Use letters and supported special characters only.",
constraints="0-50 characters; matches ^[\p{L} .'-]+$",
example="John"
) }}

{{ api_field(
name="last_name",
field_type="string",
requirement="optional",
description="Customer last name. Use letters and supported special characters only.",
constraints="0-50 characters; matches ^[\p{L} .'-]+$",
example="Doe"
) }}

{{ api_field(
name="email",
field_type="string",
format="email",
requirement="optional",
description="Customer email address in a standard email format.",
example="[user@example.com](mailto:user@example.com)"
) }}

{{ api_field(
name="phone",
field_type="string",
requirement="optional",
description="Customer phone number in international format. The value must start with + and contain digits after the country calling code.",
constraints="Matches ^\+[0-9]{5,30}$",
example="+3599597573"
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
example="AF"
) }}

{{ api_field(
name="city",
field_type="string",
requirement="optional",
description="Customer city name.",
constraints="0-100 characters; matches ^[\p{L} .'-]+$",
example="Kabul"
) }}

{{ api_field(
name="street",
field_type="string",
requirement="optional",
description="Customer street address.",
constraints="0-255 characters",
example="Example Street 1"
) }}

{{ api_field(
name="post_code",
field_type="string",
requirement="optional",
description="Customer postal or ZIP code.",
constraints="0-50 characters",
example="1001"
) }}

{% endcall %}

{% endcall %}

{% call api_object(
name="browser_info",
requirement="required",
description="Customer browser information required for card payment processing."
) %}

{{ api_field(
name="color_depth",
field_type="string",
requirement="required",
description="Color depth value reported by the customer browser.",
constraints="At least 1 character; matches ^[1-9][0-9]*$",
example="24"
) }}

{{ api_field(
name="java_enabled",
field_type="boolean",
requirement="required",
description="Indicates whether Java is enabled in the customer browser.",
example="true"
) }}

{{ api_field(
name="screen_height",
field_type="string",
requirement="required",
description="Screen height value reported by the customer browser.",
constraints="At least 1 character; matches ^[1-9][0-9]{0,4}$",
example="1080"
) }}

{{ api_field(
name="screen_width",
field_type="string",
requirement="required",
description="Screen width value reported by the customer browser.",
constraints="At least 1 character; matches ^[1-9][0-9]{0,4}$",
example="1920"
) }}

{{ api_field(
name="timezone",
field_type="string",
requirement="required",
description="Timezone value reported by the customer browser.",
constraints="At least 1 character; matches ^-?[0-9]{1,4}$",
example="120"
) }}

{{ api_field(
name="device_channel",
field_type="string",
format="enum",
requirement="required",
description="Device channel value used for card payment processing.",
enum=["01", "02", "03"],
constraints="At least 1 character; matches ^(01|02|03)$",
example="03"
) }}

{{ api_field(
name="window_height",
field_type="string",
requirement="required",
description="Browser window height value reported by the customer browser.",
constraints="At least 1 character; matches ^[1-9][0-9]{0,4}$",
example="900"
) }}

{{ api_field(
name="window_width",
field_type="string",
requirement="required",
description="Browser window width value reported by the customer browser.",
constraints="At least 1 character; matches ^[1-9][0-9]{0,4}$",
example="1440"
) }}

{% endcall %}

{{ api_field(
name="exp_month",
field_type="string",
requirement="required",
description="Card expiration month.",
constraints="Matches ^(0[1-9]|1[0-2])$",
example="05"
) }}

{{ api_field(
name="exp_year",
field_type="string",
requirement="required",
description="Card expiration year in two-digit format.",
constraints="Matches ^\d{2}$",
example="07"
) }}

{% endcall %}

!!! note "Customer data"
    Customer data can be provided during gate payin order creation or during the card data submission step, depending on the merchant integration flow.

    For this endpoint, the `customer` object is required by the request schema.

<!-- ===================== RESPONSES ===================== -->

{% call api_responses() %}

{% call api_response(
status=200,
description="OK. Card data submitted successfully."
) %}

{{ api_response_description("The request was processed successfully. No response body is returned.") }}

{% endcall %}

{% endcall %}

<div class="api-reference-clear"></div>
