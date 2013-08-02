These specifications discuss and outline the integration points between different components of the Privly system. The specifications are designed to support integration across different types of platforms.

[[Injectable Applications]] integrate with content servers, browser extensions, and mobile apps. The integration points require several APIs to be supported.

**Creating new content**

* [[Posting Applications|Posting-Application]]: Generating new links directly from the extensions
* [[Communication Channel|Communication-Channel]]: The communication channel between the [[injected applications|Injectable-Applications]] and privileged code.
* [[Encryption API|Encryption-API]]: Injectable apps can make use of native (non-JavaScript) code for stronger cryptography.

**Reading Existing Content**

* [[Communication Channel|Communication-Channel]]: The communication channel between the [[injected applications|Injectable-Applications]] and privileged code.

**Integration with Host Page**

* [[URL Specification|URL-Specification]]: The URL parameters recognized by Privly.
* [[Whitelisting|Whitelist]]: User controls for determining who they trust.
* [[Link Operation Modes|Link-Operation-Modes]]: What happens to links when they are encountered by the extensions.
* [[iframe resizing|iframe-resizing]]: How iframes are resized within the host page

**Future Specifications**

* [[Identity System|Identity-System]]: How web servers will know who you are for authorizing content.
* [[Group Encryption|Group-Encryption]]: More secure sharing concepts.
* [[Peer-to-Peer|Peer-To-Peer]]: Making the system difficult to shutdown.
