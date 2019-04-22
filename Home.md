The Web Payments Working Group is looking into creating a payment method to enable [EMV® Secure Remote Commerce](https://www.emvco.com/emv-technologies/src/) through the Payment Request Ecosystem.

Resources:

* [Flow diagrams](https://www.w3.org/2018/12/src-prapi/)
* [SRC information from EMVCo](https://www.emvco.com/emv-technologies/src/) including an [SRC FAQ](https://www.emvco.com/wp-content/uploads/documents/EMV-SRC-QA_March19_FINAL.pdf)

# Status

**This is a draft.** This document is for discussion only and does not represent consensus.

# Goals

* We want to create a single SRC payment method that works across different SRC systems.
* At transaction time, if the merchant accepts the SRC payment method and the browser implements it, the user will be able to pay with an issued card. The user would either select a card previously enrolled in the SRC system or have the option to enroll one.
* 