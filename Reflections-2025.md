[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / [2022](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022) / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / [2024](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024) / 2025

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-1)
* [Day 2](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-2)
* [Day 3](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-3)
* [Day 4](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-4)
* [Day 5](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-5)
* [Day 6](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-6)
* [Day 7](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-7)
* [Day 8](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-8)
* [Day 9](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-9)
* [Day 10](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-10) (benchmark only)
* [Day 11](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-11)
* [Day 12](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025#day-12)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2025/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day01.md

Another tradition of advent of code day 1 --- everything is just a scan!

Once we parse the input into a list of integers:

```haskell
parseInp :: String -> [Int]
parseInp = read . map rephrase . lines
  where
    rephrase 'R' = ' '
    rephrase 'L' = '-'
    rephrase d = d
```

Then we can do the cumulative sum and count the zero's.  It actually becomes
even easier if we restrict ourselves to the integers modulo 100 using the
*finite-typelits* library and `Finite n`, using `modulo :: Integer -> Finite
n` to cast:

```haskell
part1 :: [Finite 100] -> Int
part1 = length . filter (== 0) . scanl' (+) 50
```

Part 2 you can probably do using more modulo and division tricks but the
simplest way is probably just to explode all of the ranges and do the same
counts. We use `mapAccumL` to map a stateful function, where the state is our
current position and our output is the list of all the traveled numbers:

```haskell
part2 :: [Int] -> Int
part2 = length . filter (== 0) . concat . snd . mapAccumL go 50
  where
    go curr bump
      | bump > 0 = (curr + bump, [curr + 1 .. curr + bump])
      | otherwise = (curr + bump, [curr + bump .. curr - 1])
```

Because of lazy lists, this is constant space! :)


### Day 1 Benchmarks

```
>> Day 01a
benchmarking...
time                 167.3 μs   (167.1 μs .. 167.8 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 168.4 μs   (167.9 μs .. 169.1 μs)
std dev              1.947 μs   (1.349 μs .. 2.629 μs)

* parsing and formatting times excluded

>> Day 01b
benchmarking...
time                 229.4 μs   (228.9 μs .. 230.0 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 229.2 μs   (229.0 μs .. 229.7 μs)
std dev              1.075 μs   (790.8 ns .. 1.538 μs)

* parsing and formatting times excluded
```



Day 2
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day02.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d02p]* / *[Code][d02g]* / *[Standalone][d02s]*

[d02p]: https://adventofcode.com/2025/day/2
[d02g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day02.hs
[d02s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day02.md

You can do this nicely using the `IntSet` type in the *containers* library,
with `IS.fromRange :: (Int, Int) -> IntSet`. Then you can just turn the ranges
`IntSet`s and intersect them with the IntSet of all invalid IDs.

```haskell
-- | repDigits 3 567 = 567567567
repDigits :: Int -> Int -> Int
repDigits n = read . concat . replicate n . show

-- | All duplicated IDs up to 1e11
rep2 :: IntSet
rep2 = IS.fromAscList . takeWhile (< 1e11) . map (repDigits 2) $ [1 ..]

part1 :: [(Int, Int)] -> Int
part1 = IS.foldl' (+) 0 . foldMap (IS.intersection rep2 . IS.fromRange)
```

And you can union together `rep2`, `rep3`, etc. too:

```haskell
repN :: IntSet
repN = flip foldMap [2..11] \n ->
  IS.fromAscList . takeWhile (< 1e11) . map (repDigits n) $ [1 ..]

part2 :: [(Int, Int)] -> Int
part2 = IS.foldl' (+) 0 . foldMap (IS.intersection repN . IS.fromRange)
```


### Day 2 Benchmarks

```
>> Day 02a
benchmarking...
time                 242.9 μs   (240.6 μs .. 246.8 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 244.3 μs   (243.3 μs .. 245.7 μs)
std dev              4.414 μs   (2.645 μs .. 6.995 μs)
variance introduced by outliers: 11% (moderately inflated)

* parsing and formatting times excluded

>> Day 02b
benchmarking...
time                 264.2 μs   (257.1 μs .. 272.4 μs)
                     0.994 R²   (0.988 R² .. 1.000 R²)
mean                 258.2 μs   (256.5 μs .. 263.7 μs)
std dev              10.60 μs   (4.192 μs .. 19.23 μs)
variance introduced by outliers: 38% (moderately inflated)

* parsing and formatting times excluded
```



Day 3
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day03.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d03p]* / *[Code][d03g]* / *[Standalone][d03s]*

[d03p]: https://adventofcode.com/2025/day/3
[d03g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day03.hs
[d03s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day03.md

My strategy was a depth first search, basically look for 999999999999, then
999999999998, then 999999997, etc. but immediately backtrack if any of the
steps are impossible.

So, this means keeping track of a state of "what's left", and then branching
out at different digit picks -- perfect for [StateT
List](https://blog.jle.im/entry/unique-sample-drawing-searches-with-list-and-statet.html)!

```haskell
nextDigit :: StateT [Int] [] Int
nextDigit = do
  n <- lift [9,8,7,6,5,4,3,2,1]
  modifyM \xs ->
    [ xs'
    | x : xs' <- tails xs
    , x == n
    ]
  pure n
```

We pick a digit non-deterministically, and then we non-deterministically chop
down our "what's left" list until we reach that digit. So `nextDigit` for
`87681` would descend to `result, state` pairs of `(8, [7,6,8,1])`, `(8, [1])`,
`(7, [6,8,1])`, `(6, [8,1])`, and `(1, [])`.  Those are our new candidates and
the associated state after picking them.  The trick is that we list them in the
order that they are most likely to yield the biggest total number.

Once we do that, we just need to `replicateM 12` to do it 12 (or 2) times:

```haskell
search :: Int -> StateT [Int] [] String
search n = map intToDigit <$> replicateM n nextDigit
```

This will perform `nextDigit` `n` times, each time chomping down more of the
string. The ones that yield no possible continuations will be pruned --
basically any time the "what's left" state gets empty, `nextDigit` will fail
for the rest of that branch.

```haskell
solve :: Int -> [String] -> Int
solve n = sum . map (read . head . evalState (search n) . map digitToInt)

part1 = solve 2
part2 = solve 12
```


### Day 3 Benchmarks

```
>> Day 03a
benchmarking...
time                 286.6 μs   (285.6 μs .. 288.0 μs)
                     0.998 R²   (0.995 R² .. 1.000 R²)
mean                 296.5 μs   (290.5 μs .. 309.3 μs)
std dev              28.79 μs   (18.25 μs .. 45.33 μs)
variance introduced by outliers: 78% (severely inflated)

* parsing and formatting times excluded

>> Day 03b
benchmarking...
time                 4.350 ms   (4.332 ms .. 4.383 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 4.344 ms   (4.330 ms .. 4.357 ms)
std dev              44.51 μs   (33.76 μs .. 58.07 μs)

* parsing and formatting times excluded
```



Day 4
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day04.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d04p]* / *[Code][d04g]* / *[Standalone][d04s]*

[d04p]: https://adventofcode.com/2025/day/4
[d04g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day04.hs
[d04s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day04.md

For these I have a handy utility function to parse an ascii map into a set of
points:

```haskell
data V2 a = V2 a a

parseAsciiSet :: (Char -> Bool) -> String -> Set (V2 Int)
```

and also a handy function that gets all eight neighbors of a point:

```haskell
fullNeighbsSet :: V2 Int -> Set (V2 Int)
```

They're actually fun to implement, exercise left to reader :)

Anyway once you have those, you can write a function of all reachable rolls:

```haskell
reachable :: Set (V2 Int) -> Set (V2 Int)
reachable pts = flip S.filter pts \pt ->
  S.size (fullNeighbsSet pt `S.intersection` pts) < 4
```

And so we have:

```haskell
part1 :: Set (V2 Int) -> Int
part1 = S.size . reachable

part2 :: Set (V2 Int) -> Int
part2 = S.size . fold . takeWhile (not . S.null) . unfoldr (Just . go)
  where
    go pts = (removed, pts `S.difference` removed)
      where
        removed = reachable pts
```


### Day 4 Benchmarks

```
>> Day 04a
benchmarking...
time                 28.92 ms   (28.76 ms .. 29.04 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 28.96 ms   (28.84 ms .. 29.15 ms)
std dev              317.2 μs   (170.3 μs .. 444.5 μs)

* parsing and formatting times excluded

>> Day 04b
benchmarking...
time                 725.9 ms   (713.9 ms .. 731.3 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 727.0 ms   (725.3 ms .. 728.3 ms)
std dev              1.889 ms   (1.298 ms .. 2.189 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```



Day 5
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day05.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d05p]* / *[Code][d05g]* / *[Standalone][d05s]*

[d05p]: https://adventofcode.com/2025/day/5
[d05g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day05.hs
[d05s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day05.md

Maybe unfortunately, this one is just a straightforward application of the
*[data-interval](https://hackage.haskell.org/package/data-interval)* library.

The main data structure is an interval set:

```haskell
buildSet :: [(Int, Int)] -> IntervalSet Int
buildSet = foldMap \(x, y) -> IVS.singleton (Finite x I.<=..<= Finite y)
```

Part 1 is just filtering for the points in the set:

```haskell
part1 :: IntervalSet Int -> [Int] -> Int
part1 iset = length . filter (`IVS.member` iset)
```

And part 2 is just getting the size of that set:

```haskell
part2 :: IntervalSet Int -> Int
part2 = sum . map ((+ 1) . IV.width) . IVS.toAscList
```


### Day 5 Benchmarks

```
>> Day 05a
benchmarking...
time                 426.8 μs   (422.6 μs .. 431.8 μs)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 426.1 μs   (423.8 μs .. 429.8 μs)
std dev              9.564 μs   (5.527 μs .. 15.69 μs)
variance introduced by outliers: 14% (moderately inflated)

* parsing and formatting times excluded

>> Day 05b
benchmarking...
time                 307.5 μs   (306.4 μs .. 309.5 μs)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 308.3 μs   (306.9 μs .. 314.4 μs)
std dev              9.350 μs   (1.691 μs .. 19.53 μs)
variance introduced by outliers: 24% (moderately inflated)

* parsing and formatting times excluded
```



Day 6
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day06.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d06p]* / *[Code][d06g]* / *[Standalone][d06s]*

[d06p]: https://adventofcode.com/2025/day/6
[d06g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day06.hs
[d06s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day06.md

Our trusty friend `transpose` comes in handy here!

For part 1, we parse the grid and then transpose and reverse each line, matching on the `head` to get
the operation we care about:

```haskell
import Data.List (transpose)

part1 :: String -> Int
part1 = sum . map (go . reverse) . transpose . map words . lines
  where
    go ("*":xs) = product $ map read xs
    go ("+":xs) = sum $ map read xs
```

And for part 2, we actually can transpose the entire long strings to get
"columns". Splitting on blank columns, we see that they are pretty
straightforward to process:

```
["623+","431 ","  4 "]
```

We just need to grab the `+` and then add the rest. Lots of ways to do this, I
ended up using `init` (gets all but the last item) and `last` for my solve:

```haskell
import Data.Char (isSpace)
import Data.List.Split (splitWhen)

part2 :: String -> Int
part2 = sum . map go . splitWhen (all isSpace) . transpose . lines
  where
    go (x:xs) = case last x of
      '*' -> product $ map read (init x : xs)
      '+' -> sum $ map read (init x : xs)
```


### Day 6 Benchmarks

```
>> Day 06a
benchmarking...
time                 3.530 ms   (3.491 ms .. 3.589 ms)
                     0.995 R²   (0.989 R² .. 0.999 R²)
mean                 3.593 ms   (3.540 ms .. 3.654 ms)
std dev              182.6 μs   (130.5 μs .. 292.0 μs)
variance introduced by outliers: 31% (moderately inflated)

* parsing and formatting times excluded

>> Day 06b
benchmarking...
time                 2.772 ms   (2.764 ms .. 2.778 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 2.754 ms   (2.746 ms .. 2.762 ms)
std dev              29.01 μs   (22.91 μs .. 34.65 μs)

* parsing and formatting times excluded
```



Day 7
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day07.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d07p]* / *[Code][d07g]* / *[Standalone][d07s]*

[d07p]: https://adventofcode.com/2025/day/7
[d07g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day07.hs
[d07s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day07.md

Both of these can be done with knot-tying -- part 1 tying the knot upwards from
bottom to top to check if a given splitter received any light, and part 2 tying
the knot downwards to add up the number of paths under both paths of a
splitter. Assuming you have your splitter as a `Set Point`:

```haskell
type Point = V2 Int

part1 :: Point -> Set Point -> Int
part1 sourcePos splitters = M.size $ M.filter id reached
  where
    reached :: Map Point Bool
    reached = flip M.fromSet splitters \(V2 x y0) ->
      let cands = takeWhile ((`S.notMember` splitters) . V2 x) [y0 - 2, y0 - 4 .. 0]
       in flip any cands \y ->
            V2 x y == sourcePos
              || M.findWithDefault False (V2 (x - 1) y) reached
              || M.findWithDefault False (V2 (x + 1) y) reached
```

`cands` climbs all the way up until it hits a splitter, which effectively
blocks the beam. So, along the way, we either hit the source (`V2 x y ==
sourcePos`) or hit the output of a splitter, in which case our result is if
that splitter itself got any light.

```haskell
part2 :: Point -> Set Point -> Int
part2 sourcePos splitters = pathsFrom M.! (sourcePos + V2 0 2)
  where
    maxY = maximum . map (view _y) $ toList splitters
    downFrom (V2 x y0) = fromMaybe 1 $ listToMaybe
      [ n
      | Just n <- M.lookup . V2 x <$> [y0, y0 + 2 .. maxY]
      ]
    pathsFrom :: Map Point Int
    pathsFrom = flip M.fromSet splitters \p ->
      downFrom (p + V2 1 2) + downFrom (p + V2 (-1) 2)
```

`downFrom` drops downwards until we leave the map (returning 1), or until we
hit a splitter, in which case the number of paths is the number of paths from
the splitter we hit.

Overall by only memoizing/knot-tying against the splitter set, we save a lot of
time from constructing the memo table for the entire grid.

I really want to unite both of these into a single function and swap out `+`
for `||` somehow, but I can't quite seem to massage them...


### Day 7 Benchmarks

```
>> Day 07a
benchmarking...
time                 294.4 μs   (290.3 μs .. 297.8 μs)
                     0.998 R²   (0.996 R² .. 0.999 R²)
mean                 292.1 μs   (288.4 μs .. 300.8 μs)
std dev              17.52 μs   (9.509 μs .. 26.57 μs)
variance introduced by outliers: 56% (severely inflated)

* parsing and formatting times excluded

>> Day 07b
benchmarking...
time                 343.3 μs   (342.8 μs .. 343.9 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 343.1 μs   (342.7 μs .. 343.6 μs)
std dev              1.471 μs   (1.172 μs .. 1.847 μs)

* parsing and formatting times excluded
```



Day 8
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day08.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d08p]* / *[Code][d08g]* / *[Standalone][d08s]*

[d08p]: https://adventofcode.com/2025/day/8
[d08g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day08.hs
[d08s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day08.md

I originally solved this using the *fgl* library, but hand-rolling things seem
to be much faster (down from 2 seconds to 100ms), so I switched over to a
`State` monad base implementation:

```haskell
-- | Chomp the next pair and merge their networks, emitting the pair
chomp :: Ord b => State (Set (Set b), [(b, b)]) (b, b)
chomp = state \(clusts, (p, q) : pts) -> do
    let Just pclust = find (p `S.member`) clusts
        ~(Just qclust) = find (q `S.member`) clusts
        clusts'
          | q `S.member` pclust = clusts
          | otherwise = S.insert (pclust <> qclust) . S.delete pclust . S.delete qclust $ clusts
    in  ((p, q), (clusts', pts))

-- | L.qd from the linear library gives the squared equclidean distance, so we
-- don't have to worry about floating point
sortedPairs :: (Ord b, L.Metric f, Num b) => [f b] -> [(f b, f b)]
sortedPairs pts = sortOn (uncurry L.qd) [(p, q) | p : ps <- tails pts, q <- ps]
```

And for part 1 we just literally do `replicateM 1000` in `State`:

```haskell
part1 :: [V3 Int] -> Int
part1 pts = product . take 3 . sortOn Down . map S.size . S.toList $ chunks
  where
    (chunks, _) = execState (replicateM 1000 chomp) (S.fromList (S.singleton <$> pts), sortedPairs pts)
```

For part 2 we can do a check to see if this is the step that we complete the
network:

```haskell
part2 :: [V3 Int] -> Int
part2 pts = px * qx
  where
    go = do
      out <- chomp
      isOne <- gets $ (== 1) . S.size . fst
      if isOne
        then pure out
        else go
    (V3 px _ _, V3 qx _ _) = evalState go (S.fromList $ S.singleton <$> pts, sortedPairs pts)
```


### Day 8 Benchmarks

```
>> Day 08a
benchmarking...
time                 113.5 ms   (110.7 ms .. 117.3 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 111.6 ms   (109.5 ms .. 114.4 ms)
std dev              3.430 ms   (2.241 ms .. 4.954 ms)
variance introduced by outliers: 11% (moderately inflated)

* parsing and formatting times excluded

>> Day 08b
benchmarking...
time                 114.2 ms   (110.4 ms .. 116.7 ms)
                     0.999 R²   (0.996 R² .. 1.000 R²)
mean                 114.2 ms   (112.9 ms .. 116.2 ms)
std dev              2.700 ms   (1.234 ms .. 3.836 ms)
variance introduced by outliers: 11% (moderately inflated)

* parsing and formatting times excluded
```



Day 9
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day09.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d09p]* / *[Code][d09g]* / *[Standalone][d09s]*

[d09p]: https://adventofcode.com/2025/day/9
[d09g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day09.hs
[d09s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day09.md


Assuming we have our points as a list of points (`[V2 Int]`), the "area"
between two points is

```haskell
rectArea :: V2 Int -> V2 Int -> Int
rectArea p q = product $ zipWith (+) (toList p) (toList q)
```

And so part 1 is pretty straightforward to brute force:

```haskell
part1 :: [V2 Int] -> Int
part1 pts = maximum
    [ rectArea p q
    | p : ps <- tails pts
    , q <- ps
    ]
```

For part 2 it's basically the same, except we need to make sure each rectangle
is legal. For that we can use the
[data-interval](https://hackage.haskell.org/package/data-interval) library,
which has come in clutch before in this same year. We can assume we have an
`IntervalMap Int (IntervalSet Int)`, which maps each x-range to the y-ranges
that are legal.  For example, in the example set, we have:

```
 01234567890123
0..............
1.......#XXX#..
2.......XXXXX..
3..#XXXX#XXXX..
4..XXXXXXXXXX..
5..#XXXXXX#XX..
6.........XXX..
7.........#X#..
9..............
```

For the x range `2..6` we have the y range `3..5` filled, for the x range
`7..8` we have y range `1..5` filled, for the x range `9..11` we have the
y range `1..7` filled. Assuming we had this legal bounds, `part2` is the same
but we make sure the box area subtracted by the legal bounds area is empty:

```haskell
part2 :: [V2 Int] -> Int
part2 pts = maximum
    [ rectArea p q
    | p@(V2 px py) : ps <- tails pts
    , q@(V2 qx qy) <- ps
    , let xRange = Finite (min px qx) <=..< Finite (max px qx)
          yRange = Finite (min py qy) <=..< Finite (max py qy)
          region = IVM.singleton xRange (IVS.singleton yRange)
          outOfBounds = IVM.intersectionWith IVS.difference region allowedRegion
    , all IVS.null outOfBounds
    ]
  where
    allowedRegion = regions pts
```

Now the fun part is to build up `regions :: [V2 Int] -> IntervalMap Int
(InteveralSet Int)`.  I did it by using a `scanl`: first, make a list `[(Int,
Set Int)]` of `[(x, [y0,y1,y2]), ...]`, all of the x values of all the points,
paired with the y's of those points. Then, we can `scanl` over that list to
produce all of the x scan lines: at each `x`, add out the y's that just
appeared, and close out the y's that were already seen. That gives us our
entire scan.

```haskell
-- | x coords to the y coordinates they cointain
regions :: [V2 Int] -> IntervalMap Int (IntervalSet Int)
regions pts = IVM.fromList $ zip (drop 1 xRanges) yRanges
  where
    -- the (sorted) x's of all points, with the y's they are at.
    xs :: [(Int, Set Int)]
    xs =
      M.toList $
        M.fromListWith
          (<>)
          [ (x, S.singleton y)
          | V2 x y <- pts
          ]
    xRanges :: [Interval Int]
    yRanges :: [IntervalSet Int]
    (xRanges, yRanges) = unzip $ scanl' go (NegInf <..< Finite 0, IVS.empty) xs
      where
        go (i0, curr) (x, ys) = (IV.upperBound i0 <=..< Finite x, curr')
          where
            curr' = (curr `IVS.union` ivs) `IVS.difference` (curr `IVS.intersection` ivs)
            ivs =
              IVS.fromList
                [ Finite a <=..< Finite b
                | [a, b] <- chunksOf 2 (S.toList ys)
                ]
```


### Day 9 Benchmarks

```
>> Day 09a
benchmarking...
time                 1.306 ms   (1.301 ms .. 1.311 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.304 ms   (1.301 ms .. 1.307 ms)
std dev              8.638 μs   (7.239 μs .. 11.10 μs)

* parsing and formatting times excluded

>> Day 09b
benchmarking...
time                 585.0 ms   (579.4 ms .. 593.7 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 588.4 ms   (585.9 ms .. 592.4 ms)
std dev              3.868 ms   (674.5 μs .. 5.015 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```



Day 10
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day10.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d10p]* / *[Code][d10g]*

[d10p]: https://adventofcode.com/2025/day/10
[d10g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day10.hs
[d10s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day10.md



### Day 10 Benchmarks

```
>> Day 10a
benchmarking...
time                 271.1 ms   (265.7 ms .. 283.5 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 274.8 ms   (271.1 ms .. 280.7 ms)
std dev              6.121 ms   (2.155 ms .. 8.735 ms)
variance introduced by outliers: 16% (moderately inflated)

* parsing and formatting times excluded

>> Day 10b
benchmarking...
time                 54.70 s    (52.55 s .. 56.08 s)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 54.56 s    (54.25 s .. 54.92 s)
std dev              388.8 ms   (151.6 ms .. 538.7 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```



Day 11
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day11.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d11p]* / *[Code][d11g]* / *[Standalone][d11s]*

[d11p]: https://adventofcode.com/2025/day/11
[d11g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day11.hs
[d11s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day11.md


This one yields itself very nicely to knot-tying: we create the map of the
ways to get to the `"out"` by being 1 if we are one away from `out`, or else
the sum of all of the ways of our next hops.  Because of knot-tying, this
handles the memoization for us using lazy maps.

```haskell
pathsTo :: Ord a => Map a [a] -> a -> a -> Int
pathsTo conns start end = res M.! start
  where
    res =
      conns <&> \nexts ->
        sum
          [ if y == end then 1 else M.findWithDefault 0 y res
          | y <- nexts
          ]

part1 :: [(String, [String])] -> Int
part1 conns = pathsTo (M.fromList conns) "you" "out"
```

Part 2 we can do the same thing, except our "state nodes" are now `(String, Set
String)` instead of `String`: we have the current path the set of "points we
must still visit". In this case, we start at node `("svr", S.fromList ["dac","fft])`
and end at node `("out", S.empty)`:

```haskell
-- | Keys are all of the original keys, but repeated for every subset: instead
-- of 'foo', we have (foo, [dac,fft]), (foo, [dac]), (foo, [fft]), and (foo,
-- []).
addVisited :: Ord a => Map a [a] -> Set a -> Map (a, Set a) [(a, Set a)]
addVisited conns required =
  M.fromList
    [ ((x, subset), map (,S.delete x subset) xs)
    | (x, xs) <- M.toList conns
    , subset <- toList $ S.powerSet required
    ]

part2 :: [(String, [String])] -> Int
part2 conns = pathsTo (M.fromList xs `addVisited` toVisit) ("svr", toVisit) ("out", S.empty)
  where
    toVisit = S.fromList ["dac", "fft"]
```

Creating `addVisited` we just need to make sure that if we descend from one of
the required items, that item is deleted from the set: that is, `(dac,
[dac,fff])` contains `[(dac,[fff])]`.


### Day 11 Benchmarks

```
>> Day 11a
benchmarking...
time                 134.5 μs   (133.3 μs .. 135.8 μs)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 134.0 μs   (133.3 μs .. 135.1 μs)
std dev              2.577 μs   (2.250 μs .. 3.243 μs)
variance introduced by outliers: 13% (moderately inflated)

* parsing and formatting times excluded

>> Day 11b
benchmarking...
time                 1.264 ms   (1.258 ms .. 1.272 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.273 ms   (1.270 ms .. 1.277 ms)
std dev              12.59 μs   (10.23 μs .. 14.89 μs)

* parsing and formatting times excluded
```



Day 12
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2025/day12.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d12p]* / *[Code][d12g]* / *[Standalone][d12s]*

[d12p]: https://adventofcode.com/2025/day/12
[d12g]: https://github.com/mstksg/advent-of-code/blob/main/2025/AOC2025/Day12.hs
[d12s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2025/day12.md

Uhh I got spoiled on this one, that you just need to check that the area of the
region is big enough to fill the area of all of the blocks

```haskell
goodEnough
    :: [Int]   -- ^ size of each block
    -> V2 Int  -- ^ bounds
    -> [Int]   -- ^ how much of each block
    -> Bool
goodEnough blockSizes bounds ns = product bounds >= sum (zipWith (*) blockSizes ns)

day12
    :: [Set (V2 Int)]     -- ^ blocks
    -> [(V2 Int, [Int])]  -- ^ things to try out
    -> Int
day12 blocks = length . filter (uncurry (goodEnough (map S.size blocks)))
```


### Day 12 Benchmarks

```
>> Day 12a
benchmarking...
time                 23.72 μs   (23.62 μs .. 23.90 μs)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 24.60 μs   (24.04 μs .. 25.99 μs)
std dev              2.978 μs   (1.803 μs .. 5.369 μs)
variance introduced by outliers: 89% (severely inflated)

* parsing and formatting times excluded
```


