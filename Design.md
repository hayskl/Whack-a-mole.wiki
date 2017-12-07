## Overview
![Game Levels](https://github.com/hayskl/Whack-a-mole/blob/master/Game%20Levels%20(1).png)
## Level 1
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
## Timer
## Random Number Generator
The change in state for in all three levels is predominately determined by the generation of a random number. For this random number generation, an 8 bit linear feedback register was used. These registers create pseudo-random numbers by incorporating XNOR gates between the different register bits. The register was chosen to be 8 bit so that the number of states would not be limited by the size of the random number. In the final design, a 3 bit random number was sufficient for transitioning between the varying state, so the index specification "(2 downto 0)" was used in conjunction with the changing random number. A component diagram of the linear feedback register is shown below.

![Shift Register](https://github.com/hayskl/Whack-a-mole/blob/master/Random%20Number%20Generator%20(1).png)

## Point Accumulation
## 7 Segment Displays
## LCD Display Prompts