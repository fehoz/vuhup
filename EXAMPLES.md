# galom examples

Worked examples for galom: each one shows a small input with a lease guard problem and the exact report it produces.

## Example 1

```
$ galom sample1.txt
galom: expression 1: fix (lease guard)
```

Exit status: 1.

## Example 2

```
$ galom sample2.txt
galom: expression 2: warn (lease guard)
```

Exit status: 1.

## Example 3

```
$ galom sample3.txt
galom: expression 3: ok (lease guard)
```

Exit status: 0.

