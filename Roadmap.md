The current roadmap for mini2Dx is outlined below. This will be modified and updated as time passes. Please note that there may be patch versions released between the releases listed below.

If there are features you'd like to see, please add an issue to the [Issue Tracker](https://github.com/mini2Dx/mini2Dx/issues).

Version 1.6.0
---------------------
* Hexagonal TiledMap support

Version 1.7.0
---------------------
* Replace UI theme JSON format with an easier to manage format AND/OR create UI editor to simplify theme creation

Version 2.0.0
---------------------
* Decouple LibGDX-specific code
  * Internal code restructuring
  * Minimal changes to existing API but LibGDX dependency will only exist for Desktop, Android and iOS
  * Some methods will be deprecated and removed in future releases
* Additional platforms