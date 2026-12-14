# range

Half-open integer ranges for [Mårran](https://fancryer.github.io/Marran/).

A range is a pair of bounds, `lo` and `hi`, meaning `lo <= i < hi`: the lower
bound belongs to the range, the upper one does not.  An empty range is `hi <=
lo`, not an error, so `count 5 5` is `0` and every function here totals to its
empty answer rather than failing.

```sh
morko add range
```

```marr
module Main
import @native
import range/interval [count sum fold each]

funct main () : {Output} () =
  sayn (count 0 3);                       //| 3
  sayn (sum 1 5);                         //| 10
  sayn (fold {acc i = acc `+` (* i i)} 0 1 5);   //| 30
  each {i = sayn (show i)} 7 10           //| 7 8 9, one per line
```

## `range/interval`

```text
count : Int -> Int -> Int
sum   : Int -> Int -> Int
fold  : (A -> Int -> {R} A) -> A -> Int -> Int -> {R} A
each  : (Int -> {R} ()) -> Int -> Int -> {R} ()
```

| name | is |
|---|---|
| `count lo hi` | how many integers the range holds, `0` when empty |
| `sum lo hi` | the sum of the range, `0` when empty |
| `fold f z lo hi` | `f` from the left, starting at `z` |
| `each f lo hi` | `f` on every integer, in increasing order |

`fold` and `each` carry the effect row of the function they are given, so a
printing body is accepted wherever `Output` is allowed and a pure body keeps
the call pure.

## What it is not

The range is not a collection: it is a pair of `Int`, and everything here is a
walk over it.  There is no step, no descending order and no inclusive upper
bound; `hi` is always excluded.  The cost of `count` and `sum` is O(1) and
O(n) respectively, and `fold`/`each` are O(n) with one call per integer.

## Licence

MIT, see [LICENSE](LICENSE).
