***Status:*** Under development

Posts are the [[injectable application|Injectable-Applications]] endpoint developed for the Proof-of-Concept of Privly. Posts do not implement any content cryptography. The current effort for posts is to refactor it into an application we can eventually serve directly from the extension. At that time we will be able to move the Posts endpoint to the [[Privileged Track|Injectable-Applications]].

Posts were developed as a Ruby on Rails application. We need to refactor:

* Package all the templates and scripts together into a static application (no templating) and make it indifferent to where the content is stored
* Render the posted Markdown on the client
