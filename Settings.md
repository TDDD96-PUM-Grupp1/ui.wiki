# Misc
These options don't belong to any specific system and are defined in the base level of the config.
* **skipmenu** _boolean_  
Test option. Skips the menu and launches straight into the gamemode specified in `defaultGamemode`.
* **defaultGamemode** _string_  
The default gamemode used when skipping the menu.

# game  _map_
* **localPlayer** _boolean_  
If this is true there will be a player that is controlled with the keyboard from the UI.
* **dummyCount** _number__  
If this number is above 0 and the localPlayer is enabled then there will also join this many dummy players. They behave just like players but will not move by themselves.
* **forceCanvas** _boolean_  
Enabling this will tell PIXI to use a canvas for rendering. Otherwise PIXI will decide by itself. During development we found the game to run much smoother when using the canvas so we have been keeping this option enabled.
* **antialias** _boolean_  
This options tells PIXI if it should use antialiasing. The browser support for this varies depending on if the webgl and canvas is used. During development we have had this option turned off so that the game looks the same.
* **scaleUI** _boolean_  
Enabling this option will scale the game's `staticStage` to keep it the same size relative to the `gameStage`. Essentially making it take up the same amount of screen space no matter what the screen's resolution is.
* **demosystem** _boolean_  
Enabling this option will activate the demo system when the game is running. The demo system currently lets you restart the current gamemode by pressing `p` on the keyboard.

# communication _map_  
* **pingrate** _number_  
How many times per second the game checks with the service to see if players are still connected.
* **timeout_count** _number_  
How many times in a row should a player be missing from a check with the service before they are assumed to be disconnected.
* **service_name** _string_  
Address where the deepstream calls are located.
* **auth** _map_  
* * **id** _string_  
The id of the connection, can also be seen as the username of the deepstream connection.
* * **password** _string_  
The hashed password of the connected id.

#Example:

```js
{
  skipmenu: false,
  defaultGamemode: 'Knock Off',
  game: {
    localPlayer: false,
    dummyCount: 9,
    forceCanvas: true,
    antialias: false,
    scaleUI: true,
    demosystem: true,
  },
  communication: {
    pingrate: 1,
    timeout_count: 5,
    service_name: 'game',
    auth: {
      id: 'game',
      password: 'password',
    },
  },
}
```