The client makes a request to the AS, but the AS determines that the request spans multiple trust zones that require different access tokens. To fulfill the request, the AS will need to issue more than one access token to the client. 

Issues: the client would need to be prepared to receive more access tokens than it explicitly asked for, and it would need to know what to do with each token that it received.

This shouldn't be an extra burden on clients that aren't able to deal with split access tokens.

Probably related to [[Directed Access Tokens]] and [[Resource Discovery]].