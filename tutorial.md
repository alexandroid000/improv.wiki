This tutorial will outline the movements and functions available in Improv and help get you started on creating your own dances!

# Initial setup

You will need to define beforehand any additional robots (other than the first) you want to use, which is done by editing your mkDance file. The first robot is called 'turtle1', and you can add additional robots by adding lines following the format below to the mkDance file: 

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

Which will result in a robot called 'turtle1' facing right, a robot called 'turtle2' facing down, and a robot called 'turtle3' facing left.

![tutorial1](https://github.com/alexandroid000/improv.wiki/blob/master/images/tutorial1.png)


If you wanted to have just the one turtle, your file might look something like this:

```
echo "killing old node"
pkill improv-exe
echo "running new node"
#rosservice call /reset
stack exec -- improv-exe &

```

You can also comment and uncomment the line below depending on whether you want the simulation to reset or continue when you edit and save the test.imp file:

```
rosservice call /reset
```

You will also need to add any robot names to the src/Parser.hs file by editing the following line:

```
channelNames = Map.fromList [("turtle1", core)]
```

So for example, if you wanted to add a turtle called 'turtle2' and a turtle called 'turtle3', you would want to edit the line as follows:

```
channelNames = Map.fromList [("turtle1", core),("turtle2", core),("turtle3", core)]
```

You could then use these names to refer to the robot when writing your Improv code.

# Basic Movements 
## Dance speed
Movement in Improv is defined in terms of beat. You will thus first need to define the beats per minute that you want your dance to execute in at the top of your file. For example, if you want your dance to run at 60 beats per minute (1 per second), your file would start as follows:

```
beat 60
```

## Command Format

For all movement, you must specify the robot(s) the dance is being defined for with the format below:

```
robotName1 robotName2 ... robotNameN $ dance
```

You can assign a dance to a variable as follows:

```
varName = dance
```

Example code making this more clear can be seen in the following sections.

## Linear Movement
There are currently two basic linear movements in Improv: **forward** and **backward**. The below will cause turtle1 to move forward for one beat and turtle2 to move backward for one beat. 

```
beat 60

turtle1 $ forward
turtle2 $ backward
```
<img src='./images/tutorial2.png' width='350'> <img src='./images/tutorial3.png' width='350'>


## Rotational movement
There are currently four rotational movements in Improv: **right** and **left**, corresponding to 90 degree rotations, and **halfright** and **halfleft**, corresponding to 45 degree rotations. The below will cause turtle1 to rotate right and turtle2 to rotate halfleft.

```
beat 60

turtle1 $ right
turtle2 $ halfleft
```
<img src='./images/tutorial4.png' width='350'> <img src='./images/tutorial5.png' width='350'>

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

<img src='./images/tutorial6.png' width='350'>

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
<img src='./images/tutorial7.png' width='350'>

We can combine the sequence and parallel functionality to move in an 'S' shape in one beat:

```
beat 60

turtle1 $ [forward forward] || [right left]
```
<img src='./images/tutorial8.png' width='350'>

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
<img src='./images/tutorial9.png' width='350'>

The following will make turtle1 and turtle2 both move in a square then stop:

```
beat 60

turtle1 turtle2 $ repeat 4 [forward right]
```
<img src='./images/tutorial10.png' width='350'> <img src='./images/tutorial11.png' width='350'>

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
<img src='./images/tutorial12.png' width='350'> <img src='./images/tutorial13.png' width='350'>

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
<img src='./images/tutorial14.png' width='350'>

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
<img src='./images/tutorial15.png' width='350'> <img src='./images/tutorial16.png' width='350'>

# Example programs

All the above functionality can be combined to do some pretty cool things!
