This tutorial will outline the movements and functions available in Improv and
help get you get robots moving!

# Intro

In this tutorial, you will learn to control a robot. You control the robot by
saving changes in a file called `test.imp`.

To launch the *Improv* system, run `./improv.sh` on the command line.

The robot is controlled by listing movements after the command `b1 $ `, such as
in:

```
b1 $ forward right forward
```

The code will be run every time you save a new change to the file. You will see
relevant output and/or error messages in the terminal used to start the *Improv*
system.

# Basic Movements 

## Dance speed

Movement in Improv is defined in terms of a "beat" - how many "units of
movement" happen in one minute. 

Somewhere in your file, define the beat as:

```
beat 60
```

60 beats per minute is a good start. Feel free to play with this setting and see
what happens!


## Linear Movement

There is one basic linear movement in Improv: **forward**. To make your robot
move backward, you must `retrograde forward`. Retrograde is a term that
choreographers and dancers use to mean doing a movement as if it's being
"rewound".

Try adding the following line to your file, and saving to see what happens to
the robot:

```
b1 $ forward (retrograde forward)
```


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

The above basic movements can be composed together in exciting ways using the
sequence and parallel functionality!

## Dances in order

Dances can be simply executed in order by simply listing them in order at the
top level or enclosing them in parentheses **()** at lower levels:

```
Top Level: dance1 dance2 ... danceN
Sublevels: (dance1 dance2 ... danceN)
```

For example, the following code will make turtle 1 move forward for one beat,
turn right for one beat, then move forward for one beat:

```
beat 60

turtle1 $ forward right forward
```

![](./images/tutorial6.png)\

## Sequenced movements

Lists of dances can be enclosed in brackets **\[\]** to compress them into a
single unit as follows:

```
[dance1 dance2 ... danceN]
```

For example, the following code will make turtle1 move forward, turn right, then
move forward again, all in one beat!

```
beat 60

turtle1 $ [forward right forward]
```

Try this code out and note how the turtle does the same movements as the
previous example, but in one beat instead of three.

The following code will make turtle 1 move forward then right in one beat, then
just forward in the second beat.

```
beat 60

turtle1 $ [[forward right] forward]
```


## Parallel movements

Movements can be composed in parallel using the **||** operator, using the
following format. The shortest dance in parallel (dance taking the least number
of beats) will determine the overall length of the composed dance, cutting off
movements occuring after the end of the shortest.

```
dance1 || dance2 || ... || danceN
```

For an example of what this means, the following code will make turtle1 move in
a quarter-circle:

```
beat 60

turtle1 $ forward || right
```
![](./images/tutorial7.png)\

We can combine the sequence and parallel functionality to move in an 'S' shape
in one beat:

```
beat 60

turtle1 $ [forward forward] || [right left]
```
![](./images/tutorial8.png)\

# Other functions

## Repeat

The **repeat** function can be used to repeatedly execute a dance, either
infinitely or for a certain number of repetitions.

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

The **retrograde** function will flip the directions of all movements, e.g.
forward becomes backward, right becomes left, etc.

```
retrograde dance
```

For example, the following will make turtle1 move backwards, turn left, then
move forward:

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

For example, the following will make turtle1 move halfleft, then forward, then
halfright:

```
beat 60

turtle1 $ reverse (halfright forward halfleft)
```
![](./images/tutorial14.png)\

## Reflect

The **reflect** function will flip movements over a given axis. Valid axis
arguments to reflect are **XZ**, **XY**, and **YZ**.

```
reflect axis dance
```

For example, the following will make turtle1 move backwards while turning left:

```
beat 60

turtle1 $ reflect XZ (repeat (forward || right))
```
![](./images/tutorial15.png)\ ![](./images/tutorial16.png)\

## Command Format

For all movement, you must specify the robot the dance is being defined for
with the format below:

```
robotName $ dance
```

You can assign a dance to a variable as follows:

```
varName = dance
```

# Gazebo Settings

You can comment and uncomment the lines in the file `mkDance` to cause the
simulation to reset or continue when you edit and save the program file:

```
rosservice call /gazebo/reset_world
rosservice call /gazebo/reset_simulation
```

# Example programs

All the above functionality can be combined to do some pretty cool things!
