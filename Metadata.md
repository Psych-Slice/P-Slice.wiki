# Song metadata

P-Slice can store additional information about a given song in a special file called "metadata.json" (``mods/your-mod/data/song-name/metadata.json``).
They're mostly responsible for changing the way this song appears in the freeplay.

## Metadata fields
> songRating
- Stores the rating (in stars) for this song. Maximum value is 99, but star bar will only display up to 15.
> freeplayPrevStart
- The second on which freeplay's song preview *should* start. 
- Because of the implementation, it'll likely start a bit later.

> freeplayPrevEnd
- The second on which freeplay's song preview *should* end/loop. 
- Because of the implementation, it'll likely end/loop a bit earlier.

> freeplaySongLength
- The song's length in seconds.
- This field is used to properly load a song's preview.

> freeplayCharacter
- The character, to which this song belongs.
- If empty, this song won't belong to any character and any character with ``showUnownedChars`` set to "true" will display it.
> albumId
- The album, to which this song belongs.
- If empty, the album image as well as star rating bar won't display for it.

## Creating new metadata

Head over to chart editor and click on the "Metadata" tab. It should look like this:

![](https://github.com/Psych-Slice/misc/blob/main/metadata.png?raw=true)

Here are the fields as described above (except song length as this one is set automatically).

One you're done click "Export metadata" to save them as a "metadata.json" file.