[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / [2022](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022) / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / [2024](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024) / [2025](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025) / 2026

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026#day-1)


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


