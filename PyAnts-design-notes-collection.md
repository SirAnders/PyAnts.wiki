# Environment
The environment consists of a grid array where each grid square is the size of one pixel. An element is represented by a pair of numbers (i,j) where i and j go from 0 to (SCREEN_WIDTH-1) and 0 to (SCREEN_HEIGHT-1) respectively.

The elements encode the following environment states: Base, Ants, food and pheromone levels.

At the start of the program the environment looks for colony bases and updates the elements where a colony base is present, food cannot spawn in a base.