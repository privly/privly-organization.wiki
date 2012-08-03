"Burrow" focuses on the development of the [content server](https://github.com/privly/privly-web) and identity infrastructure. Upon release, Burrow will allow permanent storage of content and provide paid hosting. Temporary posts, like those found in [[Caged]] and [[Barn]] will likely still be free.

Philosophically, the content server has three purposes:

1. Store and permission content
1. Provide a web application to view content without an extension
1. Provide data management tools for one’s own content

The web application will not directly provide social network functionality, because links are shared across existing social networks and emails. People will be able to read through their posts on the content server’s web application without giving the server access to the decrypted text.

Out of scope use cases include friending functionality, user inboxes, or anything not focused on linked communications.

There are two primary components to this release:

### Identity System
The identity system will provide middleware or an implementation of an existing standard for verifying the identities of extension requests. This component requires significant discussion and specification, and requires a single user interaction to authenticate into a list of user identities. Those web identities should then be usable on any content server, which becomes important for the release of “Masked”.

### Rule-based access restrictions
Initially, the content server will validate identities (ex: the server will send an account confirmation email), but when the identity system is completed, the content server will use the identities reported by the identity system. The following access restrictions will be implemented in the content server independently of the identity system.
* Share by Password
* Share by Email
* Share by Domain (Organizational sharing)
* Share by Diaspora Aspect, Google+ Circle, Twitter List, etc
* Share by IP Address
* Share by Geography (GeoIP)
* Share by List of Sharing Rules

Permissions to read, update, destroy, or share can be granted to identity types covered by the rule based restrictions.