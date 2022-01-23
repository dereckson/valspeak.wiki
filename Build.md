## Required software

You need a C compiler and a lexical parser. 

For the lexical parser, [https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)](Flex) is the most used, with [https://en.wikipedia.org/wiki/GNU_Bison](Bison) on GNU/ Linux. You can also use the historical [https://en.wikipedia.org/wiki/Yacc](Yacc).

On a fresh Debian installation :

```
$ sudo apt install build-essential bison flex libfl-dev
```

## Build procedure

```
$ make
lex valspeak.l
cc -O lex.yy.c -ll -o valspeak
```

It's then ready and available to test it running `./valspeak`.

## Alternative build procedures

### Docker

If you don't want to install build dependencies on your machine, but have Docker at your disposal,
the `nasqueron/dev-workspace-go` image can build Lex software.

It's available at https://github.com/nasqueron/docker-dev-workspace. You can grab there support/workspace.sh there to have a convenient `workspace` command to run a temporary container with current directory attached as volume.

```
$ workspace
$ make
lex valspeak.l
cc -O lex.yy.c -ll -o valspeak
```