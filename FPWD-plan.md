Note: This is a draft plan for discussion at the 8 January 2020 card payment security task force call

# Draft Plan

During TPAC 2019, the Web Payments Working Group [expressed](https://www.w3.org/2019/09/15-wpwg-minutes.html#item05) strong consensus to work on a payment method specification for SRC.

The revised [charter](https://www.w3.org/Payments/WG/charter-201912.html) of the Web Payments Working Group therefore includes that as a deliverable. In the charter, we estimate that the first public working draft (FPWD) of this specification will be published in March 2020. I would like to leverage the group's [face-to-face meeting](https://github.com/w3c/webpayments/wiki/FTF-Mar2020) in March to reach FPWD on the following schedule:

* 23 March: WPWG Chairs send a draft SRC specification sent to the WPWG for review prior to face-to-face meeting.
* 30-31 March: Discuss draft at face-to-face meeting
* 3 April: Issue call for consensus to publish SRC as a FPWD.
* 14 April: If the WPWG has consensus to publish, we do so. Otherwise we discuss at the 16 April call to resolve issues.
* Shortly thereafter: SRC published as a FPWD.

To publish a FPWD, the card payment security task force needs to turn the [SRC data model wiki](https://github.com/w3c/src/wiki) into a payment method specification.  This will involve:

 - Choosing a payment method identifier approach. This may involve defining a single payment method identifier (whether short string or URL), or defining no payment method identifier with the expectation that the community will publish multiple PMIs for the data model and algorithms we define.
 - Completing the request and response data model (largely determined by the EMVCo specification);
 - Defining a few algorithms; we can model these on section 5 of the [Basic Card specification](https://www.w3.org/TR/payment-method-basic-card/)

Some of that work depends, in part, on our recent discussions about user experience, captured in the [UX Assumptions and Requirements](https://github.com/w3c/src/wiki/UX-Assumptions-and-Requirements) wiki page. In particular, we have been evaluating how best to meet two key user experience requirements: discoverability and no wallet selector.

## Discoverability

If a merchant accepts the SRC payment method, the user needs a path to pay, either by discovering a payment handler and adding a card, or using a card previously enrolled in an installed payment handler.  Because the Chrome Team has indicated that they do not anticipate building any SRC-specific discovery
mechanism into the browser, the best way to fulfill this goal is to identify the payment method with a URL, and for the payment method manifest available through that URL to define a default payment handler. In the task force we have discussed the idea that a default payment handler would only have to offer limited functionality, namely:

* Add card, and
* Multiplexing to different SRC systems.

## No Wallet Selector

This may be addressed through various existing mechanisms in Chrome:

* Skip-the-sheet. A payment handler can display instruments.
* Show payment handlers in the sheet, with one instrument per payment handler.

In addition, browser support for a "preferred payment handler" would help avoid a wallet selector when multiple payment handlers are available for the same payment method. 

On 27 November, Tomasz Blachowicz took the action to write down flow diagrams to see whether and how the implementation components we've discussed can be used effectively to achieve the user experience requirements.

## User identification friction

The task force has discussed another user experience goal of reducing user identification friction. Making progress on that topic will involve the Web Authentication Working Group, so we have launched a joint task force to help ensure that WebAuthn 2 supports payments use cases. We are writing down [different flows](https://github.com/w3c/webauthn-pay/wiki/Use-cases) as part of building a shared understanding between the two groups. 

I think more work is required to build a shared understanding of user identification requirements for SRC with PR API.

# Questions

To help evaluate resources and timing, here are some questions for card networks:

* Do you think that we are on track to create an W3C payment method specification for SRC? If not, what should we be discussing in the card payment security task force that we are not yet discussing?
* Do you think we can compile the pieces needed for a payment method specification (notably the identifier and data model) by roughly 23 March 2020?
* Would anyone like to volunteer to be an editor of the specification? I am happy to be a co-Editor to help make progress.
* What entity would host the payment method manifest?
* What do we need to be discussing in the joint task force with WebAuthn that we are not yet discussing?
* Also, it would be great to arrive at the Dublin face-to-face meeting with an updated proof of concept that uses the data model described in the first public working draft. Any volunteers?