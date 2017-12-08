## Overview
The goal of the Whack-a-Mole game is to reach 100 points. The play gains points by correctly pressing a push button that relates to a corresponding lit up LED. The set up for this particular Whack-a-mole game used 4 LEDs and 4 push buttons. The game set up is shown in the image below.

![LED and Button](https://github.com/hayskl/Whack-a-mole/blob/master/LED%20and%20Button.png)

The game is organized into multiple levels. The first level is while the player has accumulated 20 or few points. In this level, the player has 5 seconds to hit one of four potential push buttons to gain a point before the next LED lights up. This state is the easiest, since the player only has to keep track of one LED at a time. Also, if the player has not scored in this state, the LCD screen prompts the player to begin the game. Once the player reaches 20 points, they move to the second level. In this level, a second active LED is added. When the player reaches 40 points, they enter the final level. The player has only one second before to press a button before the arrangement of active LEDs changes. Once the player reaches 100 points, they achieve victory and are prompted that the game has ended. The player can then reset the game if they choose to play again. A summary of the level progression structure is shown in the diagram below.

![Game Levels](https://github.com/hayskl/Whack-a-mole/blob/master/Game%20Levels%20(1).png)

The game operates as a Finite State Machine (FSM) at all three levels. The states the Whack-a-mole FSM can exist in change between Level 1 and Levels 2 and 3, so they will be discussed separately.
## Level 1
In the first level, the change in state is triggered by two possibilities: the player providing correct input or the 5 second timer running out. The new state is solely reliant on the random number from the the random number generator. The state table for this level can be seen below.

| Current State |    LED On     | Random Number Value | New State |
| ------------- | ------------- | ------------------- | --------- |
|      A        |      1        |         0,1,2       |     B     |
|      A        |      1        |         3,4,5       |     C     |
|      A        |      1        |          6,7        |     D     |
|      B        |      2        |         0,1,2       |     A     |
|      B        |      2        |         3,4,5       |     C     |
|      B        |      2        |          6,7        |     D     |
|      C        |      3        |         0,1,2       |     A     |
|      C        |      3        |         3,4,5       |     B     |
|      C        |      3        |          6,7        |     D     |
|      D        |      4        |         0,1,2       |     A     |
|      D        |      4        |         3,4,5       |     B     |
|      D        |      4        |          6,7        |     C     |
## Level 2 and 3

Levels 2 and 3 operate using the same states and differ only in timer increment. However, unlike Level 1, whether or not the player has pushed the button does impact which state the Whack-a-mole game changes to. In order to keep the player from scoring multiple points for pressing the button once, the game must change to a state where that button does not give points. However, if the timer runs out, this restriction does not apply because the correct button isn't being pressed. Therefore, if the player presses the button correctly, the new state is still random, but it is not a random selection of all states in the level. In the interest of space, the combinations of button presses and possible states are not shown, but the LED assignments for each state are shown in the table below. These states cover all possible combinations of LEDs for Levels 2 and 3.

| Current State |    LED On     |
| ------------- | ------------- |
|       E       |      1,2      |
|       F       |      1,3      |
|       G       |      1,4      |
|       H       |      2,3      |
|       I       |      2,4      |
|       J       |      3,4      |

## Timer
The timer operated on fairly simple logic. If player pushed a button correctly, the timer would reset to 0 and trigger a state change. If the player did not give a correct input, the timer would increment upward until it reached 500000000 or greater and triggered a state change. If the player had 40 points or fewer (Levels 1 and 2), the timer incremented by 1. If the player had more than 40 points (Level 3), the timer incremented up by 5. This gives players in Level 1 and Level 2 5 seconds to react and players in Level 3 1 second to react before a change. The logic can be seen in the diagram below.
![Timer Logic](https://github.com/hayskl/Whack-a-mole/blob/master/Timer%20Logic.png)
## Random Number Generator
The change in state for in all three levels is predominately determined by the generation of a random number. For this random number generation, an 8 bit linear feedback register was used. These registers create pseudo-random numbers by incorporating XNOR gates between the different register bits. The register was chosen to be 8 bit so that the number of states would not be limited by the size of the random number. In the final design, a 3 bit random number was sufficient for transitioning between the varying state, so the index specification "(2 downto 0)" was used in conjunction with the changing random number. A component diagram of the linear feedback register is shown below.

![Shift Register](https://github.com/hayskl/Whack-a-mole/blob/master/Random%20Number%20Generator%20(2).png)

## Point Accumulation
The point system was created using two separate signals called points_1 and points_2. Each signal represents a digit of the score. When the player pushes a button correctly, the points_1 signal will increase by 1. If the points_1 signal reaches a value of "1010" or 10 in binary, the points_1 signal changes to "0000", and the points_2 signal increases by 1. If the points_2 signal reaches 10, then the player has scored 100 points and won the game. The value of both signals changes to "1111" or "F" for finished.
## 7 Segment Displays
The 7 segment display for the round number was coded in on a round basis. If the player was in round 1, the respective pins on the 7 segment display were turned on. If the player was in round 2 or 3, the values of each of the required segments to display the round would change to display that. This approach does not work nearly as well with a much larger numbers, so the knowledge gained from Lab 6 was used. The equations for a seven segment display for a given binary number were already know, so one 7 segment display could be used for each digit of the score. A diagram can be seen below.

![7 Segment](https://github.com/hayskl/Whack-a-mole/blob/master/7%20segment.png) 
## LCD Display Prompts
The LCD display code was pulled from an online source. The code is pretty well described in all the comments, to help make sense of what is going on. It was set up so that all that was needed to be done was to change the Hex values to fit the desired words and implement the process that would change the words being displayed. The word display was achieved using signals that could be assigned the letter specific data hex values to create the words desired on the screen. For this game, we displayed "Begin", "Play", and "Game Over!". These words were controlled within our process CNT by signals Points_2 and Points_1. A clock was used to run a state machine. The state machine sends commands and the data hex values we made to the LCD display when different commands are active such as a reset or an input switch. The main command that controlled our game was a switch that has to be up in order for the data to be sent to the LCD. The screen did nothing until the switch was flipped up. The code is pretty complex but the comments definitely help to make sense of what is going on. If you need more clarification on what is going on in the code the creator of the code made a more detailed videos on the website located in our references. 