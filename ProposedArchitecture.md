This is a proposed architecture for SRC through Payment Request API based on discussion of [UX assumptions and requirements](https://github.com/w3c/src/wiki/UX-Assumptions-and-Requirements) and [SRC flows](https://www.w3.org/2018/12/src-prapi/). Questions? Ian Jacobs

Status: This document does not reflect consensus; it is for discussion.

Note: This document does not focus on the [SRC data model](https://github.com/w3c/src/wiki).

# Identification

* There will be one payment method identifier per SRC system.
* There will be one payment method identifier for the SRC multiplexing payment handler.
* Each SRC system owner will publish a payment method manifest to authorize payment handlers for their SRC system.
* Merchants will use PMIs for the SRC systems (card networks) they accept.


# Payment Handler functionality

There will be two "flavors" of payment handler for SRC. Either one could be third party (native or Web) or built into the browser.

## SRC payment handlers

A ("full") payment handler for an SRC system is able to enroll a card in that system, to fetch and display card metadata for that system, and request payment credentials for a selected card from that system. A payment handler may --but is not required to-- provide these capabilities for more than one SRC system. SRC system payment handlers will conform to a common request/response data model (defined in the payment method specification).

## Multiplexing payment handlers

A multiplexing payment handler for SRC is focused on directing the user to the proper SRC system. It's exact functionality must be described in more detail, but at a high level it supports:

* PAN entry. The user enters a PAN and is redirected to the corresponding SRC system.
* Access to card metadata. The user enters an SRC identifier and the payment handler optionally authenticates the user then fetches card metadata. The payment handler supports selection of a card, then directs the user to the corresponding SRC system.

# User Journeys

## New user

In this scenario, the user has no SRC identity and no previously installed payment handlers.

* The merchant uses one or more SRC payment method identifier. 

   * **Note**: For security reasons, a browser will not allow installation of cross-origin service workers. Therefore, we cannot simply refer to a multiplexing payment handler on a different origin. We are discussing [alternatives](#Installation-of-multiplexing-handler-from-another-origin).

* The browser displays all of the default payment handlers for just-in-time installation. **Note:** If the browser detects the same payment handler can be used for multiple PMIs, the browser should only display that payment handler "one time" (not multiple instances of the same thing) for just-in-time installation.

* The user selects the multiplexing payment handler, which enables the user to either provide an SRC identity or enter a PAN. The payment handler is registered on the fly and is available for subsequent transactions.

* The user does not yet have an SRC identity, so the user enters a PAN. (Note the [previously discussed assumption](https://github.com/w3c/src/wiki/UX-Assumptions-and-Requirements) that it is possible for a payment handler to determine an SRC system from a PAN.)

* The payment handler redirects the user to the corresponding SRC system to create an SRC identity and enroll the card. While the user is visiting the service, the service registers a payment handler for that SRC system. The payment handler caches the user's SRC identifier so it is available when that payment handler is launched (at subsequent transactions). The payment handler can also register an instrument with the browser (via Payment Handler API). This would allow the payment handler to respond "true" to subsequent hasEnrolledInstrument() queries. Instrument registration information can be updated at a variety of times by the service worker of that payment handler.

* The user consents to pay with that card; the response (e.g., tokenized payload) is returned from the SRC server to the multiplexer payment handler, which returns it to the browser via Payment Handler API.

   * **Note** See below for information about [returning the payload to the payment handler](#How-does-the-DCF-return-data-to-the-multiplexing-payment-handler?).

* The browser returns the payload to the merchant via Payment Request.

## User with SRC identity but no payment handlers installed

In this scenario, the user has an SRC identity but no previously installed payment handlers.

* The flow is the same as above, up to the point where the user selects the multiplexing payment handler.

* This time, the user enters the SRC identity. Note that the multiplexing payment handler might already know the user's SRC identifier following the "new user" flow and can provide it to the user as a hint (e.g., via autofill).

* The payment handler authenticates the user for that SRC identity. The payment handler shares authentication results with each SRC system it speaks with, and gets back card metadata from each SRC system.

* The multiplexing payment handler displays enrolled cards.

* The user selects one to pay. The remaining flow is the same as above. The SRC system needs to be able to detect that I don't yet have a payment handler for that card on this device.

## User with one payment handler installed

In this scenario, the user has a previously installed payment handler. This implies that the user already has an SRC identity. 

* The merchant uses one or more SRC payment method identifier.

* Browser behavior here can vary:
  * If the user has identified the installed payment handler as the "preferred payment handler", the browser skips the sheet and jumps into the preferred payment handler. 
  * Otherwise, the browser can display the installed payment handler and UX for the user to choose "other payment handlers," namely the just-in-time installable multiplexing payment handler(s). (This is how the Google pay payment handler works.)
  * Otherwise the browser can display all payment handlers and the user chooses from among them. **Note:** This proposal does not require "one instrument per payment handler" but that approach can be used to further reduce scenarios where the user would have to first select a payment handler and then an instrument.

* Once the payment handler has been launched, the payment handler (optionally) authenticates the user.

* The payment handler displays enrolled card metadata from any SRC system it interacts with. 

* The user selects a card to pay.

* The payment handler fetches payment credentials and returns them to the browser via Payment Handler API.

* The browser returns the payload to the merchant via Payment Request.

NOTE:

* Each time the user selects a payment handler, the browser can give the user the option of making it the preferred payment handler. The user can change this preference at any time in the browser's usual UX (as users do today with search engine preferences).

## User with more than one payment handler installed

In this scenario, the user has more than one previously installed payment handler.  This implies that the user already has an SRC identity. 

The flow is the same as the previous scenario and relies on "preferred payment handler" functionality to avoid wallet selection.

## Uninstalling the payment handler

There may be times when the user wishes to uninstall a payment handler from the browser. We anticipate this will be done through browser UX.

There may be other times when a card becomes invalid and the SRC system (or payment handler) may wish to uninstall the payment handler.

There are two ways to remove a payment handler from the browser:

* Use a self-destroying service worker; see [example](https://github.com/NekR/self-destroying-sw)
* Clear the payment handler's instruments with ServiceWorkerRegistration.paymentManager.instruments().clear(). The service worker will remain in the browser, but can no longer be used as a payment handler.

The first approach provides a cleaner uninstallation than the second.

# Obligations Implied by this Proposal

## SRC system owners

* Maintaining a payment method manifest including reference to a default multiplexing payment handler
* Providing a Web experience for SRC interactions that a multiplexing payment handler can redirect to.

## Payment handler distributors

* Ability to interact with one SRC system (and optionally more than one)
* Conformance to standardized data model (defined by EMVCo and represented in the payment method specification)

## Browser makers

* Just in time install (supported in Chromium). 
   * **Note** There is an expectation that the browser will not display the same payment handler twice if it is named in two different payment method manifests. The browser should only show each payment handler (for JIT installation) one time. As of Chrome M81, that is how Chrome behaves.
* Skip the sheet (supported in Chromium). 
* User-configurable "preferred payment handler"

## Registry Maintainer

* Although it is not strictly speaking necessary, it may benefit the community if an entity such as EMVCo or W3C maintains a list of payment method identifiers for SRC systems.
   * Note: We could simplify life by extending the payment method manifest semantics to allow inclusion.

# Discussion Topics

## Active discussion

# Installation of multiplexing handler from another origin

If the payment method manifest of origin A refers to a default (multiplexing) payment handler from origin Z, Chrome will not be able to perform JIT installation because cross-origin installation of service workers is deemed a security risk. Several options are being discussed, some of which would have an impact on the PMI space:

* Seek changes to specifications to allow cross-origin service worker installation in this context.
* Add one PMI to the proposal, used specifically for the multiplexing payment handler.
* Replace N SRC PMIs with a single one for the multiplexing payment handler. The corresponding payment method manifest would refer to the origins of the SRC systems. Payment handlers from these origins are only installed when the user is visiting those origins, so there is no cross-origin JIT issue. However, this approach has the disadvantage of centralizing control of the payment handler space into the origin of the multiplexing payment handler. On the other hand, it is simpler for developers.

### Support for built-in payment handlers

If a particular browser supports a payment method with a built-in payment handler, how does that interact with a payment method manifest from the owner of the payment method? Should it "just work" or should the payment method owner have some mechanism (e.g., via the payment manifest) to authorize built-in payment handler support from some or "all" browsers?

### Payer identity in Web-based payment handlers

We have discussed three requirements related to persistence of information, no exfiltration, and no user gesture upon return.

## No active discussion at this time

### Manifest Inclusion

To simplify life for developers, we could rely on a single PMI for SRC in conjunction with supportedNetworks (like Basic Card). W3C could host a payment method manifest that INCLUDES links to other SRC manifests. We would need to amend the payment method manifest specification to support this type of inclusion. And we'd need a process for WPWG approval of included manifests.

### Browser-specific manifest instructions

Web App Manifest supports [platform](https://www.w3.org/TR/appmanifest/#dom-externalapplicationresource) platform information. Do we need additional information about the browser (e.g., "Firefox on MacOS")?

# FAQ

We document here some general questions we have received about the proposal.

## If a payment handler supports N payment methods that are accepted by the merchant, does it receive the request data for all N?

A. Yes. Data associated with all of the matching payment methods will be sent to the payment handler in the methodData array of the PaymentRequestEvent.

## How does "one instrument per payment handler work"?

A. Chrome's sheet displays payment handlers, not instruments. In response to the requirement to not require the user to first select a payment handler then interact with it to select an instrument, it was proposed to create each payment handler with only one instrument, and for the name and logo of that payment handler to be a nickname for the card and an appropriate card logo. An origin can register more than one payment handler with the brower, each with its own name and logo. The user perceives the sheet as a list of cards, even though it is a list of payment handlers. The name and logo can be modified programmatically via ServiceWorkerRegistration.paymentManager.instruments.set().

## How can payment handlers (as service workers) persist information?

A. For the above proposal, we would expect that a payment handler from origin A would store information about the user, cards, authentication, etc. in IndexDB. 

Service workers do not have access to cookies, but they do have access to IndexDB (see [MDN documentation on IndexDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)). All web content from the same origin can access the same IndexedDB. Therefore, if an origin registers multiple payment handlers (one per card), the data in IndexDB will need to be structured to enable each payment handler to retrieve the information relevant to it. For example, each payment handler could use the instrument ID as a key to separate the data in the IndexedDB, but there is no fundamental separation in storage (i.e. no privacy separation) between the two payment handlers from the same origin.

## How can user with two cards prevent a payment handler from associating them via these protocols?

A. Via a user profile (e.g., browser profile or OS profile).

## Can the payment handler notify the user of changes to an instrument?

A. Yes, via the [Push API](https://www.w3.org/TR/push-api/). All push notifications must be shown to the user and the user has to opt-in. The payment handler can customize the content of the notification. For more information, see [Web Push Notifications: Timely, Relevant, and Precise](https://developers.google.com/web/fundamentals/push-notifications).

# How does the DCF return data to the multiplexing payment handler?

A. POST (over HTTPS) is one option. Additional security can be added using encryption in the application layer, namely symmetric key encryption between DCF and “Add Card” payment app using a shared secret key that’s established out of band. 

# Are payment handlers available in private browsing mode?

A. Yes. Note however, that:

* A payment handler will launch with no prior knowledge of instruments.
* Private browsing sessions are temporary. At the end of a private browsing session, information saved during the session will be discarded.

# When does Just-in-Time (JIT) Installation happen in Chrome?

A. JIT installation happens after the user selects the payment handler in the browser interface. If skip-the-sheet flow is triggered, then JIT installation happens upon show().

# What does hasEnrolledInstruments() return before the user has installed a payment handler?

A. If the payment handler is not yet installed, then hasEnrolledInstruments() will return "false". That's because hasEnrolledInstruments() relies on querying the payment handler through "canmakepayment" event, which is only possible after the payment handler has been installed. 