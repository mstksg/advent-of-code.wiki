[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / [2017](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017) / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / 2022 / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / [2024](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024) / [2025](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025) / [2026](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026)

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-1)
* [Day 2](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-2)
* [Day 3](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-3)
* [Day 4](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-4)
* [Day 5](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-5) (benchmark only)
* [Day 6](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-6)
* [Day 7](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-7) (benchmark only)
* [Day 8](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-8) (benchmark only)
* [Day 9](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-9) (benchmark only)
* [Day 10](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-10) (benchmark only)
* [Day 11](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-11) (benchmark only)
* [Day 12](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-12) (benchmark only)
* [Day 16](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-16) (benchmark only)
* [Day 17](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-17) (benchmark only)
* [Day 18](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-18) (benchmark only)
* [Day 20](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-20) (benchmark only)
* [Day 21](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-21) (benchmark only)
* [Day 22](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-22) (benchmark only)
* [Day 23](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-23) (benchmark only)
* [Day 24](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-24) (benchmark only)
* [Day 25](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022#day-25) (benchmark only)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2022/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day01.md

Day 1's are usually pretty good for Haskell's stream processing, and this is no
exception :)

To get the list of elf calories, we split on the double newlines, and take the
sum of the lines of each group.

```haskell
import Data.List.Split (splitOn)

getCalories :: String -> [Int]
getCalories = map (sum . map read . lines) . splitOn "\n\n"
```

For part 1, this involves just finding the maximum.

```haskell
part1 :: String -> Int
part1 = maximum . getCalories
```

For part 2, we find the sum of the top 3 values:

```haskell
part2 :: String -> Int
part2 = sum . take 3 . reverse . sort . getCalories
```


### Day 1 Benchmarks

```
>> Day 01a
benchmarking...
time                 7.571 μs   (7.562 μs .. 7.584 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 7.574 μs   (7.565 μs .. 7.586 μs)
std dev              36.95 ns   (24.04 ns .. 53.31 ns)

* parsing and formatting times excluded

>> Day 01b
benchmarking...
time                 41.90 μs   (41.83 μs .. 41.96 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 41.88 μs   (41.85 μs .. 41.93 μs)
std dev              115.5 ns   (91.71 ns .. 150.4 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 2
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day02.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d02p]* / *[Code][d02g]* / *[Standalone][d02s]*

[d02p]: https://adventofcode.com/2022/day/2
[d02g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day02.hs
[d02s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day02.md

There's a nice straightforward way to do this by just matching up all 9
combinations, but I had a bit of fun doing it algebraically using `Finite 3`, a
Haskell type that does arithmetic modulo 3, if you assume ABC and XYZ
correspond to 012, respectively.

Basically both parts 1 and 2 involve doing some modular arithmetic to get the
"shape" score, and then some modular arithmetic to get the "outcome" score.

```haskell
type Z3 = Finite 3

play
    :: (Z3 -> Z3 -> Z3)  -- ^ Get shape score
    -> (Z3 -> Z3 -> Z3)  -- ^ Get outcome score
    -> [(Z3, Z3)]
    -> Integer
play shapeScore outcomeScore = sum . map go
  where
    go (x, y) = getFinite (shapeScore x y) + 1
              + getFinite (outcomeScore x y) * 3
```

There is a bit of cute symmetry between `shapeScore` and `outcomeScore` for the
two parts.

```haskell
part1, part2 :: [(Z3, Z3)] -> Integer
part1 = play (\_ y -> y)           (\x y -> y + (1 - x))
part2 = play (\x y -> y - (1 - x)) (\_ y -> y)
```

I mostly just figured it out by using trial and error and taking advantage of
the fact that there are only so many ways you can combine two modulo 3
numbers...but there might be some nice ways to interpret them.

For example, it makes sense that the "shape score" for part 1 is literally just
your shape `y`, and the "outcome score" for part 2 is literally just your
desired outcome `y`

For the outcome score, if you assume that the answer is a "subtraction plus an
offset", then that forces the offset to be 1 in order for a match to represent
a tie.  And so for part 1, the outcome score is found by adding `1-x` to the
shape `y` in order to get the outcome.  So it makes sense that you reverse
the process for part 2: you subtract `1-x` to the outcome `y` in order to get
the shape.  I guess ???


### Day 2 Benchmarks

```
>> Day 02a
benchmarking...
time                 111.4 μs   (110.0 μs .. 112.4 μs)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 108.6 μs   (108.0 μs .. 109.3 μs)
std dev              2.178 μs   (1.623 μs .. 2.618 μs)
variance introduced by outliers: 15% (moderately inflated)

* parsing and formatting times excluded

>> Day 02b
benchmarking...
time                 123.5 μs   (122.8 μs .. 123.9 μs)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 119.7 μs   (118.6 μs .. 121.0 μs)
std dev              4.108 μs   (3.730 μs .. 4.437 μs)
variance introduced by outliers: 33% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 3
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day03.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d03p]* / *[Code][d03g]* / *[Standalone][d03s]*

[d03p]: https://adventofcode.com/2022/day/3
[d03g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day03.hs
[d03s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day03.md

Some more "string" processing!  First, let's assume that we receive a list of
priority sequences instead of a list of character strings.  Both of these parts
are actually the same problem, the only difference is how we get our groups.
Once we get the groups, we can convert each string into an `IntSet` and find
the mutual intersection between all of the groups with `IS.intersection` and
`foldl1`:

```haskell
import qualified Data.IntSet as IS

solve :: [[Int]] -> Int
solve = sum . map go
  where
    getPriority = IS.findMin . foldl1 IS.intersection . map IS.fromList
```

Then each part is just finding the right splitting function:

```haskell
part1, part2 :: [Int] -> Int
part1 = solve . map (\xs -> chunksOf (length xs `div` 2) xs)
part2 = solve . chunksOf 3
```


### Day 3 Benchmarks

```
>> Day 03a
benchmarking...
time                 304.3 μs   (303.5 μs .. 304.8 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 303.5 μs   (303.0 μs .. 303.9 μs)
std dev              1.744 μs   (1.484 μs .. 2.181 μs)

* parsing and formatting times excluded

>> Day 03b
benchmarking...
time                 207.7 μs   (207.0 μs .. 208.3 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 207.3 μs   (206.9 μs .. 207.7 μs)
std dev              1.364 μs   (1.115 μs .. 1.888 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 4
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day04.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d04p]* / *[Code][d04g]* / *[Standalone][d04s]*

[d04p]: https://adventofcode.com/2022/day/4
[d04g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day04.hs
[d04s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day04.md

A bit of fun number crunching :)  Here is a chance to leverage an interval
library, like haskell's
*[data-interval](https://hackage.haskell.org/package/data-interval)*:

```haskell
import           Data.IntegerInterval (IntegerInterval)
import qualified Data.IntegerInterval as I

part1Criterion :: IntegerInterval -> IntegerInterval -> Bool
part1Criterion xs ys = xs `I.isSubsetOf` ys || ys `I.isSubsetOf` xs

part2Criterion :: IntegerInterval -> IntegerInterval -> Bool
part2Criterion = (I.==?)
```

From there on it's just a matter of running the criteria on each pair of
intervals in the list and counting which ones are valid!


### Day 4 Benchmarks

```
>> Day 04a
benchmarking...
time                 16.22 μs   (16.14 μs .. 16.30 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 16.28 μs   (16.23 μs .. 16.36 μs)
std dev              231.1 ns   (147.2 ns .. 352.9 ns)
variance introduced by outliers: 10% (moderately inflated)

* parsing and formatting times excluded

>> Day 04b
benchmarking...
time                 19.86 μs   (19.83 μs .. 19.88 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 19.85 μs   (19.83 μs .. 19.88 μs)
std dev              80.19 ns   (63.12 ns .. 107.3 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 5
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day05.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d05p]* / *[Code][d05g]*

[d05p]: https://adventofcode.com/2022/day/5
[d05g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day05.hs
[d05s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day05.md



### Day 5 Benchmarks

```
>> Day 05a
benchmarking...
time                 77.28 μs   (75.94 μs .. 79.28 μs)
                     0.997 R²   (0.994 R² .. 1.000 R²)
mean                 76.82 μs   (75.59 μs .. 80.10 μs)
std dev              6.571 μs   (2.935 μs .. 10.98 μs)
variance introduced by outliers: 77% (severely inflated)

* parsing and formatting times excluded

>> Day 05b
benchmarking...
time                 150.0 μs   (149.8 μs .. 150.2 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 150.3 μs   (150.1 μs .. 150.5 μs)
std dev              691.8 ns   (596.8 ns .. 784.7 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 6
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day06.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d06p]* / *[Code][d06g]* / *[Standalone][d06s]*

[d06p]: https://adventofcode.com/2022/day/6
[d06g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day06.hs
[d06s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day06.md

This is a good opportunity to use the ol' sliding windows trick in Haskell list
processing!

Basically if you want sliding windows over a list `"abcdefg"` to get, ie,
`["abc","bcd","cde","def","efg"]`, one thing you can do is iteratively drop items:

```haskell
map (`drop` "abcdefg")  [0,1,2]
-- ["abcdefg","bcdefg","cdefg","defg"]
```

and then take the transpose:

```
transpose $ map (`drop` "abcdefg")  [0,1,2]
-- ["abc","bcd","cde","def","efg","fg","g"]
```

You get the sliding windows, plus a few trailing elements as the window slides
off the edge of the list.

Now at this point we just need to find the first unique sliding window:

```haskell
windows :: Int -> [a] -> [[a]]
windows n xs = transpose $ map (`drop` xs) [0..n-1]

solve :: Int -> String -> Int
solve n xs = find isUnique ws + n
  where
    ws = windows n xs
    isUnique w = S.size (S.fromList w) == n


part1, part2 :: String -> Int
part1 = solve 4
part2 = solve 14
```


### Day 6 Benchmarks

```
>> Day 06a
benchmarking...
time                 165.4 μs   (165.2 μs .. 165.6 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 165.4 μs   (165.3 μs .. 165.6 μs)
std dev              442.6 ns   (393.1 ns .. 507.0 ns)

* parsing and formatting times excluded

>> Day 06b
benchmarking...
time                 232.9 μs   (232.5 μs .. 233.5 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 233.4 μs   (232.7 μs .. 235.1 μs)
std dev              3.491 μs   (977.1 ns .. 6.434 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 7
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day07.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d07p]* / *[Code][d07g]*

[d07p]: https://adventofcode.com/2022/day/7
[d07g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day07.hs
[d07s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day07.md



### Day 7 Benchmarks

```
>> Day 07a
benchmarking...
time                 281.1 μs   (279.9 μs .. 282.3 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 280.2 μs   (279.6 μs .. 281.3 μs)
std dev              2.864 μs   (2.087 μs .. 3.976 μs)

* parsing and formatting times excluded

>> Day 07b
benchmarking...
time                 284.9 μs   (284.3 μs .. 285.6 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 284.8 μs   (284.3 μs .. 285.7 μs)
std dev              2.156 μs   (1.413 μs .. 3.148 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 8
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day08.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d08p]* / *[Code][d08g]*

[d08p]: https://adventofcode.com/2022/day/8
[d08g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day08.hs
[d08s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day08.md



### Day 8 Benchmarks

```
>> Day 08a
benchmarking...
time                 4.028 ms   (3.988 ms .. 4.063 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 3.971 ms   (3.946 ms .. 3.994 ms)
std dev              82.64 μs   (64.68 μs .. 123.7 μs)

* parsing and formatting times excluded

>> Day 08b
benchmarking...
time                 15.24 ms   (15.12 ms .. 15.37 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 14.95 ms   (14.82 ms .. 15.06 ms)
std dev              302.4 μs   (174.3 μs .. 463.6 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 9
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day09.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d09p]* / *[Code][d09g]*

[d09p]: https://adventofcode.com/2022/day/9
[d09g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day09.hs
[d09s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day09.md



### Day 9 Benchmarks

```
>> Day 09a
benchmarking...
time                 2.159 ms   (2.134 ms .. 2.180 ms)
                     0.999 R²   (0.998 R² .. 0.999 R²)
mean                 2.124 ms   (2.101 ms .. 2.147 ms)
std dev              78.09 μs   (67.30 μs .. 97.07 μs)
variance introduced by outliers: 22% (moderately inflated)

* parsing and formatting times excluded

>> Day 09b
benchmarking...
time                 2.928 ms   (2.921 ms .. 2.936 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 2.893 ms   (2.887 ms .. 2.901 ms)
std dev              26.37 μs   (19.97 μs .. 36.79 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 10
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day10.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d10p]* / *[Code][d10g]*

[d10p]: https://adventofcode.com/2022/day/10
[d10g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day10.hs
[d10s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day10.md



### Day 10 Benchmarks

```
>> Day 10a
benchmarking...
time                 3.724 μs   (3.709 μs .. 3.738 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 3.717 μs   (3.710 μs .. 3.725 μs)
std dev              28.13 ns   (23.11 ns .. 34.50 ns)

* parsing and formatting times excluded

>> Day 10b
benchmarking...
time                 13.22 μs   (12.96 μs .. 13.67 μs)
                     0.997 R²   (0.993 R² .. 1.000 R²)
mean                 13.05 μs   (12.99 μs .. 13.19 μs)
std dev              339.1 ns   (52.79 ns .. 651.4 ns)
variance introduced by outliers: 28% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 11
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day11.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d11p]* / *[Code][d11g]*

[d11p]: https://adventofcode.com/2022/day/11
[d11g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day11.hs
[d11s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day11.md



### Day 11 Benchmarks

```
>> Day 11a
benchmarking...
time                 284.8 μs   (283.4 μs .. 286.6 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 283.4 μs   (283.0 μs .. 284.7 μs)
std dev              1.951 μs   (1.043 μs .. 3.413 μs)

>> Day 11b
benchmarking...
time                 122.5 μs   (122.3 μs .. 122.7 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 122.6 μs   (122.5 μs .. 122.8 μs)
std dev              559.4 ns   (493.3 ns .. 711.5 ns)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 12
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day12.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d12p]* / *[Code][d12g]*

[d12p]: https://adventofcode.com/2022/day/12
[d12g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day12.hs
[d12s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day12.md



### Day 12 Benchmarks

```
>> Day 12a
benchmarking...
time                 125.3 ms   (124.3 ms .. 126.4 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 124.6 ms   (124.2 ms .. 125.0 ms)
std dev              631.7 μs   (436.9 μs .. 924.1 μs)
variance introduced by outliers: 11% (moderately inflated)

>> Day 12b
benchmarking...
time                 154.9 ms   (153.8 ms .. 155.7 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 153.6 ms   (152.1 ms .. 154.3 ms)
std dev              1.407 ms   (821.1 μs .. 1.924 ms)
variance introduced by outliers: 12% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 16
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day16.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d16p]* / *[Code][d16g]*

[d16p]: https://adventofcode.com/2022/day/16
[d16g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day16.hs
[d16s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day16.md



### Day 16 Benchmarks

```
>> Day 16a
benchmarking...
time                 3.179 s    (3.073 s .. 3.266 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 3.154 s    (3.130 s .. 3.172 s)
std dev              26.01 ms   (13.24 ms .. 36.14 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded

>> Day 16a
<< not benchmarked >>

```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 17
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day17.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d17p]* / *[Code][d17g]*

[d17p]: https://adventofcode.com/2022/day/17
[d17g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day17.hs
[d17s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day17.md



### Day 17 Benchmarks

```
>> Day 17a
benchmarking...
time                 72.11 ms   (60.97 ms .. 76.73 ms)
                     0.980 R²   (0.931 R² .. 0.999 R²)
mean                 72.41 ms   (69.19 ms .. 80.09 ms)
std dev              7.641 ms   (2.873 ms .. 13.09 ms)
variance introduced by outliers: 29% (moderately inflated)

>> Day 17b
benchmarking...
time                 113.6 ms   (98.50 ms .. 130.2 ms)
                     0.973 R²   (0.946 R² .. 0.999 R²)
mean                 99.94 ms   (96.52 ms .. 107.5 ms)
std dev              8.558 ms   (3.573 ms .. 13.74 ms)
variance introduced by outliers: 21% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 18
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day18.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d18p]* / *[Code][d18g]*

[d18p]: https://adventofcode.com/2022/day/18
[d18g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day18.hs
[d18s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day18.md



### Day 18 Benchmarks

```
>> Day 18a
benchmarking...
time                 4.489 ms   (4.392 ms .. 4.589 ms)
                     0.995 R²   (0.991 R² .. 0.999 R²)
mean                 4.451 ms   (4.403 ms .. 4.526 ms)
std dev              204.5 μs   (135.6 μs .. 322.7 μs)
variance introduced by outliers: 27% (moderately inflated)

* parsing and formatting times excluded

>> Day 18b
benchmarking...
time                 32.92 ms   (30.85 ms .. 35.47 ms)
                     0.989 R²   (0.980 R² .. 1.000 R²)
mean                 33.63 ms   (32.81 ms .. 35.70 ms)
std dev              2.584 ms   (993.1 μs .. 4.262 ms)
variance introduced by outliers: 30% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 20
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day20.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d20p]* / *[Code][d20g]*

[d20p]: https://adventofcode.com/2022/day/20
[d20g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day20.hs
[d20s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day20.md



### Day 20 Benchmarks

```
>> Day 20a
benchmarking...
time                 121.1 ms   (116.5 ms .. 125.6 ms)
                     0.999 R²   (0.995 R² .. 1.000 R²)
mean                 117.0 ms   (115.2 ms .. 119.0 ms)
std dev              3.035 ms   (2.007 ms .. 4.190 ms)
variance introduced by outliers: 11% (moderately inflated)

* parsing and formatting times excluded

>> Day 20b
benchmarking...
time                 2.056 s    (1.989 s .. 2.144 s)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 2.032 s    (2.018 s .. 2.044 s)
std dev              15.90 ms   (2.254 ms .. 19.96 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 21
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day21.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d21p]* / *[Code][d21g]*

[d21p]: https://adventofcode.com/2022/day/21
[d21g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day21.hs
[d21s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day21.md



### Day 21 Benchmarks

```
>> Day 21a
benchmarking...
time                 7.190 ms   (6.772 ms .. 7.722 ms)
                     0.972 R²   (0.946 R² .. 0.997 R²)
mean                 6.956 ms   (6.823 ms .. 7.178 ms)
std dev              528.2 μs   (293.3 μs .. 785.5 μs)
variance introduced by outliers: 46% (moderately inflated)

>> Day 21b
benchmarking...
time                 6.463 ms   (6.296 ms .. 6.728 ms)
                     0.982 R²   (0.953 R² .. 0.997 R²)
mean                 6.382 ms   (6.244 ms .. 6.573 ms)
std dev              456.7 μs   (211.6 μs .. 709.1 μs)
variance introduced by outliers: 42% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 22
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day22.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d22p]* / *[Code][d22g]*

[d22p]: https://adventofcode.com/2022/day/22
[d22g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day22.hs
[d22s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day22.md



### Day 22 Benchmarks

```
>> Day 22a
benchmarking...
time                 29.21 ms   (28.27 ms .. 30.32 ms)
                     0.995 R²   (0.991 R² .. 0.999 R²)
mean                 29.07 ms   (28.43 ms .. 29.73 ms)
std dev              1.303 ms   (908.5 μs .. 1.946 ms)
variance introduced by outliers: 15% (moderately inflated)

>> Day 22b
benchmarking...
time                 25.62 ms   (21.80 ms .. 29.74 ms)
                     0.938 R²   (0.906 R² .. 0.999 R²)
mean                 22.88 ms   (22.19 ms .. 24.93 ms)
std dev              2.331 ms   (903.9 μs .. 4.235 ms)
variance introduced by outliers: 46% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 23
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day23.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d23p]* / *[Code][d23g]*

[d23p]: https://adventofcode.com/2022/day/23
[d23g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day23.hs
[d23s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day23.md



### Day 23 Benchmarks

```
>> Day 23a
benchmarking...
time                 89.66 ms   (89.07 ms .. 90.05 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 89.07 ms   (88.57 ms .. 89.34 ms)
std dev              648.5 μs   (325.0 μs .. 988.8 μs)

* parsing and formatting times excluded

>> Day 23b
benchmarking...
time                 7.201 s    (7.131 s .. 7.283 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 7.200 s    (7.188 s .. 7.211 s)
std dev              14.09 ms   (5.962 ms .. 19.15 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 24
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day24.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d24p]* / *[Code][d24g]*

[d24p]: https://adventofcode.com/2022/day/24
[d24g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day24.hs
[d24s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day24.md



### Day 24 Benchmarks

```
>> Day 24a
benchmarking...
time                 591.9 ms   (572.7 ms .. 609.3 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 592.2 ms   (588.9 ms .. 594.6 ms)
std dev              3.244 ms   (1.187 ms .. 4.434 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded

>> Day 24b
benchmarking...
time                 1.552 s    (1.538 s .. NaN s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.536 s    (1.528 s .. 1.542 s)
std dev              8.241 ms   (3.646 ms .. 10.96 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 25
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2022/day25.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d25p]* / *[Code][d25g]*

[d25p]: https://adventofcode.com/2022/day/25
[d25g]: https://github.com/mstksg/advent-of-code/blob/main/2022/AOC2022/Day25.hs
[d25s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2022/day25.md



### Day 25 Benchmarks

```
>> Day 25a
benchmarking...
time                 8.245 μs   (8.232 μs .. 8.259 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 8.235 μs   (8.227 μs .. 8.244 μs)
std dev              27.27 ns   (21.45 ns .. 33.15 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*


