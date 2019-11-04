The purpose of this page is to document assumptions, requirements, and desired behaviors during SRC user journeys. This page does not represent consensus and is intended to inform the development of an SRC payment method and accompanying user experiences. Questions? Ian Jacobs <ij@w3.org>. 

# Assumptions

## No Single Common Entity

The ecosystem will include more than one payment handler. In other words, there will not be a single common entity.

A single common entity would have been able to manage functionality such as storing the user's identifier(s) for accessing SRC, adding and removing cards, and displaying all enrolled cards. In addition, such a payment handler would have been easy to just-in-time install.

However, there are likely to be multiple SRC systems, including some for organizaitons that are not EMVCo members.

## Add Card

SRC payment handlers will be responsible for adding / removing cards available through the UX. This will not be a functionality offered by the sheet.

We assume that users do not necessarily know what SRC system their card would belong to. Therefore, a user experience of adding a card should not be based on network name or SRC system name.
