# Sample Stripe Api Documentation Writing
## Introduction
Stripe's APIs enable you to seamlessly integrate payments, subscriptions, billing, and more into your applications. The framework for our API is RESTful, having URLs, form-encoded request bodies, JSON-encoded responses, and standard HTTP response codes, authentication and verbs.

Requests can be carried out in test or live mode in the Stripe Api. Test mode doesn't interact with the banking network. The Api key you use to authenticate your request determines whether the request is live mode or test mode.

You can work on only one object per request.

## How to connect to the stripe APi

Ensure you're registered to an account on Stripe.com. After this, you can connect to the stripe Api using base URL (https://api.stripe.com/)

## How to Authenticate the Stripe Api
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

As a developer using the Stripe API, here are a list of request and repsonses you can access;

### Balance: You can retrieve information about your Stripe account balance.

#### Requests

`GET` operation is possible for this request. The Endpoint for this operation is: 
`{{baseUrl}}/v1/balance`

#### Responses
Response code: `200 OK`

`{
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

### Balance Transactions: Represent individual transactions that contribute to your balance.

#### Request
`GET` operation is possible for this request. The Endpoint for this operation is:
`{{baseUrl}}/v1/balance_transactions`

#### Response

Charges: Represent individual payments made by customers.

`GET` operation is possible for this request. The Endpoint for this operation is:
`{{baseUrl}}/v1/balance_transactions`

Customers: Store information about your customers for recurring billing or future payments.
Payment Intents: Track the entire payment process, from initial authorization to final capture.
Payment Methods: Represent customer payment instruments like credit cards, bank accounts, etc.
Refunds: Manage refunds for payments made through Stripe.
Sources: Represent a variety of payment methods that can be charged or attached to customers.
Balance: Retrieve information about your Stripe account balance.
Balance Transactions: Represent individual transactions that contribute to your balance.
Disputes: Manage chargebacks and disputes initiated by customers.



