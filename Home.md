## Player

A player is a user that creates an account in the game and starts to play it.

### Player attributes

* first_name
* last_name
* email

## Character

Represents one of the avatars of an user. A user could have one or many characters.

### Character attributes

* player;    
* name;
* attack;
* defense;
* intelligence;
* agility;

# Workflow

- A user creates an account
  - Input the name and email
- Create the first char
  - Choose a name
  - Distribute skill points (20 max)
- Start a battle
  - Chars are loaded
  - Enemies are loaded
  - Player can select one of the actions
    - Attack
      - Choose the target enemy
      - Verify if the enemy has evaded or not
      - Decrease HP
    - Defend
      - Increase the defense of that char for one turn
    - Run
      - There is a % of chance to run from the battle

