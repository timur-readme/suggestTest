---
title: Fourthline Test 2
deprecated: false
hidden: false
metadata:
  robots: index
---
<div className="cards cards--tabintegration">
  <a href="/docs/bav-integration" className="card card--integrationgreen">
    <img alt="Setup" src="https://files.readme.io/a61c0ad-Tabs_Settings.svg" />

    <div className="card--title">Setup</div>
  </a>

  <a href="/docs/bav-integration-app" className="card card--integration">
    <img alt="App drop-in" src="https://files.readme.io/b479c23-Tabs_AppDropin.svg" />

    <div className="card--title">Mobile SDK</div>
  </a>

  <a href="/docs/bav-integration-web" className="card card--integration">
    <img alt="Web SDK" src="https://files.readme.io/3a561d1-Tabs_Web.svg" />

    <div className="card--title">Web SDK</div>
  </a>
</div>

# Setup

This page provides guidance on preparing to integrate [Bank Account Verification](https://docs.fourthline.com/docs/bav-overview) via the App Drop-in or Web SDK.

Before you begin your integration, make sure you have the following in place:

## Prerequisites

* You need your Fourthline [API key](https://docs.fourthline.com/docs/api-key).
* You must have already integrated an Identity Verification solution.
* The client must have a related Identity Verification case with status `new`, `pending` or `completed` and a risk score of **less than** 500 (unacceptable risk).
* Agree with your Fourthline delivery manager the identifiers of your product and country-specific workflows. For default options, see [Create workflow](ref:create-workflow).

## Statuses

Set up handling for the [Bank Account Verification statuses](https://docs.fourthline.com/docs/bav-statuses).

## Webhook

[Set up a webhook](https://docs.fourthline.com/docs/webhooks) and handling for the [Bank Account Verification notifications](ref:bav-webhooks).

<br />

<div className="call-out call-out__support">
  <div className="call-out--icon">
    <img src="https://files.readme.io/372d218-Inline_Support.svg" alt="Support" />
  </div>

  <div>
    <div className="call-out--title">Support</div>
    <div className="call-out--text">For any questions, contact your Fourthline delivery manager.</div>
  </div>
</div>

<br />

[Top of page](#)






This page provides guidance on preparing to integrate the 101 Payments Solution via the **App Drop-in**.

# Overview

Before you begin your integration, make sure you have the following in place:

## Prerequisites

- [ ] You need your Fourthline [API key](https://docs.fourthline.com/docs/api-key).
- [ ] Make sure you are using the latest **App Drop-in SDK**.  
- [ ] Agree with your Fourthline delivery manager the identifiers of your product and country-specific workflows. For default options, see [Create workflow](ref:create-workflow).


***

## Configuration

Discuss with your Fourthline delivery manager the configuration options. We recommend configuring both the 101 Payments and Online banking solutions. 

This allows your clients to complete payments verification using their preferred method

***

## Testing

To test your 101 Payments solution, contact your Fourhtline delivery manager to help you configure the solution.

***

<Tabs>
  <Tab title="Mobile SDK" icon="fa-android" iconColor="green-500">
    <br />

### App Drop-in guide

This guide provides step-by-step instructions on how to integrate the [101 Payments Solution](https://docs.fourthline.com/docs/101-payments-solution) with the App Drop-in.

Before you begin, make sure you have completed the following:

* App Drop-in Setup with your chosen [SDK](https://docs.fourthline.com/docs/app-drop-in#configuration)
* [App UI Customization](https://docs.fourthline.com/docs/app-ui)

***

## 1. Authenticate

Create an access token to authenticate in our API:

* You provide your Fourthline API key.
* You receive an `access_token`.

<Recipe slug="create-access-token" title="Create access token" />

API Reference – [Create access token](ref:create-access-token)

<div class="call-out call-out__caution">
  <div class="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" />
  </div>

  <div>
    <div class="call-out--title">Important</div>
    <div class="call-out--text">For security, access tokens are valid for <strong>1 hour</strong> only. <br /> If your token expires, make another <strong>Create access token</strong> request.</div>
  </div>
</div>

***

## 2. Create workflow

Create an `IDVandBAVandQES` workflow:

* You specify the `workflowName` and provide your unique identifier for the client.
* You receive a `workflowId` and a Fourthline `clientId`.

API Reference – [Create workflow](ref:create-workflow)

***

## 3. Upload the client's mobile number

Upload the client's mobile phone number for them to receive the passcode SMS to confirm the signature:

* You provide the `workflowId` and the phone number.
* A successful response is empty.

<Recipe slug="upload-mobile-phone-number" title="Upload mobile phone number" />

API Reference – [Upload mobile phone number](ref:upload-mobile-phone-number)

***

## 4. Create the SDK session

Create the App Drop-in session:

<ul>
  <li>Provide the <code>workflowId</code>.</li>
  <li>Receive a <code>validationCode</code> to pass to the SDK in your backend.</li>
</ul>

<Recipe slug="create-app-drop-in-sdk-session" title="Create App Drop-in SDK session" />

API Reference – [Create SDK session](ref:create-sdk-session)

<div class="call-out call-out__caution">
  <div class="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" />
  </div>

  <div>
    <div class="call-out--title">Important</div>
    <div class="call-out--text">• SDK validation codes are single use and expire after <strong>2 hours</strong>. <br />• If the client stops in the middle of the workflow, you need to create a new SDK session. <br />• When the client closes the app, the <tt>validationCode</tt> is invalidated and cleared from the cache.</div>
  </div>
</div>

 </Tab>

  <Tab title="Web SDK" icon="fa-android" iconColor="green-500">
    <br />

### Web SDK guide

This guide provides step-by-step instructions on how to integrate the [101 Payments Solution](https://docs.fourthline.com/docs/101-payments-solution) with the Web SDK.

Before you begin, make sure you have completed the following:

* Web SDK Setup with your chosen [SDK](https://docs.fourthline.com/docs/web-setup)
* [Web UI Customization](https://docs.fourthline.com/docs/web-ui)

***

## 1. Authenticate

Create an access token to authenticate in our API:

* You provide your Fourthline API key.
* You receive an `access_token`.

<Recipe slug="create-access-token" title="Create access token" />

API Reference – [Create access token](ref:create-access-token)

<div class="call-out call-out__caution">
  <div class="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" />
  </div>

  <div>
    <div class="call-out--title">Important</div>
    <div class="call-out--text">For security, access tokens are valid for <strong>1 hour</strong> only. <br /> If your token expires, make another <strong>Create access token</strong> request.</div>
  </div>
</div>

***

## 2. Create workflow

Create an `IDVandBAVandQES` workflow:

* You specify the `workflowName` and provide your unique identifier for the client.
* You receive a `workflowId` and a Fourthline `clientId`.

API Reference – [Create workflow](ref:create-workflow)

***

## 3. Upload the client's mobile number

Upload the client's mobile phone number for them to receive the passcode SMS to confirm the signature:

* You provide the `workflowId` and the phone number.
* A successful response is empty.

<Recipe slug="upload-mobile-phone-number" title="Upload mobile phone number" />

API Reference – [Upload mobile phone number](ref:upload-mobile-phone-number)

***

## 4. Create the SDK session

Create the App Drop-in session:

<ul>
  <li>Provide the <code>workflowId</code>.</li>
  <li>Receive a <code>validationCode</code> to pass to the SDK in your backend.</li>
</ul>

<Recipe slug="create-app-drop-in-sdk-session" title="Create App Drop-in SDK session" />

API Reference – [Create SDK session](ref:create-sdk-session)

<div class="call-out call-out__caution">
  <div class="call-out--icon">
    <img src="https://files.readme.io/310d4d3-Inline_Caution.svg" />
  </div>

  <div>
    <div class="call-out--title">Important</div>
    <div class="call-out--text">• SDK validation codes are single use and expire after <strong>2 hours</strong>. <br />• If the client stops in the middle of the workflow, you need to create a new SDK session. <br />• When the client closes the app, the <tt>validationCode</tt> is invalidated and cleared from the cache.</div>
  </div>
</div>


 </Tab>

</Tabs>

[Top of page](#)