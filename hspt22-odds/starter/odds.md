# What are the Odds?

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `odds`

Malachi and his robot friend Robette are bored one afternoon and have a sudden and deep desire
to analyze strings of characters. So, they invent a game nicknamed the “Unicode Character
Fizzle”. At the start of each game, Robette is given a string of two or more characters. Malachi
is also given a string of one or more characters with length exactly one less than that of
Robette’s string.

Malachi challenges Robette to remove exactly one character from a position in her string. If
after the removal, Robette’s resulting string exactly matches Malachi’s initial string, then
Robette wins the game. If this does not occur, then Robette, like many of us, will have lost the
game.

Robette finds this game trivial, until realizing that she is in fact a robot, and can only make
completely random decisions. She is limited to removing a single character from a uniformly
random position in the string (i.e. there is equal probability she removes the first character as
the second character as the third character, and so on).

## The Problem

Please help Robette determine the chances that she successfully wins against Malachi.

## The Input

The first line of input will be a single, positive integer, $t$, representing the number of games
played between Malachi and Robette. For each game, two lines of input will be given. The first
will be the string, $r$, representing the string given to Robette. This string will consist of
only lowercase letters and will have length between 2 and $10^5$ inclusive. The second input
line for each game will be the string, $m$, representing the string given to Malachi. This string
will also consist of only lowercase letters and will have length exactly equal to one less the
length of $r$.

## The Output

For each game, print the probability of Robette winning the game on one line as a reduced
fraction in the form of `p/q`, where $p$ and $q$ are both integers and are separated by a
single ‘`/`’ character with no spaces. A reduced fraction is one in which the numerator and
denominator share no common factors other than the number 1.

## Sample Input

```text
3
aba
ab
noooooonoo
nooooonoo
brother
please
```

## Sample Output

```text
1/3
3/5
0/1
```
