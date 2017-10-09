The current roadmap for mini2Dx is outlined below. This will be modified and updated as time passes. Please note that there may be patch versions released between the releases listed below.

If there are features you'd like to see, please add an issue to the [Issue Tracker](https://github.com/mini2Dx/mini2Dx/issues).

Version 1.7.0
---------------------
* Improved UI layout capabilities
  * Better support for element alignment + centering
  * Better support for absolute element width + height values

Version 1.8.0
---------------------
* Simplified UI theme format

Version 2.0.0
---------------------
* Decouple LibGDX-specific code
  * Internal code restructuring
  * Minimal changes to existing API but LibGDX dependency will only exist for Desktop, Android and iOS
  * Some methods will be deprecated and removed in future releases
* Additional platforms
* Internally handle interpolation phase so that developers don't need to implement it themselves