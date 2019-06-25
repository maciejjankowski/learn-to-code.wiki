How do we draw the board?

for example:
````
X | X | X
--+---+--
O | O | X
--+---+--
O | X | O
````


You can see:
* value of each cell, separated by pipe symbol
* separating horizontal line

Now, in the first lines we should have:
````python
def draw_board(board_data):
  line_1 = cell_1 + " | " + cell_2 + " | " + cell_3
  line_2 = "--+--+--"
````

## and so on
So you basically repeat the steps of breaking down the tasks until you know how to do them. That's the magic behind writing code :)
