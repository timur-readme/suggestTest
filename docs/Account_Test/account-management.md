---
title: Account Management
deprecated: false
hidden: false
metadata:
  robots: index
---
## Overview

As a platform client using Reap Connect, you will first be given a Manager Account. You must then create a Managed Account for each end user (your client) that is going to send payments via Reap (this must be the entity originating the payment for themselves, the Managed Account cannot be an intermediary). The creation and management of Managed Accounts are done via the Business Account API endpoints.

|                                | Manager Account                                                                                            | Managed Account                                                                                                                        |
| :----------------------------- | :--------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Purpose**                    | Master account with Reap where you can oversee and manage your Managed Accounts for each of your end user. | Account assigned to an end user on your platform, from which you will facilitate their payments via their unique business IDs (BUUID). |
| **Wallets**                    | Dedicated wallets created for Manager Account                                                              | Dedicated wallets created for each Managed Account (i.e. balances for each Manager Account and Managed Account are segregated)         |
| **API Key**                    | Generate API key from the Dashboard under Settings page                                                    | Inherit the API key of the Manager Account; can be modified at a per-account level                                                     |
| **Production IP Whitelisting** | Whitelist IP addresses on the Dashboard for Production API requests                                        | Inherit the IP addresses whitelisted on the Manager Account; can be modified at a per-account level                                    |
| **Webhooks**                   | Dedicated webhooks configured via API                                                                      | Inherit webhook setup configured within the Manager Account; can be modified at a per-account level                                    |

## Creating a Managed Account

```mermaid
sequenceDiagram 
    participant EU as End User
    participant C as Client
    participant API as Reap
    
    EU->>C: Sign up/Request payment feature
    C->>API: POST /business-account
    API-->>C: Return unique Business ID (BUUID)
    C->>EU: Account creation in progress
    API->>API: Review account creation request
    API-->>C: Webhook triggered
    Note over API,C: "eventType": "account_information"
    Note over API,C: "eventName": "account_status_update"
    C->>EU: Account created/rejected

```

For each end user, you must send a `POST /business-account` request to our API to create a unique business account (Managed Account) in our system. When [creating a business account](https://reap-paas.readme.io/reference/post_api-business-account) with Reap, you will be required to share the data below:

* The end user's business name
* The end user's registered business address (cannot be a P.O. box address)
* A registered business identifier, either a Tax ID or business entity ID
* Confirmation of end user's acceptance of Reap's terms of service (achieved via logging date and IP address)
  * You as the platform are responsible for presenting these terms to the end users. We require that:
    * Both of the following documents must be included as hyperlinks:
      * [General Terms](https://www.reap.co/general-terms)
      * [Managed Account Terms](https://www.reap.co/managed-account-terms)
    * You must implement at least one form of explicit acceptance (e.g. checkbox)
    * The date and end user IP address at the time of acceptance are passed to Reap in the API request
    * Before going live with your first end user, you must share evidence (i.e. screenshot or demo, async or live) with the Reap team of how this flow looks like from the end user's POV

Upon receiving this request, the API will generate and return a unique Business ID (BUUID), which must be used in all subsequent API calls related to that specific business or end user. Learn more about our API structure and authentication [here](). Once the Managed Account is created, you will be able to see this account in your Reap dashboard (top left hand side via the drop down).

Once the account review is complete, we will trigger an [account information webhook]() to you with the result. An active business will then be allowed to create receiving party and make payment. For Sandbox integration, you can simulate activations and rejections via the [account status simulation endpoint](https://reap-paas.readme.io/reference/post_api-simulate-business-account-businessid-account-status).