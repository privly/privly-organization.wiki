Welcome to the central Privly Wiki. This wiki is for Privly information of concern to all the Privly repositories.

# Sections

For a high-level overview, read the [[System and Organization Overview|Privly-System-and-Organization-Overview]].

* [[System Hierarchy|System-Hierarchy]]
* [[Information on Specifications|Specifications]]
* [[Information on Versioning and Priorities|Version-List]]
* [[Information on Injectable Applications|Injectable-Applications]]
* [[System Security Documentation|Security]]

# Development Statuses

## Cryptography Plugin

The cryptography plugin will expose the operations of [Mozilla's NSS library](http://www.mozilla.org/projects/security/pki/nss/) to [permissioned JavaScript](Injectable Applications). The plugin is currently awaiting a complete specification and threat model for an [injectable application](Injectable Applications) using the library, most notably the [[Group Encryption]] application.

## Extensions

**[Firefox](https://github.com/privly/privly-firefox)**: [Burrowing](Burrowing) Alpha.

**[Chrome](https://github.com/privly/privly-chrome)**: [Burrowing](Burrowing) Alpha.

**[Opera](https://github.com/privly/privly-opera)**: [Burrowing](Burrowing) pre-Alpha.

**[Safari](https://github.com/privly/privly-safari)**: [Caged](Caged) pre-Alpha with no maintainers.

**[Internet Explorer](https://github.com/privly/privly-ie)**: The repository has no current maintainers.

## Content Servers

**[Ruby on Rails](https://github.com/privly/privly-web)**: [Burrowing](Burrowing) Alpha.

## Injectable Applications

### Plain Post Injectable Application

[Plain Posts](Posts) are being refactored into a static application so it can be incorporated directly into the extensions. See issues [70](https://github.com/privly/privly-web/issues/70) and [76](https://github.com/privly/privly-web/issues/76) in the [Rails Content Server](https://github.com/privly/privly-web).

The [Plain Post Threat Model](Plain-Posts-Threat-Model) is also under development.

### ZeroBin Injectable Application

[ZeroBins](ZeroBin) need a formal [Threat Model](ZeroBin-Threat-Model), but since it layers JavaScript Cryptography on top of the [Plain Post Threat Model](Plain-Posts-Threat-Model), this threat model will not be a focus until the Plain Post model is completed.

### Group Encryption Injectable Application

The [[Group Encryption]] specification is under development, but no code has been written.

