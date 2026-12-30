# Campus Parade

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `parade`

An annual parade is taking place on the UCF campus. Each year, a line of $n$ people, numbered
from 1 to $n$ from front to back, marches through campus. Initially, the line begins in
increasing order from front to back $[1, 2, \ldots, n]$. Along the way, they will travel through
$m$ doors. Every time they encounter a door, the first person in the line holds the door open
for everyone else. Then, everyone in the line after the first passes through the door in order.
Finally, after everyone is through, the person holding the door rejoins the line in the back.
However, if the first person is all alone in the parade, then that parader simply passes through
the door by their lonesome.

The event organizer wants to know who the first person in the line will be at the end of the
parade. The university has chosen you to write a program that completes this task.

## The Problem

Given the number of people and number of doors, determine the first person in line at the end of
the parade.

## The Input

The first line of input will be a single, positive integer, $y$, representing the number of years
the parade will run for. For each year, there will be one line of input with two integers, $n$
and $m$ ($1 \le n \le 1{,}000$; $1 \le m \le 1{,}000$), representing the number of people in the
line and the number of doors they will go through, respectively.

## The Output

Output $y$ lines with the $i^\text{th}$ line containing a single integer, the number of the
person in the front of the line at the end of $i^\text{th}$ parade.

## Sample Input

```text
3
5 2
3 1
4 100
```

## Sample Output

```text
3
2
1
```
