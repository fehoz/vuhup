# xezaf examples

Worked examples for xezaf: each one shows a small input with a etag scan problem and the exact report it produces.

## Example 1

```
$ xezaf sample1.txt
xezaf: digest 1: ok (etag scan)
```

Exit status: 0.

## Example 2

```
$ xezaf sample2.txt
xezaf: digest 2: fix (etag scan)
```

Exit status: 1.

## Example 3

```
$ xezaf sample3.txt
xezaf: digest 3: fix (etag scan)
```

Exit status: 1.

