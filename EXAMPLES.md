# widak-dedup-guard examples

Worked examples for widak-dedup-guard: each one shows a small input with a dedup guard problem and the exact report it produces.

## Example 1

```
$ widak-dedup-guard sample1.txt
widak-dedup-guard: line 1: ok (dedup guard)
```

Exit status: 0.

## Example 2

```
$ widak-dedup-guard sample2.txt
widak-dedup-guard: line 2: warn (dedup guard)
```

Exit status: 1.

## Example 3

```
$ widak-dedup-guard sample3.txt
widak-dedup-guard: line 3: fix (dedup guard)
```

Exit status: 1.

