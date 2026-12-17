# rekap examples

Worked examples for rekap: each one shows a small input with a toml diff problem and the exact report it produces.

## Example 1

```
$ rekap sample1.txt
rekap: variable 1: warn (toml diff)
```

Exit status: 1.

## Example 2

```
$ rekap sample2.txt
rekap: variable 2: fix (toml diff)
```

Exit status: 1.

## Example 3

```
$ rekap sample3.txt
rekap: variable 3: warn (toml diff)
```

Exit status: 1.

