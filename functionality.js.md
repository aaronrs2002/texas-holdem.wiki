Description of functionality:

First things first. Declare all global game variables.
These variables are referenced throughout the game in order to explain to the browser which hand is worth more than the next and the cards are placed into a hierarchy which leads the browser into the ability. to compare cards based on their index number. just like the hand hierarchy. 

const playersHands = [player0Obj, player1Obj, player2Obj, player3Obj];
The player objects will be storing each players 2 personal cards through each hand. They will be compared against each other and evaluated through game functionality.

let resultList = [0, 0, 0, 0];//These variables will be storing the players best hands.

let compareCards = [0, 0, 0, 0];//Shows players highest cards. These get turned to a negative number if the player does not obtain the winning hand. This way they do not win a card comparison if there is a tie.

let activePlayers = [0, 1, 2, 3];//our players are represented here. You would be player 0. When a player folds they are removed from this list so the "evaluate" function ignores them through the remainder of the game.

let playerCardsInvolved = ""; //Descriptive text
let playerHighCards = [0, 0, 0, 0];// saves the player high cards. Will be reduced to a negative number is the player at each particular index does not obtain a winning hand.


```javascript
function setPlayerMoney(passPlayerMoney) {
```
A function which is universal throughout all games. The player's money is updated within the DOM and saved to localStorage.

```javascript
function generate() {
```
Selects a random number within the "activeCards:" array. After each card is used, it is pushed into the "usedCards" array.

```javascript
function  getOccurrence() {
```
Finds how many time the same number is represented within an array. This will be utilized when more than one player has the same hand or the same high card.


```javascript
function   clear(action) {
```
Resets the DOM to guid the user onto the next game. Used a couple times through the game. the "action" argument determines if the user folded. if so some elements are hidden from the user.

```javascript
function   fold(action) {
```
Updates the DOM with the latest game details and fires off the "clear()" function.

```javascript
function   youWin(type) {
```
Determines if there is a tie. If so, the user is given half the money. Otherwise, the user gets all the pot and the DOM is reset for the next game.


```javascript
function  youLose(topHand) {
```
This function passes the argument 'topHand', which is the index/iteration number of the winning player. This players identity is revealed within this function while the users losing are subtracted. All DOM elements affiliated with this game ending are updated.

```javascript
function  removeActivePlyr(plyrID)  {
```
When a player folds this function is called. The active player index/player iteration ect is passed into this function in order to remove them from the activePlayers array. If the activePlayers array only has the user left (player 0). then the user wins and youWon() is called.

```javascript
function evaluateHand(iteration, gameStep) {
```
This is the meat of the game where iteration represents each player individually. The game is divided into 4 steps ("pre flop", "flop", "turn", "river") which gameStep will determine which section of the "evaluateHand" will be utilized. First each hand is evaluated and its results are stored for comparison individually. "cardsArr" breaks down each plays hand by card. Depending on which "gameStep" the game is on determines which version of "cardsArr" will be used. The first gameStep the player only have their 2 personal cards. Later gameSteps include community card the players share.
Next, each card is documented by its suit and value. based on the number of similar suits, the flush may be determined right away. Aces will be represented as 12 and as -1 to prepare for the players who have a straight from ace to five, or a ten to ace.

The "cardIndexes" array is sorted and run through a loop to see if any cards are in incremental order. Based on the gameStep, this will determine wether or not a player stays in the game or folds.

Pairs are determined if the "valueArr" has a number higher than one within the array values. If so, the card with the pair is determined by it's index number within the array, which is mapped identically with "cardHeirarchy."Then I will be updating the "cardsInvolved" string with any pairs the loop comes across. The best hand is update by numeric value by updating the "compareCards" index/player id / player iteration number."HighCardMessage = ""; will be a string utilized if the player only has a high card and no better hand. "(iteration === 0) " is me. This will update the DOM explaining what hand I, the user, has. This :  "if (iteration !== 0 && gameStep === 4) {" waits until gameStep 4, the last step of the game, to determine what the other players have. 
"*player cannot have 3 pair. Get rid of lowest pair here*/. it will mess up the wining hand, so if the player has 3 pair, they are only allowed 2, so I negate the pair worth the least amount.

        let winningHand = Math.max(...resultList);//finds the best hand based on the highest number within the "resultList" array.
        let winningCard;
        if (getOccurrence(resultList, winningHand) === 1) {/
            topHand = resultList.indexOf(winningHand);/*WINNING HAND!*/
        } else {/*IF 2 players have winning hand, go through the "resultList" and determine who has the winning hand. With the same indexes we find, if the player does not have the winning hand, we turn their highest card to a negative number so their cards do not interrupt the winning player card comparison.

 let highCardCount = 0;  /*FIRST ROUND*/ will determine if the computer wants to stay in after the first round. Then /*determine if the first round has match suit*/

if (stepPlayed === false/*makes sure the game is not repeating a step*/ && activePlayers.indexOf(iteration) !== -1/*only evaluates players that have not folded*/) {

gameStep 1 players determine if they want to bet or not:

 (resultList[iteration] >= 1/*If they have a pair or better*/ 

|| connectedTwo === true /*two cards in incremental order*/
|| highCardCount > 1 /*player has a high card*/

|| firstRoundSuited === true /*player has suited pair*/

|| valueArr[12] > 0) {/*player has an ace*/
------------------------------------------------------------------------



Upon the last iteration the javascript finds out if any player placed a bet. if so, any players that checked are automatically folded.

This same process happens for gameStep 2 and 3. However, the circumstances in which they bet are different based on the gameStep.


gameStep 2 the players will stay in if:

  if (resultList[iteration] >= 1 /*has a pair or better 
&& valueArr[12] > 0/*has an ace (should be or ||) I WILL NEED TO REVIEW THIS*/) {

More conditions that determine if the player bets.
if (connectedThree === true 
|| highCardCount > 1 
|| firstRoundSuited === true)

------------------------------------------------------------------------------

gameStep 3 conditions wether a player bets or not:

if (connectedThree === true 
|| connectedFour > 1 
|| threeSuited === true 
|| fourSuited === true

Then, the same step from before is done. If any players placed a bet, any player that checks automatically folds.


Once the evaluation is on the last player/iteration and the last gameStep, the topHand is announced, which is the player id that had the best hand. youWin() or youLose() shall be fired here. Next, each players original cards are written out for the user to see what they were up against and the DOM is updated.


```javascript
function   match(checked) {
```

- Prevent buttons from being clicked again

- bring the user to the top of the page

-each time match is fired "gameStep" is incremented up one time. If the user did not check and they are matching the bet, the "monetaryVal" is determined by gameStep and applied accordingly to the players balance and the DOM is updated. If they do check, the DOM must still be updated. 

gameStep 2 /*the flop*/ Selects a random number with "genNumber" from the list of activeCards three times and creates the community cards for all players to share.  (while (communityCards.length < 3) {). Otherwise the community cards get one added for the "turn" and the "river."

Next we fire off "evaluateHand(activePlayers[i], gameStep);" strictly with the players that are still in the game.

```javascript
function   deal() {
```

Resets all variables to their original state except the players balance. All DOM elements are reset to prepare for the next game.


```javascript
 function generatePlayer(iteration) {
```

generatePlayer() is the only nested function within the application. This generates 2 random number from the activeCard list for each player. The players card objects are updated with the selected cards and pushed to "playersCards"  and "usedCards" array accordingly. the DOM is updated with the new card details. generatePlayer(iteration) is fired off 4 times in a loop. One time per player while each player is assign their new card info:
DOM is updated:
document.getElementById(playerIds[iteration]).innerHTML = playerCardsHTML;

playerObject is assigned the keys "suit" and "value" and their values.
playersHands[iteration] = handObj;

evaluateHand(iteration, 1); is fired passing the player id(iteration0 and the gameStep of 1.


