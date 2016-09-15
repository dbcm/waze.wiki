Welcome to the Waze tools that...!

### ... i've developed
 * [WURM](https://www.waze.com/forum/viewtopic.php?f=819&t=182751) (iOS and Android webapp)

   Project to report data/issues while driving for later process in WME. Focused on speed and simplicity.

 * FixC - Fix Country - Automatically fix usual problems (Tampermonkey) [WIP, soon™]

   New (and old!?) Waze editors forget some simple actions, this tool corrects them though magic
  * add default speed limits based on the road type
  * simplifies Rua and Avenida (base concept to assimilate PTRNC)
  * force unnamed segments with that type
  * transforms unknown direction segments in both directions
  * auto level locks segments based on their types
  * sanitise speed limit reports, converts kmh<->mph based on the WME prefs
  * add pre build messages for easy reply to reporters
  * auto save changes after *42* seconds(\o/)


### ... adapted to Portugal
 * [PTRNC](https://profundos.org/waze/ptrnc/) - PT Road Name Checker/Normalizer (Tampermonkey)
  * simplifies road names
  * normalise city names
  * tries to normalise venues (places) [WIP]

 * [PTANM](https://profundos.org/waze/ptanm/) - PT AEs Ns Ms (Tampermonkey)
  
  Adds a new layer in the WME to differentiate freeways, national and municipal roads


### ... i use as a Waze Map Editor
* WME Tollbox (Chrome Extension)
* WME Validator (Chrome Extension)
* WME Roundabout Angles (Tampermonkey)
* WME Speedhelper (Tampermonkey)
* WME Edit Count Monitor (Tampermonkey)
* UROverview (Chrome Extension)
* Map Overlays (Chrome Extension)
* WME Google Maps link (Chrome Extension)
* WME Color Highlights (Chrome Extension)
* WME JunctionAngle (Chrome Extension)