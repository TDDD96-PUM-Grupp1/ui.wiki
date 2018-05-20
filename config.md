# Misc
These options don't belong to any specific system and are defined in the base level of the config.
* **joinPhase** _number_ default: 0  
How long the player's circle will phase after they join.
* **moveWhilePhased** _boolean_ default: true  
Should player's be able to move while phasing?
* **playerRadius** _number_ default: 32  
The player circle's radius. Usually it would be a better idea to change the scale of the game than to change the radius since the speed relative to the size will stay the same.
* **backgroundColor** _color_ (uint 6 bytes) default: 0x061639  
The color of the background.
* **rules** _array_  
Array of strings. The array is combined into one string with linebreaks as seperator.
The text is showed as info when selecting the gamemode and when pressing the info button on the controller. The text should describe the goal of the gamemode and the abilities used.

# **leave** _map_ 
The leave system is always active regardless of if it is configured.
* **removeTime** _number_ default: 5  
How long it takes until a player's circle is automatically killed after a player leaves. During this period the circle will be gray and have a growing dark circle inside it. When the dark circle hits the edge it is removed.

# **abilities** _array_  
Array of ability objects. The button for each ability is its index in the array. The ability objects have the following properties:
* **name** _string_  
The "name" of the ability. This is shown on the button on the controller.
* **cooldown** _number_  
Minimum time between the activation of an ability.
* **duration** _number_  
How long it should be between the activateFunc being called and the deactivateFunc being called.
* **color** _string_ (6 bytes hex) example: '#061639'  
Color of the button on the controller.
* **activateFunc** _function_ params: (playerEntity, resources, game)  
Function to be called when an ability is triggered. It receives the entity of the player who pressed it, the gamemode's resources and a reference to the game class.
A lot of things can be done here, such as changing the physical properties and appearance of the player's entity.
* **deactivateFunc** _function_ params: (playerEntity, resources, game)  
This function should undo what the activateFunc does so that the player is returned to a normal state.

# **kill** _map_  
This will activate the kill system.
* **tag** _map_  
Currently the kill system only has this method of tracking kills. The tag system works by tagging players whenever they collide. If they have any unexpired tags on them when they die it counts as a kill.
* * **tagTime** _number_ default: 0  
How long until a tag expires. This number is best determined by testing in game and feeling how long it takes from players colliding to the kill happening.

# **respawn** _map_
This will activate the respawn system.
* **time** _number_ default: 0  
How long until a player respawns.
* **phase** _number_ default: 0  
How long a player should phase after respawning.

# **highscore** _map_
This activates the highscore system.
* **order** _highscore_order_enum_  
Sets the order that the highscore list is sorted in.
* **scores** _map  
Map of the different scores. The key is the title/name of the score.
* * **name** _map_ (multiple)  
Highscore object.
* * * **initial** _var_  
The initial value of the score
* * * **primary** _boolean_  
Is this the primary score? The highscore list is sorted on the primary score. There can only be one primary score.
* * * **display** _highscore_display_enum_  
Optional. A score display is a direct way to change the value of the score and is constantly updated.
* * * **events** _array_  
Array of event objects. A highscore event is a simple modification of a score after an event happens.
* * * * **trigger** _highscore_event_trigger_enum_  
The event that triggers the change.
* * * * **action** _highscore_event_action_enum_  
The action describing how the score should be changed.

## HighscoreEnums
The enums used to configure the highscore system.
* **event**
* * **trigger**
* * * **death**  
Trigger when the player dies.
* * * **kill**  
Trigger when the player kills another player.
* * **action**
* * * **reset**
Change the score back to the initial value.
* * * **increment**  
Increase the score by 1.
* * * **decrement**  
Decrease the score by 1.
* **order**
* * **ascending**  
Sort ascending. Lowest score will be on top of the list.
* * **descending**  
Sort descending. Largest score will be on top of the list.
* **display**
* * **time**  
Makes the score continously increase at the speed of 1 per second.
* * **latency**  
Show the player's ping. (Not implemented, instead it is assumed if the score is named `Latency`.)
* * **best**(_name_)  
Advanced display type that takes a paremeter. This is the only advanced display implemented. Will show the highest value that another score (name) has been.

# Example (Taken from the _Knock Off_ gamemode)
```js
{
  joinPhase: 2,
  playerRadius: 32,
  backgroundColor: 0x061639,
  rules: [
    'Knock the players off the arena!',
    'Abillities:',
    'SuperHeavy - Become super heavy and knock your enemies with an extreme force!',
  ],
  leave: {
    removeTime: 2,
  },
  abilities: [
    {
      name: 'Super Heavy',
      cooldown: 10,
      duration: 3,
      color: '#ff0000',
      activateFunc: (entity, resources) => {
        entity.mass *= 50;
        resources.baseCircle = entity.graphic.texture;
        entity.graphic.texture = resources.ability;
      },
      deactivateFunc: (entity, resources) => {
        entity.mass /= 50;
        entity.graphic.texture = resources.baseCircle;
      },
    },
  ],
  kill: {
    tag: {
      tagTime: 1.5,
    },
  },
  respawn: {
    time: 1,
    phase: 2,
  },
  highscore: {
    order: HighscoreEnums.order.descending,
    scores: {
      Kills: {
        initial: 0,
        primary: true,
        events: [
          {
            trigger: HighscoreEnums.event.trigger.kill,
            action: HighscoreEnums.event.action.increment,
          },
        ],
      },
      Deaths: {
        initial: 0,
        events: [
          {
            trigger: HighscoreEnums.event.trigger.death,
            action: HighscoreEnums.event.action.increment,
          },
        ],
      },
      Latency: { initial: '- ms', display: HighscoreEnums.display.latency },
    },
  },
};
```