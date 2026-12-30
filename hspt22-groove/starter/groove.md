# Let’s Groove

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `groove`

DJ Saturday Nite loves writing music for improvised song and dance numbers in high schools
across America. She isn't afraid to make her music wild and exciting, although it is
simultaneously well-structured, with an exposition, development, and recapitulation.

A song may be represented by an array of positive integers, where each integer is a note. The
*flow* of a song is defined as the largest positive integer, $k$, such that the subsequence
$[1, 2, 3, \ldots, k-1, k, k, k-1, \ldots, 3, 2, 1]$ exists in the array. For example, the array
[1, 4, 2, 3, 1, 3, 2, 3 1] contains the subsequence [1, 2, 3, 3, 2, 1], so its flow is 3. If no
such $k$ exists, the flow of the song is 0. Note that a subsequence of an array can be obtained by
deleting some elements from the array (possibly none), without changing the order of the
remaining elements.

DJ Saturday Nite has written many songs, and she needs your help to determine the flow of each.

## The Problem

Given a song, determine its flow.

## The Input

The first line of input contains a single, positive integer, $t$, representing the number of
songs. For each song, the first line of that song contains an integer, $n$ ($1 \le n \le 10^5$),
representing the number of notes in the song. The following line contains $n$ integers, $a_i$
($1 \le a_i \le 10^5$), representing the notes of the song, respectively.

## The Output

For each song, output a single integer on its own line: the flow of the song.

## Sample Input

```text
3
9
1 4 2 3 1 3 2 3 1
5
1 3 4 2 1
6
5 4 3 2 1 2
```

## Sample Output

```text
3
1
0
```
