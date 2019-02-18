This tutorial will outline the movements and functions available in Improv and
help get you started on creating your own dances!

If you don't have improv installed or don't know how to run the program, read through the [README](https://github.com/alexandroid000/improv)!

# Basic Movements 

Improv programs require at least two lines of code. The first is one where you specify the "beat" of the program - the number of top-level movements executed on the robot per minute. We recommend 30 beats per minute to start, so your program would start with

```
beat 30
```

The only other required line is one where you specifically command the robot. In general, we write the robot's name, a dollar sign, and then the desired movements. The default robot name is `turtle1`, so the next line of your program could look like

```
turtle1 $ left right left
```

When you save your program with the `beat` command and the movement command, you should see your robot rotate left, then right, then left again.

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

Improv is an *interpreted* language, so you must define variables before they are used.

You can then use these variable names like you would regular movement
primitives.

# Combining movements

## Sequenced movements

We've already seen that by listing movements with a space in between, they'll be
executed one after the other, with one movement per beat.

To speed things up and perform multiple movements in one beat, enclose them in square brackets:

```
beat 30

turtle1 $ left [forward right forward] left
```

This "squishes" all the movements in the brackets into one beat. You can also 
nest brackets, for even more speed!

```
beat 30

turtle1 $ left [[forward right] forward] left
```

At some point you will run into the limits of how fast the robot can move! If
you're using the three dimensional Gazebo simulator, you may also notice the
robot sliding around if it goes too fast (as this simulator models momentum and other physical properties).

## Parallel movements

Movements can be composed in parallel by typing **||** in between (look on the
top right hand side of your keyboard for the vertical bar symbol. You may need to hold down the shift key.). 
For example, if we tell the robot to go right and forward at the same time, its 
path will curve! Try it:

```
beat 30

turtle1 $ forward || right
```

The shortest movement (movement taking the least number of beats) on either side of the parallel operator will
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

The **repeat** function can be used to repeatedly execute a dance forever (if the first argument to `repeat` is a movement sequence) or for a certain number of repetitions (if the first argument is an integer and the second is a movement sequence).

For example, the following will make `turtle1` repeatedly circle forever:

```
beat 30

turtle1 $ repeat (forward || right)
```

The following will make turtle1 move in a square then stop:

```
beat 30

turtle1 $ repeat 4 [forward right]
```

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

For example, the following will make turtle1 move backwards while turning left:

```
beat 30

turtle1 $ reflect XZ (repeat (forward || right))
```

![](./images/tutorial15.png)\ ![](./images/tutorial16.png)\

Now you've learned all the basic commands in Improv! Have fun improvising!
