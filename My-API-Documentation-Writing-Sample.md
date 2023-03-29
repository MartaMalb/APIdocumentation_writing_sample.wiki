This is the technical writing portfolio of Marta Malberti. 

# Samples Stripe API documentation
## Introduction
 -> What is Stripe; what's this API about; Uses of this API (financial services - finance management of online stores)
## How to connect to Stripe API
... To connect to the Stripe API, use the https://api.stripe.com base URL. 
You also need to register for an account on stripe.com, to be able to get full access to resources.

## How to authenticate to the Stripe API
go there.. do this step.. obtain the API key
Stripe API supports the following types of authentication methods:
- bearer token
- basic auth
- digest auth
- AWS signature
I can give an example how the bearer token looks like. 
Authorization: Bearer sk_test_51MqxLpD7kiJ8JkHzhi1ThvoidKrnpDMcXKks8NiaxMFa6JKpu1i21hofhffRHhEWAND39ZGqJZYWrX6CLuwQro5000fSrw8zGi" instead of -u sk_test_51MqxLpD7kiJ8JkHzhi1ThvoidKrnpDMcXKks8NiaxMFa6JKpu1i21hofhffRHhEWAND39ZGqJZYWrX6CLuwQro5000fSrw8zGi.

## Requests and Responses of the Stripe API
what are the requests you can use
what can you expect as responses

## Functionality 
what you can do using this Stripe API?

As a developer, you can use the Stripe API to: 
- check balance and transactions on a credit card
- manage and solve disputes 
- manage refunds
- set up payment methods

The goal of this document is to describe one of the available functionalities, with the intent of building a bigger portfolio in the future.

### Balance

Use the 'Balance' functionality to find out the remaining balance available on a credit card.
`GET `operation is possible only for this request. 
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses

If the operation is successful, the standard return response code is 

- Response Code `200: OK`

`{ "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "gbp",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

- If the response is unsuccessful, the standard report code is:

Response Code: `400 Bad Request`

`{
    "error": {
        "message": "This property cannot be expanded (<string>).",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_zkiDHpJTEPqqyv?t=1680101633",
        "type": "invalid_request_error"
    }
}`
### Parameters

Here is a sample list of parameters that can be applied to the Balance functionality

`parameter1 `- this is when you should use it: specify if the parameter is optional or mandatory if there are prefixed values and enter an example
