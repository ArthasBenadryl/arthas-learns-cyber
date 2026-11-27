# Bandit Level 4

> Level Goal
> The password for the next level is stored in a hidden file in the `/home/bandit3/inhere/` directory

## My initial thoughts

- I have to use the `ls -a` command to not ignore hidden files starting with '.', as mentioned in [level-01](level-01.md).

## Execution

```console
$ ls 
inhere/
$ cd inhere
$ ls -a
. .. ...Hiding-From-You
$ cat ...Hiding-From-You
XXXX
```

## Where I got stuck

- Nowhere

## What I learned

- Placing a '.' at the start of a file name makes it hidden.
- That this is getting very addicting :)
