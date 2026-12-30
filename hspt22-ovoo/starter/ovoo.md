# Ovoo? What’s That?

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `ovoo`

An Ovoo (oh-voo) is a sacred stone heap that serves as an altar or shrine in Mongolian folk
religion. (Fictional information starts here). Each Mongolian clan constructs their own Ovoos.
Every day is either a work day or a worship day. During a workday, a new Ovoo is built; during
a worship day, the favor of the gods towards a clan (initially zero) increases by the *total*
amount of Ovoos constructed up to that day. The favor of each clan only depends on the amount of
Ovoos they constructed, and no Ovoos of other clans are considered.

## The Problem

Given a clan’s schedule, determine the favor of the gods on each worship day.

## The Input

The first line of input will contain a single, positive integer, $c$, representing the number of
clans. For each clan, several input lines follow. The first line of input contains a single
integer, $n$ ($2 \le n \le 100$), representing the number of days. Then, $n$ lines follow, each
containing a single string: `WORK` or `WORSHIP`, depending on whether the day is a work day or
a worship day. It is guaranteed that the input for each clan begins with a workday and ends with
a worship day.

## The Output

For each clan, output a single line containing “`Clan #i:`” where $i$ is the number of the clan
in the input (starting at 1). Then for each worship day, output the favor of the gods on its own
line. Leave a blank line after the output for each clan.

## Sample Input

```text
2
10
WORK
WORSHIP
WORK
WORSHIP
WORK
WORSHIP
WORK
WORSHIP
WORK
WORSHIP
4
WORK
WORK
WORSHIP
WORSHIP
```

## Sample Output

```text
Clan #1:
1
3
6
10
15

Clan #2:
2
4

```
