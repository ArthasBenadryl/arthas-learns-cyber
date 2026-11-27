# Bandit Level 1

>Level Goal
>The password for the next level is stored in a file called 'readme' located in the home directory.
>Use this password to log into bandit1 using SSH.
>Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.
>

## My initial thoughts

- I have to look in the home directory using `ls`, check if the readme is there and `cat` the readme to see the password.

## First steps

- Connecting to the server using `ssh` as mentioned in [level-00(level-00.md). 
- I know of the `ls` and `cat` commands, but since it's wise I take a look at their respective man pages.

## Execution

By using
```console
$ ls
readme
```
I was able to see the contents of `/home/bandit0/`
Which contained the `readme` file.

Then by using
```console
$ cat readme
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: XXXX
```
I was able to read the contents of the file, that in fact held the password to the next level.
After reading through the rules I copied the password and went on to the next level.

## Where I got stuck

- Luckily this level was very doable without external resources.

## What I learned

- The basic use of `ls` and `cat`, and some of their parameters that I
  skimmed through. Such as -a and -l for ls.
- `ls -a` prints all entries, including the normally hidden ones.
- `ls -l` prints the entries in a list format.

