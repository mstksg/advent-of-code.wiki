[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / [2017](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017) / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / [2022](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022) / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / [2024](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024) / [2025](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025) / 2026

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-1)
* [Day 2](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-2)
* [Day 3](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-3)
* [Day 4](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-4)
* [Day 5](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-5)
* [Day 6](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-6) (benchmark only)
* [Day 7](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-7) (benchmark only)
* [Day 8](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-8)
* [Day 9](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-9) (benchmark only)
* [Day 10](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-10) (benchmark only)
* [Day 11](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-11) (benchmark only)
* [Day 12](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-12) (benchmark only)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2026/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day01.md

Wow am I washed :) Some silly mistakes I made:

1. Parsed as `Double` instead of `Int` even though Double never shows up in
   Advent of Code.
2. Calculated the sum of the first three frequencies instead of the product
3. Found the product of the three least common instead of the three most
   common.

All of these silly mistakes motivate me to get back in practice haha. The
struggle is real.

Anyway in Haskell this is pretty simple, it reads the same in bash or any other
text processing language probably. Parsing is `lines`, and you can
find the freq list using `Data.Map.fromListWith (+)`. And the difference
between Part 1 and Part 2 is just the order that you sort the frequencies
before you sum them.

```haskell
import Data.Map qualified as M

-- | List of codes and their frequencies
freqList :: String -> [(String, Int)]
freqList = M.toList . M.fromListWith (+) . map (,1) . lines

part1 :: String -> Int
part1 = product . map (read . fst) . take 3 . sortOn (Down . snd) . freqList

part2 :: String -> Int
part2 = product . map (read . fst) . take 3 . sortOn snd . freqList
```


### Day 1 Benchmarks

```
>> Day 01a
benchmarking...
time                 11.42 μs   (11.37 μs .. 11.51 μs)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 11.40 μs   (11.36 μs .. 11.48 μs)
std dev              175.0 ns   (81.19 ns .. 303.6 ns)
variance introduced by outliers: 12% (moderately inflated)

* parsing and formatting times excluded

>> Day 01b
benchmarking...
time                 10.45 μs   (10.27 μs .. 10.71 μs)
                     0.998 R²   (0.997 R² .. 1.000 R²)
mean                 10.31 μs   (10.25 μs .. 10.44 μs)
std dev              270.6 ns   (85.08 ns .. 453.2 ns)
variance introduced by outliers: 29% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 2
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day02.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d02p]* / *[Code][d02g]* / *[Standalone][d02s]*

[d02p]: https://adventofcode.com/2026/day/2
[d02g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day02.hs
[d02s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day02.md

Day 2 can be pretty clean with some modular arithmetic, which is where the
*finite-typelits* library comes in handy.

We can parse the colors into our `Finite 6`, which is `{0,1,2,3,4,5}`:

```haskell
colors :: Map Char (Finite 6)
colors = M.fromList $ zip "roygbv" [0..]

parse :: String -> [Finite 6]
parse = map (colors M.!)
```

Now, if we are currently on 2 (yellow) and need to get to 5 (violet), the cost
is `5 - 3` (since we start from `3` green, the spot after yellow). So the
formula for the cost of moving from `prev` to `next` is `next - (prev + 1)`.
And, if we are using `Finite 6`, the wrap-around works out.

So part 1 is just the step-by-step difference, starting from 0 (red):

```haskell
part1 :: [Finite 6] -> Int
part1 xs = sum $ zipWith go (0 : xs) xs
  where
    go prev next = fromIntegral (next - prev) + 1
```

Part 2 actually works out well for modular arithmetic too: from every step, the
optimal step is the _previous_ color from where we are, starting from red, so
we ideally want all `0`s, all `5`s, all `4`s, all `3`s, etc. in that order. For
modular arithmetic, that's just `sortOn negate`.

```haskell
part2 :: [Finite 6] -> Int
part2 = part1 . sortOn negate
```

Neat!

However, we can do even better.  We know that the cost of going from one color
to the next spot of the same color is 6. So, if all things are the same color,
that's just `6 * count`. But, we do have the situation where we de-advance
color, so we need to subtract that from our total. If you work out the
arithmetic it ends up as `6 * (count - 1) + lastItem`. This is a closed form
that we can gather in one pass, and the *foldl* library makes it easy:

```haskell
part2 :: [Int] -> Int
part2 = F.fold do
    count <- F.length
    lastItem <- fromMaybe 0 <$> F.prefilter (> 0) F.minimum
    pure $ 6 * (count - 1) + lastItem
```


### Day 2 Benchmarks

```
>> Day 02a
benchmarking...
time                 20.15 μs   (20.05 μs .. 20.27 μs)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 20.30 μs   (20.17 μs .. 20.43 μs)
std dev              461.9 ns   (338.6 ns .. 572.9 ns)
variance introduced by outliers: 22% (moderately inflated)

* parsing and formatting times excluded

>> Day 02b
benchmarking...
time                 8.645 μs   (8.595 μs .. 8.709 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 8.664 μs   (8.629 μs .. 8.693 μs)
std dev              99.16 ns   (79.10 ns .. 131.3 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 3
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day03.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d03p]* / *[Code][d03g]* / *[Standalone][d03s]*

[d03p]: https://adventofcode.com/2026/day/3
[d03g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day03.hs
[d03s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day03.md


One nice structure for this is an `IntMap IntSet`, where points are listed by
their `y` values first, then their `x` values. This is because most of the
lookups we will be doing involve iterating along a row, so it's nice to have
each row be separated out. Parsing it:

```haskell
scanLines :: String -> IntMap IntSet
scanLines =
  IM.fromAscList
    . filter (not . IS.null . snd)
    . zip [0 ..]
    . map (IS.fromList . map fst . filter ((== '#') . snd) . zip [0 ..])
    . lines
```

Now for both parts we can use the `tails` iteration trick, which lets us pick
out each item and the "rest" of the items: `tails [1,2,3,4]` gives us
`1:[2,3,4]`, `2:[3,4]`, `3:[4]` and `4:[]`. When used on an `IntSet`/`IntMap`,
they are sorted, so we can easily pick out each "value and all values greater
than it". So the loop is:

1. Iterate over each row
2. For each row, iterate over each item-and-all-items-after
3. Treat those two items as the top corners of a square, and check for the
   other corners.

```haskell
scanLineMember :: V2 Int -> IntMap IntSet -> Bool
scanLineMember (V2 x y) = any (x `IS.member`) . IM.lookup y

part1 :: IntMap IntSet -> Int
part1 pts = length do
    (y, xs) <- IM.toList pts
    x : xs' <- tails $ IS.toList xs
    x' <- xs'
    let y' = y + x' - x
    guard $ V2 x y' `scanLineMember` pts
    guard $ V2 x' y' `scanLineMember` pts
```

Using the *linear* library's `data V2 a = V2 a a` as a nice tuple.

For part 2 we can do the similar thing, but the "candidate second corner"
doesn't necessarily exist on the same row. Instead, we search through the rest
of the rows as well, only caring about the items with an `x` value after our
candidate first corner. This isn't as insta-efficient as our `tails` in part 1,
but we can at least get O(log n) splitting with `split`. We can use the
*linear* library's `perp :: V2 Int -> V2 Int` function to get the
perpendicular direction from the first to second corner to find the candidate
third and fourth corners.

```haskell
part2 :: IntMap IntSet -> Int
part2 pts = length do
    yxs@((y, xs) : _) <- tails $ IM.toList pts
    x <- IS.toList xs
    let p = V2 x y
    (y', xs') <- yxs
    x' <- IS.toList . snd . IS.split x $ xs'
    let p' = V2 x' y'
        d = perp $ p' - p
    guard $ (p + d) `scanLineMember` pts
    guard $ (p' + d) `scanLineMember` pts
```


### Day 3 Benchmarks

```
>> Day 03a
benchmarking...
time                 396.1 μs   (393.8 μs .. 400.3 μs)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 402.2 μs   (397.0 μs .. 412.9 μs)
std dev              24.86 μs   (6.443 μs .. 42.75 μs)
variance introduced by outliers: 56% (severely inflated)

* parsing and formatting times excluded

>> Day 03b
benchmarking...
time                 31.35 ms   (31.13 ms .. 31.62 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 30.89 ms   (30.66 ms .. 31.05 ms)
std dev              435.9 μs   (345.9 μs .. 536.3 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 4
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day04.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d04p]* / *[Code][d04g]* / *[Standalone][d04s]*

[d04p]: https://adventofcode.com/2026/day/4
[d04g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day04.hs
[d04s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day04.md

Here is a chance to do some neat knot-tying.

Let's say that we want to evaluate if `?g?rgy?g?rgb` can be filled at cost 3.
That means that that initial `?g?` string has to be tiled at period 3: every
letter has to agree with the letter 3 steps back. We can step through the
string lagged with itself 3 steps.

The tricky thing is the `?`s which need to be filled _consistently_. To do
this, we will build a back-filled string that is compared with itself lagged by
3 steps.

-   If the current position is `?`, our backfilled value is the value three
    items back in the backfilled string.
-   If the current position is non-`?`, we can check the conflict:
    -   If it's the same as the value 3 steps back in the backfilled string,
        we're fine
    *   Otherwise, we have an inconsistency, and we can mark it with a special
        value like `!`.

By doing this, "bad cycles" and "inconsistent `?`"s both resolve themselves,
since `?`s solidify in the backfilled string as we step through.

```
?g?rgy?g?rgb
   r<-^
     y<-^
?g?rgyrgyrg!
        ^--^ conflict
```

```haskell
goodPrefix :: String -> String -> Bool
goodPrefix prefix suffix = '!' `notElem` res
  where
    res = prefix ++ zipWith pick suffix res   -- recursively refer it itself
    pick '?' p = p -- backfill please
    pick r p
      | r == p = r -- consistent
      | p == '?' = r -- nothing to conflic with
      | otherwise = '!' -- conflict
```

As a final check, we can check if we have any `!` conflicts. And, `notElem` is
short-circuiting via laziness so we only check and fill as far as we need until
we find the first conflict.

And yeah that should be it. Use `inits` and `tails` to iterate over the
possible prefixes-suffixes, starting with the shorter prefixes.

```haskell
bestCost :: String -> Int
bestCost xs =
  maybe (length xs) fst . find (uncurry goodPrefix . snd)
    . drop 1 . zip [0 ..]
    $ zip (inits xs) (tails xs)

part1 :: String -> Int
part1 = sum . map bestCost . lines

part2 :: String -> Int
part2 = bestCost . concat . lines
```


### Day 4 Benchmarks

```
>> Day 04a
benchmarking...
time                 779.8 μs   (768.9 μs .. 792.9 μs)
                     0.997 R²   (0.994 R² .. 0.999 R²)
mean                 797.3 μs   (785.7 μs .. 826.5 μs)
std dev              61.90 μs   (23.29 μs .. 112.5 μs)
variance introduced by outliers: 63% (severely inflated)

* parsing and formatting times excluded

>> Day 04b
benchmarking...
time                 781.7 μs   (778.2 μs .. 785.4 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 786.5 μs   (784.5 μs .. 788.4 μs)
std dev              7.431 μs   (6.199 μs .. 9.888 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 5
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day05.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d05p]* / *[Code][d05g]* / *[Standalone][d05s]*

[d05p]: https://adventofcode.com/2026/day/5
[d05g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day05.hs
[d05s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day05.md

Advent of Parsing Instructions today heh. But overall not too bad.

```haskell
parseButt :: String -> Int -> Int
parseButt = \case
  ['*', n] -> (* digitToInt n)
  ['/', n] -> (`div` digitToInt n)
  [c, '-', '>', d] -> read . map (\r -> if r == c then d else r) . show
  "oct" -> read . flip (showIntAtBase 8 intToDigit) ""
  "bksp" -> (`div` 10)
  c -> (+ read c) . (* 10)

parseButts :: String -> [Int -> Int]
parseButts = map (parseButt . tail . init) . words
```

The typical "try N combinations of all things" is `replicateM` for lists:

```haskell
part1 :: String -> Int
part1 = sum . nubOrd . map (foldr ($) 0) . replicateM 3 . parseButts
```

For part 2 I pulled out my pre-written flood fill algorithm: we are basically
"flood filling" all of the numbers reachable from 0 with buttons.

```haskell
floodFill :: Ord a => a -> (a -> [a]) -> Set a
floodFill x0 f = go S.empty (S.singleton x0)
  where
    go innr outr
      | S.null outr' = innr'
      | otherwise = go innr' outr'
      where
        innr' = S.union innr outr
        outr' = foldMap (S.fromList . f) outr `S.difference` innr'
```

This works nicely with `sequence :: [Int -> Int] -> Int -> [Int]`, so `sequence
. parseButts` is literally the expander function (once we add the `9999`
cutoff) for our flood fill.

```haskell
part2 :: String -> Int
part2 = sum . floodFill 0 . rmap (filter (<= 9999)) . sequence . parseButts
```


### Day 5 Benchmarks

```
>> Day 05a
benchmarking...
time                 116.9 μs   (116.3 μs .. 117.4 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 117.0 μs   (116.8 μs .. 117.2 μs)
std dev              947.4 ns   (812.7 ns .. 1.115 μs)

* parsing and formatting times excluded

>> Day 05b
benchmarking...
time                 25.06 ms   (24.79 ms .. 25.54 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 25.03 ms   (24.94 ms .. 25.24 ms)
std dev              304.1 μs   (155.3 μs .. 452.6 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 6
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day06.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d06p]* / *[Code][d06g]*

[d06p]: https://adventofcode.com/2026/day/6
[d06g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day06.hs
[d06s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day06.md



### Day 6 Benchmarks

```
>> Day 06a
benchmarking...
time                 5.371 ms   (5.246 ms .. 5.526 ms)
                     0.995 R²   (0.993 R² .. 0.997 R²)
mean                 5.242 ms   (5.168 ms .. 5.323 ms)
std dev              229.6 μs   (191.2 μs .. 272.6 μs)
variance introduced by outliers: 24% (moderately inflated)

* parsing and formatting times excluded

>> Day 06b
benchmarking...
time                 6.374 ms   (6.167 ms .. 6.527 ms)
                     0.997 R²   (0.996 R² .. 0.999 R²)
mean                 6.210 ms   (6.170 ms .. 6.289 ms)
std dev              154.7 μs   (126.1 μs .. 203.5 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 7
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day07.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d07p]* / *[Code][d07g]*

[d07p]: https://adventofcode.com/2026/day/7
[d07g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day07.hs
[d07s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day07.md



### Day 7 Benchmarks

```
>> Day 07a
benchmarking...
time                 3.802 ms   (3.705 ms .. 3.877 ms)
                     0.993 R²   (0.986 R² .. 0.997 R²)
mean                 3.893 ms   (3.820 ms .. 4.048 ms)
std dev              303.2 μs   (208.8 μs .. 438.1 μs)
variance introduced by outliers: 52% (severely inflated)

>> Day 07b
benchmarking...
time                 51.77 ms   (51.23 ms .. 52.37 ms)
                     0.999 R²   (0.995 R² .. 1.000 R²)
mean                 52.16 ms   (51.73 ms .. 52.94 ms)
std dev              1.113 ms   (486.3 μs .. 1.871 ms)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 8
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day08.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d08p]* / *[Code][d08g]* / *[Standalone][d08s]*

[d08p]: https://adventofcode.com/2026/day/8
[d08g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day08.hs
[d08s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day08.md

Well Part 1's solution is a bit of clean knot-tying in Haskell:

```haskell
part1 :: String -> Int -> Int -> String
part1 seed start len = take len . drop (start - 1) $ pw
  where
   pw = seed ++ concat (zipWith go [1 ..] (tails pw))
   go i = reverse . take i
```


But unfortunately that O(n) sol doesn't quite scale for part 2. So we have to
be a little smarter.

One thing I noticed is tracing where each index comes from. If you use the
example:

```
-- 0 1 2 3 4 5 6 7 8 9 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2  <- index
--                     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
-- a b c d e a c b e d c c a e d e b c a e c d e b c a
-- x x x x x 0 2 1 4 3 2 6 5 4 3 8 7 6 5 4 1 9 8 7 6 5  <- where it came from
--                                         0
```

Uhh i made the numbers vertical. but the first birow is the index in the
original string, and the second birow is the index where that character came
from in the algorithm.

So the pattern is: the first new item comes from `0`, then the next two from
from `2,1`, then the next three from from `4,3,2`, then the enxt four from
`6,5,4,3`, then the next five from `8,7,6,5,4`. You can group them up like:

```
[0],[2,1],[4,3,2],[6,5,4,3],[8,7,6,5,4],[10,9,8,7,6,5], ...
```

Each region starts at the triangular number index. ie, each triangle region
starts at 0, 1, 3, 6, 10, 15, etc.. And within each region, the last number is
the index of the region you are in (0, 1, 2, 3, 4, etc.), so you can compute
your "source index" by just tracing your index from the last index in your
region.

So the trick is: (for example, where does index 7 come from?)

1.  Find which triangle region you are in: 
2.  If you're in region `i`, the last index in that region is `i`, so find your
    current index relative to the position of that `i` and count up from there.
3.  Repeat until you end up back at the original string.

This is pretty much:

```haskell
triangleNumber :: Integer -> Integer
triangleNumber n = (n * (n + 1)) `div` 2

inverseTriangular :: Integer -> Integer
inverseTriangular n = floor (sqrt (8 * fromIntegral n + 1) - 1) `div` 2

backIndex :: Integer -> Integer
backIndex n = (endChun - n - 1) + chun
  where
    chun = inverseTriangular n
    endChun = triangleNumber (chun + 1)

followBack :: forall n. KnownNat n => Integer -> Finite n
followBack i = case packFinite i of
  Just t -> t
  Nothing -> followBack $ backIndex (i - fromIntegral (natVal (Proxy @n)))
```

We can use `Finite n` to represent a valid index into an original string.
`packFinite` will return `Nothing` until we are in the valid range of `0` to
`n-1`.

And so the final sol is, once we used `SV.withSizedList` from *vector-sized* to
pull out the size of the initial string into the type level:

```haskell
part1 :: String -> Int -> Int -> String
part2 seed start len =
    SV.withSizedList seed $ \v ->
      let ixes = followBack <$> take len [fromIntegral start - 1 + 100000000000000 ..]
       in SV.index v <$> ixes
```

In this context we can think of `followBack` as iterating the backjumps until
we reach a valid index of `Vector n Char`, `n` the type-level length of our
seed.


### Day 8 Benchmarks

```
>> Day 08a
benchmarking...
time                 19.08 μs   (18.98 μs .. 19.22 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 19.16 μs   (19.07 μs .. 19.25 μs)
std dev              293.8 ns   (245.7 ns .. 353.9 ns)
variance introduced by outliers: 11% (moderately inflated)

* parsing and formatting times excluded

>> Day 08b
benchmarking...
time                 25.98 μs   (25.61 μs .. 26.63 μs)
                     0.998 R²   (0.996 R² .. 1.000 R²)
mean                 25.93 μs   (25.80 μs .. 26.27 μs)
std dev              757.8 ns   (225.9 ns .. 1.301 μs)
variance introduced by outliers: 31% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 9
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day09.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d09p]* / *[Code][d09g]*

[d09p]: https://adventofcode.com/2026/day/9
[d09g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day09.hs
[d09s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day09.md



### Day 9 Benchmarks

```
>> Day 09a
benchmarking...
time                 212.5 ms   (205.5 ms .. 226.6 ms)
                     0.998 R²   (0.992 R² .. 1.000 R²)
mean                 210.7 ms   (208.3 ms .. 215.6 ms)
std dev              4.407 ms   (1.661 ms .. 6.414 ms)
variance introduced by outliers: 14% (moderately inflated)

* parsing and formatting times excluded

>> Day 09b
benchmarking...
time                 17.41 s    (17.31 s .. 17.48 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 17.35 s    (17.27 s .. 17.37 s)
std dev              50.41 ms   (10.12 ms .. 64.16 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 10
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day10.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d10p]* / *[Code][d10g]*

[d10p]: https://adventofcode.com/2026/day/10
[d10g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day10.hs
[d10s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day10.md



### Day 10 Benchmarks

```
>> Day 10a
benchmarking...
time                 8.167 ms   (8.022 ms .. 8.282 ms)
                     0.997 R²   (0.992 R² .. 0.999 R²)
mean                 8.333 ms   (8.206 ms .. 8.592 ms)
std dev              409.9 μs   (195.9 μs .. 725.0 μs)
variance introduced by outliers: 23% (moderately inflated)

* parsing and formatting times excluded

>> Day 10b
benchmarking...
time                 3.817 s    (3.690 s .. 3.946 s)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 3.785 s    (3.754 s .. 3.805 s)
std dev              30.57 ms   (5.188 ms .. 39.41 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 11
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day11.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d11p]* / *[Code][d11g]*

[d11p]: https://adventofcode.com/2026/day/11
[d11g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day11.hs
[d11s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day11.md



### Day 11 Benchmarks

```
>> Day 11a
benchmarking...
time                 1.097 μs   (1.083 μs .. 1.114 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 1.089 μs   (1.084 μs .. 1.100 μs)
std dev              22.20 ns   (15.63 ns .. 32.56 ns)
variance introduced by outliers: 24% (moderately inflated)

* parsing and formatting times excluded

>> Day 11b
benchmarking...
time                 959.3 ms   (923.9 ms .. 980.8 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 957.6 ms   (948.4 ms .. 963.0 ms)
std dev              8.846 ms   (4.184 ms .. 11.19 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 12
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2026/day12.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d12p]* / *[Code][d12g]*

[d12p]: https://adventofcode.com/2026/day/12
[d12g]: https://github.com/mstksg/advent-of-code/blob/main/2026/AOC2026/Day12.hs
[d12s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2026/day12.md



### Day 12 Benchmarks

```
>> Day 12a
benchmarking...
time                 726.0 ms   (647.9 ms .. 770.9 ms)
                     0.999 R²   (0.996 R² .. 1.000 R²)
mean                 718.7 ms   (699.4 ms .. 729.9 ms)
std dev              18.92 ms   (7.262 ms .. 25.94 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*


