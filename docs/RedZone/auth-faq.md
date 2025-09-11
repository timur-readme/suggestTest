---
title: Auth FAQ
deprecated: false
hidden: false
metadata:
  robots: index
---
We're making big strides in improving how Redzone users are authenticated. This allows us to create a more tailored experience to fit the unique security and compliance requirements of all members in the Redzone Community.

### Are there any new considerations for device setup?

> The only device setup requirement is that cookies cannot be blocked.<br /><br />**If cookies are blocked in your iPad Settings, users will not be able to login.**

### Are there changes to the login workflow?

> You will see an additional pop-up, pictured below. This pop-up is a security requirement of Apple.<br /><br />If you see additional pop-up messages, it is likely related to your device Settings. If the `Autofill Passwords` setting is enabled, you will receive an additional pop-up asking to save your credentials.

<Image align="center" alt="New Log in Screen" border={false} caption="_New Log in Screen_" src="https://files.readme.io/c79a478-Image20230225175348.jpg" width="80% " />

### Are username requirements changing?

> Usernames will be all lowercase.<br /><br />Some special characters are not permitted in usernames.<br /><br />The following characters are allowed: a-z 0-9 ~ @ ^ _ ` ! # $ ' . + -<br /><br />Usernames must be unique across an Organization - regardless of case.<br /><br />

### What if I have access to multiple sites using the same username?

> Centralized user management will allow for a single person with one username to have access to multiple sites in your Organization.<br /><br />Duplicate usernames for separate individuals will not be allowed.<br /><br />For example:<br />User `jsmith`, John Smith, can have access to sites "2" and "3" in the Organization.<br />However, if `jsmith` in site 2 is _John_ Smith, but `jsmith` in site 3 is _Jane_ Smith, one of the usernames will need to be changed to be made unique.<br /><br />👍 Same username because one person with multi-site access<br /><br />👎 Same username, but different people

### Why am I receiving an error when attempting to login?

> The most common causes of login errors include:
>
> * Incorrect Organization Name
> * Incorrect password
> * Auth0 (authentication platform) traffic is blocked --> [see this article for more information](doc:security-whitelisting-ip-addresses#client-traffic)

### Can I still use outbound web filtering on my iOS devices?

> Yes.<br /><br />If you have outbound web filtering or traffic management in place for iOS devices, [see this article for more information.](doc:security-whitelisting-ip-addresses#client-traffic)<br /><br />Authentication requests will be directed through `*.auth0.com` moving forward.

### Can we use single app mode with this new authentication process?

> Yes. The authentication workflow will still continue to work while in single app mode.

### Why am I receiving an "email already exists" error when editing a user in Admin?

> Email addresses must be unique within an Organization. There is likely an existing user already associated to the email address.
