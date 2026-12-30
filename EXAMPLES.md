# zahag examples

Worked examples for zahag: each one shows a small input with a slot guard problem and the exact report it produces.

## Example 1

```
$ zahag sample1.txt
zahag: expression 1: ok (slot guard)
```

Exit status: 0.

## Example 2

```
$ zahag sample2.txt
zahag: expression 2: ok (slot guard)
```

Exit status: 0.

## Example 3

```
$ zahag sample3.txt
zahag: expression 3: warn (slot guard)
```

Exit status: 1.

