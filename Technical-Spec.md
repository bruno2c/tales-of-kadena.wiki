# Player

* Create player
  * Validation:
    * Email must be unique
    * First name and email must be filled
  * Save to the database
  * Emit event

* Update Scoreboard

# Character

* Player listener
  * Reads the event
  * Save the player_id in the database

* Create char
  * Validation:
    * All the fields must be filled
    * The player_id informed must exists in the database
    * Sum of skill points could not be greater than the max allowed
  * Save to the database

* Get chars
  * Receives a player_id
  * Returns the active chars of that player

# Battle

* Player listener
  * Reads the event
  * Save the player_id in the database
    * Status IDLE

* Search battle
  * Check the player status
    * If status is SEARCHING_BATTLE, does nothing
    * if status is IDLE, change to SEARCHING_BATTLE
  * Search for other player with status SEARCHING_BATTLE
    * Time limit: 30 seconds
  * If a player is found
    * Register the pair in the database
    * Change status of both player to IN_BATTLE
    * Create a battle
      * Status CREATED
    * Returns battle_id
  * If no player is found
    * Change status to IDLE
    * Returns an error

* Start battle
  * Receives
    * battle_id
  * Fetch active characters of both players
  * Save the chars in the database
  * Determine who is going to have act in the first turn
  * Change status of battle to IN_PROGRESS
  * Return all the chars information

* Register Turn
  * Receives
    * battle_id
    * source_char_id
    * action
    * target_char_id
  * Verify if it is the source char turn
    * If it is not, returns an error
  * Execute the requested action
  * Returns the refreshed chars (source + target)
    * HP, stats, etc

* End Battle
  * Receives
    * battle_id
  * Verify if all the chars of one of the sides are with 0 HP
  * The side who has alive chars win
  * Change status of players to IDLE
  * Change status of the battle to FINISHED
  * Call the service Player.UpdateScoreboard