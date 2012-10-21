# Injectable Applications

When Privly injects content into a host page in place of a Privly-type hyperlink, the resulting content is displayed within a web application. This page contains a list of finished or in-development applications. Expanding the injectable application offerings is the major effort of [[Horned]]. For more information on the implementation of these applications, read: [[Viewing and Posting Applications|Viewing-and-Posting-Applications]]. The current list of injectable applications are:

* [[Posts]]: [Privly-Web's](https://github.com/privly/privly-web) Proof-of-Concept endpoint
* [[ZeroBin]]: Link-key encryption
* [[Group Encryption]]: Strong-encryption for groups of users

# Style Guide

## Cryptographic Philosophy

1. Private keys are not exported unencrypted from the cryptography library.
1. Keys applied to more than one injectable link should be encrypted by public keys before being transfer from content servers to the browsers. The encryption of the content keys should usually be performed by the user creating the content behind the link.
1. Keys applied to more than one injectable link should not be decrypted within Javascript. Javascript is not a safe environment to process protected information which has implications beyond the immediate content being displayed. 
1. Cryptographic operations involving an **encrypted** key that is applied to more than one injectable link require library compositions (more than one cryptography operation performed in the library in sequence before returning the result to Javascript). Contact the library developers if you have a proposed API composition you want added to the library.

## Rules

Injectable applications need to abide by the (non-exhaustive) list of rules below in order to be added to the extensions and listed as "safe" for the cryptographic API.

* The injectable application may not generate `get` or `post` requests aside from requests for content or keys associated with the link.
* The applications are currently hosted remotely by Privly, but we are going to package them directly into the extensions (or their checksums) once they reach maturity. The applications must be capable of running without template rendering. Build your applications to use data, not rendered templates. These concepts draw significant inspiration from [Unhosted](http://unhosted.org/).
* [Injectable Applications](Injectable-Applications) should identify themselves with a tooltip to indicate that they are not a natural element of the page in which they are embedded. Users need to know when the content they are viewing is not a natural element of the page.
* You must be able to click on the application to view the application without being inside a host page. This is how users can determine the origin of content.

## Good Design

This list of design concerns for injectable applications.

* Account for these layout cases when the application is injected into a host page:
 * The user does not have access to either the underlying keys or content (server responds with "unauthorized"). If the server is doing its job properly, the application will not know whether the user is unauthorized or the content doesn't exist.
 * The user is unable to decrypt the content or keys
 * The user has full access to the content and keys and all operations are successful
* Account for all the layout cases above when the application is viewed outside an iframe.
* Account for all the layout cases above when the application is viewed on a mobile device (none of the current applications do this properly...).
* If the application is delivered remotely (not recommended once we have local storage implemented), don't have the request for the application send any of the content information. Put the content URLs on the anchor text. Anchor text is never sent to remote servers.
* Don't make an application that demands attention. It should be a natural element of any page in which it is presented. Your use case should activate when the user's mouse interacts with the iframe, which does not include incidental pans over the iframe.

# See Also

[[Viewing and Posting Applications]], [[Posting Application]]