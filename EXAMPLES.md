# gusir examples

Worked examples for gusir: each one shows a small input with a status fix problem and the exact report it produces.

## Example 1

```
$ gusir sample1.txt
gusir: line 1: fix (status fix)
```

Exit status: 1.

## Example 2

```
$ gusir sample2.txt
gusir: line 2: warn (status fix)
```

Exit status: 1.

## Example 3

```
$ gusir sample3.txt
gusir: line 3: ok (status fix)
```

Exit status: 0.

