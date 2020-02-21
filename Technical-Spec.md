# Player

* Create player
  * Validation:
    * Email must be unique
    * First name and email must be filled
  * Save to the database
  * Emit event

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


