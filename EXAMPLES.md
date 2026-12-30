# wonor examples

Worked examples for wonor: each one shows a small input with a escape trace problem and the exact report it produces.

## Example 1

```
$ wonor sample1.txt
wonor: row 1: ok (escape trace)
```

Exit status: 0.

## Example 2

```
$ wonor sample2.txt
wonor: row 2: fix (escape trace)
```

Exit status: 1.

## Example 3

```
$ wonor sample3.txt
wonor: row 3: warn (escape trace)
```

Exit status: 1.

