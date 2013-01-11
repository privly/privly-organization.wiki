# System Hierarchy

Building secure applications on top of web browsers requires significant "separation of concerns." Following the inspiration of extension sandboxing and [Unhosted Web Apps](http://unhosted.org/), Privly is working with several layers of permissions in building the system. The ordering of "trust," from lowest to highest is:

1. Host pages, like Gmail and Facebook. We modify host pages through [Content Scripts](https://addons.mozilla.org/en-US/developers/docs/sdk/1.5/dev-guide/addon-development/web-content.html), which are assumed to be as trustworthy as the pages in which they run.
1. Content servers, which host the content.
1. [Injectable Applications](Injectable-Applications), which are the applications we inject into web pages. Think of these as our "little world" inside host pages. The [Same Origin Policy](http://en.wikipedia.org/wiki/Same_origin_policy) protects these applications from the scripting environment of host web pages.
1. The extension, which has access to all the host pages and injectable applications via message passing, but they don't operate in the same scripting environment as either.
1. The cryptography library, which will only communicate with the extension via an API.

## Host Page

The host page could be any web application on the internet. Consequently, the host page is not given any trust. All messages and events from the host pages are ignored by the extension. The primary point of interaction with the host page is to inject the [Content Scripts](https://addons.mozilla.org/en-US/developers/docs/sdk/1.5/dev-guide/addon-development/web-content.html) [privly.js](https://github.com/privly/privly-firefox/blob/master/chrome/content/privly.js). The content script handles searching host pages for the [injectable URL](URL-Specification), and then creates the iframe for the injectable application. The injectable application will then ask the host page to resize the iframe to match the height of its content.

## Content Server

The content servers contain content intended for injectable applications. In general they should present data-only endpoints, but in cases where users do not have the extension installed, they should present a fallback web application.

Any server could potentially host Privly content. The [reference implementation](https://github.com/privly/privly-web) content server adds authorization and authentication functionality, but a [static server](http://seanbmcgregor.com/privly/2012/12/21/Setting-Jekyll-Up-For-Privly/) could host Privly content.

## Injectable Applications

The [Injectable Applications](Injectable-Applications) are trusted and studied applications with known security and privacy guarantees. By limiting the operations the applications can perform, we can provide security guarantees for user data and cryptographic identities. The injectable application will be permitted to make requests to the extension's API with message passing.

The only element of interaction between the Injected Application and the host page is a message from the injected application to the host page containing the height of the content. The content script found in the host page will then resize the iframe so that its height matches the message sent by the application. Future versions may allow the host page to send formatting instructions, but this is not currently in the scope of development.

A second use case of the injected applications is to generate a new link for injection into the host page. These "[posting](Posting-Application)" applications will typically not be viewed in host pages. The preferred method of viewing these applications is to open them in an element of the UI that is only accessible to pages opened by the extension.

## The Extension

Browser extensions typically have permissions to message any web page opened in the browser, and they are (or must be) protected from the potentially malevolent code of host pages and untrusted Injectable Applications. The extension handles injections of the content scripts, and the posting process. Once the injected application is running in a host page, it may make requests to the extension using the message passing interface of the browser. The extension layer will act as gatekeeper between the injected application and the cryptography API.

## The Cryptography Library

We are using Mozilla's [NSS Library](http://www.mozilla.org/projects/security/pki/nss/) to provide a set of cryptographic primitives for injectable applications. The extension will act as gatekeeper to the library, which will pass permissioned requests on to the compiled cryptography library. The initial version will support a subset of the operations capable of NSS, until Privly matures as a software and organizational solution to content privacy. We are likely going to start with basic [public and private key API](Encryption-API), but through the use of injectable applications, advanced sharing and security concepts become a possibility.

## Diagrams

The following diagrams show the general activities carried out in the reading and posting processes. Injectable applications will follow these steps exactly as shown below. For specific examples, look at the [[injectable applications]].

**Encountering Content**

This process is for injecting content directly into host pages.

1. The extension injects a content script into the host page.
1. The content script finds a Privly-type link and injects it into the host page.
1. The injectable application requests the content from the content server.
1. The content server returns the content to the injectable application.
1. The injectable application requests cryptographic operations from the extension.
1. The extension passes the cryptographic request onto the compiled library.
1. The compiled library returns the cryptographic result to the extension.
1. The extension passes the cryptographic result to the injectable application.
1. The injectable application tells the host page the height of the application's content

<center>
<pre>

      ________________________ Inject Content Script ______________________                                       
     \/                                                                   |                                       
 ____________                     ___________                       ______|____                       ___________ 
|            |  >--Inject App --> |         | >--Crypto Request--> |           | >--Crypto Request--> |          |
|  Host Page |                    | Inj.App |                      | Extension |                      | Compiled |
|            |  &lt;--iframe size--&lt; |         | &lt;-- Crypto Result--&lt; |           | &lt;-- Crypto Result--&lt; | Library  |
|____________|                    |_________|                      |___________|                      |__________|
                                    |     /\                                                                      
                          Content Req.    Ciphertext                                                              
                                   \/      |                                                                      
                                  ____________                                                                    
                                 |            |                                                                   
                                 |  Content   |                                                                   
                                 |  Server    |                                                                   
                                 |____________|                                                                   
</pre>
</center>

**Posting New Content**

This process is for generating a new Privly-type link directly from the extension.

1. The user initiates the posting process and types content into the injectable application.
1. The injectable application makes cryptographic requests to the extension.
1. The extension passes the cryptographic request onto the compiled library.
1. The compiled library returns the ciphertext to the extension.
1. The extension passes the ciphertext to the injectable application.
1. The injectable application sends the ciphertext to the content server.
1. The content server returns the content URL to the injectable application.
1. The injectable application passes the content URL onto the extension.
1. The extension places the content URL into the host page.

<center>
<pre>
 ____________                       ____________________________________________                       ___________
|            |                      |                                          | >--Crypto Request--> |          |
|  Host Page |                      |                Extension                 |                      | Compiled |
|            |  &lt;---Content URL---&lt; |                                          | &lt;-- Ciphertext ----&lt; | Library  |
|____________|                      |__________________________________________|                      |__________|
                                       /\                |            /\                                          
                                Crypto Request     Ciphertext        Content URL                                  
                                        |               \/            |                                           
 ____________                       ____________________________________________                                  
|            |                      |                                           |                                 
|   User     |  >--User Content---> |              Injectable App               |                                 
|            |                      |                                           |                                 
|____________|                      |___________________________________________|                                 
                                            |                       /\                                            
                                        Ciphertext              Content URL                                       
                                            \/                       |                                            
                                    ____________________________________________                                  
                                    |                                           |                                 
                                    |              Content Server               |                                 
                                    |                                           |                                 
                                    |___________________________________________|                                 
</pre>
</center>

