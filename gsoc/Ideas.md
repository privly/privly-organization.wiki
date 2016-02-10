# Warning #

We are in the process of updating the ideas list for 2016. This is the 2015 list.

# Overview #

The Privly Foundation builds a first-of-its-kind [[privacy application stack|System-Hierarchy]] for the web. If you are new to the Privly Project, you should first watch the [non-technical overview video](https://vimeo.com/83073455) and the [technical overview video](https://vimeo.com/83258935).

For a first-person demonstration of the stack's capabilities, try out the [Google Chrome Extension](https://chrome.google.com/webstore/detail/privly-content-extension/pkokikcdapfpkkkjpdaamjanniaempol) or [Firefox Extension](https://addons.mozilla.org/en-US/firefox/addon/privly/). You will need an account on either privlyalpha.org (invite only) or dev.privly.org (open for developers).

Prospective students should note that successful GSoC applications are built on understanding the architecture and context of the system-- the best projects can be ones that the current community hasn't yet thought about. So don't be afraid to propose your own!

Privly's core development areas can be broken into the following broad categories, but many ideas will be at the intersection of two or more of these development areas.

**Injectable Application Developers:** This is the biggest area where you can express your creativity as a developer. An injectable application is a Javascript application that is displayed inside an iframe on a potentially unsafe webpage. Injectable application developers work primarily in Javascript and HTML. Example ideas include: [Implement an Encrypted Rich Media Privly Application](#user-content-implement-an-encrypted-rich-media-privly-application-), [Implement a Chat Injectable Application](#user-content-implement-a-chat-privly-application-), [Develop Injectable App API for Host Pages (formatting, content length, etc)](#user-content-develop-injectable-app-api-for-host-pages-formatting-content-length-etc-). Read about injectable applications on [O'Reilly's Programming Blog](http://radar.oreilly.com/2013/07/securing-user-content-in-the-javascriptable-web.html).

**Extension Developers:** Extension developers build Privly's User Interface on top of web browsers. Extension developers work primarily in Javascript. Example ideas include [UX Development](#user-content-user-experience-engineering-), [Porting the Firefox Extension to Jetpack](#user-content-port-firefox-extension-to-jetpack-), [Developing Mobile](#user-content-advance-android-application-), [Add locally served injectable application support to the Safari Extension](#user-content-add-locally-served-injectable-application-support-to-the-safari-extension-), and building a [User Content Extensible Web Annotation System](#user-content-extensible-web-annotation-system-).

**Content Server Developers:** People who work on server side development primarily work on making it easier for any server technology to host for Injectable Applications. The applications viewable on web pages are Javascript applications making JSON requests to content servers for their referenced content. Content server developers can work with any server backend, but the most advanced content server is the [reference implementation content server][Web]. Server-side developers should note that the Privly Project does not build much dynamic functionality on the server side since an important element of the system is pushing content cryptography into the client. Keep this in mind if you want to develop on the server side.

## Mentors and Resources ##

We prefer you contact mentors on the [development mailing list][DevList] or on [IRC][IRC]. Please only contact people's personal email if there is a good reason why it can't be discussed openly. Non-mentor contributors to the project will want to know what you are working on so they can contribute from time to time.

**Mentors**  
[Sean McGregor][Sean] is the lead developer of the Privly project. He is the person to go to for questions on the overall architecture, as well as the [Chrome][Chrome] and [Firefox][Firefox] extensions. smcgregor on irc.freenode.net and privly@privly.org by email.  
[Shivam Verma][Shivam] maintains the [Android][android] application and was one of Privly's 2013 GSoC students before becoming a mentor in the 2014 GSoC.  
[Daniel Reichert][Daniel] develops privly-applications outside his work at the Oregon State University Open Source Lab.  

**Resources**  
Two of the Privly Foundation's board members will also be available for consultation during the summer.  
[Leslie Hawthorn][Leslie]  
[Carlos Jensen][Carlos]  
[Jen Davidson][Jen] (community manager, emeritus)    



### User Experience Engineering <a id="idea14-1"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]  
**Mentors** | [Sean][Sean], [Daniel][Daniel]  
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | The user experience of the Privly project is intended to be as seamless as possible, meaning you don't need to know when you are interacting with the Privly extension. This project aims to translate these ideals into reality. Only approach this project if you have an imagination for different ways of interacting with users on the extensible web. Challenging but fun!
**Skills needed** | Javascript experience is a requirement, but we can work with you to develop the UX skills for Cognitive Walkthroughs, Think-Alouds, and more. Proposals to this idea would benefit from including a link to a blog post of a think-aloud of the applicants first-use of a Privly system.
**Blueprints** | The [seamless posting](https://github.com/privly/privly-chrome/issues/70) issue is an excellent issue to begin building a proposal around. You can consider it your task to make the UI of the browser extension optional for performing any posting or reading tasks.
**Other resources** | [Here](https://github.com/privly/privly-chrome/issues/70) is an example UX issue. Compare Privly's current operation to [Mail Envelope](http://www.mailvelope.com/) and others and propose changes to the posting process.

### Implement an Encrypted Rich Media Privly Application <a id="idea16"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]  
**Mentors** | [Daniel][Daniel], [Sean][Sean]  
**Preferred communication** | You can either comment on the [GitHub issue](https://github.com/privly/privly-applications/issues/160) or Email the [development mailing list][DevList] discuss.
**Brief description** | Have you ever shared encrypted rich media? It is so difficult to do that very few people have. We have a [proof of concept](https://www.privly.org/content/new-experimental-application-splitimage) encrypted image sharing application built on Privly that drastically improves the UX of encrypted media sharing, but we need someone to develop the proof of concept into something ready for production. This project puts you into the center of developing a full application from design to production.
**Skills needed** | JavaScript experience. 
**Blueprints** | [see the blog post](https://www.privly.org/content/new-experimental-application-splitimage)
**Other resources** | You should read about [Data URIs](http://en.wikipedia.org/wiki/Data_URI_scheme) since these are how we render images that are decrypted client-side.

### Advance Android Application <a id="idea15"></a> ###

 |  | 
----|------|----
**Platform** | [Android][Android]
**Mentors** | [Shivam][Shivam], [Sean][Sean]  
**Preferred communication** | Comment on the [GitHub issue](https://github.com/privly/privly-android/issues/35), or Email the [development mailing list][DevList] to discuss.
**Brief description** | The Android version of Privly has been developed considerable functionality since it was first introduced in the 2013 Google Summer of Code, but these developments have been largely targeted at mirroring the functionality found on the Privly desktop clients. For this GSoC, we would like to encourage applicants to think beyond mirroring functionality to begin leveraging the mobile nature of the platform.
**Skills needed** | Android Development and Some Javascript.
**Blueprints** |  Coming Soon. In particular, we are interested in seeing proposals that facilitate secure exchange and verification of key sets among mobile users. While people are generally unskilled in exchanging and signing keys, people understand the implications of sharing contacts via phones. Your task here is to build the sharing facility via NFC and/or QR codes and to make this trusted database shareable with other platforms.
**Other resources** |  [GitHub issue](https://github.com/privly/privly-android/issues/35), [Why Johnny Can't Encrypt](http://www.cs.berkeley.edu/~tygar/papers/Why_Johnny_Cant_Encrypt/OReilly.pdf)

### Implement a Chat Privly Application <a id="idea6"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]  
**Mentors** | [Daniel][Daniel], [Sean][Sean]  
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | Privly's current injectable applications are oriented towards asynchronous communication, but the extensions work inside chat services like gchat and Facebook chat. Two approaches to adding synchronous communication to Privly are to implement an encrypted chat application using [OTR][OTR] or to build on top of old standards like IRC. If you build on IRC or WebRTC, then we expect most of the summer will focus on developing the user experience until it is as smooth as possible. If you build an [OTR][OTR] application, then we expect you to spend most of the time evaluating and documenting the security of the application.
**Skills needed** | JavaScript experience. 
**Hard Requirements** | This GSoC idea has additional requirements that must be satisfied before proposals will be reviewed: Complete all non-project "levels" in the [development guide](https://priv.ly/pages/develop.html#StartingWithBasics). If you are planning on working on the OTR app, you will need to fully specify the threat model before the application closes. Project mentors will be able to help you complete these requirements before the proposal period closes.  
**Blueprints** | [A related UX issue can be found on GitHub](https://github.com/privly/privly-applications/issues/161), [see discussion from last year](https://groups.google.com/forum/?fromgroups#!topic/privly/0EwlEzZ9Zss)
**Other resources** | If you base the proposal on IRC, you should plan on porting something like [qwebirc](http://webchat.freenode.net/). If you base the plan on OTR, you should plan on porting something like [CryptoCat](https://github.com/cryptocat/cryptocat).

### Develop Injectable App API for Host Pages (formatting, content length, etc) <a id="idea8"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Daniel][Daniel]  
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | An injectable application may expose a message-based API to the host page it is embedded into. This idea focuses on enabling the host page to appropriately influence the operation of the application.
**Skills needed** | JavaScript
**Blueprints** | Coming Soon
**Other resources** | See the [issue on GitHub](https://github.com/privly/privly-applications/issues/162)

### Add locally served injectable application support to the Safari Extension <a id="idea10"></a> ###

 |  | 
----|------|----
**Platform** | [Safari][Safari]
**Mentors** | [Sean][Sean], [Daniel][Daniel]  
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | The Safari extension currently inject remotely-served applications into the context of the host page. This prevents the opening of the extension to non-privly content servers due to security concerns. For this project you will add the [[PlainPost|Posts]] and [[ZeroBin]] injectable applications to the extensions so they don't have to execute remote code.
**Skills needed** | Strong in JavaScript
**Blueprints** | Task specific blueprint coming soon.
**Other resources** | This extension currently [does not have a maintainer](https://github.com/privly/privly-safari/issues/5), which is why it only provides basic support for a remotely-delivered Privly application. If you want to adopt this project you should first prove your Safari development competency by demonstrating injection of a locally-served privly-application.

### Port Firefox Extension to JetPack <a id="idea11"></a> ###

 |  | 
----|------|----
**Platform** | [Firefox][Firefox]  
**Mentors** | [Daniel][Daniel], [Sean][Sean]  
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | The Firefox extension is built on top of Mozilla's Xul-type extensions but over the last 4 years Mozilla has been increasing support for a different type of extension while not building out their old Xul infrastructure. This means old Xul-style extensions are less secure and not fully-featured. Your task with this GSoC idea is to build a Firefox extension on top of Mozilla's JetPack instead of the old Xul style. This project *requires* prior experience with JavaScript because there will be no time to figure out both JavaScript and extension frameworks.
**Skills needed** | Strong in JavaScript, experience with Firefox Extensions is desirable.
**Blueprints** | See the [Firefox][Firefox] extension for the reference implementation. You will begin with rewriting the content scripts before implementing the new UI on JetPack.
**Other resources** | See the [issue](https://github.com/privly/privly-firefox/issues/38) on GitHub and the [migration guide](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/XUL_Migration_Guide) from Mozilla.

### Extensible Web Annotation System <a id="idea12"></a> ###

 |  | 
----|------|----
**Platform** | [Firefox][Firefox], [Chrome][Chrome]
**Mentors** | [Sean][Sean], [Daniel][Daniel]
**Preferred communication** | Email the [development mailing list][DevList] to discuss.
**Brief description** | Browser extensions that modify web pages either look for a fixed string to modify (Privly) or they pre-store an [xpath](http://en.wikipedia.org/wiki/XPath) to the modified contents of their application (Mailvelope, ShadowCrypt, etc). Your task in this project is to build a shared database for all extensions that accepts xpath expressions for including and excluding regions for extension operations. A stronger proposal will include tactics on combating [sybil attacks](http://en.wikipedia.org/wiki/Sybil_attack) and preventing the storage of private information in extension-contributed xpath expressions.
**Skills needed** | Strong in JavaScript
**Blueprints** | Coming soon.
**Other resources** |[A short video showing how you can get an xPath on Chrome](https://www.youtube.com/watch?v=vCNLPHP3E_U).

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
[IRC]: https://priv.ly/pages/develop.html#Communication "IRC information"

[OTR]: http://www.cypherpunks.ca/otr/ "Off-the-Record"
[PGP]: http://en.wikipedia.org/wiki/Pretty_Good_Privacy "Pretty Good Privacy"