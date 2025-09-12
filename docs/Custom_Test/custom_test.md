---
title: Custom_Test
deprecated: false
hidden: false
metadata:
  robots: index
---
Integration guide

<div className="cards cards--tabintegration">
<a href="/docs/idv-integration" className="card card--integration">
<img alt="Setup" src="https://files.readme.io/a61c0ad-Tabs_Settings.svg" />
<div className="card--title">Setup</div>
</a>
<a href="/page/idv-integration-app" className="card card--integration">
<img alt="App drop-in" src="https://files.readme.io/b479c23-Tabs_AppDropin.svg" />
<div className="card--title">App Drop-in</div>
</a>
<a href="/page/idv-integration-web" className="card card--integrationgreen">
<img alt="Web SDK" src="https://files.readme.io/3a561d1-Tabs_Web.svg" />
<div className="card--title">Web SDK</div>
</a>
<a href="/page/idv-integration-api" className="card card--integration">
<img alt="API Only" src="https://files.readme.io/9d869b0-Tabs_API.svg" />
<div className="card--title">API Only</div>
</a>
</div>

# Web SDK guide

This guide provides step-by-step instructions on how to integrate the [European Identity Verification solution](/docs/idv-solutions#european-solution) with the Web SDK. 

Before you begin, make sure you have completed the following:

- [Web SDK Setup](/docs/web-setup)
- [Web UI Customization](/docs/web-ui)
- [Identity Verification Setup](/docs/idv-integration#setup)  
  <br/>

***

# Flow

*Click to magnify*

![Integration IDV SDK Web](https://files.readme.io/4890032-Integration-IDV-SDK-Web.png)

<br/>

***

## 1. Authenticate

Create an access token to authenticate in our API.

**📖 Recipe: Create access token**  
[View the recipe](https://fourthline.readme.io/v1.0/recipes/create-access-token)

<div className="call-out call-out__note">
<div className="call-out--icon">
<img src="https://files.readme.io/ad2486a-Inline_Note.svg" alt="Note" />
</div>
<div>
<div className="call-out--title">Note</div>
<div className="call-out--text">For security, access tokens are valid for <strong>1 hour</strong> only. <br/> If your token expires, make another Create access token request.</div>
</div>
</div>
<br/>

***

## 2. Create workflow

Create a European Identity Verification workflow, providing your unique identifier for the client.

**📖 Recipe: Create workflow**  
[View the recipe](https://fourthline.readme.io/v1.0/recipes/create-workflow)

<br/>

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" align="left"/> **Status:** The Identity Verification [case status](/docs/idv-statuses) changes to `new`.  
<br/>

***

## 3. Upload identity data

Upload the client's &lt;&lt;glossary:identity data&gt;&gt; via the following request:

**📖 Recipe: Upload identity data**  
[View the recipe](https://fourthline.readme.io/v1.0/recipes/upload-identity-data)

<br/>

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" align="left"/> **Status:** The Identity Verification [case status](/docs/idv-statuses) remains `new`.  
<br/>

***

## 4. Create SDK session

Create the Web SDK session and link it to the `workflowId` in your backend.

If the client starts on your website in their:

- **Desktop browser:** Initialize the Web SDK, display the redirect options, and redirect the client to the workflow in their mobile browser. 
- **Mobile browser:** Display the redirect options and then redirect them to the workflow on your subdomain.  
  <br/>

**📖 Recipe: Create Web SDK session**  
[View the recipe](https://fourthline.readme.io/v1.0/recipes/create-web-sdk-session)

<div className="call-out call-out__note">
<div className="call-out--icon">
<img src="https://files.readme.io/ad2486a-Inline_Note.svg" alt="Note" />
</div>
<div>
<div className="call-out--title">Notes</div>
<div className="call-out--text">• SDK validation codes are single use and expire after <strong>2 hours</strong>. <br/>• If the client stops in the middle of the workflow, you need to create a new SDK session. <br/>• When the client closes the browser, the <tt>validationCode</tt> is invalidated and cleared from the cache.</div>
</div>
</div>
<br/> 

<br/>

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" align="left"/> **Status:** The [case status](/docs/idv-statuses) changes to `pending` and we send a `pending` [webhook notification](/docs/idv-webhooks).

Then, the case status changes to one of the following and we send the relevant webhook notification:

| Status              | Description                                                                                                                     | Action                                                |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------- |
| `inconsistent_data` | We found inconsistent data.                                                                                                     | [Create a new workflow](/reference/create-workflow).  |
| `invalid_data`      | We found invalid or missing data.                                                                                               | [Create a new workflow](/reference/create-workflow).  |
| `completed`         | We have processed the case. <br/>For our recommendation to accept or reject, see the [risk code](/docs/idv-statuses#risk-codes). | [Download the CDD Report](/reference/get-cdd-report). |

<br/>

***

## 5. Download CDD Report

Check the [case status](/docs/idv-statuses) in the [webhook notification](/docs/idv-webhooks), or make the following request: 

**📖 Recipe: Get case status**  
[View the recipe](https://docs.fourthline.com/v1.0/recipes/get-case-status)

<br/>

<img src="https://files.readme.io/5bbc534-Inline_Status.svg" align="left"/> **Status:** When the status changes to `completed`, download the [CDD Report](/docs/reports) via the following request:

[**📖 Recipe: Download CDD Report**](https://fourthline.readme.io/v1.0/recipes/download-cdd-report)

<br/>

<div className="call-out call-out__success">
<div className="call-out--icon">
<img src="https://files.readme.io/a7f52d1-Inline_Success.svg" alt="Success" />
</div>
<div>
<div className="call-out--title">Success</div>
<div className="call-out--text">You have integrated Identity Verification for web!</div>
</div>
</div>
<br/>

[Top of page](#)