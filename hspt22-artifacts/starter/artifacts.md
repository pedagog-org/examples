# Arcane Artifacts

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `artifacts`

Rumor has it that there is a set of arcane artifacts which hold unimaginable power. Marcus, a
prestigious treasure hunter, is determined to collect them. These artifacts, however, are quite
unstable and will relocate periodically. Through rigorous calculation, Marcus has been able to
locate the coordinates of where the next several artifacts will appear and wants to collect as
many as possible. To conserve time and resources, Marcus wants to construct a team to gather
these artifacts such that each person pursues exactly one artifact.

Artifacts will generate at new locations and no two artifacts will ever generate at the same time
as per the Hyper-Sorcery Particle Theorem. When a new artifact appears, it has a magical field
that can be represented as a circle. When this field interacts with other artifacts’ fields, the
respective artifacts will begin to attract one another and merge into a single, more powerful
artifact. The new position of these artifacts is the simple average position and the area of the
new field is equal to the sum of the areas of each field. Two artifacts interact if their areas
of magical fields overlap or are within $10^{-5}$ of each other.

For example, assume one artifact appears at (1, 3), another at (3, 5), followed by a third at
(3, 2). All three of these artifacts’ fields have a radius of 1. Since none of these artifacts
have interacting fields, none of them merge. A fourth artifact then appears at (1, 5) with a field
radius of 2. This fourth artifact now interacts with the first and the second, resulting in them
merging into one artifact. Taking the average position of these three results in approximately
(1.667, 4.333), which is the location of the new artifact. The field area of this new artifact
will then be the sum of the three separate artifacts: $\pi(1)^2 + \pi(1)^2 + \pi(2)^2 = 6\pi$. So
the radius of the new artifact will be $\sqrt{6}$. This new artifact is now large enough to
interact with the third artifact, resulting in a single artifact with a position of
(2.333, 3.167) and a radius of $\sqrt{7}$. This scenario is modeled below.

![Four stages: after the first 3 artifacts appear, after the fourth artifact appears, after the first merge, after the second merge](artifacts-figure-1.png)

## The Problem

Given a list of artifacts’ coordinates and their radii of influence, determine the minimum number
of people needed in order to collect all artifacts after every artifact has been generated and
merged.

## The Input

The first line of input will contain a single, positive integer, $t$, representing the number of
expeditions. Each expedition will begin with a line containing a single integer,
$n$ ($1 \le n \le 100$), indicating the number of artifacts. The next $n$ lines will each contain
three integers, $x_i$, $y_i$, and $r_i$ ($-1{,}000 \le x_i \le 1{,}000$;
$-1{,}000 \le y_i \le 1{,}000$; $1 \le r_i \le 1{,}000$), where $x_i$ is the $x$-coordinate of the
$i^{\text{th}}$ artifact, $y_i$ is the $y$-coordinate of the $i^{\text{th}}$ artifact and $r_i$ is
the radius of influence of the $i^{\text{th}}$ artifact. Artifacts appear in the given order, one
by one. The next artifact appears only after the existing artifacts stop interacting. It is
guaranteed that for any point in time, no artifacts share the same positions.

## The Output

For each expedition, output one number: the number of people needed to complete Marcus’s
expedition.

## Sample Input

```text
3
4
1 3 1
3 5 1
3 2 1
1 5 2
4
1 3 1
0 0 1
2 0 1
5 8 4
5
0 0 4
1 0 1
-3 4 2
1 -5 5
-1 -3 6
```

## Sample Output

```text
1
3
1
```
