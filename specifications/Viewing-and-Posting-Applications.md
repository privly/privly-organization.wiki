## Viewing Content from the Extension

The following is the link viewing process for Privly links which are already injected into the host page. A link is injected into the host page when the extension creates an iframe in place of the link. For information on link formats, setting up the viewing iframe, and how the iframes are opened, see: [[URL Specification|URL-Specification]], [[iframe resizing|Iframe-Resizing]], and [[Whitelist]].

## Injectable Applications

The injected iframe, like all HTML iframes, is a complete application. It has its own scripting environment and data access restrictions. There will be two kinds of applications injectable into the web page.

### Remotely Served Application

Remotely served applications are iframes whose source is served from a remote web server. They will have no access to the user's private or public key. For more information, see: [Injectable Applications|Injectable-Applications]

### Locally Served Application

Locally served applications are ones packaged into the distribution of each extension. Future versions will support downloadable applications independent of the Privly extension distribution. TThey will have access to the user's private or public key. For more information, see: [Injectable Applications](Injectable-Applications)

## Posting from the Extension

Any application can potentially generate a [[Privly-type link|URL-Specification]]. [This](Posting-Application) section outlines how to build a posting application for integration with the Privly family of extensions.