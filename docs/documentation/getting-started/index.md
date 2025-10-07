---
title: Getting Started with Test2222
excerpt: >-
  This page will help you get started with Test2222. You'll be up and running in
  a jiffy!
hidden: false
---
Welcome to ReadMe! :owlbert:

You're on your way to building an awesome developer hub! Here's some of the things you'll want to check out. \{id}

# 📝 Customize your docs

What you're looking at right now is what we call our **Guides**. It's a free-form place to write to your heart's content! And the best part is... you aren't alone! Your users can contribute (with your approval, don't worry!) using the  **[Suggested Edits](https://docs.readme.com/main/docs/suggested-edits)** feature on every page. It's like GitHub Pull Requests, but for text!

Want to ease your users into it with some fancy marketing pages? You can enable 'a' **[Landing Page](https://docs.readme.com/main/docs/landing-page)**, and write as much HTML as you want to make it look like your brand.

# 🚦 Interactive API Docs

If you don't have an API, then no worries! ReadMe is great for any sort of documentation. But if you have an API, there are a few features to make your experience with ReadMe (and your users' experience with your developer hub!) a magical one:

* **Upload your OpenAPI file:** First step is to describe your API to us! If you already have an OpenAPI file, there's lots of ways to upload it in the _API Reference_ section. Our favorite is the GitHub Action, but you can use our CLI or you can upload it directly to the UI!
* **Add API Keys:** Don't make your users hunt around for API keys. You can surface their API key [right in the docs](https://docs.readme.com/main/docs/personalized-docs), so they can play around with your API right inside ReadMe.
* **Add Logs:** The coolest thing about ReadMe is you can add [real-time API Logs](https://docs.readme.com/main/docs/developer-dashboard) right to your docs, so you and your users can both see what's going on with their API. Trust us, it's magical!

# 📈 Know your users

One of the best ways to know if you're nailing the dev experience is checking out how your users are interacting with both your docs and API.

* **Documentation Metrics** let you see who's using your docs, what your best and worst pages are, what people are searching for and more!
* **API Metrics** are a bit harder to set up (I promise we do our best to make it painless!), but once you set this up you'll know _everything_ that's going on with your users!

# 💬 We're here to help!

ReadMe has a _ton_ of ways to make your docs the envy of any <Glossary>parliament</Glossary> (like that mouseover!). If you get stuck, [shoot us an email](mailto:support@readme.io) or use the Intercom widget on the bottom right of any page.

We're excited you're here! :blue_heart:

<Image alt="This won't be fun to clean up..." border={false} src="https://owlbert.io/images/popper.gif" />

<Image align="left" border={false} src="https://files.readme.io/12234704879c117bcdc65ddb111fa508c6049a60fcec5ea4a37f3c70b137da37-image_bg_removed.png.png" />

This is a test paragraph

<Image border={false} src="https://files.readme.io/b3aabd12a29608802c476c75fd9ddaa5bdff56c71d9fe0f555c0254b2378b3f8-image.png" />

> 📘 sssdsddssdfsfsfg
>
> mmmm,mm,,mm,m,

> ❗️ warning

> ❗️ sssss

> ❗️ ssss

<TestTable />

<br />

<Accordion title="My Accordion Title" icon="fa-info-circle">
  Lorem ipsum dolor sit amet, **consectetur adipiscing elit.** Ut enim
  ad minim veniam, quis nostrud exercitation ullamco. Excepteur sint
  occaecat cupidatat non proident!
</Accordion>

<details>
  <summary style={{color: '#007bff'}}>Click to <strong>expand</strong></summary>

  <HTMLBlock>{`
                            <ul style="list-style-type: circle; margin-left: 20px;">
                              <li>To edit or delete a field, click the 3 dots at the end of a field row and select <strong>Settings</strong>, then select the required option.</li>
                             </ul>
  `}</HTMLBlock>
</details>

| This is a custom LLM for Capillary with access to user documentation and all developer documentation materials. |    |    |
| :-------------------------------------------------------------------------------------------------------------- | :- | :- |
|                                                                                                                 |    |    |
|                                                                                                                 |    |    |

<br />

|                        |                                                                                                                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Connection Timeout** | The time before timeout (or cancellation), in seconds, that Sigma waits for the query to return results.<br />The default is 120, or 2 minutes.<br />The maximum is 600, or 10 minutes. |
| **Use friendly names** | This setting, which is on by default, makes column names from the data source more readable.<br />For example, a database column ORDER_NUMBER or OrderNumber appears as Order Number.   |

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Connection authentication</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Error message object <span class="no-wrap">prefix <sup>1</sup></span></th>
  <th style="border: 1px solid #ddd; padding: 8px;">Root cause</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Resolution in Snowflake</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Non-OAuth<br>(basic or key pair)</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS</code> or <code>SIGDS_WAL</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role used by the connection cannot access tables containing input table data and the edit log</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role used by the connection:<ul><li>On tables containing input table data (<code>SIGDS</code> prefix), grant <strong>ALL PRIVILEGES</strong></li><li>On the table containing the edit log (<code>SIGDS_WAL</code> prefix), grant <strong>INSERT</strong> and <strong>SELECT</strong></li></ul></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>OAuth</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS_WAL</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role used by the connection&#39;s service account cannot access the table containing the edit log</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role used by the connection&#39;s service account:<ul><li>On the table containing the edit log (<code>SIGDS_WAL</code> prefix), grant <strong>INSERT</strong> and <strong>SELECT</strong></li></ul></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>OAuth</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role assigned to the user cannot access the tables containing input table data</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role assigned to the user:<ul><li>On tables containing input table data (<code>SIGDS</code> prefix), grant <strong>ALL PRIVILEGES</strong></li></ul></p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>

<br />

<HTMLBlock>{`
<table style="width: 100%; border-collapse: collapse;">
<thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 8px;">Connection authentication</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Error message object <span class="no-wrap">prefix <sup>1</sup></span></th>
  <th style="border: 1px solid #ddd; padding: 8px;">Root cause</th>
  <th style="border: 1px solid #ddd; padding: 8px;">Resolution in Snowflake</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>Non-OAuth<br>(basic or key pair)</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS</code> or <code>SIGDS_WAL</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role used by the connection cannot access tables containing input table data and the edit log</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role used by the connection:<ul><li>On tables containing input table data (<code>SIGDS</code> prefix), grant <strong>ALL PRIVILEGES</strong></li><li>On the table containing the edit log (<code>SIGDS_WAL</code> prefix), grant <strong>INSERT</strong> and <strong>SELECT</strong></li></ul></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>OAuth</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS_WAL</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role used by the connection&#39;s service account cannot access the table containing the edit log</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role used by the connection&#39;s service account:<ul><li>On the table containing the edit log (<code>SIGDS_WAL</code> prefix), grant <strong>INSERT</strong> and <strong>SELECT</strong></li></ul></p>
</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>OAuth</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p><code>SIGDS</code></p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>The role assigned to the user cannot access the tables containing input table data</p>
</td>
  <td style="border: 1px solid #ddd; padding: 8px;"><p>In the write-back schema, grant the following privileges to the role assigned to the user:<ul><li>On tables containing input table data (<code>SIGDS</code> prefix), grant <strong>ALL PRIVILEGES</strong></li></ul></p>
</td>
</tr>
</tbody>
</table>
`}</HTMLBlock>

```sql
grant imported privileges on database snowflake to role {_SigmaServiceRole_};
```

<br />

TestTestTest docreference [End-to-End Tutorial: H\&M Kaggle Example](doc:end-to-end-tutorial-hm-kaggle-example)
