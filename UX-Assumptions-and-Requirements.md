The purpose of this page is to document assumptions, requirements, and desired behaviors during SRC user journeys. This page does not represent consensus and is intended to inform the development of an SRC payment method and accompanying user experiences. Questions? Ian Jacobs <ij@w3.org>. 

# Assumptions

## No Universal SRC Common Software

The ecosystem will include more than one payment handler. In other words, there will not be a universal SRC Common Software (defined in section 8.3 of the SRC 1.0 specification).

A universal Common Software would have been able to manage functionality such as storing the user's identifier(s) for accessing SRC, adding and removing cards, and displaying all enrolled cards. In addition, such a payment handler would have been easy to just-in-time install.

However, there are likely to be multiple SRC systems, including some for organizations that are not EMVCo members.

## Add Card

SRC payment handlers will be responsible for adding / removing cards available through the UX. This will not be a functionality offered by the sheet.

Users do not necessarily know what SRC system their card would belong to. Therefore, a user experience of adding a card should not be based on network name or SRC system name.

## Cross-SRC Enrollment

Any (EMVCo member) payment handler can enroll a card in any (EMVCo Member) SRC system.

## Cross-SRC Display and Selection

Any (EMVCo member) payment handler can display a card from any network for selection. 

After selection, the payment handler hands the selected card info to some component (e.g., through redirection) that is SRC-system specific.

# Requirements

## User Must Have Path to Use a Card

The user experience must always provide a way to either add a card or pay with a previously enrolled card.

See related [blog post](https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/) on browser-default payment handlers.

## No Payment Handler / Wallet Selector

Users must be able to select an instrument without an intermediate step of selecting from a set of available payment handlers (wallets).

In the case of one registered payment handler, skip the sheet fulfills this requirement.

A sheet that displays instruments and allows their selection (launching the responsible payment handler) fulfills this requirement.

## Infrequent authentication

Once a payment handler has authenticated a user to provide access to the card metadata of one SRC system, the user must not have to re-authenticate to that SRC system for some period of time.

Notes regarding techniques:

* It will be less and less possible to fulfill this requirement through third-party cookies.
* To discuss: role of trust tokens.
* To discuss: sharing authentication results in a standard fashion.

# Desire Behaviors

## Minimize typing

We seek to minimize the need to enter the identifier (email) used to access SRC systems.

#


