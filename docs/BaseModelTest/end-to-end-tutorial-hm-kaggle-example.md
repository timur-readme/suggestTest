---
title: 'End-to-End Tutorial: H&M Kaggle Example'
deprecated: false
hidden: false
metadata:
  robots: index
---
This guide will walk you through the process of creating your first foundation model and scenario model using the [HM Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) dataset. We'll cover data preparation, model training, testing, and interpreting predictions.

\<Accordion title="Prerequisites" icon="fa-check-square">
&#x20; Before we begin, ensure you have:

&#x20; \* Access to the H\\\&M dataset, either:
&#x20;   \* Stored locally as Parquet files.
&#x20;   \* Uploaded to a Snowflake account.
&#x20; \* BaseModel installed and configured. \<br />

&#x20; We assume you have basic understanding of YAML and Python.
\</Accordion>

\<Accordion title="Preparing the Data" icon="fa-database">
&#x20; The H\\\&M dataset consists of three main tables:

&#x20; \* \*\*Customers\*\*: Customer metadata.
&#x20; \* \*\*Transactions\*\*: Purchase history.
&#x20; \* \*\*Articles\*\*: Product information.\<br />

&#x20; Ensure these tables are available in your chosen data storage:

&#x20; \* \*\*Local Parquet Files\*\*: Convert the CSV files to Parquet format and store them locally.
&#x20; \* \*\*Snowflake\*\*: Upload the CSV files to your Snowflake account.\<br />
\</Accordion>

\<Accordion title="Preparing the Configuration File" icon="fa-sliders-h">
&#x20; Create a configuration file to define your data sources, loading, optimisation and training parameters.\<br />
&#x20; You can do that by creating a new text file and saving it with a .yaml extension (e.g., \`config.yaml\`).\<br />
&#x20; Review the sections below to learn how to:

&#x20; \* define your \*\*data sources\*\*,
&#x20; \* configure \*\*data-related, optimization, and training parameters\*\*.\<br />

&#x20; \<Accordion title="Defining Data Sources" icon="fa-plug">
&#x20;   \<br >

&#x20;   \<Tabs>
&#x20;     \<Tab title="Local Parquet Files">
&#x20;       In this YAML configuration, we define three data sources for BaseModel:

&#x20;       \* \*\*Customers Table\*\*: Designated as main\\\_entity\\\_attribute, this table contains metadata about the primary entities (customers) and is automatically joined with event data based on the \`customer\_id\`.
&#x20;       \* \*\*Articles Table\*\*: Defined as an attribute type, this table holds information about products.
&#x20;       \* \*\*Transactions Table\*\*: Marked as an event type, this table records customer transactions over time. It includes a date\\\_column (\`t\_dat\`) to timestamp events. In the joined\\\_data\\\_sources section it specifies the join to articles attribute table using the \`article\_id\` to enrich event data with product attributes.

&#x20;       This setup enables BaseModel to process customer behaviors (transactions) enriched with product information, facilitating the training of a foundation model that captures the interactions between customers and products.

&#x20;       \<br />

&#x20;       \`\`\`yaml
&#x20;       data\_sources:

&#x20;         \- type: main\_entity\_attribute
&#x20;           main\_entity\_column: customer\_id
&#x20;           name: customers
&#x20;           data\_location:
&#x20;             database\_type: parquet
&#x20;             connection\_params:
&#x20;               path: "/path/to/hm\_data/customers.parquet"
&#x20;               cache\_path: "/db\_cache/"
&#x20;             table\_name: customers

&#x20;         \- type: attribute
&#x20;           name: articles
&#x20;           data\_location:
&#x20;             database\_type: parquet
&#x20;             connection\_params:
&#x20;               path: "/path/to/hm\_data/articles.parquet"
&#x20;               cache\_path: "/db\_cache/"
&#x20;             table\_name: articles
&#x20;            &#x20;
&#x20;         \- type: event
&#x20;           main\_entity\_column: customer\_id
&#x20;           name: transactions
&#x20;           date\_column:
&#x20;             name: t\_dat
&#x20;             format: '%Y-%m-%d'
&#x20;           joined\_data\_sources:
&#x20;             \- name: articles
&#x20;               join\_on:&#x20;
&#x20;                 \- \[article\_id, article\_id]
&#x20;           data\_location:
&#x20;             database\_type: parquet
&#x20;             connection\_params:
&#x20;               path: "/path/to/hm\_data/transactions\_train.parquet"
&#x20;               cache\_path: "/db\_cache/"
&#x20;             table\_name: transactions

&#x20;       \`\`\`
&#x20;     \</Tab>

&#x20;     \<Tab title="Snowflake Workspace">
&#x20;       In this YAML configuration, we define three data sources for BaseModel:

&#x20;       \* \*\*Customers Table\*\*: Designated as main\\\_entity\\\_attribute, this table contains metadata about the primary entities (customers) and is automatically joined with event data based on the customer\\\_id.
&#x20;       \* \*\*Articles Table\*\*: Defined as an attribute type, this table holds information about products.
&#x20;       \* \*\*Transactions Table\*\*: Marked as an event type, this table records customer transactions over time. It includes a date\\\_column (\`t\_dat\`) to timestamp events. In the joined\\\_data\\\_sources section it specifies the join to articles attribute table using the article\\\_id to enrich event data with product attributes.

&#x20;       This setup enables BaseModel to process customer behaviors (transactions) enriched with product information, facilitating the training of a foundation model that captures the interactions between customers and products.\<br />
&#x20;       We assume that Snowflake connection parameters (credentials: user, password, account and role, warehouse) were previously added as environment variables.

&#x20;       \`\`\`yaml
&#x20;       data\_sources:

&#x20;         \- type: main\_entity\_attribute
&#x20;           main\_entity\_column: customer\_id
&#x20;           name: customers
&#x20;           data\_location:
&#x20;             database\_type: snowflake
&#x20;             connection\_params:
&#x20;               user: $\{SNOWFLAKE\_USER}
&#x20;               password: $\{SNOWFLAKE\_PASSWORD}
&#x20;               account: $\{SNOWFLAKE\_ACCOUNT}
&#x20;               warehouse: $\{SNOWFLAKE\_WAREHOUSE}
&#x20;               role: $\{SNOWFLAKE\_ROLE}
&#x20;               database: HM\_KAGGLE
&#x20;               db\_schema: PRIVATE
&#x20;             table\_name: CUSTOMERS

&#x20;         \- type: attribute
&#x20;           name: articles
&#x20;           data\_location:
&#x20;             database\_type: snowflake
&#x20;             connection\_params:
&#x20;               user: $\{SNOWFLAKE\_USER}
&#x20;               password: $\{SNOWFLAKE\_PASSWORD}
&#x20;               account: $\{SNOWFLAKE\_ACCOUNT}
&#x20;               warehouse: $\{SNOWFLAKE\_WAREHOUSE}
&#x20;               role: $\{SNOWFLAKE\_ROLE}
&#x20;               database: HM\_KAGGLE
&#x20;               db\_schema: PRIVATE
&#x20;             table\_name: ARTICLES
&#x20;            &#x20;
&#x20;         \- type: event
&#x20;           main\_entity\_column: customer\_id
&#x20;           name: transactions
&#x20;           date\_column:
&#x20;             name: t\_dat
&#x20;           joined\_data\_sources:
&#x20;             \- name: articles
&#x20;               join\_on:&#x20;
&#x20;                 \- \[article\_id, article\_id]
&#x20;           data\_location:
&#x20;             database\_type: snowflake
&#x20;             connection\_params:
&#x20;               user: $\{SNOWFLAKE\_USER}
&#x20;               password: $\{SNOWFLAKE\_PASSWORD}
&#x20;               account: $\{SNOWFLAKE\_ACCOUNT}
&#x20;               warehouse: $\{SNOWFLAKE\_WAREHOUSE}
&#x20;               role: $\{SNOWFLAKE\_ROLE}
&#x20;               database: HM\_KAGGLE
&#x20;               db\_schema: PRIVATE
&#x20;             table\_name: TRANSACTIONS\_NO\_ARTICLES

&#x20;       \`\`\`
&#x20;     \</Tab>
&#x20;   \</Tabs>
&#x20; \</Accordion>

&#x20; \<br />

&#x20; \<Accordion title="Configuring Parameters" icon="fa-cog">
&#x20;   The data sources in YAML file should be followed by configuration of data sets, data loading, training and other parameters. In our example:

&#x20;   \* In \*\*data\\\_params\*\* we set:
&#x20;     \* the initial date to be considered for training (\`data\_start\_date\`) for 2018-09-20 00:00:00,
&#x20;     \* the boundaries for training, validation and test sets to be temporal (\`split\`→\`type\`→\`time\`),
&#x20;     \* and separate these datasets with \`start\_date\` parameter in respective blocks.\<br />
&#x20;   \* In \*\*loader\\\_params\*\* we set:
&#x20;     \* \`batch\_size\` to 256, to process the training in batches of 256 samples (main entity IDs),
&#x20;     \* \`num\_workers\` to 5, to parallelise data loading in five subprocesses.\<br />
&#x20;   \* In \*\*training\\\_params\*\* we configure:
&#x20;     \* \`learning\_rate\` to 0.0003, a good starting point for BaseModel,
&#x20;     \* \`epochs\`, for the training to go through the entire dataset only once.\<br />

&#x20;   \`\`\`yaml

&#x20;   data\_params:
&#x20;     data\_start\_date: 2018-09-20 00:00:00
&#x20;     split:
&#x20;       type: time
&#x20;       training:
&#x20;         start\_date: 2018-09-20 00:00:00
&#x20;       validation:
&#x20;         start\_date: 2020-07-01 00:00:00
&#x20;       test:
&#x20;         start\_date: 2020-09-01 00:00:00

&#x20;   data\_loader\_params:
&#x20;     batch\_size: 256
&#x20;     num\_workers: 5

&#x20;   training\_params:
&#x20;     learning\_rate: 0.0003
&#x20;     epochs: 1

&#x20;   \`\`\`
&#x20; \</Accordion>

&#x20; \<br />
\</Accordion>

\<Accordion title="Train the Foundation Model" icon="fa-gears">
&#x20; With the YAML configuration saved, you can now train the foundation model—either via a terminal command or a Python script calling the appropriate function.

&#x20; \<br />

&#x20; \<Accordion title="Command Line" icon="fa-terminal">
&#x20;   Run the following command to train the foundation model:

&#x20;   \<br />

&#x20;   \`\`\`shell
&#x20;   python -m monad.run \\
&#x20;   \--pretrain \\
&#x20;   \--config-path "path/to/config.yml" \\&#x20;
&#x20;   \--output-path "path/to/store/pretrain/artifacts" \\
&#x20;   \--overwrite
&#x20;   \`\`\`
&#x20; \</Accordion>

&#x20; \<br />

&#x20; \<Accordion title="Python Script" icon="fa-code">
&#x20;   Run the following script to train the foundation model:

&#x20;   \<br />

&#x20;   \`\`\`python
&#x20;   from monad.ui import pretrain
&#x20;   from pathlib import Path


&#x20;   pretrain(
&#x20;       config\_path=Path("path/to/config.yaml"),&#x20;
&#x20;       output\_path=Path("path/to/store/pretrain/artifacts")
&#x20;   )
&#x20;   \`\`\`
&#x20; \</Accordion>

&#x20; \<br />
\</Accordion>

\<Accordion title="Train the Scenario Model" icon="fa-gears">
&#x20; With BaseModel, you can fine-tune your foundation model to a broad range of scenarios and supporting ML problems. In this tutorial we will demonstrate a buying propensity use case which is a multi-label classification problem.

&#x20; \<br />

&#x20; \<Accordion title="Import required libraries" icon="fa-boxes-stacked">
&#x20;   First, we need to import a few required libraries:

&#x20;   \* We want to load our foundation model and build a multi-label classifier on top of it, so we need \`load\_from\_foundation\_model\` and \`MultilabelClassificationTask\` from \`monad.ui.module\`,
&#x20;   \* From \`monad.ui.target\_function\` we need a few other imports required to define the function,
&#x20;   \* \`TrainingParams\` from \`monad.ui.config\` allows us to configure the training,
&#x20;   \* \`numpy\` library and \`Dict\` from \`typing\` close our list for this script.

&#x20;   \<br />

&#x20;   \`\`\`python
&#x20;   from typing import Dict
&#x20;   import numpy as np
&#x20;   from monad.ui.config import TrainingParams
&#x20;   from monad.ui.module import MultilabelClassificationTask, load\_from\_foundation\_model
&#x20;   from monad.ui.target\_function import Attributes, Events, has\_incomplete\_training\_window, get\_qualified\_column\_name, next\_n\_days, SPLIT\_TIMESTAMP
&#x20;   \`\`\`
&#x20; \</Accordion>

&#x20; \<br />

&#x20; \<Accordion title="Define the target function" icon="fa-crosshairs">
&#x20;   Now we will define the objective for our model:

&#x20;   \* We start with defining \`TARGET\_NAMES\` as a list of product categories (e.g., "Denim Trousers", "Swimwear") that the model should predict.
&#x20;   \* We also need to point BaseModel to the right column which stores the category names as \`TARGET\_ENTITY\`; in our case it exists in the joined attribute table which is why we need a helper function \`get\_qualified\_column\_name\`.
&#x20;   \* We then implement Target Function (\`target\_fn\`) by:
&#x20;     \* Checking for sufficient historical data using \`has\_incomplete\_training\_window\`, otherwise returning \`None\` for that main entity (customer).
&#x20;     \* Limiting future events in scope to a 21-day campaign window using \`next\_n\_days\`.
&#x20;     \* Creating \`purchase\_target\`: a binary vector indicating which categories were purchased by each customer; this is done by grouping future transactions by \`TARGET\_ENTITY\` and flagging the presence of each target category with \`exists\`.
&#x20;     \* Our function needs to return that vector.

&#x20;   \<br />

&#x20;   \`\`\`python
&#x20;   TARGET\_NAMES = \[   &#x20;
&#x20;       "Denim Trousers", "Swimwear", "Trousers", "Jersey Basic", "Ladies Sport Bottoms",
&#x20;       "Basic 1", "Jersey fancy", "Blouse", "Shorts", "Trouser", "Ladies Sport Bras",
&#x20;       "Casual Lingerie", "Expressive Lingerie", "Dress", "Dresses", "Tops Knitwear",
&#x20;       "Skirt", "Nightwear", "Knitwear",
&#x20;   ]
&#x20;   TARGET\_ENTITY = get\_qualified\_column\_name("department\_name", \["articles"])

&#x20;   def target\_fn(\_history: Events, future: Events, \_entity: Attributes, \_ctx: Dict) -> np.ndarray:
&#x20;       target\_window\_days = 21
&#x20;       if has\_incomplete\_training\_window(\_ctx, target\_window\_days):
&#x20;           return None
&#x20;       future = next\_n\_days(future, \_ctx\[SPLIT\_TIMESTAMP], target\_window\_days)
&#x20;       purchase\_target, \_ = future\["transactions"].groupBy(TARGET\_ENTITY).exists(groups=TARGET\_NAMES)
&#x20;       return purchase\_target
&#x20;   \`\`\`

&#x20;   For more examples, see the \[Target Function Examples]\(doc:example-target-functions) page.
&#x20; \</Accordion>

&#x20; \<br />

&#x20; \<Accordion title="Configure and fit the model" icon="fa-cog">
&#x20;   In the final section of our scenario training script we:

&#x20;   \* Initialize the task (\`MultilabelClassificationTask\`) providing it with names of target categories as \`class\_names\`.
&#x20;   \* Set Paths to the pre-trained foundation model (\`fm\_path\`), and the directory to save the scenario model checkpoints (\`checkpoint\_dir\`).
&#x20;   \* Configure \`TrainingParams\` - you can define your desired location to save the model with \`checkpoint\_dir\`, modify the default \`learning\_rate\`, \`epochs\`, set the GPU with \`devices\` etc.
&#x20;   \* Train the Model:
&#x20;     \* Load the foundation model using \`load\_from\_foundation\_model\`, providing the \`checkpoint\_path\`, \`downstream\_task\`, and \`target\_fn\`.
&#x20;     \* Call fit on the trainer with the specified \`training\_params\` to commence training.

&#x20;   \<br />

&#x20;   \`\`\`python
&#x20;   task = MultilabelClassificationTask(class\_names=TARGET\_NAMES)

&#x20;   fm\_path = "/path/to/your/model/fm"
&#x20;   checkpoint\_dir = "/path/to/store/your/downstream/scenario"

&#x20;   training\_params = TrainingParams(
&#x20;       learning\_rate=0.0001,
&#x20;       checkpoint\_dir=checkpoint\_dir,
&#x20;       epochs=1,
&#x20;       devices=\[1],
&#x20;   )

&#x20;   if \_\_name\_\_ == "\_\_main\_\_":
&#x20;       trainer = load\_from\_foundation\_model(
&#x20;           checkpoint\_path=fm\_path,
&#x20;           downstream\_task=task,
&#x20;           target\_fn=target\_fn,
&#x20;       )
&#x20;       trainer.fit(training\_params=training\_params)
&#x20;   \`\`\`

&#x20;   Save this script and run it to train the scenario model.
&#x20; \</Accordion>

&#x20; \<br />
\</Accordion>

\<Accordion title="Evaluate the model" icon="fa-vial">
&#x20; Once you have trained a downstream model, you will likely want to test its performance. To do this, you should prepare and execute a Python script with the following steps:

&#x20; \* Import required functions and packages; at minimum, we need:
&#x20;   \* \`load\_from\_checkpoint\` from \`monad.ui.module\` - to instantiate the testing module.
&#x20;   \* \`TestingParams\` from monad.ui.config - to configure your evaluation.\<br />
&#x20;     Please note that in the example below we import a few other, in order to use temporal split for testing set, and to specify the model output.
&#x20; \* Instantiate the testing module by calling \`load\_from\_checkpoint\` and providing \`checkpoint\_path\` (the location of your scenario model's checkpoints). Additionally, as we want to use a specific period for our test, we pass \`start\_date\` and \`end\_date\` as \`TEST\` in \`split\`.
&#x20; \* Configure \`TestingParams\` - here we want to specify the output as \`DECODED\`, so we get interpretable likelihood values, and point BaseModel to the desired location to save our results (\`local\_save\_location\`).
&#x20; \* Run evaluation by calling the \`test()\` method of the testing module and providing \`testing\_params\` as its argument.

&#x20; \<br />

&#x20; \`\`\`python
&#x20; from monad.config import DataTimeSplit, TimeRange
&#x20; from monad.ui.config import OutputType, TestingParams, DataMode
&#x20; from monad.ui.module import load\_from\_checkpoint
&#x20; from datetime import datetime

&#x20; \# declare variables
&#x20; checkpoint\_path = "/path/to/downstream/model/checkpoints" # location of scenario model checkpoints
&#x20; save\_path = "/path/to/test/predictions\_and\_ground\_truth.tsv" # location to store evaluation results
&#x20; test\_start\_date = datetime(2020, 9, 1) # first day of test period
&#x20; test\_end\_date = datetime(2020, 9, 21) # last day of test period

&#x20; \# load scenario model to instantiate testing module
&#x20; testing\_module = load\_from\_checkpoint(
&#x20;   checkpoint\_path = checkpoint\_path,
&#x20;   split=\{DataMode.TEST: TimeRange(start\_date=test\_start\_date, end\_date=test\_end\_date)}
&#x20; )

&#x20; \# define testing parameters
&#x20; testing\_params = TestingParams(
&#x20;     local\_save\_location = save\_path,
&#x20;     output\_type = OutputType.DECODED,
&#x20; )

&#x20; \# run evaluation
&#x20; testing\_module.test(testing\_params = testing\_params)
&#x20; \`\`\`

&#x20; Save this script and execute it to test your scenario model.
\</Accordion>

\<Accordion title="Generate predictions" icon="fa-binoculars">
&#x20; Time for the final step of this tutorial: running predictions. As before, we need to prepare and run a Python script with the following elements:

&#x20; \* Import required functions and packages; at minimum, we need:
&#x20;   \* \`load\_from\_checkpoint\` from \`monad.ui.module\` - to instantiate the testing module.
&#x20;   \* \`TestingParams\` from monad.ui.config - to configure your inference.
&#x20; \* Instantiate the testing module by calling \`load\_from\_checkpoint\` and providing \`checkpoint\_path\` (the location of your scenario model's checkpoints).
&#x20; \* Configure \`TestingParams\` - here we want to specify the output as \`DECODED\`, so we get interpretable likelihood values, and point BaseModel to the desired location to save our results (\`local\_save\_location\`). We also pass the \`prediction\_date\` - ie. the date we want to obtain our prediction for.
&#x20; \* Run inference by calling the \`predict()\` method of the testing module and providing \`testing\_params\` as its argument.

&#x20; \<br />

&#x20; \`\`\`python
&#x20; from monad.ui.config import OutputType, TestingParams
&#x20; from monad.ui.module import load\_from\_checkpoint
&#x20; from datetime import datetime

&#x20; \# declare variables
&#x20; save\_path = "/path/to/predictions/predictions.tsv" # location to store predictions
&#x20; checkpoint\_path = "/path/to/downstream/model/checkpoints" # location of scenario model checkpoints
&#x20; prediction\_date = datetime(2020, 9, 22) # first day of prediction period

&#x20; \# load scenario model to instantiate testing module
&#x20; testing\_module = load\_from\_checkpoint(
&#x20;   checkpoint\_path = checkpoint\_path,
&#x20; )

&#x20; \# define testing parameters
&#x20; testing\_params = TestingParams(
&#x20;   local\_save\_location = save\_path,
&#x20;   output\_type = OutputType.DECODED,
&#x20;   prediction\_date=prediction\_date
&#x20; )

&#x20; \# run inference
&#x20; testing\_module.predict(testing\_params = testing\_params)
&#x20; \`\`\`

&#x20; This concludes our tutorial using H\\\&M Fashion Kaggle dataset.

&#x20; \<br />
\</Accordion>