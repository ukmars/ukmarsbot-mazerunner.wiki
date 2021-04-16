## Find the Goal

The first thing the micromouse must do in the maze is find the goal. 

In the classic contest, the goal is always the block of four cells in the centre. Using x and y coordinates, this block has corners (7,7) and (8,8). The entire block is the goal area and there may be more than one entrance. Also there is no guarantee that any other entrance/exit will lead to a path back to the start.

The half-size contest has a slightly different rule in that the goal area is any pre-defined rectangular region in the maze. A single cell may be used or a large rectangular area of any dimension. As with the classic contest, the goal area is denoted by the two opposite corner cells.

## Improve the Path

Depending on the maze configuration and the searching technique, it is unlikely that the robot has used an optimal path to find the goal. Optimal here means a path that is the fastest that a particular robot can run. It is not always the path that covers the least cells. A slightly longer path with fewer turns may suit some robots rather than others.
