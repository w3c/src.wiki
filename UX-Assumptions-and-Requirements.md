The purpose of this page is to document assumptions, requirements, and desired behaviors during SRC user journeys. This page does not represent consensus and is intended to inform the development of an SRC payment method and accompanying user experiences. Questions? Ian Jacobs <ij@w3.org>. 

# Assumptions

## Cross-SRC Enrollment

Any (EMVCo member) payment handler can enroll a card in any (EMVCo Member) SRC system.

## Cross-SRC Display and Selection

Any (EMVCo member) payment handler can display a card from any network for selection. 

After selection, the payment handler hands the selected card info to some component (e.g., through redirection) that is SRC-system specific.

## No Universal SRC Common Software

There are some practical, technical, and regulatory reasons for not having a universal SRC Common Software (defined in section 8.3 of the SRC 1.0 specification). The ecosystem will thus include more than one payment handler.

A universal Common Software would have been able to manage functionality such as storing the user's identifier(s) for accessing SRC, adding and removing cards, and displaying all enrolled cards. In addition, such a payment handler would have been easy to just-in-time install.

## User Does Not Know Relevant SRC System

A user should not be required to know what SRC system a card would be enrolled in. Therefore, we should not rely on payment handler enrollment experiences that rely on the user knowing and selecting the relevant card network payment handler (e.g., by card network logo).

## Add Card Based on PAN entry.

Because of the previous assumption, add card functionality will involve the user entering a PAN. For PCI reasons, the user must not enter the PAN on the merchant site.

A user-side entity therefore needs to identify the relevant SRC system based on a PAN. Because there will not be a universal Common Software for this function, several alternatives are possible.

### No Installed Payment Handlers

The user agent could enable the user to enter a card number in native UX, identify the relevant SRC payment handler via a BIN lookup, register the payment handler (possibly just-in-time), launch it (possibly skipping the sheet), and provide it with the card number.

### One or more installed payment handlers

* The user agent could perform the same functionality.
* Because any (EMVCo) payment handler can enroll a card in any (EMVCo) SRC system, the user agent could show the user registered payment handlers for add card.

### Note on Relation to Basic Card Implementations in Browsers

Browsers that implement Basic Card have stored PANs. They could enable users to move from Basic Card to SRC.

# Requirements

## User Must Have Path to Use a Card

The user experience must always provide a way to either add a card or pay with a previously enrolled card.

See related [blog post](https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/) on browser-default payment handlers.

## No Payment Handler / Wallet Selector

Users must be able to select an instrument without an intermediate step of selecting from a set of available payment handlers (wallets).

In the case of one registered payment handler, skip the sheet fulfills this requirement.

A sheet that displays instruments and allows their selection (launching the responsible payment handler) fulfills this requirement.

## Infrequent authentication to access card metadata

Once a payment handler has authenticated a user to provide access to the card metadata of one SRC system, the user must not have to re-authenticate to that SRC system for some period of time.

Notes regarding techniques:

* It will be less and less possible to fulfill this requirement through third-party cookies.
* To discuss: role of trust tokens.
* To discuss: sharing authentication results in a standard fashion.

# Desire Behaviors

## Minimize typing user email

Minimize the need to enter the identifier (email) used to access SRC systems.
