The development focus is to push towards a 1.0 Release across all browsers.
This requires more development on some platforms, while others only require
an outside audit of the security of the platform. This release target is
independent of releasing individual Privly applications, which are released 
across all platforms simultaneously. Since the platform is backend-agnostic,
the release target also assumes no functionality implemented server-side.

Minimum requirements include:

* (1) Compatibility with the privly-applications bundle as served from the local extension.
* (2) The ability to assign the users chosen content servers.
* (3) The ability to whitelist domains for network requests.

Platforms only requiring a security audit:

* Chrome
* Opera

Platforms requiring completion of (2) and (3):

* Firefox (this functionality will be merged from a fork shortly)
* Android
* iOS

All other platforms are not near completion.
