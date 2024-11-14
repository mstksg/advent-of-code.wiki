[2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / 2023

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023#day-1)
* [Day 2](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023#day-2)
* [Day 5](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023#day-5)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2023/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2023/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/master/2023/AOC2023/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2023/day01.md

This year's day 1 was definitely a little spicier than most!  But Haskell's
stream processing works well for us, again.

First let's get a nice utility function to make a number the first and last
seen digit:

```haskell
firstAndLast :: [Int] -> Int
firstAndLast xs = head xs * 10 + last xs
```

And now we have to figure out how to extract the digits from each part.  For
part 1, we need only to extract all of the `isDigit` characters:

```haskell
extract1 :: String -> [Int]
extract1 = map digitToInt . filter isDigit
```

For part 2, it's a little bit trickier: we can look at each position and see if
it is a new number string:

```haskell
extract2 :: String -> [Int]
extract2 = mapMaybe isNumberString . tails
  where
    isNumberString :: String -> Maybe Int
    isNumberString str = listToMaybe
      [ d
      | (numStr, d) <-
          [ ("one",1), ("two",2), ("three",3)
          , ("four",4), ("five",5), ("six",6)
          , ("seven",7), ("eight",8), ("nine",9)
          ]
      | numStr `isPrefixOf` str
      ]
```

Note that `tails` is a function that takes `"abc"` and returns
`["abc","bc","c"]`, allowing us to look at each position in order.

And that gives us the solutions:

```haskell
day01 :: (String -> [Int]) -> String -> Int
day01 extractor = sum . map (sum . extractor) . lines

day01a = day01 extract1
day01b = day01 extract2
```






Day 2
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2023/day02.md`.  If you want to edit this, edit that file instead!
-->

*[Prompt][d02p]* / *[Code][d02g]* / *[Standalone][d02s]*

[d02p]: https://adventofcode.com/2023/day/2
[d02g]: https://github.com/mstksg/advent-of-code/blob/master/2023/AOC2023/Day02.hs
[d02s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2023/day02.md

This one was definitely a bit too heavy on the parsing side heh. But maybe the
more interesting Haskell insight would be that we can use a nice data type --
`V3` from the *linear* library (`data V3 a = V3 a a a`) to make the actual
solving logic very simple.  I've always held that `V2` and `V3` are pretty much
some of the most useful non-standard data types for advent of code, and they
were pretty helpful today.  They have the most convenient `Num`, `Functor`,
`Applicative`, `Foldable`, and `Traversable` instances!

If we encode each "set" as `V3 <red> <green> <blue>`, then the filters and
checksums become very simple.

For part 1, we need to see if all `V3 Int`s in a line are legal.  We can
implement that as `all isLegal`:

```hasell
isLegal :: V3 Int -> Bool
isLegal colorVec = and do
  allowed <- V3 12 13 14
  amount <- colorVec
  pure (amount <= allowed)
```

It reads a little silly, but you just have to remember that `and` just checks
if every item is true, and here the `do` notation semantics are to compare each
`allowed` and `amount` point-wise, first the red-by-red, then the
green-by-green, and then the blue-by-blue.

Part 2 is a little simpler, we just need to aggregate the max per-color, and
then find the product:

```haskell
calcPower = product . foldr (liftA2 max) 0
```

where `liftA2 max (V3 x y z) (V3 a b c) = V3 (max x a) (max y b) (max z c)`,
and `0` for `V3` is `V3 0 0 0`.  And `product` works like how you'd think.

Going back to parsing, one neat way we can leverage `V3` is with its `Functor`
instance:

```
-- [("red", 1), ("blue", 2), ("green", 6)] => V3 1 6 2
pairUp :: [(String, Int)] -> V3 Int
pairUp pairs = do
    color <- V3 "red" "green" "blue"
    pure $ fromMaybe 0 (lookup color pairs)
```

This performs an action per-color and fills in the spot with the result of
`lookup`, with `0` if the lookup fails.





Day 5
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2023/day05.md`.  If you want to edit this, edit that file instead!
-->

*[Prompt][d05p]* / *[Code][d05g]* / *[Standalone][d05s]*

[d05p]: https://adventofcode.com/2023/day/5
[d05g]: https://github.com/mstksg/advent-of-code/blob/master/2023/AOC2023/Day05.hs
[d05s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2023/day05.md

Another year and another puzzle where I feel like using Haskell's
[data-interval][] is cheating :)  It lets us work with ranged intervals and
gives us types like `IntervalSet` (a set of intervals) and `IntervalMap`
(mapping intervals to values), but with the correct implementations of map
intersection, set intersection, etc. that is aware of how intervals work.  We 
can generate a single `Interval`:

[data-interval]: https://hackage.haskell.org/package/data-interval

```haskell
import Data.Interval (Interval)
import qualified Data.Interval as IV

fromRange :: Int -> Int -> Interval Int
fromRange x len = IV.Finite x IV.<=..< IV.Finite (x + len)
```

The main type we will be using here is the `IntervalMap` type.  We will use it 
to map intervals to deltas: if you fall inside the interval, your value will 
update by `+ delta`.

```haskell
import Data.IntervalMap.Strict (IntervalMap)
import qualified Data.IntervalMap.Strict as IVM

-- | Takes in the (a, b, c) triples that the problem gives map chunks
buildMap :: [(Int, Int, Int)] -> IntervalMap Int Int
buildMap = IVM.fromList
         . map (\(dest, src, len) -> fromRange src len, dest - src)
```

Now we can run it on a single point:

```haskell
convertSingle :: Int -> IntervalMap Int Int -> Int
convertSingle x mp = case IVM.lookup x mp of
  Nothing    -> x           -- the value is not in any known interval
  Just delta -> x + delta   -- that interval has the given delta
```

So part 1 is simply finding the minimum after iterating `convertSingle` across 
every range:

```haskell
day05a :: [IntervalMap Int Int] -> [Int] -> Int
day05a imaps = minimum . map (\s0 -> foldl' convertSingle s0 imaps)
```

Part 2 is where it gets interesting.  We actually want to keep track of an 
`IntervalSet` -- the set of all intervals that we have seeds at.  We need to 
write a function `convertMany` that takes an `IntervalSet` and runs that 
interval set through an `IntervalMap` appropriately.

To do this, we find all of the "misses" (the intervals in the `IntervalSet` 
that aren't mapped) and the "hits" (the intervals in the `IntervalSet` that do 
exist in the map, shifted by the delta) and then recombine it:

```haskell
import Data.IntervalSet (IntervalSet)
import qualified Data.IntervalSet as IVS

convertMany :: IntervalMap Int Int -> IntervalSet Int -> IntervalSet Int
convertMany mp xs = misses <> hits
  where
    -- dummy map corresponding to putting `()` at every interval in our
    -- `IntervalSet`, needed because interval map functions require maps
    tempMap :: IntervalMap Int ()
    tempMap = IVM.fromList . map (,()) . IVS.toList $ xs

    misses = IVM.keysSet $ tempMap `IVM.difference` mp
    hits =
      IVS.fromList
        . map (\(iv, delta) -> IV.mapMonotonic (+ delta) iv)
        . IVM.toList
        $ IVM.intersectionWith const mp tempMap
```

And run it all together with:

```haskell
day05b :: IntervalSet Int -> [IntervalMap Int Int] -> IntervalSet Int
day05b = foldl' convertMany
```




