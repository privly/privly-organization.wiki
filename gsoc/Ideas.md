# Overview #

The Privly Foundation builds a first-of-its-kind [[privacy application stack|System-Hierarchy]] for the web. If you are new to the Privly Project, you should first watch the [non-technical overview video](https://vimeo.com/83073455) and the [technical overview video](https://vimeo.com/83258935).

For a first-person demonstration of the stack's capabilities, try out the [Google Chrome Extension](https://chrome.google.com/webstore/detail/privly-content-extension/pkokikcdapfpkkkjpdaamjanniaempol) or [Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/privly/).

Prospective students should note that successful GSoC applications are built on understanding the architecture and context of the system-- the best projects can be ones that the current community hasn't yet thought about. So don't be afraid to propose your own!

Privly's core development areas can be broken into the following broad categories, but many ideas will be at the intersection of two or more of these development areas.

**Infrastructure Developers:** People who work on infrastructure work on critical development needs. These can be wide ranging in nature. An example includes the ["Continuous Integration"](#idea11) idea.

**Injectable Application Developers:** This is the biggest area where you can express your creativity as a developer. An injectable application is a Javascript application that is displayed inside an iframe on a potentially unsafe webpage. Injectable application developers work primarily in Javascript and HTML. Example ideas include: [Implement a Chat Injectable Application](#idea6), [Develop Injectable App API for Host Pages (formatting, content length, etc)](#idea8). Read about injectable applications on [O'Reilly's Programming Blog](programming.oreilly.com/2013/07/securing-user-content-in-the-javascriptable-web.html).

**Extension Developers:** Extension developers build Privly's User Interface and [[Communication Channel]] on top of web browsers. Extension developers work primarily in Javascript. Example ideas include [UX Development](#idea14-1), [Develop Mobile Version of Privly](#idea2), [Build Abstracted Message Library for Browser Extensions](#idea7), and [Add locally served injectable application support to the Safari Extension](#idea10).

**Content Server Developers:** People who work on server side development primarily work on making it easier for any server technology to host for Injectable Applications. The applications viewable on web pages are Javascript applications making JSON requests to content servers for their referenced content. Content server developers can work with any server backend, but the most advanced content server is the [reference implementation content server][Web]. An example idea is [Building a Drupal Module](#idea9). Server-side developers should note that the Privly Project does not build much dynamic functionality on the server side since an important element of the system is pushing content cryptography into the client. Keep this in mind if you want to develop on the server side.

## Mentors and Resources ##

We prefer you contact mentors on the [development mailing list][DevList] or on [IRC][IRC]. Please only contact people's personal email if there is a good reason why it can't be discussed openly. Non-mentor contributors to the project will want to know what you are working on so they can contribute from time to time.

**Mentors**  
[Sean McGregor][Sean] is the lead developer of the Privly project. He is the person to go to for questions on the overall architecture, as well as the [Chrome][Chrome] and [Firefox][Firefox] extensions. smcgregor on irc.freenode.net and privly@privly.org by email.   
[Jen Davidson][Jen] is Privly's community manager and is working to build out the community infrastructure for the project. She is a great person to ask about community resources, or to find out who you should talk to about a problem. jenerator on irc.freenode.net and community@privly.org by email.  
[Hery Ratsimihah][Hery] maintains the [iOS][iOS] application and was one of Privly's 2013 GSoC students.  
[Shivam Verma][Shivam] maintains the [Android][android] application and was one of Privly's 2013 GSoC students.  

**Resources**  
Two of the Privly Foundation's board members will also be available for consultation during the summer.  
[Leslie Hawthorn][Leslie]  
[Carlos Jensen][Carlos]  

### Extensible Web Annotation System <a id="idea12"></a> ###

 |  | 
----|------|----
**Platform** | [Firefox][Firefox], [Chrome][Chrome]
**Mentors** | [Sean][Sean]
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | Browser extensions that modify web pages either look for a fixed string to modify (Privly) or they pre-store an [xpath](http://en.wikipedia.org/wiki/XPath) to the modified contents of their application (Mailvelope, ShadowCrypt, etc). Your task in this project is to build a shared database that accepts xpath expressions for including and excluding regions for extension operations. A stronger proposal will include tactics on combating [sybil attacks](http://en.wikipedia.org/wiki/Sybil_attack) and preventing the storage of private information in extension-contributed xpath expressions.
**Skills needed** | Strong in JavaScript
**Blueprints** | Coming soon.
**Other resources** | todo

### User Experience Engineering <a id="idea14-1"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | The user experience of the Privly project is intended to be as seamless as possible, meaning you don't need to know when you are interacting with the Privly extension. This project aims to translate these ideals into reality. Only approach this project if you have an imagination for different ways of interacting with users on the extensible web. Challenging but fun!
**Skills needed** | User experience engineering and Javascript experience.
**Blueprints** | Coming soon
**Other resources** | [Here](https://github.com/privly/privly-chrome/issues/70) is an example UX issue. Compare Privly's current operation to [Mail Envelope](http://www.mailvelope.com/) and others and propose changes to the posting process.


### Implement a Chat Privly Application <a id="idea6"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | Privly's current injectable applications are oriented towards asynchronous communication, but the extensions work inside chat services like gchat and Facebook chat. Two approaches to adding synchronous communication to Privly are to implement an encrypted chat application using [OTR][OTR] or to build on top of old standards like IRC. If you build on IRC or WebRTC, then we expect most of the summer will focus on developing the user experience until it is as smooth as possible. If you build an [OTR][OTR] application, then we expect you to spend most of the time evaluating and documenting the security of the application.
**Skills needed** | JavaScript experience. 
**Blueprints** | [see discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/0EwlEzZ9Zss)
**Other resources** | If you base the proposal on IRC, you should plan on porting something like [qwebirc](http://webchat.freenode.net/). If you base the plan on OTR, you should plan on porting something like [CryptoCat](https://github.com/cryptocat/cryptocat).

### Develop Injectable App API for Host Pages (formatting, content length, etc) <a id="idea8"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | An injectable application may expose a message-based API to the host page it is embedded into. This idea focuses on enabling the host page to appropriately influence the operation of the application.
**Skills needed** | JavaScript and documentation
**Blueprints** | [see discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/0EwlEzZ9Zss)
**Other resources** |

### Add locally served injectable application support to the Safari Extension <a id="idea10"></a> ###

 |  | 
----|------|----
**Platform** | [Safari][Safari]
**Mentors** | [Sean][Sean]
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | The Safari extension currently inject remotely-served applications into the context of the host page. This prevents the opening of the extension to non-privly content servers due to security concerns. For this project you will add the [[PlainPost|Posts]] and [[ZeroBin]] injectable applications to the extensions so they don't have to execute remote code.
**Skills needed** | Strong in JavaScript
**Blueprints** | Task specific blueprint coming soon.
**Other resources** | 

### Port Firefox Extension to JetPack <a id="idea11"></a> ###

 |  | 
----|------|----
**Platform** | [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Daniel][Daniel]
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | The Firefox extension is built on top of Mozilla's Xul-type extensions but over the last 4 years Mozilla has been increasing support for a different type of extension while not building out their old Xul infrastructure. This means old Xul-style extensions are less secure and not fully-featured. Your task with this GSoC idea is to build a Firefox extension on top of Mozilla's JetPack instead of the old Xul style. This project *requires* prior experience with JavaScript because there will be no time to figure out both JavaScript and extension frameworks.
**Skills needed** | Strong in JavaScript
**Blueprints** | See the [Firefox][Firefox] extension for the reference implementation. You will begin with rewriting the content scripts before implementing the new UI on JetPack.
**Other resources** | See the [issue](https://github.com/privly/privly-firefox/issues/38) on GitHub and the [migration guide](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/XUL_Migration_Guide) from Mozilla.

## Template ##

### Title ###
 |  | 
----|------|----
**Platform** | Which Privly project this applies to – Chrome, Firefox, Safari, Opera, Mobile, Web, Cross-platform
**Mentors** | Names of people willing to mentor this project
**Preferred communication** | IRC/Nick; e-mail to [privly](http://groups.google.com/group/privly); private e-mail to me@domain.com; skype to my.name
**Brief description** | One paragraph narrative description of project
**Skills needed** | Any specific useful skills or knowledge (other than basics).
**Blueprints** | Links to blueprints or detailed descriptions
**Other resources** | Links to references, supporting material, relevant standards, partner organizations, examples of use cases...



[Sean]: http://www.linkedin.com/in/seanbmcgregor "Sean McGregor"
[Jen]: http://www.linkedin.com/profile/view?id=51003889 "Jen Davidson"
[Leslie]: http://hawthornlandings.org/about-2/ "Leslie Hawthorn"
[Carlos]: http://eecs.oregonstate.edu/people/jensen "Carlos Jensen"
[Hery]: https://github.com/hery "Hery Ratsimihah"
[Shivam]: http://www.linkedin.com/in/shivamverma "Shivam Verma"
[Daniel]: www.linkedin.com/pub/daniel-reichert/65/444/987 "Daniel Reichert"

[Chrome]: https://chrome.google.com/webstore/detail/privly-content-extension/pkokikcdapfpkkkjpdaamjanniaempol "Chrome Extension Download"
[Android]: https://github.com/privly/privly-android "Android Repository"
[Opera]: https://github.com/privly/privly-opera "Opera Repository"
[Firefox]: https://github.com/privly/privly-firefox "Firefox Repository"
[Drupal]: https://github.com/privly/privly-drupal "Drupal Repository"
[Test]: https://github.com/privly/privly-test "Test Repository"
[Library]: https://github.com/privly/privly-library "Library Repository"
[Web]: https://github.com/privly/privly-web "Rails Repository"
[ZeroBin]: https://github.com/privly/ZeroBin "ZeroBin Repository"
[Safari]: https://github.com/privly/privly-safari "Safari Repository"
[Greasemonkey]: https://github.com/privly/privly-greasemonkey "Greasemonkey Repository"
[IE]: https://github.com/privly/privly-ie "IE Repository"
[IOS]: https://github.com/privly/privly-ios "ios Repository"
[Library-Gem]: https://github.com/privly/privly-library-gem "Library Repository"

[DevList]: http://groups.google.com/group/privly "Development Mailing List"
[IRC]: http://www.privly.org/content/irc "IRC information"

[OTR]: http://www.cypherpunks.ca/otr/ "Off-the-Record"
[PGP]: http://en.wikipedia.org/wiki/Pretty_Good_Privacy "Pretty Good Privacy"