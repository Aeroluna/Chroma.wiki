# Lightmap Events

Chroma is capable of enabling more lighting options, as well as doing other crazy lighting stuff.
Note that specially-coloured lightmaps can be designed to work well with AND without Chroma installed.

Note that currently **only the RGB event is enabled in MediocreMapper**.  The below info is *technobabble* - in other words, if you're interested in other features and/or JSON event data, this is for you.

All of these events are done through CustomJSONData, from either the "_customData" field or "_customEvents"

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

## Color Events
* RGB
  * Will apply color to all future lights of the same type
  * `"_customEvents"`
    * `"_type"`: `"_lightRGB"`
    * `"_data"`:
      * `"_lightsID"`: Which type of lights to affect
      * `"r"`: Red value
      * `"g"`: Green value
      * `"b"`: Blue value
      * `"a"`: Alpha value (OPTIONAL)
  * `"_events"` -> `"_customData"`
    * `"_propID"`: Causes event to only affect specified [propagation group](https://streamable.com/byyda)
    * `"_lightID"`: Causes event to only affect specified [ID](https://streamable.com/dhs31)
    * `"_lightR"`: Red value
    * `"_lightG"`: Green value
    * `"_lightB"`: Blue value
    * `"_lightA"`: Alpha value (OPTIONAL)
* Gradient
  * Hate placing a thousand color blocks for a gradient? So do I. This will handle all of that for you
  * `"_customEvents"`
    * `"_type"`: `"_lightGradient"`
    * `"_data"`:
      * `"_lightsID"`: Which type of lights to affect
      * `"_duration"`: How long should it take to get from start color to end color (in beats)
      * `"_startR"`: Initial red value
      * `"_startG"`: Initial green value
      * `"_startB"`: Initial blue value
      * `"_startA"`: Initial alpha value (OPTIONAL)
      * `"_endR"`: Final red value
      * `"_endG"`: Final green value
      * `"_endB"`: Final blue value
      * `"_endA"`: Final alpha value (OPTIONAL)
  * `"_events"` -> `"_customData"`
    * A gradient can be declared inside a `_event`'s `_customData` in pretty much the identical way
    * `"_lightsID"`: Which type of lights to affect
    * `"_duration"`: How long should it take to get from start color to end color (in beats)
      * `"_startR`": Initial red value
      * `"_startG"`: Initial green value
      * `"_startB"`: Initial blue value
      * `"_startA"`: Initial alpha value (OPTIONAL)
      * `"_endR"`: Final red value
      * `"_endG"`: Final green value
      * `"_endB"`: Final blue value
      * `"_endA"`: Final alpha value (OPTIONAL)
* Obstacle Color
  * `"_customEvents"`
    * Will apply to all future walls
    * `"_type"`: `"_obstacleColor"`
    * `"_data"`:
      * `"r"`: Red value
      * `"g"`: Green value
      * `"b"`: Blue value
  * `"_obstacles"` -> `"_customData"`
    * Will only apply to the single wall it's attached to
    * `"_obstacleR"`: Red value
    * `"_obstacleG"`: Green value
    * `"_obstacleB"`: Blue value
* Bomb Color
  * `"_customEvents"`
    * Will apply to all bombs
    * `"_type"`: `"_bombColor"`
    * `"_data"`:
      * `"r"`: Red value
      * `"g"`: Green value
      * `"b"`: Blue value
  * `"_notes"` -> `"_customData"`
    * Can only be applied to notes of type 3
    * Will only apply to the single bomb it's attached to
    * `"_bombR"`: Red value
    * `"_bombG"`: Green value
    * `"_bombB"`: Blue value
* Note Color
  * When a note with a custom color is cut, the saber will turn its color to that custom color
  * `"_customEvents"`
    * Will apply to all notes
    * `"_type"`: `"_noteColor"`
    * `"_data"`:
      * `"_id"`: Note type to set. 0 = left/red, 1 = right/blue
      * `"r"`: Red value
      * `"g"`: Green value
      * `"b"`: Blue value
  * `"_notes"` -> `"_customData"`
    * Will only apply to the single note it's attached to
    * `"_noteR"`: Red value
    * `"_noteG"`: Green value
    * `"_noteB"`: Blue value
  
## Data Events
* Precise Laser Event
  * `"_events"` -> `"_customData"`
    * Can only be applied to laser speed events
    * `"_lockPosition"`: Set to true and the event it is attached to will not reset laser positions
    * `"_preciseSpeed"`: Identical to just setting value, but allows for decimals (Will overwrite value)
    * `"_direction"`: Set the spin direction (Can either be 0 or 1)
* Precise Rotation Event
  * `"_events"` -> `"_customData"`
    * Can only be applied to ring rotation events
    * `"_nameFilter"`: Causes event to only affect rings with a listed name (e.g. SmallTrackLaneRings, BigTrackLaneRings)
    * `"_reset"`: Will reset the rings when set to true (Overwrites values below)
    * `"_stepMult"`: I'm honestly not sure what effect this has.
    * `"_propMult"`: Dictates the rate at which rings behind the first one have physics applied to them.  High value makes all rings move simultaneously, low value gives them [significant delay](https://streamable.com/vsdr9)
    * `"_speedMult"`: Dictates the [speed multiplier of the rings](https://streamable.com/fxlse)
    * `"_counterSpin"`: Causes the smaller ring to [spin in the opposite direction](https://streamable.com/4duyy)