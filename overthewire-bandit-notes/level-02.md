# Bandit Level 2

> Level Goal
> The password for the next level is stored in a file called '-' located in the home directory.
>

## My initial thoughts

- I have to move into the `/home/bandit1/` directory to find the file using `cd`, then verify that the file is there using `ls` and `cat` the file to look at its contents.

## First steps

- Connecting to the server using `ssh` as mentioned in [level-01](level-01.md).

## Execution

```console
$ ls
-
$ cat -

$ cat ./-
XXXX
```
I had now found the password and could move on to level 3.

## Where I got stuck

- After my input of `cat -` the terminal hung, I stopped the command with Ctrl+c and tried a different route.

## What I learned

- By reading the manual for `cat` I found that `cat -` reads standard input, which makes the terminal wait for my keyboard input.
- I can circumvent a file named or starting with '-' by writing the path to the file instead of just the file name.

