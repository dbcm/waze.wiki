Welcome to the Waze tools that...!

### ... i've developed
 * [WURM](https://www.waze.com/forum/viewtopic.php?f=819&t=182751) (iOS and Android webapp)

   Project to report data/issues while driving for later process in WME. Focused on speed and simplicity.

 * FixC - Fix Country - Automatically fix usual problems (Tampermonkey) [WIP, soon™]

   New (and old!?) Waze editors forget some simple actions, this tool corrects them through magic
  * add default speed limits based on the road type
  * simplifies Rua and Avenida (base concept to assimilate PTRNC)
  * force unnamed segments with that type
  * transforms unknown direction segments in both directions
  * auto level locks segments based on their types
  * sanitise speed limit reports, converts kmh<->mph based on the WME prefs
  * add pre build messages for easy reply to reporters
  * auto save changes after *42* seconds(*\o/*)

  * fixes one way segments that points to nowhere [WIP]
  * enforce toll marked segments with a € in their name [WIP]
  * enforce [P] to parking lot venues [TODO]
  * normalise gas stations names [TODO] 

### ... adapted to Portugal
 * [PTRNC](https://profundos.org/waze/ptrnc/) - PT Road Name Checker/Normalizer (Tampermonkey)
  * simplifies road names
  * normalise city names
  * tries to normalise venues (places) [WIP]

 * [PTANM](https://profundos.org/waze/ptanm/) - PT AEs Ns Ms (Tampermonkey)
  
  Adds a new layer in the WME to differentiate freeways, national and municipal roads


### ... i use as a Waze Map Editor
* WME Tollbox (Chrome Extension)
  * rich tool with a lot of utilities
* WME Validator (Chrome Extension)
  * visual warning of a lot of usual mistakes
* WME Roundabout Angles (Tampermonkey)
  * good tool to create roundabout to respect the turn (left|right) instead of exit 4th exit
* WME Speedhelper (Tampermonkey)
  * easy mark speeds
* WME Edit Count Monitor (Tampermonkey)
  * follow your daily edits, watch out the throttling monster
* UROverview (Chrome Extension)
  * eye candy tool
* Map Overlays (Chrome Extension)
  * most of the maps are outdated, with this tool you can double/triple check where the road goes
* WME Google Maps link (Chrome Extension)
  * quick access the same latitude and longitude in gMaps
* WME Color Highlights (Chrome Extension)
  * highlight users, cities and other parameters for debug and analysis
* WME JunctionAngle (Chrome Extension)
  * the same as the roundabout angles but for junctions