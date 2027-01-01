# Examples — Readme Quality Audit

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
banner=90
demo=95
guide=87
badges=79
total=351 average=87 grade=excellent
strong metrics=[90, 95, 87]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
