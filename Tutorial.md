This tutorial will outline the movements and functions available in Improv and
help get you started on creating your own dances!

# Basic Movements 

## Dance speed

Movement in Improv is defined in terms of beat: one top-level movement will
take one beat to execute (movements can also be compressed within one beat). A
higher number of beats per minute means the robot will move faster.

For example, if you want your dance to run at 60 beats per minute (one movement
per second), your file would start as follows:

```
beat 60
```

## Command Format

For all movements, you must specify the robot(s) the dance is being defined for 
with the format below:

```
robotName1 robotName2 ... robotNameN $ dance
```

You can assign dances to a variable with the equals sign, such as

```
myFancyDance = left right left right
turtle1 $ myFancyDance
```

## Linear Movement

There are currently two basic linear movements in Improv: **forward** and
**backward**. To make `turtle1` move forward for one beat and 
backward for one beat, try running:

```
beat 60

turtle1 $ forward backward
```
![](./images/tutorial2.png)\ ![](./images/tutorial3.png)\


## Rotational movement

There are currently four rotational movements in Improv: **right** and **left**,
corresponding to 90 degree rotations, and **halfright** and **halfleft**,
corresponding to 45 degree rotations. The below will cause turtle1 to rotate
right and turtle2 to rotate halfleft.

```
beat 60

turtle1 $ right
turtle2 $ halfleft
```
![](./images/tutorial4.png)\ ![](./images/tutorial5.png)\

# Composing movements

The above basic movements can be composed together in exciting ways using the sequence and parallel functionality!

## Dances in order

Dances can be simply executed in order by simply listing them in order at the top level or enclosing them in parentheses **()** at lower levels:

```
Top Level: dance1 dance2 ... danceN
Sublevels: (dance1 dance2 ... danceN)
```

For example, the following code will make turtle 1 move forward for one beat, turn right for one beat, then move forward for one beat:

```
beat 60

turtle1 $ forward right forward
```

![](./images/tutorial6.png)\

## Sequenced movements

Lists of dances can be enclosed in brackets **[]** to compress them into a single unit as follows:

```
[dance1 dance2 ... danceN]
```

For example, the following code will make turtle1 move forward, turn right, then move forward again, all in one beat!

```
beat 60

turtle1 $ [forward right forward]
```

Try this code out and note how the turtle does the same movements as the previous example, but in one beat instead of three.

The following code will make turtle 1 move forward then right in one beat, then just forward in the second beat.

```
beat 60

turtle1 $ [[forward right] forward]
```


## Parallel movements

Movements can be composed in parallel using the **||** operator, using the following format. The shortest dance in parallel (dance taking the least number of beats) will determine the overall length of the composed dance, cutting off movements occuring after the end of the shortest.

```
dance1 || dance2 || ... || danceN
```

For an example of what this means, the following code will make turtle1 move in a quarter-circle:

```
beat 60

turtle1 $ forward || right
```
![](./images/tutorial7.png)\

We can combine the sequence and parallel functionality to move in an 'S' shape in one beat:

```
beat 60

turtle1 $ [forward forward] || [right left]
```
![](./images/tutorial8.png)\

# Other functions

## Repeat

The **repeat** function can be used to repeatedly execute a dance, either infinitely or for a certain number of repetitions.

```
Infinitely: repeat dance
N repetitions: repeat N dance
```

For example, the following will make turtle1 and turtle2 repeatedly circle:

```
beat 60

turtle1 $ repeat (forward || right)
turtle2 $ repeat (forward || left)
```
![](./images/tutorial9.png)\

The following will make turtle1 and turtle2 both move in a square then stop:

```
beat 60

turtle1 turtle2 $ repeat 4 [forward right]
```
![](./images/tutorial10.png)\ ![](./images/tutorial11.png)\

## Retrograde

The **retrograde** function will flip the directions of all movements, e.g. forward becomes backward, right becomes left, etc.

```
retrograde dance
```

For example, the following will make turtle1 move backwards, turn left, then move forward:

```
beat 60

turtle1 $ retrograde (forward right backward)
```
![](./images/tutorial12.png) ![](./images/tutorial13.png)\

## Reverse

The **reverse** function will reverse the order that movements occur in.

```
reverse dance
```

For example, the following will make turtle1 move halfleft, then forward, then halfright:

```
beat 60

turtle1 $ reverse (halfright forward halfleft)
```
![](./images/tutorial14.png)\

## Reflect

The **reflect** function will flip movements over a given axis. Valid axis arguments to reflect are **XZ**, **XY**, and **YZ**.

```
reflect axis dance
```

For example, the following will make turtle1 move backwards while turning left:

```
beat 60

turtle1 $ reflect XZ (repeat (forward || right))
```
![](./images/tutorial15.png)\ ![](./images/tutorial16.png)\

# Multiple Turtles

To define any additional robots, you will need to edit the file `mkDance` in
the `improv` folder you cloned. The first robot is called `turtle1`, and you can add
additional robots by adding lines following the format below to the `mkDance`
file:

```
rosservice call /spawn POSX POSY ROTATION
```

So your mkDance file might look something like this:

```
echo "killing old node"
pkill improv-exe
echo "running new node"
#rosservice call /reset
rosservice call /spawn 5.5 7 1.57 "turtle2"
rosservice call /spawn 5.5 8.5 3.14 "turtle3"
stack exec -- improv-exe &
```

Which will result in a robot called `turtle1` facing right, a robot called `turtle2` facing down, and a robot called `turtle3` facing left.

![tutorial1](./images/tutorial1.png)


If you wanted to have just the one turtle, your file might look something like this:

```
echo "killing old node"
pkill improv-exe
echo "running new node"
#rosservice call /reset
stack exec -- improv-exe &

```

You can also comment and uncomment the line `rosservice call /reset`
below depending on whether you want the simulation to reset or continue 
when you edit and save the `userinstructions` file:

If you make new robot names other than `turtle1`, `turtle2`, or `turtle3`,
you will need to add the names to the `src/Parser.hs` file by editing the 
following line:

```
channelNames = Map.fromList [
                ("turtle1", core)
              , ("turtle2", core)
              , ("turtle3", core)]
```

So for example, if you wanted to add a robot named `peanut`, this line would
become:

```
channelNames = Map.fromList [
                ("turtle1", core)
              , ("turtle2", core)
              , ("turtle3", core)
              , ("peanut", core)]
```

You could then use `peanut` to refer to a robot when writing your Improv code.

# Example programs

All the above functionality can be combined to do some pretty cool things!
