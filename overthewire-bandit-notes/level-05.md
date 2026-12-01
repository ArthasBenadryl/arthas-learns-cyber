# Bandit Level 5

> Level Goal
> The password for the next level is stored in the only human-readable file in the `/home/bandit4/inhere/` directory.

## First thoughts

- I have to use a certain command to search through files and filter by file types it outputs.
- I should read through the `file` and `find` manuals.

## Execution

```console
$ ls
inhere/
$ cd inhere
$ ls
-file00  -file01  -file02  -file03  -file04  -file05  -file06  -file07  -file08  -file09
```
- I can see there are 10 files starting with a hyphen in the `/home/bandit4/inhere/` directory.
- It would be possible to `cat` all of them, but for the sake of learning I should look at the commands mentioned in my first thoughts.
- I can use the `file` command to see what type of data is stored in each file.
- It would be possible to use this command on every file in the directory, either separately or by using pipes, but I want to find a more efficient way.
- It would be possible to use a wildcard instead of typing out all the file names.

```console
$ file ./* 
./-file00: data
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
$ cat -- -file07
XXXX
```

- I had now solved the level, but should look further at some possible outputs to learn a bit more about these commands.
- Something worth looking at is seeing what the wildcard outputs using `echo`, it would also be worth seeing what happens if I use the wildcard without `./` in front to see if it works through the hyphens by itself.

```console
$ echo * 
-file00 -file01 -file02 -file03 -file04 -file05 -file06 -file07 -file08 -file09
$ echo ./*
./-file00 ./-file01 ./-file02 ./-file03 ./-file04 ./-file05 ./-file06 ./-file07 ./-file08 ./-file09
$ file *
file: Cannot open `ile00' (No such file or directory)
file: Cannot open `ile01' (No such file or directory)
file: Cannot open `ile02' (No such file or directory)
file: Cannot open `ile03' (No such file or directory)
file: Cannot open `ile04' (No such file or directory)
file: Cannot open `ile05' (No such file or directory)
file: Cannot open `ile06' (No such file or directory)
file: Cannot open `ile07' (No such file or directory)
file: Cannot open `ile08' (No such file or directory)
file: Cannot open `ile09' (No such file or directory)
```

- This gave some valuable insights on how the wildcard works. 
- One more thing to try out would be to see what `-file02` and `-file09` contain. I instinctively went for `-file07` since it showed only ASCII text, but these other two also contain some form of ASCII.

```console
$ cat ./-file02
����f   kK����Vʁ�3)��h�,����c��
$ cat ./-file09
ÿ@ЬD^V�H�<qQ[Q�΄���6:�
                      ���}
$ cat ./-file00
�A�s�2�Y3�^Ȝ�yT�        ��ڢ�W� ݡ�
```

- This did not give me any usable information so far, since they all look alike to me.
- I will look through the `file` manual to find what these outputs mean.

## Where I got stuck

- I had some trouble finding the right information in the large manual files.
- I did not know what the `file` outputs of `-file02` and `-file09` meant.

## What I learned

- I can use a wildcard to look through all the files in a certain directory.
- Using a wildcard without `./` in front of it would try to determine a file as if I used `file -fileXX`, so it would try to read the hyphen followed by an `-f` as a parameter.
- `file -f` reads the files from namefile. This makes the command read from a list of file names, and expects at least one filename argument, or 'namefile'. In my case it read `-f ile00` and tried to open a file named `ile00` as a list of names which does not exist.
- The basic use of the `file` command.
- I can use /ASCII or /human readable in a manual page to find certain keywords.
- The possible outputs of `file`.
- After looking for `/ISO` in the `file` manual I found the sequence in which the command looks for data in files. 
- According to the manual, extended-ASCII files are identified as "text" because they are most likely readable on any terminal.
- I did not completely understand this so I looked it up. Extended ASCII according to [Wikipedia](https://en.wikipedia.org/wiki/Extended_ASCII) has no formal definition, but generally is the original set of 96 ASCII characters, with up to 128 additional characters. This might explain why it cannot be read in this case, except for some letters here and there. 
- I did not need `find` for this level.
