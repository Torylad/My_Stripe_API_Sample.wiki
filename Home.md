# Sample Stripe Api Documentation Writing
## Introduction
Stripe's APIs enable you to seamlessly integrate payments, subscriptions, billing, and more into your applications. The framework for our API is RESTful, having URLs, form-encoded request bodies, JSON-encoded responses, and standard HTTP response codes, authentication, and verbs.

Requests can be carried out in test or live mode in the Stripe API. Test mode doesn't interact with the banking network. The API key you use to authenticate your request determines whether the request is live mode or test mode.

You can work on only one object per request.

The Stripe API differs for every account as we release new [versions](https://docs.stripe.com/api/versioning) and tailor functionality.

## How to connect to the stripe API

Ensure you're registered to an account on Stripe.com. After this, you can connect to the stripe API using base URL (https://api.stripe.com/)

## How to Authenticate the Stripe API
After registering with Postman, locate the small search bar on the topmost part of the page and type "Stripe Developer." A new space will appear. 

To get started, fork the collection from Stripe's public workspace within Postman. Forking creates a copy of the collection and enables you to perform changes without affecting the original.

On the left hand side of the space, locate "Environment." Then find the "+" icon on the top of the space to create a new environment. A field will immediately appear. You can name the new environment.

To fill in this field, open another browsing page and log in to your stripe account. Locate the search bar and type "API keys." Click reveal test keys and copy the secret key. 

Enter your Postman workspace and begin to input the fields. For the "variable", input "Secret_key." And for the "current value," paste the secret key you copied from Stripe's website. Then save.

Once again, on the left hand side of the space, click "collection" and select the forked Api. Select "Authorization" from the space that appears. "Auth Type" select "bearer token" from the list of options, and for the Token, input two curl brackets ({{). Select the option for "secret key" that will appear among the list of options. 

There are different Authentication types for the Stripe API, Bearer token is the most commonly used. This bearer token looks like this. "Authorization: Bearer sk_test_51PpGZ6JfddYGIw9tNolHYNM1WmsRvxqegPB7X3HJTpEXiv74yFXTad5Z2r25lbsfFuEdUfhKaP4B3ua5f6AJ2LqB00jw5Mb6d3"

## Requests and Responses
Stripe API requests are sent to specific URLs that represent resources (e.g., https://api.stripe.com/v1/charges to create a charge). 

Stripe uses standard HTTP status codes to indicate the responses (e.g., 200 OK for success, 400 Bad Request for errors).

## Functionality

Stripe API uses standard HTTP methods (GET, POST, PUT, DELETE) to interact with resources.

As a developer using the Stripe API, here is a list of requests and responses you can access;

### Balance

 You can retrieve information about your Stripe account balance.

#### Request

`GET` operation is possible for this request! The Endpoint for this operation is: 
`{{baseUrl}}/v1/balance`


#### Response
Response code: `200 OK`


``{
  
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`


#### Parameter

`expand[]` is primarily used when you need more detailed information about specific aspects of your balance than what's provided in the default response. For example, to expand or get a breakdown of the available balance by source types;

`GET https://api.stripe.com/v1/balance?expand[]=available[0].source_types`

The response for this parameter will look like this.

 Response code: `200 OK`
{
  "object": "balance",
  "available": [
    {
      "amount": 10000, // Available balance in cents (e.g., $100.00)
      "currency": "usd",
      "source_types": { // Expanded object
        "card": 8000, 
        "bank_account": 2000
      }
    }
  ],
  "pending": [
    // ... (other pending balance objects)
  ]
}


### Balance Transactions

Represent individual transactions that contribute to your balance.

#### Request

`GET` operation is possible for this request! The Endpoint for this operation is:
`{{baseUrl}}/v1/balance_transactions`

#### Response

Response code: `200 OK`


`{
  
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/balance_transactions"
}`

### Charges

Represent individual payments made by customers.

#### Retrieve a charge

#### Request 

`GET` operation is possible for this request! The Endpoint for this operation is:
`{{baseUrl}}/v1/balance_transactions`

#### Response

Response code: `200 OK`

`{
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/charges"
}`

#### Create a Charge

#### Request

`POST`operation is also possible for this request!The Endpoint for this operation is:

`{{baseUrl}}/v1/charges`

#### Response

Response code: `200 OK`





## Error Responses

### 404 Not Found

This error indicates that the requested resource could not be found.

The response may look like this;

`{

  "error": {
    "type": "invalid_request_error",
    "message": "No such balance_transaction: ch_invalid_id",
    // ... other error details
  }
}`

### 401 Unauthorized

This error indicates invalid or missing API key in the request header.

The response may look like this;

`{

  "error": {
    "message": "Invalid API Key provided: sk_test_********************0abc", 
    "type": "invalid_request_error"
  }
}`

### 402 Request Failed

This error indicates the request was processed, but the underlying action failed (e.g., card declined due to insufficient funds).

The response may look like this;

`{
  "error": {
    "code": "card_declined",
    "decline_code": "insufficient_funds",
    "message": "Your card has insufficient funds.",
    "type": "card_error"
  }
}`

### 403 Forbidden

This response indicates the API key lacks the necessary permissions to perform the requested action.

The response may look like this;

`{
  "error": {
    "message": "The provided key 'rk_test_...' does not have access to this endpoint.",
    "type": "invalid_request_error"
  }
}`


### 409 Conflict

The request conflicts with another recent request, often due to using the same idempotency key.

The response may look like this;

`{

  "error": {
    "message": "Idempotency key conflict. This request was already processed with the same idempotency key.",
    "type": "idempotency_error"
  }
}`


### 429 Too Many Requests

You're sending requests too frequently, exceeding the API rate limits.

The response may look like this;

`{

  "error": {
    "message": "Too many requests.",
    "type": "rate_limit_error"
  }
}`


### 500 502 503 504 Server Errors

Unexpected issues on Stripe's servers (rare).

The response may look like this;

`{

  "error": {
    "message": "An unexpected error occurred",
    "type": "api_error"
  }
}`







Customers: Store information about your customers for recurring billing or future payments.
Payment Intents: Track the entire payment process, from initial authorization to final capture.
Payment Methods: Represent customer payment instruments like credit cards, bank accounts, etc.
Refunds: Manage refunds for payments made through Stripe.
Sources: Represent a variety of payment methods that can be charged or attached to customers.

Disputes: Manage chargebacks and disputes initiated by customers.



