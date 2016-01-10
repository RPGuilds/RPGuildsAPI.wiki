***/char alignment [alignment]***

This sets the alignment for your selected character. This tells people what kind of person your character is whether he is Lawfully good meaning he follows the law and is kind and friendly to everyone or Chaotic evil being wreckless and not caring for anyone who stands in their way. Note the arguments for alignments has been shortened to the initials of the following alignments:
* Lawful Good (LG)
* Lawful Neutral (LN)
* Lawful Evil (LE)
* Neutral Good (NG)
* Neutral (N)
* Neutral Evil (NE)
* Chaotic Good (CG)
* Chaotic Neutral (CN)
* Chaotic Evil (CE)

***/char class [class]***

This sets the class for your selected character. If you are using character 1, it will set the name for that character.

Current classes:
* Archer
* Battlemage
* Brute
* Child
* Monk
* Ranger
* Rogue
* Scout
* Warlock
* Warrior
* Wizard

***/char gender [gender]***

This sets the gender for your selected character. If you are using character 1, it will set the gender for that character.

Gender options:
* Male
* Female

***/char help***

This lists the basic commands for the plugin.

***/char hometown [hometown]***

This sets the hometown for your selected character. Note: This only takes the first argument unlike the */char name* command. If you are using character 1, it will set the hometown for that character.

***/char magic [player name] [magic type] [level]***

This sets the type of magic to a specified level on a character you have been teaching. This will apply it to their **current** selected character. If they are using character 1, it will set the specified magic to the specified level you have been teaching them to.

Current magic types:
* Aeromancy
* Aquamancy
* Bloodmagic
* Druidry
* Geomancy
* Illusions
* Necromancy
* Psionics
* Pyromancy
* Restoration

Current levels (In rank order):
* Novice
* Apprentice
* Adept
* Expert
* Master

A player can become a novice in magic from having a lesson with an apprentice teacher or above. 
Teacher would type after the lesson: */char magic [student name] [magic] [novice]*

A player can become an apprentice in magic from having a lesson with an adept teacher or above.
Teacher would type after the lesson: */char magic [student name] [magic] [apprentice]*

A player can become an adept in magic from another adept teacher or above.
Teacher would type after the lesson: */char magic [student name] [magic] [adept]*

A player can become an expert in magic from another expert teacher or above.
Teacher would type after the lesson: */char magic [student name] [magic] [expert]*

A player can become a master in magic only from a master who has the permissions to do so and filled the criteria.
Teacher would type after the lesson: */char magic [student name] [magic] [master]*

Note: Players cannot level yourself.

***/char name [name]***

This sets the name for the current selected character. This command does take multiple arguments allowing names with spaces in. It does also support the Essentials /nick function and will automatically set the name but replaces the spaces with underscores (_). If you are using character 1, it will set the name for that character.

***/char race [race]***

This sets the race for the current selected character. If you are using character 1, it will set the race for that character.

Current races:
* Darkelf
* Droconar
* Dwarf
* Elf
* Human
* JaQol
* Orc
* Golem

Note: The Golem race requires permissions to use.

***/char reset***

This command will reset **ALL** of your characters back to the default

***/char show [player name (optional)]***

This will show the data for your/their character, your/their name, gender, race, class, magic capabilities, alignment and hometown. This will also tell you the character in use if there is no player name supplied. 

***/char stats [player name]***

This will show the stat modifiers for rolls. Each stat will be added to the roll value for that skill and for your selected character.

***/roll [roll type (optional)]***

This will roll and unbiased dice for your character and will broadcast it to other players within a specified range of the player. The default range is 20 blocks in all directions.

Roll types:
* Agility (Usually used for dodging)
* Dexterity (Usually used for ranged weapons)
* Strength (Usually used for melee weapons or breaking away from guards etc.)
* Wisdom (Usually used for magic spells)

Note: Wisdom rolls require a default roll with a value of 15 or above to focus before the can cast a spell and */roll wisdom*


Note to all: All of these commands can only be executed from a player. Console commands are not available due to errors from methods.