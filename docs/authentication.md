# Request Signature Authentication

To ensure request integrity and authenticity, each request must include the `X-Signature` header.

The signature is generated from the raw request body and the shared secret key.

## Signature Generation

The signature is calculated using the following steps:

1. Take the raw request body as a string.
2. Generate an HMAC using the SHA-512 algorithm and the shared secret key.
3. Encode the resulting hash using Base64.
4. Send the generated value in the `X-Signature` HTTP header.

## Formula

{% call api_code_block(language="text") %}
signature = Base64(HMAC_SHA512(requestBody, secretKey))
{% endcall %}

## Example

### Request body

{% call api_code_block(language="json") %}
{
  "orderId": "12345",
  "amount": 100.00,
  "currency": "USD"
}
{% endcall %}

### Secret key

{% call api_code_block(language="text") %}
secretKey
{% endcall %}

### Generated header

{% call api_code_block(language="http") %}
X-Signature: <generated-signature>
{% endcall %}

## Postman Example

Use the following script in Postman to generate the `X-Signature` header before sending the request.

{% call api_code_block(language="javascript") %}
const secret = "secretKey";
const body = pm.request.body.raw;

const signature = CryptoJS
    .HmacSHA512(body, secret)
    .toString(CryptoJS.enc.Base64);

pm.request.headers.upsert({
    key: "X-Signature",
    value: signature
});
{% endcall %}
