## <sub>v0.6.0</sub>
#### _Jan. 14, 2017_

  * Started using a Changelog
  * Changed how sticks work, instead of having a value of type object like { x: 0, y: 0 } they now are simple arrays of numbers [0, 0]
  * Sticks can now have any number of axes instead of being forced into only having 2
  * Implemented full rebinding support
  * Added the data structure parsedGamepad for ease of use

## <sub>v0.5.0 and previous versions</sub>
#### _2016_

  * Built JoyMap from the ground up
  * Refactored it several times, including one complete rewrite
  * Decided to have an actual README
  * Replaced all mentions of npm with yarn
  * Changed the dev environment several times
  * Added three examples of usage using different techniques
  * Removed the lodash dependency from the library
  * Added flowtype support
  * Exported flowtypes of library using babel-plugin-transform-flow-comments
  * Realized flowtype comments are not being maintained
  * Regretted spending so much time on flowtype comments
