Table of Contents

1. ## #overview
2. ## #getting-started
3. ## #api-endpoints
4. ## #token-management
5. ## #debit-requests
6. ## #debit-requests
6. ## #error-handling
7. ## #best-practices
8. ## #troubleshooting
9. ## #faq

### **Overview**

MoMo OpenAPI Sandbox is a testing environment for developers to explore MoMo's OpenAPI capabilities. This wiki provides documentation, code samples, and best practices for integrating MoMo OpenAPI into your applications.

### Getting Started

Prerequisites

- MoMo developer account
- API credentials (client ID and client secret)

### Setup

1. Clone the GitHub repository: (link unavailable)
2. Install required dependencies: pip install -r requirements.txt
3. Configure API credentials: client_id and client_secret

### API Endpoints

#### Token Endpoint

- URL: /v1/token
- Method: POST
- Parameters: grant_type, client_id, client_secret

#### Debit Endpoint

- URL: /v1/debit
- Method: POST
- Parameters: amount, currency, external_id, payer_party_id

#### Token Management

#### Token Generation

- Use client_id and client_secret to generate token
- Token expires in 1 hour

Token Refresh

- Use refresh_token to obtain new token

#### Debit Requests

#### Request Parameters

- amount: integer
- currency: string
- external_id: string
- payer_party_id: string

#### Error Handling

- Catch specific exceptions: requests.exceptions.RequestException

#### Best Practices

#### API Rate Limiting

- Handle API rate limits

#### API Response Validation

- Validate API responses

#### Troubleshooting

#### Common Issues

- Token expiration
- Invalid API credentials

#### Solutions

- Refresh token
- Verify API credentials

#### FAQ

Q: How do I obtain API credentials?

A: Contact MoMo support to obtain API credentials.

Q: How long does the token expire?

A: 1 hour

4. Something else.Welcome to the MoMoOpenAPI_SandBox wiki!
