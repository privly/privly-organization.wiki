Status: **testing**  

Working Draft for Version 2, "[[Horned Owl|Horned]]," URL format.

### Revision History

* Version 1.1 (**Current**): Removed parameters specific to [[injectable applications]].  
* Version 1.0: First draft.

## Revision History

This draft is currently being implemented in the Google Chrome Extension and it uses more advanced system concepts such as message passing between different layers of the [[system hierarchy]]. The old specification is now considered deprecated, but this specification is a superset of the old specification, so everything should continue working.

* Working Draft for Version 4, "[[Horned Owl|Horned]]," URL format: Introduces Injectable Application Selection
* Working Draft for Version 1, "[[Barn Owl|Barn]]," URL format: Basic URL format

***

## Domains:

Privly will support any domain, but initially we will have a short default [[whitelist|Whitelist]] for automatic injection. The whitelist combined with the user preferences will set the link's [mode of operation](link-operation-modes).

Developers can currently [[modify their whitelist|Manually-Adding-Domains-to-the-Whitelist]].

***

## Parameters

The URL format for [[Horned]] places parameter strings in the URL anchor as well as the parameter string. Parameters in the anchor text are never sent to the remote server, whereas server parameters are. In cases where the parameter is specified in both the parameter string and the anchor text, the anchor parameter is ignored.

There are three types of parameters, outlined below.

### Content Script Parameters

The content script parameters give additional instructions to the content script on how to handle a Privly-type link. Only one of these parameters is currently required. The other parameters influence the operation mode of the link.

* `privlyInject1` (Required): Indicates the link is capable of being injected.
* `privlyBurntAfter`: specifies a time in seconds in the Unix epoch until the content is likely destroyed on the remote server. Destruction of the content should result in a change of message, but not a request to the remote server for the content
* `privlyBurntMessage`: Display this message if the content was burnt, as ndicated by the burnAfter parameter.
* `privlyPassiveMessage`: Display this message when the extension is in passive mode.
* `privlyPassive`: Forces the link into passive mode 
* `privlyExclude`: Force the link to not be replaced or put into passive mode

### Extension Parameters

When the injectable application is served from remote code, the injected application's iframe has the same source URL as the URL found on the host page. When the user has a Privly extension installed, it is preferable to not execute the remote code, and the application is instead served directly from the extension. Serving the application locally means it is no longer served from the same domain as the content server. Since the domain of the injected application does not match its content, a cross domain request must be made by the extension.

* `privlyInjectableApplication`: Indicates which application should be served from local storage if it is available. If the injectable application is not found in local storage, then it is either not injected or it allows the content server to deliver the application code. Applications may only be served with remote code if the user is a developer. Remote code execution will be disabled for users who don't explicitly turn it on.
* `privlyDataURL`: The injected web application fetches the content from this URL. When the application is injected by an extension, the content found at this URL will be messaged to this application from the extension. If this parameter is not specified, the data URL is assumed to be the complete URL with the addition of the parameter `format=json`.

### Injectable Application Parameters

[[Injectable applications]] often place configuration parameters on the URLs added to host pages. These special parameters need to be available to the injectable application when they are injected into the host page. The injected application will either be served from the extension directly or from the domain hosting the content. When the extension serves the application locally, it must provide the original link to the injectable application.

* `privlyOriginalURL`: The original link found in the host page. This link is broken up by the injected application.

For more information about the parameters required by injectable applications, look at specific [[injectable applications]].

***

## Discussion

This version introduces the selection of an injectable application in the URL. Future versions should have the content server determine the injectable application without the link needing to specify it. Putting the application name into the hyperlink provides the host page with knowledge of the type of data behind the link.

