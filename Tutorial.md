This tutorial will outline the movements and functions available in Improv and
help get you started on creating your own dances!

To get started, run `./improv.sh` in a terminal, and open
`user_instructions.txt` in any text editor.

# Basic Movements 

When coding with Improv, you are designing a movement sequence for a robot (or
multiple robots).

The way to do this is to write the name of the robot(s) you're controlling, then
put a dollar sign, then the movements you want. For example:

```
beat 30 

turtle1 $ left right left
```

`beat 30` tells the system how fast to perform movements. Try changing the
number and seeing what happens!

The basic movements, like `right` and `left`, are *hard-coded*: they translate
into control instructions for the robot. All the basic movement available,
which we call *motion primitives*, are `left`, `right`, `halfleft`, `halfright`, 
`forward`, `backward`, and `rest`.

We can take these motion primitives and make them into more exciting movement
sequences by *combining* and *transforming* movements!

# Variables

If you want to make your own motion primitives, you can store a movement
sequence in a *variable* with the equals sign.

For example, if we want `spin` to cause the robot to spin in place once, we can
write

```
spin = left left left left
turtle1 $ spin
```

You can then use these variable names like you would regular movement
primitives:

```
spin = left left left left
turtle1 $ spin right
```

# Combining movements

## Sequenced movements

We've already seen that by listing movements with a space in between, they'll be
executed one after the other, with one movement per beat.

To perform multiple movements in one beat, enclose them in square brackets:

```
beat 30 

turtle1 $ left [forward right forward] left
```

This "squishes" all the movements in the brackets into one beat. You can also 
nest brackets, for even more speed!

```
beat 30 

turtle1 $ [[forward right] forward]
```

At some point you will run into the limits of how fast the robot can move! If
you're using the three dimensional Gazebo simulator, you may also notice the
robot sliding (as this simulator models momentum and other physical properties).

## Parallel movements

Movements can be composed in parallel by typing **||** in between (look on the
top right hand side of your keyboard. You may need to hold down the shift key.). 
For example, if we tell the robot to go right and forward at the same time, its 
path will curve! Try it:

```
beat 30 

turtle1 $ forward || right
```

The shortest dance (dance taking the least number of beats) will
determine the overall length of the parallel movement, cutting off movements
occuring after the end of the shortest. For example, in the following code, the
`left` command will be ignored:

```
beat 30 

turtle1 $ forward || (right left)
```

We can combine the sequence and parallel functionality to move in an 'S' shape
in one beat:

```
beat 30 

turtle1 $ [forward forward] || [right left]
```

![](./images/tutorial8.png)\

# Transforming Movements

You can add parenthesis to make things easier to keep track of. This can be
especially helpful for grouping movements to do them in parallel:

```
turtle1 $ (left left) || (forward forward)
```

## Repeat

The **repeat** function can be used to repeatedly execute a dance, either
infinitely or for a certain number of repetitions.

```
Infinitely: repeat dance
N repetitions: repeat N dance
```

For example, the following will make turtle1 and turtle2 repeatedly circle:

```
beat 30 

turtle1 $ repeat (forward || right)
turtle2 $ repeat (forward || left)
```
![](./images/tutorial9.png)\

The following will make turtle1 and turtle2 both move in a square then stop:

```
beat 30 

turtle1 turtle2 $ repeat 4 [forward right]
```
![](./images/tutorial10.png)\ ![](./images/tutorial11.png)\

## Retrograde

The **retrograde** function will cause the robot to trace the original trajectory, but in the opposite
direction, like rewinding a video.

For example, the following will make turtle1 move right, then left, then
backward:

```
beat 30 

turtle1 $ retrograde (forward right left)
```

## Reverse

The **reverse** function will reverse the order that movements occur in.

For example, the following will make turtle1 move left, then right, then
forward:

```
beat 30 

turtle1 $ reverse (forward right left)
```

## Reflect

The **reflect** function will flip movements over a given (body-centered) axis. 
Valid axis arguments to reflect are **XZ**, **XY**, and **YZ**.

```
reflect axis dance
```

For example, the following will make turtle1 move backwards while turning left:

```
beat 30 

turtle1 $ reflect XZ (repeat (forward || right))
```

![](./images/tutorial15.png)\ ![](./images/tutorial16.png)\

# Multiple Turtles

Right now, you can have up to four robots, named `turtle1`, `turtle2`,
`turtle3`, and `turtle4`.

`turtle1` will always launch in the center by default.

To define any additional robots (or change their names), you will need to edit the file `mkDance` in
the `improv` folder you cloned. The lines which specify where the robots start
look like:

```
rosservice call /spawn POSX POSY ROTATION
```

So your `mkDance` file might look something like this:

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


If you wanted to have just the one turtle, your file will look something like
this:

```
echo "killing old node"
pkill improv-exe
echo "running new node"
#rosservice call /reset
stack exec -- improv-exe &

```

You can also comment and uncomment the line `rosservice call /reset`
below depending on whether you want the simulation to reset or continue 
when you edit and save the `user_instructions` file:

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

You would also need to change the name in the `mkDance` file.

You could then use `peanut` to refer to a robot when writing your Improv code.
