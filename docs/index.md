# Sensus API Documentation

The Sensus API allows merchants to integrate with Sensus payment flows and manage payment operations programmatically.

This documentation currently covers the main gate payin and gate payout flows, order retrieval, webhook notifications, request signing, and balance retrieval.

!!! note "Documentation scope"
    Additional endpoints, examples, and operational details will be added as the API documentation expands.

## Overview

Sensus provides API endpoints for creating payment orders, submitting additional payment data when required, retrieving order information, receiving final order status notifications, and checking balance data.

The API is designed for merchant-side integrations where payment operations are initiated and tracked from the merchant system.

## Integration Flow

A typical integration flow consists of the following steps:

1. Authenticate API requests using `X-Merchant-Id` and `X-Signature`.
2. Create a gate payin or gate payout order.
3. For host-to-host card payin integrations, submit card data for the created order.
4. Retrieve order details when needed by ID, reference ID, or filtered list.
5. Receive final order status notifications through webhooks.
6. Reconcile available funds using the Balances endpoint.

## Authentication

Most API requests require the following headers:

- `X-Merchant-Id` identifies the merchant context.
- `X-Signature` contains the request signature generated from the raw request body.

For endpoints that use an empty JSON object as the request body, the signature is generated from `{}`.

{{ api_page_link(
  title="Request Signature Authentication",
  href="authentication/",
  icon="authentication",
  description="Learn how to generate and verify request signatures."
) }}

## Gate Payin Orders

Gate payin endpoints are used to create and track incoming payment orders.

For host-to-host card integrations, the merchant first creates a gate payin order and then submits card data for the created order.

{{ api_page_link(
  title="Create Gate Payin Order",
  href="gate-payin/create-gate-payin-order/",
  icon="payment-gateway",
  description="Create an incoming gate payin order."
) }}

{{ api_page_link(
  title="Submit Gate Payin Card Data",
  href="gate-payin/submit-gate-payin-card-data/",
  icon="card",
  description="Submit card data for host-to-host payin processing."
) }}

{{ api_page_link(
  title="Gate Payin Order Retrieval",
  href="gate-payin/get-gate-payin-order/",
  icon="payment-gateway",
  description="Retrieve payin orders by ID, reference ID, or filtered list."
) }}

## Gate Payout Orders

Gate payout endpoints are used to create outgoing payment orders from a gate balance to an external destination account.

After a gate payout order is created, the merchant can retrieve its state by Sensus order ID, by merchant reference ID, or through a filtered paginated list.

{{ api_page_link(
  title="Create Gate Payout Order",
  href="gate-payout/create-gate-payout-order/",
  icon="payout-gateway",
  description="Create an outgoing gate payout order."
) }}

{{ api_page_link(
  title="Gate Payout Order Retrieval",
  href="gate-payout/get-gate-payout-order/",
  icon="payout-gateway",
  description="Retrieve payout orders by ID, reference ID, or filtered list."
) }}

## Webhooks and Balances

Sensus sends webhook notifications when a gate payin or gate payout order reaches a final status.

Final statuses currently include `SUCCESS`, `FAILED`, and `CLOSED`.

Webhook requests are sent as `POST` requests with an `application/json` payload and an `X-Signature` header. The merchant webhook endpoint should return any `2xx` HTTP status to confirm successful delivery.

The Balances endpoint returns merchant balance data grouped by currency, including wallet-level balance data and gate-level balance information.

{{ api_page_link(
  title="Webhooks",
  href="webhooks/",
  icon="webhook",
  description="Review webhook payloads, headers, and delivery expectations."
) }}

{{ api_page_link(
  title="Balances",
  href="balances/",
  icon="wallet",
  description="Retrieve wallet-level and gate-level balance information."
) }}
