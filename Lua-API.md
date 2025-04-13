# P-Slice API calls

> versionPS

Returns a version of P-Slice the script is running on
> markAsPicoCapable(force:Bool = false)

Adds additional code responsible for Nene's behaviour. This includes adding ABot to Nene (with proper visualiser). 

Optionally let's you ignore checks for Nene and add ABot with whatever gf you have on your stage (in case you want a standalone ABot) 
> changeTransStickers(stickerSet:String,stickerPack:String)

Changes the sticker set and pack for the next transition. You can set a argument value to "null" in case you don't want to change it.


# Extra Buttons Functions

#> Note: These functions are only available on builds with ``TOUCH_CONTROLS_ALLOWED`` (by default on mobile, html and debug)


> The button argument in all of these functions can be either `"first"` or `"second"`
>

ex usage:
```lua
if extraHintJustPressed("first") then
-- logic
end
```

> extraHintPressed(button:String)

Checks if the extra hint is pressed

> extraHintJustPressed(button:String)

Checks if the extra hint got pressed once

> extraHintJustReleased(button:String)

Checks if the extra hint got released

> extraHintReleased(button:String)

Checks if the extra hint is released

# Touch Functions

> touchPressed()

Checks if the screen is touched

> touchJustPressed()

Checks if the screen gets touched once

> touchJustReleased()

Checks if the screen gets released

> touchPressedObject(object:String, ?camera:String)

Checks if the object is touched

> touchJustPressedObject(object:String, ?camera:String)

Checks if the object gets touched once

> touchJustReleasedObject(object:String, ?camera:String)

Checks if the object gets released

> touchReleasedObject(object:String, ?camera:String)

Checks if the object is released

> touchPressedObjectComplex(object:String, ?camera:String)

Checks if the object is touched

> touchJustPressedObjectComplex(object:String, ?camera:String)

Checks if the object gets touched once

> touchJustReleasedObjectComplex(object:String, ?camera:String)

Checks if the object gets released

> touchReleasedObjectComplex(object:String, ?camera:String)

Checks if the object is released

> touchOverlapsObject(object:String, ?camera:String)

Checks if the object gets overlapped to touch

> touchOverlapsObjectComplex(object:String, ?camera:String)

Checks if the object gets overlapped to touch

# Lua Touch Pad Functions

> addTouchPad(DPadMode:String, ActionMode:String, ?addToCustomSubstate:Bool, ?posAtCustomSubstate:Int)

Adds the lua touch pad

> addTouchPadCamera()

Adds a lua touch pad camera for the touchpad

> removeTouchPad()

Removes the lua touch pad

> touchPadPressed(button:Dynamic)

Checks if a specific lua touch pad button is pressed

> touchPadJustPressed(button:Dynamic)

Checks if a specific lua touch pad button gets pressed once

> touchPadJustReleased(button:Dynamic)

Checks if a specific lua touch pad button gets released

> touchPadReleased(button:Dynamic)

Checks if a specific lua touch pad button is released

# Android Functions

> ~~isRooted~~

~~A variable checks if your Android device is rooted~~

> isDolbyAtmos

A variable checks if your Android device has Dolby Atmos

> isAndroidTV

A variable checks if your Android device is an Android TV

> isTablet

A variable checks if your Android device is a tablet

> isChromeBook

A variable checks if your Android device is a Chromebook laptop

> isDeXMode

A variable checks if your Android device is in Samsung DeX mode

> ~~isCharging~~

~~A variable checks if your Android device is being charged~~

> backPressed()

Checks if the back button is pressed

> backJustPressed()

Checks if the back button gets pressed once

> backJustReleased()

Checks if the back button gets released

> menuPressed()

Checks if the menu button is pressed

> menuJustPressed()

Checks if the menu button gets pressed once

> menuJustReleased()

Checks if the menu button gets released

> setOrientation(hint:String)

Sets a orientation. Possible values are `"Portrait"`, `"PortraitUpsideDown"`, `"LandscapeLeft"` and `"LandscapeRight"`

> getCurrentOrientation()

Gets current orientation

> isScreenKeyboardShown()

Checks if screen keyboard is shown

> clipboardHasText()

Checks if clipboard has something on it

> clipboardGetText()

Gets clipboard text

> clipboardSetText(string:String)

Sets the clipboard text

> manualBackButton()

Simulates a back button press

> setActivityTitle(title:String)

Sets the activity title

# Other Things

> mobileC

A variable that returns mobile controls are visible or not

> mobileControlsMode

A variable representing the current mobile controls the player is using
all the possible values are `"hitbox"` and `"none"`.

> vibrate(duration:Int, ?period:Int)

Vibrates your device