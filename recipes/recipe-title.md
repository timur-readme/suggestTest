---
title: Recipe Title
description: Recipe Description
hidden: false
recipe:
  color: '#018FF4'
  icon: 🦉
---
```shell Shell
const sdk = require('api')('https://docs.readme.com/developers/openapi/679965bf6efdd80042a5925a');
sdk.auth('PROJECT_API_KEY');

async function publishDocs() {
  
	const categories = await sdk
  	.getCategories({ perPage: "10", page: "1" })
		.then(res => res.data)
		.catch(err => console.log(err));

	const docs = await sdk
  	.getCategoryDocs({ slug: categories[0].slug })
		.then(res => res.data)
		.catch(err => console.log(err));

	docs.forEach(async (doc) => {
  	await sdk.updateDoc({ hidden: false }, { slug: doc.slug });
	});
}

publishDocs()
```

```json Response Example
{"success":true}
```

# TestRecipe

<!-- shell@ -->



# TestRecipe2

<!-- shell@ -->



# TestRecipe3

<!-- shell@ -->

