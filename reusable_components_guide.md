
# Sensus API documentation components

## Purpose

The reusable API components are used to create GitBook-like API documentation pages in Material for MkDocs. They cover:

* authorization blocks;
* path/query/header parameter sections;
* request body schemas;
* nested objects and arrays;
* response schemas;
* request and response code examples with selectable options.

The components are written as MkDocs Macros in `main.py` and are styled through `api-components.css`.



# Basic usage rules

Use simple output macros with `{{ ... }}` when the component has no nested content.


{{ api_authorizations() }}


Use call blocks with `{% call ... %}` when the component contains nested fields, objects, responses, or code examples.


{% call api_body(description="Request body description.") %}

{{ api_field(
  name="id",
  field_type="string",
  requirement="required",
  description="Unique identifier."
) }}

{% endcall %}


Use `open=True` only when a block must be expanded by default. Otherwise, omit it so objects and responses stay collapsed.



# Authorization block

Use `api_authorizations()` to render the authorization section.


{{ api_authorizations(
  scheme="basicAuth",
  description="Merchant API uses Basic Authentication. Include your account username and password, encoded in Base64, within the Authorization header."
) }}



Optional parameters:

| Parameter     | Purpose                                                           |
| - | -- |
| `scheme`      | Authorization scheme shown in the dropdown. Default: `basicAuth`. |
| `field_name`  | Field name. Default: `Authorization`.                             |
| `field_type`  | Field type. Default: `string`.                                    |
| `requirement` | `required` or `optional`. Default: `required`.                    |
| `description` | Text shown under the field.                                       |



# Parameters block

Use `api_parameters()` as a wrapper for path, query, or header parameters. Add individual parameters with `api_param()`.


{% call api_parameters("Path parameters") %}

{{ api_param(
  name="id",
  field_type="string",
  requirement="required",
  description="The unique identifier of the payment invoice operation.",
  example="cpi_nBS12OcfadAICXxvT"
) }}

{% endcall %}


You can reuse the same wrapper for other sections:


{% call api_parameters("Query parameters") %}

{{ api_param(
  name="limit",
  field_type="integer",
  requirement="optional",
  description="Maximum number of records returned in the response.",
  example="50"
) }}

{% endcall %}




# Request body

Use `api_body()` for the request body section.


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
  description="The unique identifier of the payment invoice to refund.",
  example="cpi_NB2CYngxrRNgpw6H"
) }}

{% endcall %}

{% endcall %}


Optional parameters:

| Parameter      | Purpose                                                          |
| -- | - |
| `description`  | Body-level description.                                          |
| `content_type` | Content type shown in the dropdown. Default: `application/json`. |



# Fields

Use `api_field()` for simple scalar fields.


{{ api_field(
  name="amount",
  field_type="number",
  format="float",
  requirement="optional",
  description="The amount to refund.",
  example="123.45"
) }}


Supported parameters:

| Parameter     | Purpose                                                            |
| - |  |
| `name`        | Field name.                                                        |
| `field_type`  | Field type, for example `string`, `number`, `boolean`.             |
| `format`      | Optional format, for example `uuid`, `date-time`, `enum`, `float`. |
| `requirement` | `required` or `optional`.                                          |
| `description` | Field description.                                                 |
| `default`     | Default value.                                                     |
| `example`     | Example value.                                                     |
| `enum`        | List of possible values.                                           |
| `constraints` | Validation or length constraints.                                  |

Example with enum:


{{ api_field(
  name="status",
  field_type="string",
  format="enum",
  requirement="optional",
  description="Current order status.",
  example="CREATED",
  enum=["CREATED", "IN_PROGRESS", "SUCCESS", "FAILED"]
) }}




# Objects and arrays

Use `api_object()` for nested objects.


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


Use `api_array()` for arrays.


{% call api_array(
  name="items",
  item_type="object",
  requirement="optional",
  description="List of returned items."
) %}

{{ api_field(
  name="id",
  field_type="string",
  requirement="optional",
  description="Item identifier."
) }}

{% endcall %}


Both `api_object()` and `api_array()` support `open=True`, but keep it omitted for collapsed-by-default behavior.



# Responses schema

Use `api_responses()` as the wrapper, then add each response with `api_response()`.


{% call api_responses() %}

{% call api_response(
  status=200,
  description="OK. The refund was successfully processed.",
  content_type="application/json"
) %}

{{ api_response_description("Returns the processed refund operation.") }}

{% call api_object(
  name="data",
  requirement="optional",
  description="Represents the refund operation."
) %}

{{ api_field(
  name="id",
  field_type="string",
  requirement="optional",
  description="Unique identifier of the payment invoice operation.",
  example="cpi_XLZfQth7iIFmMEer"
) }}

{% endcall %}

{% endcall %}

{% call api_response(
  status=404,
  description="Not Found. The specified payment invoice was not found.",
  content_type="application/json"
) %}

{{ api_response_description("The payment invoice could not be found.") }}

{% endcall %}

{% endcall %}




# General code examples

Use these components for guide, overview, integration-flow, or tutorial pages where you need GitBook-like code blocks that are not endpoint request/response cards.

They keep the same visual language as the API request/response code cards, but they do not show an endpoint method, response status, or right-side reference layout.

## Standalone code block

Use `api_code_block()` when there is one code example.

```
{% call api_code_block(
  title="Create test payment invoice request sample (minimum data set)",
  language="json"
) %}
{
  "data": {
    "type": "payment-invoices",
    "attributes": {
      "reference_id": "MERCHANT_PAYMENT_ID",
      "currency": "USD",
      "amount": 100.00,
      "service": "payment_card_usd_hpp",
      "test_mode": true
    }
  }
}
{% endcall %}
```

Parameters:

* `title` is optional. When present, it appears as a small caption attached to the code surface.
* `language` controls syntax highlighting and should match the code fence language you would normally use, for example `json`, `html`, `bash`, or `http`.
* Put only raw code inside the call block.

## Tabbed code examples

Use `api_code_tabs()` with nested `api_code_tab()` blocks when a page needs examples such as `Request example` and `Response example`.

```
{% call api_code_tabs() %}

{% call api_code_tab(
  label="Request example",
  title="Create payment invoice request example (minimum data set)",
  language="json",
  active=True
) %}
{
  "data": {
    "type": "payment-invoices",
    "attributes": {
      "reference_id": "MERCHANT_PAYMENT_ID",
      "currency": "USD",
      "amount": 100.00,
      "service": "payment_card_usd_hpp"
    }
  }
}
{% endcall %}

{% call api_code_tab(
  label="Response example",
  title="Create payment invoice response example",
  language="json"
) %}
{
  "data": {
    "type": "payment-invoices",
    "id": "cpi_q9VC786kWZdae5eE",
    "attributes": {
      "status": "process_pending",
      "resolution": "ok"
    }
  }
}
{% endcall %}

{% endcall %}
```

Rules:

* Add `active=True` to one tab. If none is active, the first tab is shown.
* `label` is shown in the tab bar.
* `title` is optional and appears above that tab's code block.
* Use these for documentation examples, integration snippets, HTML forms, redirect payloads, and guide pages.
* Use `api_request_code_group()` and `api_response_code_group()` instead for endpoint reference examples, especially when placing code examples on the right side of schema documentation.
* Material's code copy and line-selection buttons remain available through `content.code.copy` and `content.code.select`. Line selection is enabled by default. Normal drag-copying inside code text is preserved by the custom code-selection guard in `api-components.js`.



# Request code examples

Use `api_request_code_group()` as the wrapper and add one or more `api_code_option()` blocks inside it.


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
  -H "Content-Type: application/json"
{% endcall %}

{% endcall %}


Rules:

* One option should usually have `active=True`.
* `label` is shown in the dropdown.
* `language` controls syntax highlighting.
* Put only raw code inside `api_code_option()`.



# Response code examples

Use `api_response_code_group()` for response examples. Add one `api_code_option()` per status code.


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
    "id": "cpi_XLZfQth7iIFmMEer"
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

{% endcall %}


The dropdown shows the selected status code, while the header status badge and status text update through JavaScript.



# Two-column API reference layout

Use the API reference layout when request or response examples should sit on the right side of the schema, similar to GitBook.

On each page that uses this layout, disable the Material right-side table of contents with page metadata:

```
---
hide:
  - toc
---
```

Then place the request and response examples before the request details and add `aside=True` to both code-card groups. This stacks both code cards in the right column.

```
## Endpoint

<span class="api-method post">POST</span> `/a/orders`

{% call api_request_code_group(
  method="POST",
  path="/a/orders",
  default_label="HTTP",
  aside=True
) %}
...
{% endcall %}

{% call api_response_code_group(
  default_status="200",
  default_text="OK. Order returned successfully.",
  default_content_type="application/json",
  aside=True
) %}
...
{% endcall %}

{% call api_parameters("Headers") %}
...
{% endcall %}

{% call api_schema(
  title="Request body",
  content_type="application/json",
  description="Request body for creating an order."
) %}
...
{% endcall %}
```

Add the response schema below the request details, then add one clear marker after the two-column API area ends.

```
{% call api_responses() %}
...
{% endcall %}

<div class="api-reference-clear"></div>
```

Rules:

* Do not wrap schema macros in a Markdown-enabled layout container.
* Put request and response examples before the reusable API sections so the right column stacks from the top.
* Add `<div class="api-reference-clear"></div>` once after the paired API area.
* `api_page_link()` cards follow the same compact left-lane width on pages with right-side examples.
* The examples float to the right on wide screens and automatically return to normal full-width cards on smaller screens.



# Recommended page order

For a standard endpoint page, use this order:


# Endpoint name

Short endpoint description.

## Endpoint

<span class="api-method post">POST</span> `/payment-invoices/{id}/refund`

{% call api_request_code_group(..., aside=True) %}
...
{% endcall %}

{% call api_response_code_group(..., aside=True) %}
...
{% endcall %}

{{ api_authorizations() }}

{% call api_parameters("Path parameters") %}
...
{% endcall %}

{% call api_body(description="Request description.") %}
...
{% endcall %}

{% call api_responses() %}
...
{% endcall %}

<div class="api-reference-clear"></div>




# Common mistakes to avoid

Do not place schema macros inside `api_code_option()`. Everything inside `api_code_option()` is treated as code.

Do not leave unmatched `{% endcall %}` blocks. Each `{% call ... %}` must have one closing `{% endcall %}`.

Do not use `open=True` unless a schema object or response must be expanded when the page loads.

Do not load multiple old versions of `api-components.css`, because duplicate `.api-object__toggle`, `.api-response`, or `.api-code-card` rules can override each other.
