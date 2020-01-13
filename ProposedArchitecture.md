This is a proposed architecture for SRC through Payment Request API based on discussion of [UX assumptions and requirements](https://github.com/w3c/src/wiki/UX-Assumptions-and-Requirements) and [SRC flows](https://www.w3.org/2018/12/src-prapi/). Questions? Ian Jacobs

Status: This document does not reflect consensus; it is for discussion.

# Identification

* There will be one payment method identifier per SRC system.
* Each SRC system owner will publish a payment method manifest to authorize payment handlers for their SRC system.
* Merchants will use PMIs for the SRC systems (card networks) they accept.

# Payment Handler functionality

There are two types of payment handlers.

## SRC payment handlers

A payment handler for an SRC system is able to enroll a card in that system, to fetch and display card metadata for that system, and request payment credentials for a selected card from that system. A payment handler may --but is not required to-- provide these capabilities for more than one SRC system. SRC system payment handlers will conform to a common request/response data model (defined in the payment method specification).

## Multiplexing payment handlers

These payment handlers redirect the user to an SRC payment handler based either on the user entering a PAN or the user providing an SRC identifier. 

# User Journeys

## New user

In this scenario, the user has no SRC identity and no previously installed payment handlers.

* The merchant uses one or more SRC payment method identifier. Each corresponding payment method manifest specifies a multiplexing payment handler as the default. 

* The browser displays all of the default payment handlers for just-in-time installation. **Note:** If the browser detects the same payment handler can be used for multiple PMIs, the browser should only display that payment handler "one time" (not multiple instances of the same thing) for just-in-time installation.

* The user selects the multiplexing payment handler, which enables the user to either provide an SRC identity or enter a PAN.

* The user does not yet have an SRC identity, so the user enters a PAN. (Note the previously discussed assumption that it is possible to map from PAN to SRC system.)

* The payment handler redirects the user to the corresponding SRC system to create an SRC identity and enroll the card. While the user is visiting the service, the service installs a payment handler for that SRC system. The payment handler knows the user's SRC identity.

* The user consents to pay with that card; the response is returned to the multiplexer payment handler, who returns it to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

## User with SRC identity but no payment handlers installed

In this scenario, the user has an SRC identity but no previously installed payment handlers.

* The flow is the same as before to the point where the user selects the multiplexing payment handler.

* The user enters the SRC identity. Note that the multiplexing payment handler might know an SRC identity following the "new user" flow and can provide it to the user as a hint.

* The payment handler authenticates the user for that SRC identity. The payment handler shares authentication results with the SRC systems in a request to each system for enrolled card metadata.

* The multiplexing payment handler displays enrolled cards.

* The user selects one to pay.

* The multiplexing payment handler redirects the user to the corresponding SRC system which installs a payment handler for that SRC system. The service returns payment credentials to the multiplexer payment handler, who returns it to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

## User with one payment handler installed

In this scenario, the user has a previously installed payment handler. This implies that the user already has an SRC identity. 

* The merchant uses one or more SRC payment method identifier.

* Browser behavior here can vary:
** If the user has identified the installed payment handler as the "preferred payment handler", the browser skips the sheet and jumps into the preferred payment handler. 
** Otherwise, the browser can display the installed payment handler and UX for the user to choose "other payment handlers" including the multiplexing payment handler(s).
** Otherwise the browser can display all available payment handlers and the user chooses one.

* Once the payment handler is running, the payment handler (optionally) authenticates the user.

* The payment handler displays enrolled card metadata from any SRC system it interacts with, using the user's identifier. The user selects a card to pay.

* The payment handler fetches payment credentials and returns them to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

NOTE:

* Each time the user selects a payment handler, the browser can give the user the option of making it the preferred payment handler. The user can change this preference at any time in the browser's usual UX (as users do today with search engine preferences).

## User with more than one payment handler installed

In this scenario, the user has more than one previously installed payment handler.  This implies that the user already has an SRC identity. The flow is the same as the previous scenario and relies on "preferred payment handler" functionality to avoid wallet selection.

# Obligations Implied by this Proposal

## SRC system owners

* Maintaining a payment method manifest including reference to a default multiplexing payment handler

## Payment handler distributors

* Ability to interact with one or more SRC systems
* Conformance to standardized data model (defined by EMVCo and represented in the payment method specification)

## Browser makers

* Just in time install (supported in Chromium). Note, however, that there is an expectation that the browser will not display the same payment handler twice if it is named in two different payment method manifests. The browser should only show each payment handler (for JIT installation) one time.
* Skip the sheet (supported in Chromium). 
* User-configurable "preferred payment handler"

## Registry Maintainer

* Although it is not strictly speaking necessary, it may benefit the community if an entity such as EMVCo or W3C maintains a list of payment method identifiers for SRC systems.
** Note: We could simplify life by extending the payment method manifest semantics to allow inclusion.
