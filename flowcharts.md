Before you start writing code it is important to learn how to break down problems into the smaller, manageable chunks. We use flowcharts and pseudocode for that.
* [Flowcharts primer](https://www.youtube.com/watch?v=AlEBMhxreo0) 7:30
* [Flowcharts and pseudocode](https://www.youtube.com/watch?v=nG_2fCIjK8U) 10:13
* [Flowcharts if you prefer to read](https://www.codeavengers.com/notes/planning/flowcharts)

There is an excellent program to create flowcharts just by writing the connections, see for yourself:
[Chartmage](http://chartmage.com/), just paste the code below into chartmage and see the result

````
((Start)) ->> draw board
draw board ->> ask for position X
ask for position X ->> put X on the board
put X on the board  ->> ask for position O
ask for position O ->> put O on the board 
put O on the board ->> game over?
game over? - No ->> New round
game over? - Yes ->> show the winner
New round ->> draw board
show the winner ->> ((End))
````

After you have the flow, let's try to write a piece of code using [[Python syntax]]