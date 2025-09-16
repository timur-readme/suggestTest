---
title: ZipTest
deprecated: false
hidden: false
metadata:
  robots: index
---
<HTMLBlock>{`  
    <div className="article_header">
    <div className="article__header--icon">
      <img src="https://zip.co/static/zip-docs/docs-assets/icons/plugins.svg" alt="Plugin icon" />
    </div>
    <div className="article__header--title" id="page-introduction">
      <h1 className="article__title article_title_subpage">
        BigCommerce
      </h1>
      <p className="subpage_title">
        Enable the Zip on-site messaging
      </p>
    </div>
    <div className="clearfix"></div>
  </div>
`}</HTMLBlock>

<br />

## Mobile & Desktop Views

<HTMLBlock>{`
  <div className="tabs">
    <input type="radio" name="tabs" id="tab1" defaultChecked />
    <label htmlFor="tab1"><i className="fa fa-html5"></i><span>Mobile</span></label>

    <input type="radio" name="tabs" id="tab2" />
    <label htmlFor="tab2"><i className="fa fa-css3"></i><span>Desktop</span></label>

    <div id="tab-content1" className="tab-content">
      <blockquote className="callout callout_info" theme="📘">
        <h3 className="callout-heading empty"><span className="callout-icon">📘</span></h3>
        <p>Mobile view of Zip widgets</p>
      </blockquote>
      <img className="img_box_shadow img_list" style={{ width: "914px" }} src="https://zip.co/static/Readme%20Guides/asset%20images/mobile-widget.png" />
    </div>

    <div id="tab-content2" className="tab-content">
      <blockquote className="callout callout_info" theme="📘">
        <h3 className="callout-heading empty"><span className="callout-icon">📘</span></h3>
        <p>Desktop view of Zip widgets</p>
      </blockquote>
      <img className="img_box_shadow img_list" style={{ width: "914px" }} src="https://zip.co/static/Readme%20Guides/asset%20images/desktop-widget.png" />
    </div>

    <div id="tab-content3" className="tab-content">
      <h3>#3 Tab title here</h3>
      <p>#3 Tab content here</p>
      <p>Dolor sit amet</p>
      <p>Ololo pysh pysh</p>
    </div>
  </div>

  <style>
    .tabs { float:none; list-style:none; padding:0; }
    .tabs:after { content:''; display:table; clear:both; }
    .tabs input[type=radio] { display:none; }
    .tabs label { display:block; float:left; color:#ccc; text-decoration:none; text-align:center; line-height:2; cursor:pointer; padding:10px; margin-left:-1px; position:relative; left:1px; }
    .tabs label i { padding:5px; margin-right:0; }
    .tab-content { display:none; width:100%; float:left; padding:15px; box-sizing:border-box; background-color:#ffffff; border-top:1px solid var(--sail-color-gray-100); margin-top:-3px; }
    .tabs [id^="tab"]:checked + label { border-bottom:2px solid #1c70f2; color:#1c70f2; }
    #tab1:checked ~ #tab-content1, #tab2:checked ~ #tab-content2, #tab3:checked ~ #tab-content3 { display:block; }
    @media (min-width:768px) { .tabs i { padding:5px; margin-right:10px; } .tabs label span { display:inline-block; } }
  </style>
`}</HTMLBlock>

<br />

***

## Zip assets configuration

Simply tick the box of the widget you would like to display from the Zip configuration page.

<Callout icon="📘" theme="info">
  Note: that the **Merchant Public Key** value is required for Australian stores only. This field can be left empty when enabling the Zip widgets for other countries.
</Callout>

<div align="center">
  <img src="https://files.readme.io/3952a08-BC-widget-config.jpg" width="514" />
</div>

> 🚧 Don't see the option for Zip widgets?
>
>
> Not all BigCommerce versions will have the option to select the widgets directly from the Zip settings.
> If you can't see these settings, please reach out to our integrations team who will be able to assist with adding the Zip widgets to your theme directly.

***

## Next Steps

* **Create a Zip landing page**
  Create a Zip landing page using our default assets. Supported for ANZ.
  [Link to instructions](bigcommerce-create-a-zip-landing-page)