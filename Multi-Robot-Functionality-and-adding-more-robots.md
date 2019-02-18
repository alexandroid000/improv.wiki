# Multiple Robots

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
