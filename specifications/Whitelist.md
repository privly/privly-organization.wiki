Status: **developing**  
There is currently only a single hard-coded full-trust white list. We are adding support for the "some trust" list now.

Whitelisting in Privly assigns a trust level to [[Privly-type links|URL-Specification]]. Given that user concern for tracking is dependent on the host site (users tracking users on Facebook is worse than on nytimes.com), how Privly runs will be dependent on both the Privly link's host, and the host site's domain.

## Trust Levels (For Privly-Type Content Hosts)

Every domain will operate under one of three "Trust Levels." Descriptions of each trust level are provided below.

**Full Trust**

Full-Trust hosts abide by the [[Privly Host Guidlines|Privly-Host-Guidlines]]. User's can remove domains from this tier of trust, but they cannot add domains not found on the default whitelist. The current defaults include:
* priv.ly
* dev.privly.org
* localhost
* privlyalpha.org
* privlybeta.org
* localhost:3000

**Some Trust**

Some-Trust domains are manually added to the trusted list by the user

**Untrusted**

Untrusted domains are any domain not explicitly marked for "Some Trust" or "Full Trust"

## Injection Configuration (For Host Sites)

Every host site will be configurable according to these settings:

1. Inject Full Trust links only, all others are placed into passive mode
1. Inject Full Trust and Some Trust links, all others are placed in passive mode
1. Inject none, put all links in [[Passive Mode|Modes-Of-Operation]]
1. Deactivate Privly

Sites will all default to setting (2). Settings will be stored in the host site's cookie store, which will prevent the extension from storing a browsing history.

The operation mode toggle button will switch between modes (2) and (4), and changes to this mode will be remembered in the cookie store. 

Users will be able to manage their whitelists beginning in [[Masked Owl|Masked]]. 

[See Also: [Why the Privly Server?](http://www.privly.org/content/why-privly-server)) and [[Modes of Operation|Modes-Of-Operation]]