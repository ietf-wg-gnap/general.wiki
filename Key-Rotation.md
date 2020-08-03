A client should be able to programmatically rotate the key that it is known by at the AS without losing continuity with the AS.

This could be a matter of a client pushing an update and signing the payload appropriately:

`sign(newKey, sign(oldKey, newKey-as-payload))`

Assuming the client is using newKey to sign the actual request, this could be simplified to having a means for the client to sign the new key material with the old key as the payload of the request for changing keys.