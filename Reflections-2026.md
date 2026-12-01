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
time                 225.7 μs   (224.6 μs .. 227.5 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 227.2 μs   (225.6 μs .. 231.5 μs)
std dev              8.673 μs   (3.231 μs .. 15.69 μs)
variance introduced by outliers: 35% (moderately inflated)

* parsing and formatting times excluded

>> Day 01b
benchmarking...
time                 227.4 μs   (223.8 μs .. 232.6 μs)
                     0.997 R²   (0.993 R² .. 1.000 R²)
mean                 224.7 μs   (222.9 μs .. 229.4 μs)
std dev              9.393 μs   (5.063 μs .. 17.48 μs)
variance introduced by outliers: 39% (moderately inflated)

* parsing and formatting times excluded
```


