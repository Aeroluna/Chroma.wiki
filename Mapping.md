Chroma is capable of enabling more lighting options, as well as doing other crazy lighting stuff.
Note that specially-coloured lightmaps can be designed to work well with AND without Chroma installed.

NOTE: All RGBA values are on a 0-1 scale (Not a 0-255 scale)

All of these cool features are done through CustomJSONData, from either the "_customData" field or "_customEvents"

Example of _customData:

    "_notes":[
        {
            "_time":8.0,
            "_lineIndex":2,
            "_lineLayer":0,
            "_type":1,
            "_cutDirection":1,
            "_customData":{
                "foo":3,
                "bar":"Hello, BSMG!"
            }
        },

Example of _customEvents:


    "_version":"2.0.0",
    "_customEvents":[
	    {
	        "_time":0.0,
	        "_type":"HelloWorld",
	        "_data":{
	            "foo":1.0,
	            "message":"Hello from a custom event!"
	        }
	    }
	],
    "_events":[
    // ...

## Info.dat Data
* Environment Removal
  * Hate the Green Day logo or the cars in RocketEnvironment? This allows you to disable any objects in the environment
  * This goes within the per-level _customData, NOT the top level _customData
  * `"_customData"`
    * `"_environmentRemoval"`: `[List of objects you want to remove goes here, with commas between]` Recommended to use UnityIPADebugger to find the name of the objects. e.g. `RocketCar` for cars in RocketEnvironment, `Logo` for Green Day logo

## Color Data
* RGB
  * Will apply color to all future lights of the same type
  * `"_customEvents"`
    * `"_type"`: `"SetLightColor"`
    * `"_data"`:
      * `"_event"`: (int) Which type of lights to affect
      * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
  * `"_events"` -> `"_customData"`
    * Will only apply to the single light it's attached to
    * `"_propID"`: (int) Causes event to only affect specified [propagation group](https://streamable.com/byyda) (OPTIONAL)
    * `"_lightID"`: (int) Causes event to only affect specified [ID](https://streamable.com/dhs31) (OPTIONAL)
    * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
* Gradient
  * Hate placing a thousand color blocks for a gradient? So do I. This will handle all of that for you
  * `"_customEvents"`
    * `"_type"`: `"AddGradient"`
    * `"_data"`:
      * `"_event"`: (int) Which type of lights to affect
      * `"_duration"`: (float) How long should it take to get from start color to end color (in beats)
      * `"_startColor"`: `[r, g, b, a]` (float) Initial color at beginning of gradient
      * `"_endColor"`: `[r, g, b, a]` (float) Final color of gradient
  * `"_events"` -> `"_customData"`
    * A gradient can be declared inside a `_event`'s `_customData` in pretty much the identical way
    * `"_event"`: (int) Which type of lights to affect
    * `"_duration"`: (float) How long should it take to get from start color to end color (in beats)
    * `"_startColor"`: `[r, g, b, a]` (float) Initial color at beginning of gradient
    * `"_endColor"`: `[r, g, b, a]` (float) Final color of gradient
* Obstacle Color
  * `"_customEvents"`
    * Will apply to all future walls
    * `"_type"`: `"SetObstacleColor"`
    * `"_data"`:
      * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Note on alpha: contrary to what you might think, this will not make walls invisible. This just affects the glow on the walls and you really shouldn't set it. If we're all being honest here, I just included this to do dumb stuff with like this: [["_a": 1]](https://cdn.discordapp.com/attachments/642393483000283146/679470944103825428/unknown.png), [["_a": 0]](https://cdn.discordapp.com/attachments/642393483000283146/679470028097192026/unknown.png) Yes, that is about 22k RGB walls)
  * `"_obstacles"` -> `"_customData"`
    * Will only apply to the single wall it's attached to
    * `"_color"`: (float) See above
* Bomb Color
  * `"_customEvents"`
    * Will apply to all bombs
    * `"_type"`: `"SetBombColor"`
    * `"_data"`:
      * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
  * `"_notes"` -> `"_customData"`
    * Can only be applied to notes of type 3
    * Will only apply to the single bomb it's attached to
    * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
* Note Color
  * When a note with a custom color is cut, the saber will turn its color to that custom color
  * `"_customEvents"`
    * `"_type"`: `"SetNoteColor"`
    * `"_data"`:
      * `"_id"`: (int) Note type to set. 0 = left/red, 1 = right/blue
      * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
  * `"_notes"` -> `"_customData"`
    * Will only apply to the single note it's attached to
    * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
* Saber Color
  * Instantly sets the color of the sabers. Will be overridden when hitting a note
  * `"_customEvents"`
    * Will apply to all notes
    * `"_type"`: `"SetSaberColor"`
    * `"_data"`:
      * `"_id"`: (int) Saber type to set. 0 = left/red, 1 = right/blue
      * `"_color"`: `[r, g, b, a]` (float) Array of RGB values (Alpha is optional and will default to 1 if not specified)
  
## Data Events
* Precise Laser Event
  * `"_events"` -> `"_customData"`
    * Can only be applied to laser speed events
    * `"_lockPosition"`: (bool) Set to true and the event it is attached to will not reset laser positions (OPTIONAL)
    * `"_preciseSpeed"`: (float) Identical to just setting value, but allows for decimals. Will overwrite value (Because the game will randomize laser position on anything other than value 0, a small trick you can do is set value to 1 and _preciseSpeed to 0, creating 0 speed lasers with a randomized position) (OPTIONAL)
    * `"_direction"`: (int) Set the spin direction (0 left lasers spin CCW, 1 left lasers spin CW) (OPTIONAL)
* Precise Rotation Event
  * `"_events"` -> `"_customData"`
    * Can only be applied to ring rotation events
    * `"_nameFilter"`: (string) Causes event to only affect rings with a listed name (e.g. SmallTrackLaneRings, BigTrackLaneRings) (OPTIONAL)
    * `"_reset"`: (bool) Will reset the rings when set to true (Overwrites values below) (OPTIONAL)
    * `"_stepMult"`: (float) Dictates how far the rings will spin. (OPTIONAL)
    * `"_propMult"`: (float) Dictates the rate at which rings behind the first one have physics applied to them.  High value makes all rings move simultaneously, low value gives them [significant delay](https://streamable.com/vsdr9) (OPTIONAL)
    * `"_speedMult"`: (float) Dictates the [speed multiplier of the rings](https://streamable.com/fxlse) (OPTIONAL)
    * `"_direction"`: (int) Direction to spin the rings (1 spins clockwise, 0 spins counter-clockwise) (OPTIONAL)
    * `"_counterSpin"`: (bool) Causes the smaller ring to [spin in the opposite direction](https://streamable.com/4duyy) (OPTIONAL)