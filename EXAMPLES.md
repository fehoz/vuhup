# gipef examples

Worked examples for gipef: each one shows a small input with a missed watch problem and the exact report it produces.

## Example 1

```
$ gipef sample1.txt
gipef: expression 1: fix (missed watch)
```

Exit status: 1.

## Example 2

```
$ gipef sample2.txt
gipef: expression 2: ok (missed watch)
```

Exit status: 0.

## Example 3

```
$ gipef sample3.txt
gipef: expression 3: warn (missed watch)
```

Exit status: 1.

