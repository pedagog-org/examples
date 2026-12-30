# Astronomy Rules!

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `astronomy`

Geoff, a student attending the University of Crispy Fries, recently aced his astronomy class.
Obviously, he is now a well-renowned expert in the field. During his studies, he found that if the
energy from the large star Betelgeuse is focused in just the right way, Geoff can cause an
explosion on the surface of the earth large enough to eliminate all greenhouse gases in the
atmosphere, therefore saving the planet and humanity as a whole.

Luckily, he has just the tools to pull off this amazing feat. In his basement sit two circular
disk lenses atop each other. Each disk has the numbers 1 through $n$ written around the outside in
some jumbled order. The disks must be placed flat on the basement, one on top of the other. The
first disk is extremely heavy and Geoff is unable to lift it off of the ground. The second disk is
light enough for Geoff to rotate, and even flip, to his liking. Geoff’s goal is to align the disks
so that the numbers on the sides of the disks line up perfectly with each other (i.e. the 1 of the
first disk is below the 1 of the second disk, the 2 of the first disk is below the 2 of the second
disk, and so on).

For example, given the following original orientation of two circular disks with 4 numbers
written on them, the second disk could first be flipped left to right and then given a clockwise
rotation. This results in the second disk matching the first.

![The second disk above the first, in three columns: original orientation, after a flip left to right, then a clockwise rotation](astronomy-figure-1.png)

If Geoff is able to line up these disks, he will then bore a vertical hole through his entire
home from the roof all the way through the ceiling of the basement. At the time of the winter
solstice, the light from Betelgeuse will strike these disks, causing an explosion that will wipe
away all pesky greenhouse gases lingering in the atmosphere in an event called the “Harmless Star
Photon Transform.”

## The Problem

Help Geoff determine if he can save the planet, or if humanity is truly doomed.

## The Input

The first line of input will contain a single, positive integer, $t$, representing the number of
parallel universes that Geoff will help. Each universe will be represented by multiple lines. For
each universe, it will begin with a line consisting of an integer, $n$ ($1 \le n \le 10^5$),
representing the number of numbers written on each of the disks. Then the next line will be a
sequence of $n$ integers, each distinct and between 1 and $n$ (inclusive), specifying the numbers
on the outside of the first disk in clockwise order. The next line will have the same format as
the previous and will specify the numbers on the outside of the second disk in clockwise order.
Note: a flip of the second disk can be thought of as a reversal of the second sequence, and a
rotation can be thought of as a circular shift of the second sequence.

## The Output

For each universe, if Geoff can save the Earth, print “`Saved`” on one line. If not, print
“`Doomed`” on the one line instead.

## Sample Input

```text
4
4
1 2 3 4
2 1 4 3
3
1 2 3
1 3 2
5
2 1 3 5 4
3 2 1 4 5
7
1 5 3 2 4 7 6
7 6 1 5 3 2 4
```

## Sample Output

```text
Saved
Saved
Doomed
Saved
```
