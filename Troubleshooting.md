## Make Sure You Have The Required Dependencies

* Chroma
  * Requires BS_Utils (Beat Saber Utils)
  * Requires BeatSaberMarkupLanguage
  * Requires CustomJSONData

## General Fix Checklist

Here's a checklist you should knock out before asking most troubleshooting related questions in the Discord.

* Ensure you have the correct versions of Chroma.
  * This includes properly reinstalling them.
  * Download the latest from Mod Assitant or if downloading manually, make sure you install *everything inside the zips* to their proper place.
    * The recommended way is to simply unzip the entire zip in the Beat Saber installation folder
    * Chroma's zips will only override Chroma's stuff.
      * You don't need to worry about it messing with other files.

* Ensure you have all the other requirements for Chroma.  See above.

* Reset your Chroma preferences to default.
  * You can do this by finding the `Userdata/Chroma/Preferences` folder, and removing or renaming all the .ini files inside it.

* If all the above fails, you may wish to do a systemic check on your plugins to find an incompatibility.  Remove all plugins except the core plugins (songcore, etc), Chroma, and all relevant dependencies.  If the plugin now works properly, you know you have a conflict.  Now start adding the plugins back in (either one by one or in bundles, just make sure you keep track) and rebooting the game until it breaks again, and you'll find your conflicting plugin.