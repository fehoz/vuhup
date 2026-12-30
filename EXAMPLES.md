# momid examples

Worked examples for momid: each one shows a small input with a toml lint problem and the exact report it produces.

## Example 1

```
$ momid sample1.txt
momid: variable 1: ok (toml lint)
```

Exit status: 0.

## Example 2

```
$ momid sample2.txt
momid: variable 2: warn (toml lint)
```

Exit status: 1.

## Example 3

```
$ momid sample3.txt
momid: variable 3: ok (toml lint)
```

Exit status: 0.

