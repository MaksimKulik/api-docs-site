# Gate Payout Order Retrieval

Gate payout orders can be retrieved using different request modes.

Two endpoint paths are used:

<span class="api-method post">POST</span> `/a/gate-payout-orders`

<span class="api-method post">POST</span> `/a/gate-payout-orders/list`

Use `/a/gate-payout-orders` when retrieving orders by `id` or `reference_id`.
Use `/a/gate-payout-orders/list` when retrieving a filtered and paginated list of orders.

<!-- ===================== OVERVIEW ===================== -->

## Overview

Use this group of endpoints to retrieve existing gate payout orders from the merchant context.

Gate payout orders can be retrieved in three ways:

| Retrieval mode             | Endpoint path                | Query parameter        | Request body  | Response structure                             |
| -------------------------- | ---------------------------- | ---------------------- | ------------- | ---------------------------------------------- |
| Get order by ID            | `/a/gate-payout-orders`      | `id`                   | `{}`          | Single gate payout order object                |
| Get orders by reference ID | `/a/gate-payout-orders`      | `reference_id`         | `{}`          | Array of gate payout order objects             |
| List gate payout orders    | `/a/gate-payout-orders/list` | `page`, `size`, `sort` | Filter object | Paginated response object with `content` array |

<!-- ===================== RETRIEVAL MODES ===================== -->

## Retrieval Modes

### Get Order by ID

Use this mode to retrieve one specific gate payout order by its Sensus order identifier.

```http
POST /a/gate-payout-orders?id=3fa85f64-5717-4562-b3fc-2c963f66afa6
```

The request body must be an empty JSON object:

```json
{}
```

The `X-Signature` value must be generated from this empty JSON object.

{{ api_page_link(
title="Get Order by ID",
href="../get-gate-payout-order-by-id/",
icon="payout-gateway"
) }}

### Get Orders by Reference ID

Use this mode to retrieve gate payout orders by the merchant-side order reference identifier.

```http
POST /a/gate-payout-orders?reference_id=string
```

The request body must be an empty JSON object:

```json
{}
```

The `X-Signature` value must be generated from this empty JSON object.

{{ api_page_link(
title="Get Orders by Reference ID",
href="../get-gate-payout-order-by-reference/",
icon="payout-gateway"
) }}

### List Gate Payout Orders

Use this mode to retrieve a paginated list of gate payout orders by filter criteria.

```http
POST /a/gate-payout-orders/list?page=1&size=10&sort=createDate,asc
```

This mode uses pagination query parameters and a request body with filter parameters.

The request body can include filters such as order ID, group ID, reference ID, creation date range, update date range, statuses, accounts, and currencies.

The response is a paginated object. The returned orders are included in the `content` array.

{{ api_page_link(
title="List Gate Payout Orders",
href="../get-list-of-gate-payout-orders/",
icon="payout-gateway"
) }}

<!-- ===================== AUTHENTICATION ===================== -->

## Authentication

All retrieval modes require the following request headers:

| Header          | Description                                                                        |
| --------------- | ---------------------------------------------------------------------------------- |
| `X-Merchant-Id` | Identifies the merchant context for the request.                                   |
| `X-Signature`   | Request signature generated from the raw request body using the shared secret key. |

For retrieval by `id` or `reference_id`, the request body is `{}`. Therefore, the signature is generated from `{}`.

For the filtered list mode, the signature is generated from the filter request body.

For signature generation rules, see [Request Signature Authentication](../../authentication/).

<!-- ===================== RESPONSE STRUCTURES ===================== -->

## Response Structures

### Single order object

Returned when the request includes the `id` query parameter.

This response contains one gate payout order object.

### Array of order objects

Returned when the request includes the `reference_id` query parameter.

This response contains an array of gate payout order objects.

### Paginated object

Returned when the request uses the list endpoint with pagination query parameters and a filter request body.

This response contains pagination metadata and a `content` array with gate payout order objects for the current page.
