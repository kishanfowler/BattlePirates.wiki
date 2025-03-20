## Variables
- use CamelCasing for variables.
### Examples
1. ExamplePlayerController
2. MaxHealthPoints
3. EndOfFile

- Use nouns for variable names: Variable names should be clear and descriptive because they represent a specific thing or state. Use a noun when naming them except when the variable is of the type bool (see below).

1. Prefix Booleans with a verb: These variables indicate a true or false value. Often they are the answer to a question, such as: Is the player running? Is the game over?

2. Prefix them with a verb to make their meaning more apparent. Often this is paired with a description or condition, e.g., isDead, isWalking, hasDamageMultiplier, etc.

- Use meaningful names. Don’t abbreviate (unless it’s math): Your variable names will reveal their intent. Choose names that are easy to pronounce and search for.

- While single-letter variables are fine for loops and math expressions, don’t abbreviate in other situations. Clarity is more important than any time saved from omitting a few vowels.

- Always use the access modifier.

- Local variables should be in camelCasing.

## Enums
- Use pascal case for enum names and values. You can place public enums outside of a class to make them global. Use a singular noun for the enum name.

## Classes
- Use pascal case nouns for class names.

- Prefix interface names with a capital “I”

## Methods
- Start the name with a verb.

- Use camelCase for parameters.

- Methods returning bool should ask questions.


## Events and event handlers
- Name the event with a verb phrase. Be sure to choose one that communicates the state change accurately.

- Use the present or past participle to indicate the state of events as before or after. For example, specify “OpeningDoor” for an event before opening a door and “DoorOpened” for an event afterward.

- Prefix the event raising method (in the subject) with “On.” The subject that invokes the event typically does so from a method prefixed with “On” (e.g., “OnOpeningDoor” or “OnDoorOpened”).