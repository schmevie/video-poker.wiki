# Video Poker

Video poker game made with React + Redux.

# Actions
------
There are three actions:

startGame()
-   Starts the game and updates the ``` started ``` property to true

toggleCardButtonState(cardIndex, buttonState)
- Takes in ```cardIndex``` to grab the corresponding card, then uses ```buttonState``` to update the button state of the card depending on what was pressed/toggled.
- 
goCalculate()
-Basically the end of the game, calculates your score and updates the UI accordingly, also disables/enables some buttons and text.    

### Components
------
Basic React components, some are composed of grouped components, like  ```Card``` which has ```Keep Button``` and ```Discard Button```.

### Formulas
------
Some functions and formulas used throughout to either calculate score or deal/shuffle the deck in fashion.