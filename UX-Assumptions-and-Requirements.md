The purpose of this page is to document assumptions, requirements, and desired behaviors during SRC user journeys. This page does not represent consensus and is intended to inform the development of an SRC payment method and accompanying user experiences. Questions? Ian Jacobs <ij@w3.org>. 

# Summary

As part of designing an SRC experience with the Payment Request ecosystem, we have been considering not just the data requirements of an SRC payment, but user journeys in detail. It seems useful to distinguish two main user experience scenarios:

* The user has zero SRC Payment Handlers
* The user has one or more SRC Payment Handlers

One the user has an SRC payment handler (DCF), as documented in the assumptions below, the user should be able to add cards to SRC, select from enrolled cards, and pay with them.

How does the user get their (first) SRC payment handler? We have discussed multiple approaches:

* While browsing on their issuing bank site, the bank silently registers a payment handler that can be used at the next transaction (through PR API).
* The owner of the SRC payment method publishes a payment method manifest that identifies one or more payment handlers.
* The browser knows (out of band) about payment handlers and offers the user a choice; see this [blog post](https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/) on browser-default payment handlers.

All of the above would work with all payment methods (not just SRC). The first two work today in Chrome; the third would require some changes to Chrome.

However, based on discussions with SRC stakeholders, no option above suffices on its own. 

The purpose of this document is to get a better shared understanding of assumptions and requirements 
to see whether there are any other approaches that could facilitate procurement of the user's first SRC payment handler.

# Assumptions

## BIN to SRC Mapping

There exists a unique mapping from BIN to SRC system that is discoverable by a piece of software (e.g., a DCF).

## Cross-SRC Enrollment

Based on 13 November 2020 discussion, we should not assume that all SRC payment handlers will be able to enroll a card in all SRC systems.

## Cross-SRC Display and Selection

Based on 13 November 2020 discussion, we should not assume that all SRC payment handlers will be able to display a card from any SRC system for selection.

## No Universal SRC Common Software

There are some practical, technical, and regulatory reasons why SRC systems may not be able to publish a common payment handler. The ecosystem will thus likely include more than one payment handler.

A universal Common Software would have been able to manage functionality such as storing the user's identifier(s) for accessing SRC, adding and removing cards, and displaying all enrolled cards. In addition, such a payment handler would have been easy to just-in-time install.

## User Not Required to Know SRC Sytems

A user should not be required to know what SRC system a card would be enrolled in. Therefore, we should not rely on payment handler enrollment experiences that rely on the user knowing and selecting the relevant card network payment handler (e.g., by card network logo).

## User Not Required to Visit Issuing Bank Site

A user should not be required to visit their issuing bank's site in order to enroll their card(s) in an SRC system.

## Add Card Based on PAN entry

Because of the previous assumption, add card functionality will involve the user entering a PAN.

A user-side entity therefore needs to identify the relevant SRC system based on a PAN. Because there is not likely to be a universal payment handler for this function from SRC systems, several alternatives are possible.

### No Installed Payment Handlers

The user agent &mdash;or "thin" payment handlers known to the user agent&mdash; could provide a discovery functionality. The user would enter a PAN, leading ultimately to installation of a relevant payment handler capable of enrolling that PAN, authenticating the user, and other aspects of SRC flows.

### Installed Payment Handlers

These payment handlers can support "add card: functionality.

## Browsers will reduce role of third-party cookies.

This will have an impact on user experiences such as authentication.

# Requirements

## User Must Have Path to Use a Card

The user experience must always provide a way to either add a card or pay with a previously enrolled card.

See related [blog post](https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/) on browser-default payment handlers.

## No Payment Handler / Wallet Selector

Users must be able to select an instrument for payment without an intermediate step of selecting from a set of available payment handlers (wallets).

In the case of one registered payment handler, skip the sheet fulfills this requirement. Browsers could also provide "skip the sheet" functionality when the user has more than one payment handler for a given payment method (and the user would change the default in the browser settings). This is how search functionality in the browser works today.

A sheet that displays instruments and allows their selection (launching the responsible payment handler) fulfills this requirement.

Based on 13 November 2019 discussion, "no wallet selector" includes the use case where the user has not yet installed any SRC payment handlers. That is: prompting the user to select one from among multiple wallet options is not an acceptable user experience to bootstrap the ecosystem. One concern that was raised was: what if the user tries that payment handler and then decides to try another one. The concern was about the cognitive load of having to remove a payment handler and then choosing a different one from among multiple options.

## User recognition with SRC systems

A payment handler may support access to one or more SRC systems. Once the payment handler has established a user identity with one of the supported SRC systems, the user should not have to revalidate identity across any of the SRC systems supported by the payment handler, for some period of time.

Techniques to discuss (since third party cookies expected to be less prevalent):

* Trust Tokens
* Sharing authentication results in a standard fashion.
* [requestStorageAccess](https://developer.mozilla.org/en-US/docs/Web/API/Document/requestStorageAccess)

# Desired Behaviors

## Minimize typing user email

Minimize the need to enter the identifier (email) used to access SRC systems.

# Design Ideas

## One instrument per payment handler

Rouslan recommended this approach as a way to display card art directly in the sheet. This would satisfy the "No wallet selector" requirement and would not require any changes to Chrome.

## Distinguish Discovery from Payment

Rather than imagining a monolithic SRC payment method, it may be useful to distinguish functionality in multiple related payment methods (and thus who implements it).

### SRC-Discover

If canMakePayment for src-payment payment method is false, merchant can call this payment method.

#### Request Data

* supportedNetworks

#### Response Data

* paymentMethodIdentifier. An SRC-system specific payment method identifier.
* opaqueCard. An opaque identifier for the card that was enrolled in 

#### Payment Handler Functionality

* Offer UX to collect a PAN. 
* Generate an opaque identifier for the PAN and store the pair.
* Identify the relevant supportedNetwork for that PAN (e.g., through BIN lookup)
* If the supportedNetwork is not one of supportedNetworks, then fail.
* Determine the SRC-system specific payment method identifier for the supportedNetwork.
* Return the payment method identifier and the opaque identifier corresponding to the PAN.

Note:

* Browsers that implement Basic Card could leverage their implementation and take advantage of existing stored PANs.
* It should be possible to do the above without opening a window.
* Returning an SRC-system payment method identifier enables each SRC system to control the payment handler ecosystem independently.

### SRC-Payment

It should be possible to call PR API with this payment method immediately after SRC-Discover and maintain a seamless user experience.

#### Request Data

* opaqueCard. This is the opaque string from the SRC-enroll response. This is necessary to create a seamless user experience for a card the user has just entered into the party that implements the payment method.
* See [data model](https://github.com/w3c/src/wiki#data-model)

#### Response Data

* See [data model](https://github.com/w3c/src/wiki#data-model)

#### Payment Handler Functionality

* The payment handler translates the opaqueCard to a PAN as input to the payment handler.
* The rest is usual behavior.

# How are Requirements Met

| Requirement | Addressed by |
|-------------| ------------- |
| User Must Have Path to Use a Card| Payment Method Manifest or <br/> SRC-Discover + One Instrument Per PH |
| No Wallet Selector| One Instrument Per PH |
| Infrequent authentication | TBD | 

# Questions

## How do payment handlers refresh the list of cards they know?

* Ian thinks part of the answer is "service workers"
* But there is also an idea of show() triggering an event in payment handlers to refresh their list of instruments.

## How should the user journey look if the user has already enrolled in an SRC system?

* For example, the discovery payment handler could first prompt the user to enter (or get from the ecosystem) their SRC identifier.