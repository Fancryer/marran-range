# range

Half-open integer ranges for [Mårran](https://fancryer.github.io/Marran/).

A range is an **opaque** value representing the integers `lo <= i < hi`: the
lower bound belongs to the range, the upper one does not.  `range lo hi` builds
one; when `hi` is not above `lo` the result is the empty range at `lo`.
The representation is hidden, so a consumer works through `range`, `lo`, `hi`
and the operations below.

Requires compiler `0.3.0.4` and depends on `std.core` and `std.containers` for
`Maybe`, `List` and `Iter`.

```sh
morko add range
```

```marr
module Main
import @native Numbers [+ - * <]
import @native Output [sayn]
import @range interval [range sum contains map filter fold count_if each]

funct main () : {Output} () =
  val r = range 1 6;
  sayn (sum r);                              //| 15
  sayn (contains 3 r);                       //| true
  sayn (map {i = i `*` i} r);                //| [1, 4, 9, 16, 25]
  sayn (filter {i = (i `*` 2) `<` 10} r);    //| [1, 2, 3, 4]
  sayn (fold {acc i = acc `+` i} 0 r);       //| 15
  sayn (count_if {i = i `<` 4} r);           //| 3
  each {i = sayn i} (range 7 10)             //| 7 8 9, one per line
```

## `range/interval`

```text
range     : Int -> Int -> Range
lo        : Range -> Int
hi        : Range -> Int
bounds    : Range -> (Int, Int)
is_empty  : Range -> Boolean
count     : Range -> Int
contains  : Int -> Range -> Boolean
clamp     : Int -> Range -> Int
shift     : Int -> Range -> Range
intersect : Range -> Range -> Range
overlaps  : Range -> Range -> Boolean
is_subrange : Range -> Range -> Boolean
split_at  : Int -> Range -> (Range, Range)
sum       : Range -> Int
product   : Range -> Int
to_array  : Range -> [Int]
to_list   : Range -> List#[Int]
to_iter   : Range -> Iter#[Int]
map       : (Int -> {R} A) -> Range -> {R} [A]
filter    : (Int -> {R} Boolean) -> Range -> {R} [Int]
fold      : (A -> Int -> {R} A) -> A -> Range -> {R} A
fold_right : (Int -> A -> {R} A) -> A -> Range -> {R} A
each      : (Int -> {R} ()) -> Range -> {R} ()
each_reverse : (Int -> {R} ()) -> Range -> {R} ()
any       : (Int -> {R} Boolean) -> Range -> {R} Boolean
all       : (Int -> {R} Boolean) -> Range -> {R} Boolean
count_if  : (Int -> {R} Boolean) -> Range -> {R} Int
find      : (Int -> {R} Boolean) -> Range -> {R} Maybe#[Int]
find_map  : (Int -> {R} Maybe#[B]) -> Range -> {R} Maybe#[B]
```

| name | is |
|---|---|
| `range lo hi` | the half-open range `[lo, hi)` |
| `lo r`, `hi r`, `bounds r` | the bounds |
| `is_empty r`, `count r` | whether the range is empty and how many integers it has |
| `contains i r` | whether `i` belongs to the range |
| `clamp i r` | `i` clamped into the range; an empty range returns its lower bound |
| `shift delta r` | both bounds moved by `delta` |
| `intersect a b` | the common part; empty when the ranges do not overlap |
| `overlaps a b` | whether two ranges share an integer |
| `is_subrange a b` | whether every integer of `a` is also in `b`; an empty range is a subrange of every range |
| `split_at i r` | the parts before and from `i`, clamped to the bounds |
| `sum r` | the sum in O(1), `0` when empty |
| `product r` | the product, `1` when empty |
| `to_array r`, `to_list r` | eager conversions in increasing order |
| `to_iter r` | a lazy `Iter` in increasing order |
| `map f r`, `filter p r` | eager array results |
| `fold f z r`, `fold_right f z r` | left and right folds |
| `each f r`, `each_reverse f r` | increasing and decreasing walks |
| `any p r`, `all p r` | short-circuiting predicates; `all` is true when empty |
| `count_if p r` | how many integers satisfy `p` |
| `find p r`, `find_map f r` | the first match, or `None` |

`fold`, `fold_right`, `each`, `each_reverse`, `any`, `all`, `count_if`,
`find`, `find_map`, `map` and `filter` carry the effect row of their callback in
the result row.  `any` and `all` stop at the first deciding element; `find` and
`find_map` stop at the first match.

## What it is not

The range is not a collection: it is an opaque pair of bounds, and the
conversions materialise elements only when asked.  There is no step, no
descending order stored in the value and no inclusive upper bound; `hi` is
always excluded.  `count`, `sum`, `contains`, `clamp`, `shift`, `intersect`,
`overlaps`, `is_subrange` and `split_at` are O(1); `product`, conversions and
walks are O(n) in the number of integers visited.

## Licence

MIT, see [LICENSE](LICENSE).
