[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / [2022](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022) / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / 2024

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024#day-1)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2024/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2024/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/master/2024/AOC2024/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2024/day01.md

Day 1 is always a Haskell warmup :)

One nice way to get both lists is to parse `[(Int, Int)]` and use `unzip ::
[(a,b)] -> ([a], [b])]`, getting a list of pairs into a pair of lists.

Once we have our two `[Int]`s, part 1 is a zip:

```haskell
part1 :: [Int] -> [Int] -> Int
part1 xs ys = sum $ map abs (zipWith subtract xs ys)
```

Part 2 we can build a frequency map and then map a lookup:


```haskell
import qualified Data.Map as M

part2 :: [Int] -> [Int] -> Int
part2 xs ys = sum $ map (\x -> x * M.findWithDefault 0 x freqMap) xs
  where
    freqMap :: M.Map Int Int
    freqMap = M.fromListWith (+) (map (,1) ys)
```




