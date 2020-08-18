
# Centralized access control management vs. decentralized access control management

In general, access control can be performed using either capabilities or ACLs (Access Control Lists). Originally, ACLs were based on the use of identifiers. They have been extended to support Role-based Access Control (RBAC) and more generally to support Attribute-based Access Control (ABAC).

Note : a capability identifies a resource and one or more allowed operations that can be performed on that resource.

Capabilities are well suited in an enterprise environment since the permissions allowed to the personal of the enterprise can be managed from a central location, i.e. an Authorization Server (AS) of the enterprise.

On the other end, Attribute-based Access Control (ABAC) is well suited for Internet servers since the permissions allowed to the Internet users can be directly managed by the Internet server being accessed while keeping the AS ignorant of what the Internet users are doing.

Presently OAuth only supports capabilities. In the context of GNAP, Attribute-based Access Control (ABAC) should also be supported.

# "Public clients" and "confidential clients" vs. "individual clients" and "enterprise clients"

Public clients and confidential clients have been originally defined as two types of clients whether they are able or not to protect a secret. Rather than using this distinctive security property, it appears more appropriate to consider :
* individual clients, and
* enterprise clients.

An individual client requests access tokens on behalf of a User (i.e. a human person) that is using that individual client. Such a client is typically an app that runs on a device (e.g. a smart phone) or on a desktop / laptop computer. 

An enterprise client requests access tokens for the client application itself (i.e. not for a User) that is using that enterprise client. Enterprise clients are hosted by hosts managed by an enterprise.

# User access tokens vs. Application access tokens

As a consequence, a individual client will obtain "User access tokens" while an enterprise client will obtain "Application access tokens".

# User Consent managed by an AS vs. User Consent and choices managed by a RS

In OAuth, in the case of "individual clients" the User consent is managed by the AS using an "authorize endpoint". Then the authorization is passed to the token endpoint.

An individual client shall be able to support a User Interface (UI) usually composed of a display and of a mode of entry. Let us call this UI a **"User Agent"**. This means that individual clients are always associated with a User Agent, whereas this is not the case for enterprise clients.
In the case where the permissions allowed to the Internet users are directly managed at the Internet server being accessed, the User consent and choices need to be managed by the RS (i.e. instead of the AS).

At a first glance, the RS should be able to manage an "authorize endpoint" in the same way as for an AS. However, the functionalities are not identical.

When the User Consent is managed by the AS , the end result is a "yes" or "no" answer known to the AS which takes into account the consent. 
When the User Consent is managed by the User Agent and the RS, the end result is usually not simply a "yes" or "no" answer but a set of choices. That set of choices needs to be known to the individual client so that the appropriate access tokens can then be requested by the individual client. This means that an additional exchange is needed so that the RS can inform the individual client of the choices made by the User.

# The flows when access control management is decentralized at each RS

The individual client first contacts the RS and indicates which method on which object it would like to perform. Since the next step will be to invoke a User Agent, the individual client also indicates to the RS the type of User Interface to be used next, e.g. :

* a Graphical user interface (GUIs),
* a Voice-controlled interface (VUIs) or
* a Gesture-based interface (GBI).

Given the UI indicated by the individual client, the RS returns to the User Agent, using the appropriate interface the following data: 

* the identifier of the RS,
* optionally, the identifier of the service to which the RS belongs to,
* the method invoked by the client,
* the data object invoked by the client,
* a mathematical expression which is formed using some combination of AND and OR conditions and associated conditions used in that mathematical expression, where each individual condition x is expressed as : condition x = { AS identifier + set of attributes types + optional attribute type values}

Using the User Agent, the User then decides whether the set of conditions is appropriate to him or not. It is important to notice that this is not simply a "yes" or "no" answer, but a set of proposed choices where the User decides which ones are appropriate.

Since the choices are made using the User Agent, the individual client application then needs to be informed by the RS of the selection that has been made by the User, so that the individual client application can then know which ASs to contact and which attributes (and possibly which attribute values) to ask for.

Note: A similar approach can be used when capabilities are being used and when the RS trusts more than one AS. The associated conditions used in the previously mentioned mathematical expression formed using some combination of AND and OR conditions, become: 
condition x = { AS identifier + method + data object }

Then after, an individual client will present to a RS in one or more access tokens some attributes managed by one or more AS and at the same time the individual client will indicate to the RS which method it wants to use on which object. When there is a match, the method will be granted.

# Big Brother vs. privacy

Capabilities are well suited in an enterprise environment since the permissions allowed to the personal of the enterprise can be managed from a central location. Within an enterprise environment, privacy is not a major issue.

The problem is that capabilities have also been used with Internet servers that have no relationships with the enterprise or with servers outside of an enterprise environment that are managed by the same organization that is managing the AS.
 
Since this solution is easy to be used for these servers, users have been "invited" to take advantage of that ease of use and to use services supported by the same organization as the one managing the AS ... while forgetting that Big Brother was indeed present.

With Internet servers, it is possible to enjoy of some privacy properties: it is possible to prevent the AS to know where the access tokens it issues will be used and also, using Attribute-based Access Control (ABAC), to prevent the AS to know which method on which object will be used by the individual client application.

Note: How to conceal the true identifier of a RS while still targeting an access token has been explained on the mailing list.

# Terminology

Several terms have been introduced and used and hereafter is a summary of their definitions:

* User : human person
* individual client : application that requests access tokens on behalf of a User
* User Agent : User Interface associated with an individual client that manages the User Consent and choices
* enterprise client: application that requests access tokens on behalf of the application
* attribute: characteristic of a User or of an Application
* capability: pair of elements granted by an AS that indicates which method is allowed on which data object
* Attribute-based Access Control (ABAC): access control scheme based on a policy that uses one or more attributes to grant or to deny an operation
* User access token: access token that contains attributes related to the User or /and capabilities granted to the User
* application access token: access token that contains attributes related to the application or /and capabilities granted to an enterprise client application
