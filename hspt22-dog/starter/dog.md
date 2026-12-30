# Dog Drama

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `dog`

You were walking your dog when suddenly you got a very important phone call! You stop in the
middle of a park to take it, while your dog runs around you as you hold her leash.

As your very important phone call finishes, you realize you made a terrible mistake! You forgot
your very special dog loves flowers. She loves flowers so much that she will always eat them if
she can reach them. She can reach any flower as long as the distance to the flower does not
exceed the length of her leash.

This is very sad since flowers contribute greatly to the beauty of the park. You want to know
how many flowers are within reach of your dog when you stopped to take the call.

## The Problem

Given the length of your dog’s leash, the initial locations of the flowers, and where you were
standing during the phone call, determine how many flowers were within your dog's reach.

## The Input

The first line of input will contain a single, positive integer, $t$, representing the number
of parks to test. The first line of each park will contain two space-separated integers,
$n$ ($1 \le n \le 10^4$) and $\ell$ ($1 \le \ell \le 10^4$), where $n$ is the number of flowers
in the park and $\ell$ is the length of your dog’s leash.

The next $n+1$ lines will contain a coordinate point represented with two space-separated
integers, $x_i$ and $y_i$, each between $-10^4$ and $10^4$ inclusive. The first of these lines
is the position that you were standing, and the remaining $n$ lines each represent the position
of a flower. No two points are equivalent.

## The Output

For each park, output a single line containing the number of flowers your dog could have
reached.

## Sample Input

```text
2
4 10
0 0
1 1
0 10
-1 5
100 -10
2 50
50 50
51 53
0 0
```

## Sample Output

```text
3
1
```
