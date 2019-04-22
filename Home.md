The Web Payments Working Group is looking into creating a payment method to enable [EMV® Secure Remote Commerce](https://www.emvco.com/emv-technologies/src/) through the Payment Request Ecosystem.

Resources:

* [Flow diagrams](https://www.w3.org/2018/12/src-prapi/)
* [SRC information from EMVCo](https://www.emvco.com/emv-technologies/src/) including an [SRC FAQ](https://www.emvco.com/wp-content/uploads/documents/EMV-SRC-QA_March19_FINAL.pdf)

# Status

**This is a draft.** This document is for discussion only and does not represent consensus.

# Goals

## User experience

* At transaction time, if the merchant accepts the SRC payment method and the browser implements it, the user will be able to pay with an issued card. The user would either select a card previously enrolled in the SRC system or have the option to enroll one.

## Interoperability

* We want to create a single SRC payment method that works across multiple SRC systems (e.g., card brand). Because a merchant may not accept payments through all SRC systems, the merchant must be able to indicate which SRC systems it accepts so that the browser can show corresponding payment handlers. (This is also the model we adopted for [Basic Card](https://w3c.github.io/payment-method-basic-card/).)

## Security

* A [payment method manifest](https://w3c.github.io/payment-method-manifest/) enables a payment method owner to indicate to the browser which payment handlers are authorized for that payment method. Browsers do not show unauthorized payment handlers to the user, helping to increase security for the payment method. There are pros and cons to leveraging a payment method manifest for SRC:
