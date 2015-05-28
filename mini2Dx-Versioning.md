From 0.10.0 onwards, the following method is used to version releases.

A release number consists of the following parts:
**[MAJOR]**.**[MINOR]**.**[PATCH]**

**[MAJOR]** is incremented when new platforms are added or major breaking API changes/rewrites occur.

**[MINOR]** is incremented when new features are added to the existing API, or, if there has been a change to the API that will break games using the previous release. The MINOR version is also incremented if the version of LibGDX used is changed.

**[PATCH]** is incremented for bug fix or performance improvement releases that do not break the existing API, e.g. 0.10.1 would be a bug fix release for 0.10.0

Each release is accompanied by a set of release notes so that users can know what changes have occurred.