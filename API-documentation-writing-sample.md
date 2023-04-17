This is a technical writing portfolio.

# Sample Stripe API documentation

## Introduction

* What's Stripe
* Overview of Stripe's API
* Stripe's API use cases

## How to use Stripe API

1. Open an account on stripe.com to get proper access rights.
2. Connet the https://api.stripe.com base URL.

## How to authenticate to Stripe API

1. Navigate to ...
2. Obtain your API key.

Stripe API supports the following modes of authentication:

* x
* y
* z

## Stripe API's requests and responses

* In requests, use...
* In response, expect...

## Functionality

As a developer, you can use Stripe API for the following purposes:

* Checking a balance
* ...

### Balance

Use this resource to check the amount of money available on your credit card.

#### Request

* HTTP method: `GET`
* Endpoint: `{{baseUrl}}/v1/balance`

#### Response

Responses return standard codes.

Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "pln",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "pln",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

Code `400: Bad Request`

#### Parameters

* Param 1
  * Use for...
  * Required/ optional
  * Default
  * Min/max
  * Allowed values (enums)
  * Examples