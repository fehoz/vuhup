# corog examples

Worked examples for corog: each one shows a small input with a crc lint problem and the exact report it produces.

## Example 1

```
$ corog sample1.txt
corog: digest 1: ok (crc lint)
```

Exit status: 0.

## Example 2

```
$ corog sample2.txt
corog: digest 2: fix (crc lint)
```

Exit status: 1.

## Example 3

```
$ corog sample3.txt
corog: digest 3: ok (crc lint)
```

Exit status: 0.

