# cenic-level-report examples

Worked examples for cenic-level-report: each one shows a small input with a level report problem and the exact report it produces.

## Example 1

```
$ cenic-level-report sample1.txt
cenic-level-report: line 1: warn (level report)
```

Exit status: 1.

## Example 2

```
$ cenic-level-report sample2.txt
cenic-level-report: line 2: fix (level report)
```

Exit status: 1.

## Example 3

```
$ cenic-level-report sample3.txt
cenic-level-report: line 3: ok (level report)
```

Exit status: 0.

