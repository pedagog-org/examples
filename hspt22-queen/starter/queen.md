# The Queen’s Reign

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `queen`

Beth has recently started playing chess, and unsurprisingly, has ever since been fascinated by the
chess piece known as the queen. Who wouldn’t be? The piece can travel in all 8 directions
(vertically, horizontally, and diagonally), as far as it wants (given there are no obstacles and the
destination is within the bounds of the board), and can capture any opposing piece blocking its
path. What a powerful piece!

![A 7 by 7 board with the queen at the center and an X on every square she can reach](queen-figure-1.png)

The queen’s reign can be defined as the set of squares that the queen can move to in a single turn
on an otherwise empty board. Beth wants to know everything there is to know about the queen,
starting with exactly how many squares that are not under the queen’s reign on a given
chessboard. In other words, she wants to know the number of squares where another piece can
be placed without being captured by the queen in a single move. The chessboard Beth is
considering are $(2k + 1)$ by $(2k + 1)$ square boards, where $k$ is a non-negative integer, and
the queen is at the center of each board. For example, the image above depicts a board where
$k = 3$, and there are 24 squares not under the queen’s reign (squares not marked by ‘X’ or the
queen).

## The Problem

Given a non-negative integer, $k$, which defines a chessboard as described above, output the
number of squares not under the queen’s reign.

## The Input

The first line of the input will contain a single, positive integer, $n$, representing the number
of different chessboards Beth is curious about. The next $n$ lines will each contain an integer,
$k$, as described above ($0 \le k \le 10^4$), representing each of these chessboards.

## The Output

For each of the chessboards, output on its own line a single integer, representing the number of
squares not under the queen’s reign.

## Sample Input

```text
2
3
1
```

## Sample Output

```text
24
0
```
