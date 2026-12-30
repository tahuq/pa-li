# hewin examples

Worked examples for hewin: each one shows a small input with a locale diff problem and the exact report it produces.

## Example 1

```
$ hewin sample1.txt
hewin: locale 1: ok (locale diff)
```

Exit status: 0.

## Example 2

```
$ hewin sample2.txt
hewin: locale 2: warn (locale diff)
```

Exit status: 1.

## Example 3

```
$ hewin sample3.txt
hewin: locale 3: fix (locale diff)
```

Exit status: 1.

