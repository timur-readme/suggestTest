---
title: Fourthline Test
deprecated: false
hidden: false
metadata:
  robots: index
---
The [Single Euro Payments Area (SEPA)](https://en.wikipedia.org/wiki/Single_Euro_Payments_Area) is a European Union initiative designed to simplify euro payments within and across member countries. It introduced standardized banking rules that enable direct debits from any EUR-denominated account in the SEPA region.

## Overview

Fourthline supports the [SEPA Direct Debit Core scheme](https://www.europeanpaymentscouncil.eu/what-we-do/epc-payment-schemes/sepa-direct-debit/sepa-direct-debit-core-rulebook-and-implementation), which covers both personal and business bank accounts. The SEPA Direct Debit B2B scheme is not currently supported.

To initiate a SEPA Direct Debit payment, you must collect the client's name and bank account number in IBAN format. During the payment flow, the customer reviews and accepts a **SEPA mandate**, which authorizes the business to debit their account.

Fourthline automatically generates and manages this mandate, making it available for presentation to the customer during the payment process.

### Mandate

To create a SEPA Direct Debit, Fourthline must first obtain a signed SEPA mandate containing the user's details, after verifying that the IBAN and account holder name match.

Clients can request to cancel a mandate at any time. To do so, they must contact either the business with whom the mandate was established or their bank directly.

When a mandate is canceled, it becomes invalid for future debit requests. To continue accepting payments, a new mandate must be created and accepted by the client.

Fourthline becomes aware of a canceled SEPA mandate when a payment attempt fails. At that point, the mandate is marked as inactive.

### Timing

With SEPA DD, it can take up to two business days for funds to be refunded to the client's account.

The number of business days it takes for funds to become available is called the settlement timing. Payments submitted after the daily cutoff are processed on the next business day.

## SEPA Direct Debit availability

<details>
  <summary>
    <strong>Fourthline supports receiving SEPA Direct Debit (SEPA DD) payments in EUR from the following countries:</strong>
  </summary>

| Country        | ISO Code | Country       | ISO Code |
| -------------- | -------- | ------------- | -------- |
| Austria        | AT       | Italy         | IT       |
| Belgium        | BE       | Latvia        | LV       |
| Bulgaria       | BG       | Liechtenstein | LI       |
| Croatia        | HR       | Lithuania     | LT       |
| Cyprus         | CY       | Luxembourg    | LU       |
| Czech Republic | CZ       | Malta         | MT       |
| Denmark        | DK       | Netherlands   | NL       |
| Estonia        | EE       | Norway        | NO       |
| Finland        | FI       | Poland        | PL       |
| France         | FR       | Portugal      | PT       |
| Germany        | DE       | Romania       | RO       |
| Greece         | GR       | Slovakia      | SK       |
| Hungary        | HU       | Slovenia      | SI       |
| Ireland        | IE       | Spain         | ES       |
| Italy          | IT       | Sweden        | SE       |
| United Kingdom | GB       | Switzerland   | CH       |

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

</details>

## How to integrate

<details>
  <summary>
    <strong>APP Drop-in</strong>
  </summary>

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

**2. Create workflow**

Create a workflow, providing your unique identifier for the client:

- You specify the `workflowName` (for example: `IDVandQESandBAV` or `QESandBAV`) and provide your unique identifier for the client.
- You specify `paymentMethods`: `Sepa`
- You receive a `workflowId` and a Fourthline `clientId`.

API Reference - [Create workflow](ref:create-workflow)

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" alt="Status icon" style={{ verticalAlign: 'middle' }} /> **Status**: The Identity Verification [case status](https://docs.fourthline.com/docs/idv-statuses) and [signature status](https://docs.fourthline.com/docs/qes-statuses) change to `new`.

**3. Create SDK session**

Create the App Drop-in session:

- You provide the `workflowId`.
- You receive a `validationCode` to pass to the SDK in your backend.

<Recipe slug="create-app-drop-in-sdk-session" title="Create App Drop-in SDK session" link="https://docs.fourthline.com/recipes/create-app-drop-in-session#/" />

API Reference - [Create SDK session](ref:create-sdk-session)

<div className="call-out call-out__caution">
  <div className="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" alt="Caution icon" />
  </div>
  <div>
    <div className="call-out--title">Important</div>
    <div className="call-out--text">
      • SDK validation codes are single use and expire after <strong>2 hours</strong>.
      <br />
      • If the client stops in the middle of the workflow, you need to create a new SDK session.
      <br />
      • When the client closes the app, the <code>validationCode</code> is invalidated and cleared from the cache.
    </div>
  </div>
</div>

</details>

---

<div className="call-out call-out__next-steps">
  <div className="call-out--icon">
    <img src="https://files.readme.io/3954fb4-Inline_Next_step.svg" alt="Next steps icon" />
  </div>
  <div>
    <div className="call-out--title">Next steps</div>
    <div className="call-out--text">
      Learn how to combine Fourthline products in your <a href="https://docs.fourthline.com/docs/idv-solutions">Identity Verification solution</a>.
    </div>
  </div>
</div>

<a href="https://fourthline.com/contact-sales" className="custom-button">Get in touch</a>