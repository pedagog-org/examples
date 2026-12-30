# Team Naming

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `naming`

Jacob, Daniel, and Lior are very excited to be on a team this year! Just one problem, though:
They don’t have a team name. They considered choosing a random proper noun out of the
dictionary, but when they tried this, they landed on Hyperion, which nobody could pronounce.
They were left with only one logical choice: the minimal length lowercase English string which
contains each of their names as a subsequence and is lexicographically lower than all other valid
strings of this length. A subsequence of string $s$ is defined as a sequence that can be obtained
from $s$ by deleting some characters (possibly none or even all), without changing the order of
the remaining ones. String $s$ is lexicographically less than string $t$ if $s$ is a prefix of
$t$, or if in the first position $i$ the strings $s$ and $t$ differ, $s[i] < t[i]$.

Jacob, Daniel, and Lior ended up with the flawless team name “djaclnielobr”. Their friends
loved this idea, and wanted a team name generated with the same rules, but their names were
much longer (Atharva, Anderson, and Ahmad). Soon, every team of three in the entire nation
was emailing you asking for this hot new team name theme! Can you help them all?

## The Problem

Given three names, determine the shortest length string which contains all three names as a
subsequence. If there are multiple of these, choose the lexicographically minimal (first
alphabetical).

## The Input

The first line of the input will contain a single, positive integer, $t$, representing the number
of teams asking for your help. Then, $t$ lines will follow, each containing three space-separated
strings of lowercase English letters (a-z). The length of any team member’s name will be
between 1 and 100 characters, inclusive.

## The Output

For each team, output the shortest length string which contains all three names as a subsequence.
If there are multiple of the same length, output the lexicographically minimal one.

## Sample Input

```text
3
daniel jacob lior
tyler kyle david
atharva anderson ahmad
```

## Sample Output

```text
djaclnielobr
daktvidyler
anthmadersonva
```
