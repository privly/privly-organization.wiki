Welcome to the central Privly Wiki. This wiki is for Privly information of concern to all the Privly repositories.

# Sections

For a high-level overview, read the [[System and Organization Overview|Privly-System-and-Organization-Overview]].

* [[System Hierarchy|System-Hierarchy]]
* [[Information on Specifications|Specifications]]
* [[Information on Versioning and Priorities|Version-List]]
* [[Information on Injectable Applications|Injectable-Applications]]
* [[System Security Documentation|Security]]
* [[Google Summer of Code|Privly-Google-Summer-of-Code]]

# Development Statuses

## Extensions

**[Chrome](https://github.com/privly/privly-chrome)**: [[Horned]] Alpha.

**[Firefox](https://github.com/privly/privly-firefox)**: [[Burrowing]] Alpha.

**[Opera](https://github.com/privly/privly-opera)**: [[Burrowing]] pre-Alpha. This extension deprecated following Opera's adopting of WebKit. The [Opera branch](https://github.com/privly/privly-chrome/tree/opera) of the [privly-chrome repository](https://github.com/privly/privly-chrome) is currently being debugged for publishing on newer versions of Opera.

**[Safari](https://github.com/privly/privly-safari)**: [[Caged]] pre-Alpha with no maintainers.

**[Internet Explorer](https://github.com/privly/privly-ie)**: The repository has no developers.

## Mobile Apps

**[iOS](https://github.com/privly/privly-ios)**: Under development as part of [[Google Summer of Code|Privly-Google-Summer-of-Code]].

**[Android](https://github.com/privly/privly-android):** Under development as part of [[Google Summer of Code|Privly-Google-Summer-of-Code]].

## Content Servers

**[Ruby on Rails](https://github.com/privly/privly-web)**: [[Burrowing]] Alpha.

## Injectable Applications

**PlainPosts** are currently integrated directly into the rails content server and the Chrome extension. The [Plain Post Threat Model](Plain-Posts-Threat-Model) is also under development.

**[[ZeroBins|ZeroBin]]** needs a formal [[Threat Model|Security]], but since it layers JavaScript Cryptography on top of the [[Plain Post Threat Model|Security]], this threat model will not be a focus until the PlainPost model is completed.

Contributors are currently working on **[[OTR]]** and **[[PGP]]** applications, but these tasks are quite large and need more developers.

The **[[Group Encryption]]** specification is under development, but no code has been written.

## Cryptography Plugin

Different platforms do not have cryptographically strong random number generation. On these platforms, a cryptography plugin is added to layer stronger security on top of the JavaScript environment.
