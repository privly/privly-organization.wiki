## Viewing Content from the Extension

The following is the link viewing process for Privly links which are already injected into the host page. A link is injected into the host page when the extension creates an iframe in place of the link. For information on link formats, setting up the viewing iframe, and how the iframes are opened, see: [[URL Specification|URL-Specification]], [[iframe resizing|Iframe-Resizing]], and [[Whitelist]].

## Injectable Applications

The injected iframe, like all HTML iframes, is a complete application. It has its own scripting environment and data access restrictions. There will be two kinds of applications injectable into the web page.

### Remotely Served Application

Remotely served applications are iframes whose source is served from a remote web server. They will have no access to the user's private or public key. For more information, see: [Injectable Applications|Injectable-Applications]

### Locally Served Application

Locally served applications are ones packaged into the distribution of each extension. Future versions will support downloadable applications independent of the Privly extension distribution. TThey will have access to the user's private or public key. For more information, see: [Injectable Applications|Injectable-Applications]

## Posting from the Extension

Any application can potentially generate a [[Privly-type link|URL-Specification]]. This section outlines how to build a posting application for integration with the Privly family of applications.

### Posting Process API

A user will be able to specify any posting application by giving the extension the application's address. The extension will come with several pre-packaged posting applications which are served directly from the extensions, but will also allow the user to specify their own posting applications. The high-level process for posting a [[Privly-type link|URL-Specification]] is:

1. The user selects the form element they want to post the link to
1. The extension opens an iframe for the current posting application and messages the current contents of the host page's form element.
1. When interaction with the posting iframe completes, it fires a `privlyUrl` event (see below)
1. The extension places the URL into the host page's form element
1. The extension closes the posting application's iframe

Example Posting Application Event:
    
    var url = "" //the Privly formatted URL
    var element = document.createElement("privlyEventSender");  
    element.setAttribute("privlyUrl", url);  
    document.documentElement.appendChild(element);  
    var evt = document.createEvent("privlyEvents");  
    evt.initEvent("PrivlyUrlEvent", true, false);  
    element.dispatchEvent(evt);

When we integrate the compiled encryption library, the posting applications will have full API access to the user's public and private key. Most users will only use the pre-packaged applications, but they will have the option of using posting applications hosted on remote servers.

See Also: [[List of Current Injectable Applications|Injectable-Applications]]
