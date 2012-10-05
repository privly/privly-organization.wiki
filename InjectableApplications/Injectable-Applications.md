# Injectable Applications

When Privly injects content into a host page in place of a Privly-type hyperlink, the resulting content is displayed within a web application. This page contains a list of finished or in-development applications. Expanding the injectable application offerings is the major effort of [[Horned]]. For more information on the implementation of these applications, read: [[Viewing and Posting Applications|Viewing-and-Posting-Applications]]. Two types of applications may be injected into host pages:

## Unprivileged

Unprivileged applications are apps that will not have access to the encryption library API. A remote server will always have control over their rendering and scripting environment.

* [[Posts]]: [Privly-Web's](https://github.com/privly/privly-web) Proof-of-Concept endpoint

## Privileged

Privileged applications will eventually have access to the encryption library API. These applications will be served directly by the extension. 

* [[ZeroBin]]: Link-key encryption

# Style Guide

Injectable applications need to abide by the (non-exhaustive) list of rules below in order to be added to the extensions and listed as "safe" for the cryptographic API.

* The applications are currently hosted remotely by Privly, but we are going to package them directly into the extensions (or their checksums) once they reach maturity. The applications must be capable of running without template rendering. Build your applications to use data, not rendered templates. These concepts draw significant inspiration from [Unhosted](http://unhosted.org/).
* [Injectable Applications](Injectable-Applications) should identify themselves with a tooltip to indicate that they are not a natural element of the page in which they embedded.