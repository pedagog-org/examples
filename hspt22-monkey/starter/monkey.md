# Monkey Madness

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `monkey`

The monkeys have set out for an invasion. They are planning to take over the world. After
hijacking a fleet of gliders from Gnome Town (the gnomes were nonplussed because they were
focused on a programming competition!), the mission went south and the flying monkeys went
down. The monkeys have crash landed in the middle of a dense jungle, and are split up from
each other.

Thankfully the walkie-talkies survived the crash, and one of the monkeys outside was able to
climb a really tall tree to survey the area. The scout monkey reports the jungle layout as a
rectangular grid, where each cell is either a crash survivor monkey or a plot of dense forestry.
Each plot has a digit associated with it, representing the minimum strength of the machete
required for the monkeys to chop through it. Monkeys are able to pass through adjacent plots
that are chopped down and can chop through an adjacent plot if they have the necessary strength
machete. Plots are adjacent if they share a complete side, not just a corner. A monkey can
escape the jungle if they are able to move outside of the jungle.

## The Problem

The monkeys must get out of the jungle as soon as possible. Various machetes of different
strengths are available to them. Each monkey will receive a machete of strength $s$. Can you
determine the minimum $s$ so that all monkeys can escape the jungle (so the remaining machetes
can be reserved for gnome chopping)?

## The Input

The first line of input will contain a single positive integer, $s$, representing the number of
scenarios. For each scenario, several lines follow. The first line of each scenario contains two
integers, $n$ and $m$ ($3 \le n \le 1{,}000$; $3 \le m \le 1{,}000$), representing the number
of rows and columns in the jungle, respectively. The following $n$ lines each consist of a single
string of $m$ digits. A digit is 0 if it contains the position of a monkey, and 1-9 otherwise. It
is guaranteed that the edges of the jungle contain no monkeys, and there is at least one monkey
in the jungle.

## The Output

For each scenario, output a single line containing a single integer, the answer to the problem.

## Sample Input

```text
3
6 8
22211111
20211011
31114455
11110445
11110405
11119145
10 9
111111111
100111011
110011001
110111001
111111011
111111111
100110011
100101111
111101111
111111111
3 3
123
405
679
```

## Sample Output

```text
4
1
2
```
