# Level 1

Focus: HTTP Message Signatures

GNAP Client sign an HTTP request with `rsa-pss-sha512` algorithm (and RSA key), signature validates at GNAP AS

Resources:

* https://httpsig.org (Validate your signature here)

# Level 2

Focus: Grants

GNAP client successfully starts a grant request at GNAP AS

Resources:

* https://gnap-as.herokuapp.com (Sample AS you can use to start a grant request at)

# Level 3

Focus: Interaction

GNAP AS and Client support redirect start and redirect finish methods

# Level 4

Focus: Tokens

GNAP Client successfully receives access token

# Level 5

Focus: RS

GNAP Client uses token at GNAP RS


# Resources

* [Implementations and Libraries](https://github.com/ietf-wg-gnap/general/wiki/Implementations-and-Libraries)
* [Current GNAP Draft](https://www.ietf.org/archive/id/draft-ietf-gnap-core-protocol-09.html)