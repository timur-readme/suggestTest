---
title: Fourthline Test
deprecated: false
hidden: false
metadata:
  robots: index
---
The [Single Euro Payments Area (SEPA)](https://en.wikipedia.org/wiki/Single_Euro_Payments_Area) is a European Union initiative designed to simplify euro payments within and across member countries.

## Overview

Fourthline supports the [SEPA Direct Debit Core scheme](https://www.europeanpaymentscouncil.eu/what-we-do/epc-payment-schemes/sepa-direct-debit/sepa-direct-debit-core-rulebook-and-implementation), which covers both personal and business bank accounts.

### Mandate

To create a SEPA Direct Debit, Fourthline must first obtain a signed SEPA mandate containing the user's details.

### Timing

With SEPA DD, it can take up to two business days for funds to be refunded to the client's account.

## Test Table

| Country | ISO Code | Country | ISO Code |
| --- | --- | --- | --- |
| Austria | AT | Italy | IT |
| Belgium | BE | Latvia | LV |

## Test Recipe Component

<Recipe slug="create-access-token" title="Create access token" link="https://docs.fourthline.com/recipes/create-access-token#/" />

## Test Style Attribute

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" alt="Status icon" style={{ verticalAlign: 'middle' }} />

## Test Details/Summary

<details>
  <summary>
    <strong>Click to expand</strong>
  </summary>
  <div>

This is test content inside details.

  </div>
</details>