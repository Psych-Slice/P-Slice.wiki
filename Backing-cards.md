# Custom backing cards

You can add a custom backing card to a character by creating a new script file in ``mods/mod-name/registry/cards/<charId>.hx``

This works similarly to the custom loading screen scripts.

## Variables
> backingCard

Gives access to the backing card (That's where you add all your fancy props to freeplay)

> backingTextYeah

The text that shows up when you select a song in freeplay

> orangeBackShit

> alsoOrangeLOL

> pinkBack

> confirmGlow

> confirmGlow2

> confirmTextGlow

> cardGlow

> add(sprite:FlxSprite)

> remove(sprite:FlxSprite)

> insert(position:Int,sprite:FlxSprite)

Inserts your sprite to the given ``position``

## Callbacks
> onCreate()

Called when creating your card. You shouldn't add anything to the card yet.
> init()

Called when **actually** creating your card. Here you can start adding things to your card.

> introDone()

Called when DJ is done with his init animation. That also lets the player use the freeplay menu.
> beatHit(curBeat:Int)

Called then the a beat hits with it's number.
> confirm()

Called when the player selects a song.
> enterCharSel()

Called when entering character selection screen.
> disappear()

Called when exiting the freeplay.
> applyExitMovers(?exitMovers:FreeplayState.ExitMoverData, ?exitMoversCharSel:FreeplayState.ExitMoverData)

Called when requesting the information about the movement of elements when exiting from freeplay/to char select.

``ExitMoverData`` is a map from FlxSprite to 
```json
{
	"x":Float;
	"y":Float;
	"speed":Float;
	"wait":Float;
}
```
You can add values to them using the ``set`` method of the map.

> destroy()

Called when destroying the card. You should clean up any sprites you've created here.