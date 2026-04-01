# OpenNebula Documentation

Welcome to the OpenNebula documentation repository. 

This repository contains the documentation for the OpenNebula system. The documentation is updated here as part of a Docs-as-Code process to keep the documentation in line with the evolving OpenNebula system.

## Creating and Editing Documentation

The OpenNebula documentation is written using numerous guidelines and standards. The following pages give style and formatting guidance for different documentation aspects:

* [Document Type](https://github.com/OpenNebula/website/wiki/Document-Type)
* [Writing Style](https://github.com/OpenNebula/website/wiki/Writing-Style)
* [Capitalization](https://github.com/OpenNebula/website/wiki/Capitalization)
* [Spelling](https://github.com/OpenNebula/website/wiki/Spellikng)
* [Links and References](https://github.com/OpenNebula/website/wiki/Links-and-References)
* [Images](https://github.com/OpenNebula/website/wiki/Images)
* [Code and Command Line](https://github.com/OpenNebula/website/wiki/Code-and-Command-Line)
* [Branding](https://github.com/OpenNebula/website/wiki/Branding)

## Quick Reference

The following details a recommended workflow for creating new documentation.

1. Consider the type of documentation you are creating:

  Which document type are you creating? Refer to the [Document Type Guide](https://github.com/OpenNebula/website/wiki/Document-Type) and consider the following things:

  * Who is it for?
    * A new user or an advanced user?
    * An engineer or an administrator?

  * What is the aim of the documentation?
    * Describe concepts or system architecture - Explanatory documentation
    * Teaching a user how to do something new - Tutorial 
    * Describing a procedure for an advanced user to achieve a specific aim - How-to guide
    * Outlining arguments or parameters of an API - Reference

2. 

## Documentation Versioning

Versioning of the documentation is achieved using separate branches for each release, while the latest documentation is maintained in the `master` branch. The documentation corresponding to the most recent versions of OpenNebula is contained is maintained in the following branches:

* OpenNebula dev:
    * [master](https://github.com/OpenNebula/website/tree/master) - this is where the latest updates exist
* OpenNebula 7.2:
    * [one-7.2](https://github.com/OpenNebula/website/tree/one-7.2)
    * [one-7.2-maintenance](https://github.com/OpenNebula/website/tree/one-7.2-maintenance)
* OpenNebula 7.0:
    * [one-7.0](https://github.com/OpenNebula/website/tree/one-7.0)
    * [one-7.0-maintenance](https://github.com/OpenNebula/website/tree/one-7.0-maintenance)

Maintenance branches are used for maintenance releases of major version updates. Dopcumentation related to bug fixes and backported features from later versions are included in the maintenance branches. Maintenace branches are merged into their respective major branches upon the release of a maintenance update.

The documentation for versions 6.10 and lower is maintained in a [separate repository](https://github.com/OpenNebula/docs).
