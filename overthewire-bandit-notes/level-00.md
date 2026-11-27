# Bandit Level 0

>Level Goal
>
>The goal of this level is for you to log into the game using SSH.
>The host to which you need to connect is 
>bandit.labs.overthewire.org on port XXXX.
>The username is bandit0 and the password is XXXX.
>Once logged in, go to the Level 1 page to find out how to beat Level 1.
>

## My initial thoughts

- I have to figure out a way to use the ssh command to connect to the remote shell.

## First steps

- The ssh command has a man page, which was a useful source of information of how to use the command.

- The man page showed me the format I need to connect to the shell.

- My first idea and somewhat of an error, was that I had to find out what the IP of the OverTheWire Bandit shell is.

## Execution

By using
```bash
$ ping bandit.labs.overthewire.org
PING bandit.labs.overthewire.org (XX.XX.XXX.XXX) 56(84) bytes of data
```
I managed to get the ip address, which is:
`XX.XX.XXX.XXX`

Before using the ssh command I noticed that I have to connect through port XXXX. 

Using:
```bash
$ man ssh
```
I found that I can use the -p parameter to specify through which port I would like to connect to the shell.

So using this information and the ip address I had found before I executed:
```bash
$ ssh -p XXXX bandit0@XX.XX.XXX.XXX
```
I was now connected to the remote shell and could start the game.
But something was not right. I had connected using the ip address I have found with the ping command. 
I still wanted to try using the original address.
Using:
```bash
$ ssh -p XXXX bandit0@bandit.labs.overthewire.org
```
I was connected as well. So the address above will automatically be translated to the correct ip address.

By using the password given to me earlier on the website I was
now properly logged in to bandit0.

## Where I got stuck
- Finding the 'correct' address for the game server.
- How to specify a port to which I want to connect.

## What I learned
- Using the ssh command with the -p parameter
- The address bandit.labs.overthewire.org will automatically be translated to the correct IP address.
