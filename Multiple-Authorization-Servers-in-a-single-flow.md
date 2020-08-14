I've seen quite a few examples of where multiple OAuth 2.0 flows are joined together. In essence the same application plays the role of an AS and a Client.

Here are 4 examples:

### Step up Authentication

Client -> AS1: The user wants to perform a privileged action
AS1: Authenticates the user, decides that a higher level of assurance is needed for the action
AS1 -> AS2: Please verify user Y to LoA X
AS2: Authenticates the user
AS2 -> AS1: Identity token
AS1 -> Client: Access Token

In the above example AS2 may be a Mobile Network Operator that can provide a higher level of assurance.

### Aggregation of multiple AS flows

Client -> AS1: The user wants to connect to a bank
AS1 -> User: Which bank do you want to connect to?
User -> AS1: Bank X
AS1 -> AS-BankX: The user wants to grant access to their accounts
AS-BankX: Authenticates the user and gains consent
AS-BankX -> AS1: Bank X Access token
AS1 -> Client: AS1 Access token
Client -> RS1: GET /accounts
RS1: -> RS-BankX GET /accounts
RS-BankX -> RS1: accounts data
RS1 -> Client: accounts data

### Aggregated Claims (OpenID Connect Core)

Further information is here: https://openid.net/specs/openid-connect-core-1_0.html#AggregatedDistributedClaims
Example ID Token: 

```
  {
   "name": "Jane Doe",
   "given_name": "Jane",
   "family_name": "Doe",
   "birthdate": "0000-03-22",
   "eye_color": "blue",
   "email": "janedoe@example.com",
   "_claim_names": {
     "address": "src1",
     "phone_number": "src1"
   },
   "_claim_sources": {
     "src1": {"JWT": "jwt_header.jwt_part2.jwt_part3"}
   }
  }
```

### Distributed Claims  (OpenID Connect Core)

Further information is here: https://openid.net/specs/openid-connect-core-1_0.html#AggregatedDistributedClaims
Example ID Token: 

```
{
   "name": "Jane Doe",
   "given_name": "Jane",
   "family_name": "Doe",
   "email": "janedoe@example.com",
   "birthdate": "0000-03-22",
   "eye_color": "blue",
   "_claim_names": {
     "payment_info": "src1",
     "shipping_address": "src1",
     "credit_score": "src2"
    },
   "_claim_sources": {
     "src1": {"endpoint":
                "https://bank.example.com/claim_source"},
     "src2": {"endpoint":
                "https://creditagency.example.com/claims_here",
              "access_token": "ksj3n283dke"}
   }
  }
```