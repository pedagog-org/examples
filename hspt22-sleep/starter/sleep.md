# Catching Those Zs!

> © University of Central Florida, HSPT 2022 (the 36th Annual UCF High School Programming Tournament)\
> Rewritten in Markdown from the problem set:\
> <https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt>

Filename: `sleep`

Dr. Doofenshmirtz has finished his latest invention: the Sleep-Inator!

The Sleep-Inator works by zapping a bystander. If that bystander’s next sentence contains three
or more ‘z’s (any mixture of uppercase or lowercase), then the entire tri-state area will fall
asleep. Otherwise, the Sleep-Inator fails and nothing happens.

Perry the Platypus has arrived at Doofenshmirtz Evil Incorporated. Doofenshmirtz has just
enough time to zap one person with his Sleep-Inator before Perry can press the self-destruct
button. Perry does not know the person who will be zapped or what they will say. Your task is
to tell Perry if the tri-state area will fall asleep given possible dialogue.

## The Problem

Given a possible bystander’s sentence, tell Perry if that string contains three or more ‘z’s (any
mixture of uppercase or lowercase).

## The Input

The first line of input will contain a single, positive integer, $t$, representing the number of
bystanders to simulate. Each simulation will contain a string, $s$, to check on its own line. The
string will be between 1 and 100 (inclusive) characters in length and only contain uppercase
letters [A-Z], lowercase letters [a-z], spaces, and punctuation only in the set [! , . ?]. No
string will contain leading or trailing spaces.

## The Output

Output a single line for each sentence. If there are three or more ‘z’s (any mixture of uppercase
or lowercase) in the sentence, output “`Time to take a nap.`” Otherwise, output
“`Perry saves the day!`”

## Sample Input

```text
3
Zebras are my favorite animal!
The zombie zookeeper is surprisingly good with the zebras.
Fuzzy wuzzy was a bear.
```

## Sample Output

```text
Perry saves the day!
Time to take a nap.
Time to take a nap.
```
