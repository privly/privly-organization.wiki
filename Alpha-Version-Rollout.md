# Privly Alpha Rollout

## Summary

The Alpha version of Privly 0.1.0 "[[Burrowing]]" was released on September 22nd. The current functionality includes:

* The ability to encrypt the content so that decryption [requires access to the link](ZeroBin) shared on the web. The decryption key is never shared with the host server.
* The ability to share content with specific emails, domains, and IP addresses
* The ability to grant sharing, updating, destroying, and viewing permissions on any piece of content according to any established identity
* Alpha versions of the Chrome and Firefox extensions

Users will be added to the Privly Foundation hosted servers in the following preference order:

1. Developers in good standing. Developers with commits, pull requests, and bug reports will have full user accounts on the Privly server.
1. Testers. Testers are people who signed up for the [testing mailing list](https://groups.google.com/forum/?fromgroups#!forum/privly-test).
1. Kickstarter Alpha Invite Users. We will release Alpha invitations to Kickstarter users as we approach the release of the compiled encryption library.

Additionally, anyone will be able to create a user account for identity purposes (but not create content) after we roll the system out to testers.

## Developer Information

Anyone can download and host a Privly content server, but until we release [[Masked]] only the following domains will be default [Whitelisted](Whitelist):

* priv.ly
* dev.privly.org
* localhost
* privlyalpha.org
* privlybeta.org
* localhost:3000

Developers can add additional domains to their whitelist by following [this guide](Manually-Adding-Domains-to-the-Whitelist).

Users will be added to the Privly Foundation hosted servers in the following preference order:

The next phase of Privly development is to develop the compiled encryption library API for [[Injectable Applications]]. When the API is rolled out and tested, Privly will be released in Beta.