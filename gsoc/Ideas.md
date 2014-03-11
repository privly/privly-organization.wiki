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
[Sanchit Karve][Sanchit] develops the [Opera extension][Opera]. He is an excellent resource for systems security, and questions for the mobile use case.  
[Jen Davidson][Jen] is Privly's community manager and is working to build out the community infrastructure for the project. She is a great person to ask about community resources, or to find out who you should talk to about a problem. jenerator on irc.freenode.net and community@privly.org by email.  
[Hery Ratsimihah][Hery] maintains the [iOS][iOS] application and was one of Privly's 2013 GSoC students.  
[Shivam Verma][Shivam] maintains the [Android][android] application and was one of Privly's 2013 GSoC students.  

**Resources**  
Two of the Privly Foundation's board members will also be available for consultation during the summer.  
[Leslie Hawthorn][Leslie]  
[Carlos Jensen][Carlos]  

### "Continuous Integration System" <a id="idea11"></a> ###

 |  | 
----|------|----
**Platform** | Any
**Mentors** | [Sean][Sean], [Sanchit][Sanchit]
**Preferred communication** | Email the [development mailing list][DevList] discuss. See [this thread](https://groups.google.com/forum/?fromgroups#!topic/privly/iimgyei_Sb8).
**Brief description** | Build the framework upon which we can monitor which test are passing or failing across platforms. A consistent testing framework that integrates tests from the [host page tests][Test], extension tests, and [content server][Web] would greatly speed development by preventing regressions.
**Skills needed** | Javascript experience and ability to build testing environments.
**Blueprints** | [Discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/iimgyei_Sb8) and [documentation](https://github.com/privly/privly-organization/wiki/Testing)
**Other resources** | [Grunt](http://gruntjs.com/), [TravisCI](https://travis-ci.org/)

### User Experience Engineering <a id="idea14-1"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Sanchit][Sanchit], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | The user experience of the Privly project is intended to be as seamless as possible, meaning you don't need to know when you are interacting with the Privly extension. This project aims to translate these ideals into reality. Only approach this project if you have an imagination for different ways of interacting with users on the extensible web. Challenging but fun!
**Skills needed** | User experience engineering and Javascript experience.
**Blueprints** | Coming soon
**Other resources** | Compare Privly's current operation to [Mail Envelope](http://www.mailvelope.com/) and others and propose changes to the posting process.






### Develop Mobile Version of Privly <a id="idea2"></a> ###

 |  | 
----|------|----
**Platform** | [Android][Android] or [iOS][IOS]
**Mentors** | [Sanchit][Sanchit], [Sean][Sean], [Hery][Hery], [Shivam][Shivam]
**Preferred communication** | See [existing discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/McY3tsR3DbA). Email the [development mailing list][DevList] discuss.
**Brief description** | Privly has two mobile versions developed in the 2013 GSoC. This project will focus on plugging additional data sources into the mobile applications and smoothing the UX.
**Skills needed** | Experience with the relevant mobile platform.
**Blueprints** | Task specific blueprint coming soon.
**Other resources** | [existing discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/McY3tsR3DbA)

### Implement a Chat Injectable Application <a id="idea6"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] or [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | Privly's current injectable applications are oriented towards asynchronous communication, but the extensions work inside chat services like gchat and Facebook chat. Two approaches to adding synchronous communication to Privly are to implement an encrypted chat application using [OTR][OTR] or to build on top of old standards like IRC. If you build on IRC or WebRTC, then we expect most of the summer will focus on developing the user experience until it is as smooth as possible. If you build an [OTR][OTR] application, then we expect you to spend most of the time evaluating and documenting the security of the application.
**Skills needed** | JavaScript experience. 
**Blueprints** | [see discussion](https://groups.google.com/forum/?fromgroups#!topic/privly/0EwlEzZ9Zss)
**Other resources** | If you base the proposal on IRC, you should plan on porting something like [qwebirc](http://webchat.freenode.net/). If you base the plan on OTR, you should plan on porting something like [CryptoCat](https://github.com/cryptocat/cryptocat).



### Make PGP Injectable App More Robust ###
 |  | 
----|------|----
**Platform** | Chrome and Firefox
**Mentors** | Daniel, Sean
**Preferred communication** | Ask irdan in #privly on IRC or send e-mail to the [privly](http://groups.google.com/group/privly) mailing list. 
**Brief description** | The PGP Injectable App is currently in development. It has basic functionality but is far from feature rich.  The current progress of the app can be seen in the expirmental-pgp [branch](https://github.com/privly/privly-applications/tree/experimental-pgp).  Additional features that need to be added include importing and exporting of private/public keypairs, writing a key verifier that does not rely on remote resources, and user interface enrichment.
**Skills needed** | Knowledge of cryptography, PGP and JavaScript are required. Familiarity with Mozilla Persona would be very helpful but not required.
**Blueprints** | coming soon
**Other resources** | [OpenPGP.js](https://github.com/openpgpjs/openpgpjs),[OpenPGP](https://tools.ietf.org/html/rfc4880), [Mozilla](https://github.com/mozilla/persona) [Persona](http://mozillapersona.info/)



### Build Abstracted Message Library for Browser Extensions <a id="idea7"></a> ###

 |  | 
----|------|----
**Platform** | [Chrome][Chrome] and [Firefox][Firefox]
**Mentors** | [Sean][Sean], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | Developing standard applications across browser extensions is generally difficult due to the eccentricities of the extension frameworks. Only people experienced with cross-browser extension development should adopt this project.
**Skills needed** | Browser extension development experience.
**Blueprints** | [see discussion regarding Privly application development](https://groups.google.com/forum/?fromgroups#!topic/privly/0EwlEzZ9Zss)
**Other resources** | 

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

### Build Drupal Module <a id="idea9"></a> ###

 |  | 
----|------|----
**Platform** | Drupal
**Mentors** | [Sean][Sean], [Jen][Jen]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | Drupal could be extended to act as a content server for advanced Privly injectable applications. The necessary ingredients are: 1. It must host [[injectable applications]] as fallbacks for when the user's browser does not have the extension, and 2. it must support a JSON endpoint for the injectable application's data. A good implementation plan will be incremental. First you should add support for the [[PlainPost|Posts]] app, then the [[ZeroBin]] app.
**Skills needed** | Drupal module development experience.
**Blueprints** | Task specific blueprint coming soon.
**Other resources** | 

### Add locally served injectable application support to the Safari Extension <a id="idea10"></a> ###

 |  | 
----|------|----
**Platform** | [Safari][Safari]
**Mentors** | [Sanchit][Sanchit], [Sean][Sean]
**Preferred communication** | Email the [development mailing list][DevList] discuss.
**Brief description** | The Safari extension currently inject remotely-served applications into the context of the host page. This prevents the opening of the extension to non-privly content servers due to security concerns. For this project you will add the [[PlainPost|Posts]] and [[ZeroBin]] injectable applications to the extensions so they don't have to execute remote code.
**Skills needed** | Strong in JavaScript
**Blueprints** | Task specific blueprint coming soon.
**Other resources** | 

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
[Sanchit]: http://www.linkedin.com/profile/view?id=42046530 "Sanchit Karve"
[Leslie]: http://hawthornlandings.org/about-2/ "Leslie Hawthorn"
[Carlos]: http://eecs.oregonstate.edu/people/jensen "Carlos Jensen"
[Hery]: https://github.com/hery "Hery Ratsimihah"
[Shivam]: http://www.linkedin.com/in/shivamverma "Shivam Verma"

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