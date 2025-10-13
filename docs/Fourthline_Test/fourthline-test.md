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

## SEPA Direct Debit availability

<details>
  <summary>
    <strong>Fourthline supports receiving SEPA Direct Debit (SEPA DD) payments in EUR from the following countries:</strong>
  </summary>
  <div>

| Country | ISO Code | Country | ISO Code |
| --- | --- | --- | --- |
| Austria | AT | Italy | IT |
| Belgium | BE | Latvia | LV |
| Bulgaria | BG | Liechtenstein | LI |
| Croatia | HR | Lithuania | LT |
| Cyprus | CY | Luxembourg | LU |
| Czech Republic | CZ | Malta | MT |
| Denmark | DK | Netherlands | NL |
| Estonia | EE | Norway | NO |
| Finland | FI | Poland | PL |
| France | FR | Portugal | PT |
| Germany | DE | Romania | RO |
| Greece | GR | Slovakia | SK |
| Hungary | HU | Slovenia | SI |
| Ireland | IE | Spain | ES |
| Italy | IT | Sweden | SE |
| United Kingdom | GB | Switzerland | CH |

<div className="call-out call-out__note">
  <div className="call-out--icon">
    <img src="https://files.readme.io/ad2486a-Inline_Note.svg" alt="Note icon" />
  </div>
  <div>
    <div className="call-out--title">Note</div>
    <div className="call-out--text">
      SEPA Direct Debit transactions must be denominated in <strong>EUR</strong>, but payments can originate from banks located in any <strong>SEPA member country</strong>.
    </div>
  </div>
</div>

  </div>
</details>

## How to integrate

<details>
  <summary>
    <strong>APP Drop-in</strong>
  </summary>
  <div>

You can enable SEPA DD within your existing workflow. The instructions below describe only the additional steps required specifically for SEPA Direct Debit.

### Prerequisites

### Verification of Payee (VoP)

VoP is a name-checking service designed to help prevent fraud and misdirected payments. It ensures that the name of the account holder matches the account number (and sort code or IBAN) before a payment is sent.

### Steps

**1. Authenticate**

Create an access token to authenticate in our API:

- You provide your Fourthline API key.
- You receive an `access_token`.

<Recipe slug="create-access-token" title="Create access token" link="https://docs.fourthline.com/recipes/create-access-token#/" />

API Reference - [Create access token](ref:create-access-token)

<div className="call-out call-out__caution">
  <div className="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" alt="Caution icon" />
  </div>
  <div>
    <div className="call-out--title">Important</div>
    <div className="call-out--text">
      For security, access tokens are valid for <strong>1 hour</strong> only.
      <br />
      If your token expires, make another <strong>Create access token</strong> request.
    </div>
  </div>
</div>

  </div>
</details>

## Test Details/Summary

<details>
  <summary>
    <strong>Click to expand</strong>
  </summary>
  <div>

This is test content inside details.

  </div>
</details>