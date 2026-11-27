# Bandit Level 3

> Level Goal
> The password for the next level is stored in a file called `--spaces in this filename--` located in the `/home/bandit2/` directory

## My initial thoughts

- I have to use the same tactic to avoid a stdin like in [level-02](level-02.md).
- There are spaces in the filename. There must be something up with that.

## First steps

- Connecting to the server using `ssh`

## Execution

```console
$ ls
--spaces in this filename--
$ cat ./--spaces\ in\ this\ filename--
XXXX
```

By using tab to autocomplete I accidentally stumbled upon the solution.

To verify I tried it again by writing it out without the backslash.

```console
$ cat ./--spaces in this filename--
cat: ./--spaces: No such file or directory
cat: in: No such file or directory
cat: this: No such file or directory
cat: filename--: No such file or directory
```

The shell attempts to read every part broken up by a space as a different file.

I started trying out some more ways of referring to the filename.

```console
$ cat "--spaces in this filename--"
error: unexpected argument '--spaces in this filename--' found

  tip: to pass '--spaces in this filename--' as a value, use '-- --spaces in this filename--'

Usage: cat [OPTION]... [FILE]...

For more information, try '--help'.
```

This gave me some valuable information. It was trying to read what came after -- as a parameter like `--help`, and told me to use `--` before writing out the file name to circumvent this issue.

```console
$ cat -- '--spaces in this filename--'
XXXX
```

## Where I got stuck

- Finding the different ways of circumventing the hyphen and spaces in filenames when executing commands.

## What I learned

- Filenames with spaces in them are read as separate files when executing commands.
- I can circumvent this by using a backslash before every space to tell the shell I want to connect them.
- Using `--` after a command such as `cat` tells it there are no parameters coming so anything after this can be read as a normal character, disproving my initial thought of it causing a stdin.
- It is possible to use apostrophes to tell the shell the text in between them should be read as a whole.
