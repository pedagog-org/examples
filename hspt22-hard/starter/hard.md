# A Very Hard Problem

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `hard`

Jenna is the president of her school’s Chemistry Bowl team, and one of her duties is to compile
the list of practice problems her team will solve to train for the upcoming tournament. She wrote
two problems, and wants to give her teammates the hardest one, but isn’t sure which problem that
is. Each problem has a length and complexity, and the difficulty of a problem is the product of
these two values. Help Jenna determine the difficulty of the harder problem out of the two.

## The Problem

Given the length and complexity of both problems, determine the difficulty of the harder one.

## The Input

The first line of the input will contain a single, positive integer, $d$, representing the number
of days Jenna runs chemistry practice. Then, $d$ lines will follow, each with four integers,
$\ell_1$, $c_1$, $\ell_2$, and $c_2$ ($0 \le \ell_1 \le 100$; $0 \le c_1 \le 100$;
$0 \le \ell_2 \le 100$; $0 \le c_2 \le 100$), representing the length and complexity of the first
problem, and the length and complexity of the second problem, respectively.

## The Output

For each practice day, output a line containing a single integer, the difficulty of the harder
problem (or the difficulty of either problem if they tie with the same difficulty).

## Sample Input

```text
3
4 9 5 6
2 6 3 4
2 0 2 2
```

## Sample Output

```text
36
12
4
```
