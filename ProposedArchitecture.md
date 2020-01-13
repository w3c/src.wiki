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

### Identification of Multiplexing Payment Handlers

* Multiplexing functionality will be managed by SRC system owners via a second payment method identifier. For example:
  * https://www.visa.com/src (the main PMI)
  * https://www.visa.com/src-multi
* The payment method manifest of "src-multi" authorizes multiplexing payment handlers for that SRC system. Multiple SRC systems may wish to reference a common multiplexing payment handler. 
* The industry may wish to establish a naming convention for these URL pairs, but this is not required.

# User Journeys

## New user

In this scenario, the user has no SRC identity and no previously installed payment handlers.

* The merchant uses hasEnrolledInstrument to determine that the user does not yet have payment handlers with enrolled cards. The merchant calls Payment Request with one (or more) multiplexing PMI.

  NOTE: If the browser detects the same payment handler can be used for multiple PMIs, the browser should only show that payment handler for just-in-time installation ONCE.

* The user selects the multiplexing payment handler, which enables the user to either provide an SRC identity or enter a PAN.

* The user does not yet have an SRC identity, so the user enters a PAN. (Note the previously discussed assumption that it is possible to map from PAN to SRC system.)

* The payment handler redirects the user to the corresponding SRC system to create an SRC identity and enroll the card. While the user is visiting the service, the service installs a payment handler for that SRC system. The payment handler knows the user's SRC identity.

* The user consents to pay with that card; the reponse is returned to the multiplexer payment handler, who returns it to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

## User with SRC identity but no payment handlers installed

In this scenario, the user has an SRC identity but no previously installed payment handlers.

* The merchant uses hasEnrolledInstrument to determine that the user does not yet have payment handlers with enrolled cards. The merchant calls Payment Request with one (or more) multiplexing PMI.

* The user selects the multiplexing payment handler, which enables the user to either provide an SRC identity or enter a PAN.

* The user enters the SRC identity. Note that the multiplexing payment handler might know an SRC identity following the "new user" flow and can provide it to the user as a hint.

* The payment handler authenticates the user for that SRC identity. The payment handler shares authentication results with the SRC systems in a request to each system for enrolled card metadata.

* The multiplexing payment handler displays enrolled cards.

* The user selects one to pay.

* The multiplexing payment handler redirects the user to the corresponding SRC system which installs a payment handler for that SRC system. The service returns payment credentials to the multiplexer payment handler, who returns it to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

## User with one payment handler installed

In this scenario, the user has a previously installed payment handler. This implies that the user already has an SRC identity. 

* The merchant uses hasEnrolledInstrument to determine that the user has enrolled a card in a particular SRC system. The merchant calls Payment Request with the corresponding PMI.

* Because there is only one payment handler installed for this PMI, the browser jumps into it.

* If necessary, the payment handler authenticates the user.

* The payment handler displays enrolled card metadata from any SRC system it interacts with, using the user's identifier. The user selects a card to pay.

* The payment handler fetches payment credentials and returns them to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

Notes:

* The merchant can also include multiplexing PMIs to ensure the user can add a new card.

## User with more than one payment handler installed

In this scenario, the user has more than one previously installed payment handler.  This implies that the user already has an SRC identity.

* The merchant uses hasEnrolledInstrument to determine that the user has enrolled a card in a multiple SRC systems. The merchant calls Payment Request with the corresponding PMIs.

* If the user has previously selected a "preferred payment handler," the browser jumps into it.

* Otherwise, the browser may show a likely payment handler (e.g., based on the frecency algorithm) as well as the option to see other payment handlers. In this case, when the user chooses a payment handler, the user has the option of making it the preferred payment handler. The user can change tthis preference in the browser's usual UX (as users do today with search engine preferences).

* Once in the payment handler, the behavior is the same as the previous user journey.

# Obligations Implied by this Proposal

## SRC system owners

* Minting 2 payment method identifiers
* Maintaining 2 payment method manifests (one for SRC, one for multiplexing)

## Payment handler distributors

* Ability to interact with one or more SRC systems
* Conformance to standardized data model (defined by EMVCo and represented in the payment method specification)

## Browser makers

* Just in time install (supported in Chromium). Note, however, that there is an expectation that the browser will not display the same payment handler twice if it is named in two different payment method manifests. The browser should only show each payment handler (for JIT installation) one time.
* Skip the sheet (supported in Chromium). 
* hasEnrolledInstrument (supported in Chromium and Webkit, but not yet in interoperable fashion)
* User-configurable "preferred payment handler"

## Registry Maintainer

* Although it is not strictly speaking necessary, it may benefit the community if an entity such as EMVCo or W3C maintains a list of payment method identifiers for SRC systems.
** Note: We could simplify life by extending the payment method manifest semantics to allow inclusion.
