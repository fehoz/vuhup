# wemis examples

Worked examples for wemis: each one shows a small input with a rate lint problem and the exact report it produces.

## Example 1

```
$ wemis sample1.txt
wemis: request 1: ok (rate lint)
```

Exit status: 0.

## Example 2

```
$ wemis sample2.txt
wemis: request 2: warn (rate lint)
```

Exit status: 1.

## Example 3

```
$ wemis sample3.txt
wemis: request 3: fix (rate lint)
```

Exit status: 1.

