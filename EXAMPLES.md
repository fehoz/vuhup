# bifel examples

Worked examples for bifel: each one shows a small input with a xxhash fix problem and the exact report it produces.

## Example 1

```
$ bifel sample1.txt
bifel: digest 1: ok (xxhash fix)
```

Exit status: 0.

## Example 2

```
$ bifel sample2.txt
bifel: digest 2: warn (xxhash fix)
```

Exit status: 1.

## Example 3

```
$ bifel sample3.txt
bifel: digest 3: fix (xxhash fix)
```

Exit status: 1.

