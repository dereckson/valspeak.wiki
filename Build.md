## Required software

You need a C compiler and a lexical parser. 

For the lexical parser, [https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)](Flex) is the most used, with [https://en.wikipedia.org/wiki/GNU_Bison](Bison) on GNU/ Linux. You can also use the historical [https://en.wikipedia.org/wiki/Yacc](Yacc).

On a fresh Debian installation :

```
$ sudo apt install build-essential bison flex libfl-dev
```

## Alternative build procedures

### Docker

The `nasqueron/dev-workspace-go` image can build lexx software.

It's available at https://github.com/nasqueron/docker-dev-workspace.

```
$ workspace
$ make
lex valspeak.l
cc -O lex.yy.c -ll -o valspeak
```